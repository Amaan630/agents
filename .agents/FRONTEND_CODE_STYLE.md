# Frontend Code Style

Frontend code should optimize for product correctness, scannability, and change-resistance.

The goal is not to make Vue code clever.
The goal is to make feature behavior easy to find, easy to reason about, and hard to accidentally break.

## Core Principles

### Read Existing Composables Before Editing

Before changing a non-trivial Vue component or route page, inspect the nearby
`use*.ts` files that already own similar behavior.

This is mandatory when touching:

- route pages under `resources/js/pages`
- project media components under `resources/js/components/projects`
- any component that already imports a `use*` function
- any component where the change adds refs, computed values, watchers,
  lifecycle hooks, async actions, or permission/display rules

Use `rg --files resources/js | rg '(^|/)use[A-Z].*\.ts$'` or an equivalent
file search, then read the local composables closest to the component you are
editing. Follow their shape unless there is a concrete reason not to.

If existing files use composables such as `useSelectedImageGallery`,
`useProjectOutputVideos`, `usePublicProjectImageActions`,
`usePublicProjectVideoActions`, or a feature-specific page composable, new
behavior for that same product area must join that pattern.

### Code Must Be Scannable

Unscannable code is spaghetti code.

If a component has many equal-level refs, watchers, and helper functions for one feature, the feature is spread out too much.

Bad shape:

```ts
const activeThingId = ref(null);

watch(...);

function openThing() {}

function closeThing() {}

function assignThing() {}

function removeThing() {}
```

Better shape:

```ts
const thingFlow = useThingFlow();
```

Then the template reads like:

```vue
@click="thingFlow.open(item)"
@assign="thingFlow.assign(item, value)"
@cancel="thingFlow.close"
```

This keeps the component readable while preserving explicit behavior.

Do not satisfy this rule by creating `useThingFlow()` as a local function inside
the same `.vue` file when the flow has state, lifecycle, async work, or product
rules. That is still hidden helper sprawl. Put the composable in a `use*.ts`
file next to the feature/component that owns the behavior.

### Feature Behavior Belongs Behind a Named Boundary

When several pieces of state and behavior belong to the same product feature, group them behind one named object.

Examples:

```ts
const localCaptures = useLocalCaptureCollection();
const roomTagging = useCaptureRoomTagging(emit);
```

This is intentionally close to object-oriented design:

- the feature has a name
- the feature owns its own state
- the feature exposes a small command surface
- the component does not host all internals directly

Use Vue composables for this when reactivity matters. Treat the composable as an object boundary, not as a bag of random refs.

For stateful feature behavior, "use a composable" means an imported `use*.ts`
module, not a cluster of top-level functions inside the component file.

Allowed to stay local in a `.vue` file:

- a one-line event adapter such as `handleFileSelection(event)`
- a small formatting value used only by markup
- simple prop wiring with no state transitions

Must move to a `use*.ts` composable:

- two or more refs/computed values that describe the same product concept
- any watcher or lifecycle hook used for feature behavior
- any async command, fetch, share, upload, download, delete, save, or submit
  flow
- any permission/display rule such as `canDownload`, `canDelete`,
  `shouldShowHeader`, `hasSourceMedia`, or locked/unlocked state
- any group of methods that read like verbs for the same noun

Bad:

```ts
const isPanelOpen = ref(false);
const isPanelPinned = ref(false);
const sentinel = ref<HTMLElement | null>(null);

function togglePanel() {}
function updatePanelPinning() {}
```

Better:

```ts
const sourceDisclosure = usePublicProjectSourceDisclosure(props);
```

Where `usePublicProjectSourceDisclosure` lives in a nearby
`usePublicProjectSourceDisclosure.ts` file.

### Avoid Equal-Level Helper Sprawl

Do not split one feature across multiple peer-level component methods just because the methods are short.

If the methods are all verbs for the same noun, they probably belong together.

Bad:

```ts
function openRoomTagEditor() {}
function assignRoom() {}
function closeRoomTagEditor() {}
function deleteTaggedCapture() {}
```

Better:

```ts
const roomTagging = useCaptureRoomTagging();
```

With:

```ts
roomTagging.open(capture);
roomTagging.assign(capture, roomName);
roomTagging.close();
roomTagging.remove(capture);
```

Do not move this sprawl into local "mini-composables" at the top of the same
component. If extracting creates a named object with state or commands, extract
it to a real imported composable file.

### Components Should Read as Composition

A good component should mostly show:

- inputs
- owned feature objects
- derived render data
- lifecycle wiring
- template composition

It should not read like a pile of unrelated procedures.

If a component gets hard to scan, extract by product feature, not by generic helper category.

A page component should not define several top-level feature owners itself.
This is still too much page ownership:

```ts
function usePageDownloads() {}
function usePageDisclosure() {}
function usePageChrome() {}

const downloads = usePageDownloads(props);
const disclosure = usePageDisclosure(props);
const chrome = usePageChrome(props);
```

The route page should import those feature owners:

```ts
const downloads = usePublicProjectDownloads(props);
const disclosure = usePublicProjectSourceDisclosure(props);
const chrome = usePublicProjectPageChrome(props);
```

Then the `.vue` file reads as composition instead of implementation.

## State And Ownership

### Own State At The Smallest Durable Boundary

State belongs where the product concept lives.

Examples:

- browser media state belongs in the video player surface
- local captures belong in the ready capture state
- room-tagging editor state belongs in the capture rail
- layout math belongs in a pure layout module

Do not lift local state to a route page unless multiple sibling regions truly need to coordinate through it.

If multiple sibling regions do need to coordinate through shared state, that is
usually a reason to create a page-level composable, not to keep the state and
all commands directly in the route component.

### Use Closed State Where It Clarifies Legal Modes

Use explicit state shapes for meaningful UI modes.

Good examples:

```ts
type VideoCaptureState =
    | { kind: 'processing'; message: string }
    | { kind: 'failed'; message: string }
    | { kind: 'ready'; videoUrl: string };
```

Avoid loose combinations like:

```ts
const loading = ref(false);
const error = ref(null);
const data = ref(null);
```

Unless the state is genuinely trivial.

### Watchers Are A Smell Unless They Express A Boundary

Watchers are allowed, but they should be rare and justified by an external boundary.

Appropriate watcher examples:

- syncing to a browser API
- responding to resize observer state
- reacting to route/page props

Suspicious watcher examples:

- cleaning up state that should be owned by a feature object
- coordinating many local refs
- patching over awkward component structure

If a watcher only exists because feature state is spread across the component, refactor the feature boundary.

When a watcher or lifecycle hook survives the refactor, it should usually live
inside the composable that owns the external boundary. The component should
import the owner and call its commands.

## Data And Mutation

### Keep Domain Collections Behind Collection Objects

If a local collection has lifecycle, derived options, mutation rules, or cleanup, create a collection owner.

Example:

```ts
const localCaptures = useLocalCaptureCollection();
```

That owner should expose commands:

```ts
localCaptures.store(frame);
localCaptures.assignRoom(capture, roomName);
localCaptures.remove(capture);
localCaptures.dispose();
```

This is better than spreading collection mutations across the component.

### Avoid Recomputing What Can Be Maintained Intentionally

Do not scan an entire collection on every reactive pass if the data can be maintained at the mutation boundary.

For example, room options should be updated when a room is assigned, not repeatedly recomputed from every capture unless there is a strong reason.

### Emit Clean Domain Objects

Do not leak layout-augmented objects or view-only fields through component events.

If layout code adds fields like `anchorX`, `connectorPath`, or `offsetPx`, those fields must stay inside the rendering boundary.

Events should emit the clean product object.

## Layout And UI Logic

### Shared Layout Rules Belong In Pure Functions

If multiple UI elements depend on the same positioning rule, extract that rule once.

Example:

- thumbnail edge protection
- dropdown edge protection
- connector paths
- hover-expanded capture groups

Do not let one element use pure layout math while another uses hardcoded template classes for the same rule.

### Prefer Pure Layout Tests

Layout rules should be testable without browser simulation when possible.

Good test targets:

- exact connector start point
- edge-protected thumbnail center
- edge-protected dropdown offset
- hover group spacing

Keep the browser for final visual confidence, not as the only way to validate layout correctness.

### Avoid Accidental Scroll Containers

Do not add `overflow-auto`, `overflow-x-auto`, or forced `min-w` unless the product explicitly needs a nested scroll region.

Nested scrollbars inside editor surfaces are usually wrong.

If content grows, the page should usually grow.

### Keep Click-Away Behavior Local

Avoid document-level listener patterns for ordinary UI dismissal.

Bad:

```ts
onMounted(() => {
    document.addEventListener('pointerdown', closeFromOutsidePointer);
});
```

Prefer a rendered local click-away layer when a popover/editor is open:

```vue
<div
    v-if="roomTagging.isOpen.value"
    class="fixed inset-0"
    @pointerdown="roomTagging.close"
/>
```

This keeps the behavior visible in the component tree, avoids global event lifecycle wiring, and makes tests target a real UI boundary instead of a simulated document event.

## Template Style

### Keep Interpolation On Content Lines

Prefer:

```vue
<span>{{ time(value) }}</span>
```

Avoid:

```vue
<span>{{
    time(value)
}}</span>
```

If a line is too long, move the expression behind a short named function or computed value.

### User-Facing Copy Must Not Be Technical

Do not expose implementation details in page copy.

Bad:

```text
Screenshots appear aligned to their video position.
```

Good:

```text
Add screenshots from the walkthrough.
```

The UI should speak in product tasks, not developer implementation notes.

### Internal Tool UI Should Be Dense And Direct

Default to:

- compact text
- restrained spacing
- minimal panels
- clear controls
- simple surfaces

Avoid giant marketing-style cards, oversized headings, and decorative empty states inside the app.

For editor/player flows, controls should feel attached to the working surface instead of boxed into separate admin-card sections.

Roundedness is allowed when it improves control affordance, especially for dropdowns, cards, and interactive chips.

## File Organization

### Organize By Product Ownership

Files should teach the feature.

Prefer names like:

```text
CaptureRail.vue
CaptureRoomTagEditor.vue
captureRoomTagging.ts
localCaptureCollection.ts
captureRail.ts
```

Avoid vague dumps like:

```text
helpers.ts
utils.ts
stuff.ts
```

### Use Absolute Imports

Use `@/` imports for application files.

Prefer:

```ts
import CaptureRail from '@/pages/dashboard/admin/projects/video-capture/CaptureRail.vue';
```

Avoid:

```ts
import CaptureRail from './CaptureRail.vue';
```

Absolute imports make ownership clearer and reduce path churn when feature files move.

### Nontrivial Files Need A Header Comment

Add a short comment explaining:

- what the file owns
- who calls it
- what guarantee it provides

Comments should be factual and lowercase.

Example:

```ts
/**
 * owns the browser-local capture collection before screenshots are persisted.
 * called by ReadyVideoCapture so capture storage, room names, and object URL cleanup stay together.
 */
```

## Tests

Frontend changes should include tests when behavior changes.

Prefer:

- pure TypeScript tests for layout/state math
- component tests for emitted events and rendered contracts
- browser checks only for final visual confidence or browser-only behavior

Do not rely on manual browser checking alone for interaction logic.

## Summary

Frontend code should look like composed product objects, not scattered event handlers.

When a user-facing feature emerges, give it a name, give it an ownership boundary, keep its state and behavior together, and expose a small command surface to the component that renders it.
