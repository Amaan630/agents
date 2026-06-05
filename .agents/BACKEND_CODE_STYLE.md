# Backend Code Style

This document is a portable backend engineering manual.
Its purpose is not to describe one repository.
Its purpose is to force any human or AI writing backend code to produce code that is structurally resistant to bugs.

This is not a style guide in the cosmetic sense.
It is a correctness guide.

If you follow this document strictly, the code you write should become:

- smaller
- tighter
- more explicit
- easier to test
- easier to change
- far less likely to contain hidden invalid states

If you violate these rules, you are not merely writing code in a different style.
You are permitting bugs.

---

## 1. The Goal

The goal of backend code is not to "work."
The goal is to make incorrect behavior difficult or impossible to express.

Most software bugs do not come from mysterious runtime chaos.
They come from loose structure.

A bug exists because somewhere the code allowed one of these things:

- a value existed in a state the author did not mean to allow
- a function accepted data that was too weakly typed for what it actually required
- a class had too many responsibilities and hid a bad interaction
- a branch existed because earlier code failed to narrow the problem enough
- state was represented ambiguously
- side effects were coupled together in a way the author could not fully reason about

The cure is not "be careful."
The cure is to structure the code so tightly that the wrong thing cannot be passed, cannot be represented, or cannot happen without being explicit.

This document assumes the following standard:

The safest code is code whose moving parts are so small, and whose types are so exact, that the room available for bugs is minimal.

If a block of code is large enough that a human must "keep a lot in their head" to verify it, it is too large.

If a type is broad enough that the reader must "remember" what values are allowed, it is too broad.

If a function receives data that "should already be validated," it is insufficiently typed.

If a domain state can be represented incorrectly, the model is wrong.

---

## 2. Core Philosophy

These are the governing principles.
Everything else in this document is a consequence of them.

### 2.1 Parse, don't trust

Raw input is hostile until parsed.

Raw input includes:

- HTTP requests
- queue payloads
- database rows read into untyped structures
- external API responses
- environment variables
- files
- cache values
- CLI arguments
- event payloads from external systems

Do not let raw input flow inward.
Parse it immediately at the boundary into strict internal types.

From that point on, internal code should operate on types that already guarantee the invariants they need.

### 2.2 Make invalid states unrepresentable

This is the central rule.

If a domain concept has three valid states, model three states.
Do not model it as:

- two booleans
- a nullable string
- a string with "known possible values"
- an array with optional keys that imply modes

Use:

- enums
- sum types / tagged unions / sealed hierarchies
- narrow value objects
- distinct DTOs for distinct cases

If the invalid state can still be constructed, the model is still too weak.

### 2.3 Tight code is safer code

The smaller the unit, the easier it is to verify.

Therefore:

- methods should be short
- classes should be narrowly scoped
- pipelines should be decomposed into named steps
- decisions should be isolated from side effects
- orchestration should be isolated from implementation
- mutation should be isolated from pure transformation whenever possible

A good backend is not one giant "service" that contains the whole feature.
A good backend is a graph of very small, obvious units.

### 2.4 Every type should carry meaning

Do not pass `string` when you mean `EmailAddress`.
Do not pass `array` when you mean `CreateOrder`.
Do not pass `bool` when you mean `PublishMode`.

Primitive obsession causes bugs because primitives erase meaning.

Types exist to encode meaning.
Use them.

### 2.5 Every dependency should be visible

A class should reveal what it needs.
Its constructor or method signature should make its dependencies obvious.

Avoid hidden dependencies such as:

- service locators buried inside methods
- global mutable state
- magical conventions not visible from the type signature

The more hidden the dependency, the more surprising the bug.

### 2.6 Every side effect should be deliberate

Side effects must stand out.

Writing to the database, dispatching jobs, publishing events, sending emails, writing files, mutating caches, and calling external services are not incidental.
They are the dangerous parts.

Structure code so that side effects happen in small, named, visible places.

### 2.7 Explanation is part of correctness

Non-trivial code must be documented in a way that explains:

- what it does
- why it exists
- where it sits in the flow
- what assumptions it relies on

If future readers cannot reliably understand the code, then the code is not safe.

Comments are not decorative in this style.
They are part of the type boundary for human readers.

If the code is structurally correct but hard to navigate, the code is still unsafe.

Every newly introduced backend class must have a class docblock that explains:

- what the class does
- why this responsibility needs to exist as its own boundary
- when a frontend user reaches this code path in product terms

This is not optional decoration.
It is part of making the backend navigable and auditable.

---

## 3. The Required Thought Process Before Writing Code

When given a task, do not begin by typing.
Begin by reducing ambiguity.

Follow this exact order.

### 3.1 Define the domain fact

Ask: what is the real thing being modeled?

Not "I need to add a field."
Not "I need an endpoint."

The actual question is:

What domain fact or transition is being introduced?

Examples:

- a user can register
- an upload can expire
- a report can trigger moderation
- a payment can be captured
- an account can be suspended

If you cannot state the domain fact clearly, you are not ready to write code.

### 3.2 Define the boundary

Ask where messy data enters.

Examples:

- HTTP controller
- queue worker
- webhook handler
- scheduled job
- external API client
- config loader

Mark this boundary explicitly.
That is where parsing belongs.

### 3.3 Define the invariants

Ask what must always be true once the data is inside the system.

Examples:

- email is syntactically valid
- amount is non-negative and in minor units
- order line count is at least one
- user id is present
- status is one of the allowed states
- transcript and embedding dimensions align

Write code so internal types guarantee these invariants.

### 3.4 Define the legal states

List the actual states.
Do not infer them later from booleans.

Bad:

- `isPending`
- `isApproved`
- `isRejected`

Good:

- `ModerationStatus::Pending`
- `ModerationStatus::Approved`
- `ModerationStatus::Rejected`

### 3.5 Define the transitions

Ask what can change state, and from what, to what.

Example:

- pending -> approved
- pending -> rejected
- pending -> manual_review

If a transition is illegal, the code should reject or prevent it explicitly.

### 3.6 Define the smallest valid units

Ask what the smallest useful pieces are:

- parse request
- persist entity
- compute score
- dispatch follow-up event
- serialize response

Each piece should become a function, method, or class small enough to reason about independently.

### 3.7 Choose the representations

Before writing logic, decide:

- which values deserve value objects
- which states deserve enums
- which requests deserve DTOs
- which result shapes deserve separate success/failure types
- which actions deserve a tagged union

Do this before implementation.
Do not retrofit correctness after writing loose code.

### 3.8 Respect database identifier limits up front

Do not let the framework invent long constraint or index names when the table name is already long.

This is a correctness issue, not a cosmetic issue.

MySQL identifier names are limited to 64 characters.
Laravel's default foreign key and index naming scheme concatenates:

- table name
- column name
- suffix like `_foreign` or `_index`

That means long table names can produce migrations that fail at runtime even though the PHP code looks valid.

Required rule:

- if a migration creates foreign keys, unique constraints, or indexes on a long table name, give those constraints explicit short names

Examples of when to do this:

- pipeline-specific companion tables
- analytics tables
- verbose join tables
- any table whose name is already long enough that adding `_column_foreign` is risky

Bad:

```php
$table->foreignUuid('generated_video_variant_id')->constrained()->cascadeOnDelete();
$table->uuid('generated_video_variant_id')->unique();
```

Good:

```php
$table->uuid('generated_video_variant_id');
$table->unique('generated_video_variant_id', 'dilep_gvv_unique');
$table->foreign('generated_video_variant_id', 'dilep_gvv_fk')
    ->references('id')
    ->on('generated_video_variants')
    ->cascadeOnDelete();
```

Do not treat this as optional.
If the identifier length might be close to the MySQL limit, name it explicitly and keep it short.

### 3.9 Plan caching before writing queries

If a read operation will be cached, answer these questions before writing the query:

- what is the exact state this cache holds?
- what is the cache key, and where does it live?
- what events, writes, or transitions can make this cache stale?
- where in the codebase do those writes happen?
- is there more than one write path that invalidates it?

Do not write a cached read and plan invalidation later.
That pattern produces bugs that are invisible until production.

### 3.10 Only then write code

If you skip the steps above, you will default to:

- arrays
- booleans
- giant methods
- ad hoc checks
- brittle conventions

That is how bugs enter.

---

## 4. Architectural Laws

These are hard rules.

### 4.1 The boundary must parse

At every system boundary:

1. receive raw input
2. validate shape and primitive constraints
3. transform into strict internal types
4. never let the raw form leak inward

Boundary code may reject bad input.
Internal business logic should not need to keep re-checking it.

### 4.2 Internal functions may only accept data they can safely assume

If a function requires a valid email, it should accept `EmailAddress`, not `string`.

If a function requires a parsed order request, it should accept `CreateOrder`, not `array`.

If a function requires one of a closed set of modes, it should accept an enum or tagged union, not a string.

### 4.3 Controllers, handlers, and jobs are orchestration layers

Their job is to:

- parse input
- call the correct units
- sequence the flow
- return or emit the result

Their job is not to contain business complexity.

### 4.4 Business logic lives in small, named units

Create classes or functions whose names describe one operation.

Examples:

- `RegisterUser`
- `ApplyModerationDecision`
- `CreateReport`
- `ResolvePlaybackUrls`
- `ComputeRecommendationScore`

Avoid names like:

- `Service`
- `Helper`
- `Manager`
- `Utils`

unless the name is still precise and earns its abstraction.

### 4.5 Persistence types are not business logic dumping grounds

ORM models should represent persistence concerns:

- fields
- casts
- relations
- scopes

Do not bury system orchestration in them.

### 4.6 Side effects should be decoupled when one action has many consequences

If one action triggers multiple downstream concerns, use events or another explicit decoupling mechanism.

One state change should not force one class to know everything that follows from it.

### 4.7 Multi-stage processes should be pipelines

If a process naturally has stages, name the stages and isolate them.

Bad:

- one 150-line method that fetches, transforms, filters, stores, and emits

Good:

- parse input
- fetch candidates
- compute result
- persist
- notify

Each as separate named units.

### 4.8 Success and failure are different shapes

If an operation can succeed or fail meaningfully, model those as different types, not a mixed bag.

Examples:

- `TranscriptionSuccess` / `TranscriptionFailure`
- `EmbeddingSuccess` / `EmbeddingFailure`
- `AuthenticatedUser | null` only if null is truly sufficient and unambiguous

If failure has meaning, give it a type.

---

## 5. How Code Must Be Organized

Use feature-first organization.

The top-level unit should usually be a domain or feature, not an abstract layer.

A feature may contain folders like:

- `Http`
- `Data`
- `Logic`
- `Models`
- `Contracts`
- `Implementations`
- `Events`
- `Listeners`
- `Jobs`
- `Pipeline`
- `Resources`
- `Enums`
- `Support`

Do not create all of them by default.
Create only what the feature actually needs.

### 5.1 Organize around user experience when the code represents a workflow

Not all backend structure should be domain-static.
Some backend systems are best understood as user-facing or system-facing workflows.

Examples:

- onboarding flow
- checkout flow
- content generation flow
- scraping flow
- apply-to-job flow
- moderation review flow
- export flow

When the main complexity is sequential workflow rather than stable domain modeling, organize the code to mirror the workflow the user or system is actually moving through.

That means the file tree should help a reader answer:

- what flow is this part of?
- where in the flow does this code belong?
- what comes before this?
- what comes after this?

If the clearest representation of the system is a workflow, let the structure reflect the workflow.

### 5.2 Use workflow folders when sequence is the primary architecture

For workflow-heavy systems, it is often better to group code under a workflow folder than to scatter it across generic layers.

Examples:

- `ScraperWorkflow/`
- `ApplyerWorkflow/`
- `CheckoutWorkflow/`
- `ModerationWorkflow/`

Inside that workflow folder, keep all workflow-specific pieces together.

If the workflow is strongly sequential, explicit step folders are preferred.

Examples:

- `Step01CollectTargets/`
- `Step02FetchDetails/`
- `Step03FilterJobs/`
- `Step04GenerateApplication/`
- `Step05SubmitApplication/`

This is especially useful when:

- order matters
- each step transforms output from the previous step
- debugging often requires tracing progression through a sequence
- the user's experience is best understood as a journey through steps

The directory structure should reveal the UX flow at a glance.

### 5.3 Ordered step folders are only for real workflows

Do not number everything.

Step-prefixed folders are correct only when:

- there is a genuine sequence
- the sequence matters to correctness
- future maintainers benefit from seeing order in the tree itself

Do not use step prefixes for ordinary domain modules with no real progression.

Use them for workflow architecture, not for cosmetic organization.

### 5.4 Keep workflow code grouped under the workflow root

If you use workflow folders, keep workflow-specific code inside that workflow's namespace as much as possible.

Bad:

- workflow parser in one area
- workflow decision logic in another area
- workflow prompt builder elsewhere
- workflow persistence scattered globally

Good:

- one workflow root
- step folders or submodules inside it
- minimal integration points at the edges

If a piece of code exists mainly for a given workflow, it belongs under that workflow.

### 5.5 Feature-first and workflow-first are both valid, but choose intentionally

Use feature-first organization when the domain concept is primary.

Use workflow-first organization when the sequence of user or system actions is primary.

Examples:

Feature-first is usually better for:

- likes
- follows
- moderation decisions
- accounts
- payments

Workflow-first is usually better for:

- scraping pipelines
- application submission systems
- onboarding funnels
- multi-stage AI generation systems
- import/export pipelines

The rule is not "always use one."
The rule is "organize the tree by the thing a maintainer most needs to understand."

### 5.6 Feature cohesion rule

Related code should live together.

If one feature requires:

- request parsing
- domain logic
- events
- DTOs
- infrastructure adapters

those parts should remain clustered under the feature unless they are genuinely cross-cutting.

### 5.7 Shared code rule

Move code into shared modules only if:

- at least two separate features truly need it
- the abstraction is stable
- the shared form does not erase feature meaning

Do not create "shared" prematurely.
Premature sharing is another form of coupling.

---

## 6. File-Level Standards

### 6.1 Strict typing is mandatory

Every backend file should opt into strict typing.

### 6.2 Namespaces must mirror directories

No ambiguity.
A reader should know where the file lives from the namespace.

### 6.3 Imports belong at the top

Do not use inline imports as a convenience.
Keep file dependencies visible.

### 6.4 One main type per file

Do not hide extra unrelated classes in a file.

### 6.5 File names must reveal purpose

Use names that expose role immediately:

- `CreateOrderRequest`
- `CreateOrder`
- `OrderCreated`
- `OrderStatus`
- `PaymentProvider`
- `StripePaymentProvider`

---

## 7. Data Modeling Rules

This section matters more than formatting.

### 7.1 Prefer value objects over primitive obsession

Whenever a primitive has domain meaning and invariants, wrap it.

Examples:

- `EmailAddress`
- `Username`
- `Money`
- `Percent`
- `VideoId`
- `Cursor`

A value object should usually:

- validate at creation
- be immutable
- expose a minimal API
- guarantee its own invariants

### 7.2 Prefer enums for finite states

If a value comes from a closed set, use an enum.

Examples:

- status
- mode
- type
- decision
- source

### 7.3 Prefer tagged unions / sum types for action families

If an operation has distinct variants with different meanings, model them distinctly.

Bad:

```php
executeLike(string $userId, string $videoId, bool $remove)
```

Good:

```php
execute(LikeAction $action)
```

where `LikeAction` has explicit variants.

### 7.4 Distinguish parsed input from persisted entities from output shapes

These are not the same thing.

Use different types for:

- parsed request input
- domain decisions
- persistence models
- serialized API output

Do not reuse one shape for all layers because it is convenient.
Convenience here causes coupling.

### 7.5 Null must mean one thing only

If a value is nullable, its absence must have one clear meaning.

If null can mean several things, model those things explicitly instead.

### 7.6 Arrays are not domain models

Arrays are acceptable at boundaries and serialization edges.
They are not acceptable as the main internal representation of meaningful domain data.

---

## 8. Function and Method Rules

### 8.1 Every function should do one thing

A function does one thing if its name fully explains its reason to exist.

If the name must contain "and," it is probably doing two things.

Examples of too much:

- validate request and create user and send email
- fetch data and transform it and cache it and log analytics

Split them.

### 8.2 Functions must be small enough to verify locally

The reader should not need to scan far to understand all relevant behavior.

As a practical standard:

- if a method contains multiple phases, extract
- if a method contains nested branching, extract
- if a method mixes persistence, transformation, and event emission, extract
- if a method requires extensive commentary to explain its flow, extract

The exact line count matters less than cognitive load.
But in practice, most methods should be short.

### 8.3 Separate decision from execution when useful

Often the safest shape is:

1. decide what action applies
2. execute that action

This reduces hidden branching.

### 8.4 Prefer explicit branching over clever compression

Readable code beats dense code.

Use `match`, small guards, or clearly named methods.
Avoid clever one-liners that hide meaning.

### 8.5 One side effect per small unit when possible

A small unit that writes to the database and emits an event may still be acceptable.
A unit that writes to the database, updates cache, sends email, logs analytics, and publishes two jobs is too broad.

---

## 9. Class Category Rules

## 9.1 Request / boundary classes

These classes exist to convert messy input into typed input.

They should:

- validate shape and primitive constraints
- perform parsing
- return strict DTOs or value objects

They should not:

- contain domain orchestration
- contain persistence logic
- leak raw arrays inward

## 9.2 Data transfer objects

DTOs should usually be:

- immutable
- small
- behavior-light
- named after the concept they carry

Use DTOs for:

- parsed input
- action descriptors
- success/failure outputs
- pipeline handoff objects

## 9.3 Logic classes

Logic classes should represent one meaningful operation.

They should:

- accept strict input
- perform one focused responsibility
- return a strict output or `void`

They should not:

- also act as controllers
- also act as serializers
- also act as infrastructure registries

## 9.4 Models

Models represent stored entities.

They may contain:

- field declarations
- casts
- relations
- scopes

They should not become a secondary service layer.

## 9.5 Contracts and implementations

Use contracts when behavior is genuinely swappable or infrastructure-dependent.

Examples:

- storage provider
- search provider
- moderation provider
- payment gateway

Do not create interfaces for every class by reflex.

## 9.6 Jobs

Jobs should orchestrate asynchronous flow.

They should:

- accept minimal immutable identifiers
- resolve dependencies through injection
- call small steps
- branch on typed results explicitly

They should not be giant hidden subsystems.

## 9.7 Events and listeners

Events represent facts that happened.
Listeners represent reactions.

Use them to decouple one action from multiple consequences.

Keep listeners tiny.
If a listener grows, delegate.

## 9.8 Resources / serializers

Serialization should be explicit.

Response code should:

- expose a stable shape
- avoid leaking persistence internals
- avoid hiding business logic

---

## 10. The Anti-Bug Rules

This section is the heart of the document.

If you want code that approaches "tight enough that bugs have nowhere to live," obey these rules aggressively.

### 10.1 Never pass a weaker type than the callee needs

If a function needs a validated concept, pass the validated concept.
Not the raw material from which it could be reconstructed.

### 10.2 Never encode a state machine with booleans

Booleans multiply nonsense states.

Two booleans give four possible states.
Three booleans give eight.

Most of those combinations are accidental.

Use explicit state representations.

### 10.3 Never rely on comments for invariants the type system could enforce

Bad:

- "must be non-empty"
- "caller must validate first"
- "should only be approved or rejected"

If the type can enforce it, enforce it.

### 10.4 Never let a large method become the integration point for new features

Large existing methods attract bugs because every new concern becomes "just add another block."

Do not inject feature code into an unrelated large method.
Extract new units and integrate minimally.

### 10.5 Never mix parsing with business logic with serialization

These are separate concerns.
Mixing them causes broad methods, weak types, and hidden assumptions.

### 10.6 Never represent absence ambiguously

If no value exists, there must be one reason.
If there are several reasons, create separate states.

### 10.7 Never hide important branching in string comparisons scattered across files

Closed decisions belong in enums or tagged types.

### 10.8 Never use "helper" as a design escape hatch

If you do not know what something is, you are not ready to name it.
If you cannot name it, you probably have not isolated the concept properly.

### 10.9 Never permit write-side side effects to be accidental

State changes must be obvious.
Do not bury them among formatting and plumbing.

### 10.10 Never widen a type to save time

If the correct type is hard to model, model it anyway.
That difficulty is a signal that the domain matters.

---

## 11. Comment and Docblock Policy

This document requires more explanation than many codebases.
That is deliberate.

### 11.1 Comments are mandatory for non-trivial backend code

Do not treat comments as optional cleanup.

If a file contains real behavior, state transitions, parsing, orchestration, or infrastructure concerns, it must explain itself.

The purpose is not verbosity.
The purpose is that a developer who did not build the feature must be able to open the file and understand:

- what this file owns
- what enters this file
- what leaves this file
- who calls it
- what assumptions are guaranteed after this point

### 11.2 Every non-trivial class should have a docblock

The docblock should explain:

- what the class does
- what role it plays
- who or what calls it

### 11.3 Every non-trivial public method should have a docblock

The method docblock should explain:

- what it does
- what it accepts conceptually
- what it returns or changes
- where it sits in the flow

### 11.4 Boundary and orchestration files require stronger explanation

The following files should almost always have especially explicit documentation:

- request parsers
- DTO constructors or parse factories
- controllers
- jobs
- pipeline steps
- events
- listeners
- contract implementations
- state transition logic

These files are where developers most often need to answer "how does this feature work?"

### 11.5 Comment style must be factual and architectural

Good comments describe:

- purpose
- placement
- assumptions
- flow

Bad comments describe:

- the obvious syntax
- feelings
- jokes
- vague summaries with no operational value

### 11.6 The two-sentence standard

A strong default for docblocks is:

1. sentence one says what the unit does
2. sentence two says where it is used or why it exists

That pattern is concise and high signal.

### 11.7 Required docblock examples

Use these as the default pattern.

Controller example:

```php
/**
 * Handles account registration requests at the HTTP boundary.
 * Called by the public auth route to parse input and hand the request to RegisterUser.
 */
final class RegisterController
{
    /**
     * Parse the request into a typed DTO, create the user, and return the API response.
     * Called when the frontend submits the registration form.
     */
    public function __invoke(RegisterRequest $request, RegisterUser $registerUser): JsonResponse
    {
        // ...
    }
}
```

Request parser example:

```php
/**
 * Validates and parses the registration payload at the HTTP boundary.
 * Used by RegisterController so only typed registration data reaches application logic.
 */
final class RegisterRequest extends FormRequest
{
    /**
     * Convert validated request input into a RegisterData DTO.
     * Called by RegisterController before registration logic begins.
     */
    public function toDTO(): RegisterData
    {
        // ...
    }
}
```

Logic class example:

```php
/**
 * Creates a new user account from parsed registration data.
 * Called by RegisterController after request parsing to execute the registration workflow.
 */
final class RegisterUser
{
    /**
     * Persist the user, create follow-up records, and return the typed result.
     * Called from the registration entrypoint to perform the core write-side behavior.
     */
    public function __invoke(RegisterData $data): RegisteredUser
    {
        // ...
    }
}
```

Job example:

```php
/**
 * Orchestrates the nightly statement generation workflow.
 * Called by the queue worker to run the statement pipeline asynchronously.
 */
final class GenerateStatementJob implements ShouldQueue
{
    /**
     * Run the workflow steps and persist the final statement state.
     * Called by Laravel's queue worker when the job is dequeued.
     */
    public function handle(LoadAccount $loadAccount, BuildStatement $buildStatement): void
    {
        // ...
    }
}
```

Parser/value object example:

```php
/**
 * Represents an email address that has already passed syntactic validation.
 * Constructed only through parse() so invalid email strings cannot enter the domain layer.
 */
final readonly class EmailAddress
{
    /**
     * Parse raw input into a valid EmailAddress value object.
     * Called at boundaries before email data reaches internal logic.
     */
    public static function parse(string $input): self
    {
        // ...
    }
}
```

### 11.8 If a new developer cannot tell where to start, the comments are insufficient

The standard is not merely that the code compiles.
The standard is that a new developer assigned a niche change can find the entrypoint and follow the flow without reverse-engineering the entire feature first.

---

## 12. How To Decompose Any Task

Use this procedure every time.

### 12.1 For a new endpoint

Create:

1. boundary request parser
2. typed input DTO
3. one or more focused logic units
4. response serializer if needed

Flow:

```text
route -> request parse -> typed DTO -> logic -> response
```

### 12.2 For a state transition

Create:

1. explicit state enum or union if not already present
2. transition logic unit
3. follow-up events if the transition has consequences

### 12.3 For an external integration

Create:

1. contract
2. implementation
3. typed input and output
4. boundary parsing around the external response

Never let external untyped payloads leak through your app.

### 12.4 For a background workflow

Create:

1. job with minimal constructor data
2. named steps
3. typed intermediate results
4. explicit success/failure branches

### 12.5 For a feature that touches many concerns

Do not spread ad hoc edits everywhere first.

Instead:

1. define the feature namespace
2. place its DTOs, logic, events, and infrastructure there
3. integrate at the edges with minimal changes elsewhere

---

## 13. Templates

These are shape templates, not framework-specific law.
Adapt syntax to the language and framework, but preserve the architecture.

### 13.1 Parsed input DTO

```php
final readonly class CreateAccount
{
    public function __construct(
        public EmailAddress $email,
        public Username $username,
        public PlaintextPassword $password,
    ) {}
}
```

### 13.2 Tiny logic unit

```php
final class RegisterUser
{
    public function __invoke(CreateAccount $input): RegisteredUser
    {
        // one focused operation
    }
}
```

### 13.3 Tagged action family

```php
abstract readonly class ModerationAction
{
    public function __construct(public string $entityId) {}
}

final readonly class Approve extends ModerationAction {}
final readonly class Reject extends ModerationAction {}
final readonly class Escalate extends ModerationAction {}
```

### 13.4 Explicit result variants

```php
interface PaymentResult {}

final readonly class PaymentSucceeded implements PaymentResult
{
    public function __construct(public PaymentId $paymentId) {}
}

final readonly class PaymentDeclined implements PaymentResult
{
    public function __construct(public DeclineReason $reason) {}
}
```

### 13.5 Pipeline shape

```text
parse input
-> load aggregate
-> compute decision
-> persist change
-> emit event
-> serialize result
```

Each arrow should ideally correspond to a named small unit.

---

## 14. What The Final Code Should Feel Like

The final code should feel inevitable.

A reader should be able to look at it and conclude:

- there is one obvious place input is parsed
- there is one obvious representation of each state
- each class has one reason to change
- side effects are visible
- invalid data cannot silently flow inward
- the next maintainer will not need folklore to edit it safely

It should not feel clever.
It should feel constrained.

It should feel like every line had to justify its existence.

---

## 15. Smells That Mean The Design Is Wrong

If you see any of these, stop and redesign.

- a controller contains real business logic
- a request parser returns an array
- a function accepts data and immediately starts validating it again
- an operation is controlled by multiple booleans
- a large method gains a new conditional block for every feature
- one class parses input, writes data, emits events, and builds output
- a model contains orchestration logic
- an external API response is passed around as a raw structure
- null means several different things
- comments say "caller must ensure..."
- type signatures are broad and comments carry the real contract
- names like `Helper`, `Service`, `Manager`, or `Utils` appear without a precise meaning
- readers must remember magic strings to understand branching
- a cache key is constructed from a raw string literal in two or more separate places
- cache invalidation is described as "handled by TTL"
- a cached read exists but no invalidation logic can be found in the codebase
- cache keys are defined in helpers or utilities unrelated to the data they identify
- invalidation happens in a listener that is not named after its purpose

---

## 16. Final Checklist

Before considering a task complete, verify:

- The boundary is explicit.
- Raw input is parsed immediately.
- Internal code receives strict types only.
- Invalid states are modeled out, not merely guarded against.
- State machines use enums or tagged unions, not boolean soup.
- Methods are small enough to verify locally.
- Classes do one thing.
- Side effects are visible and intentional.
- Parsing, business logic, persistence, and serialization are not mixed together.
- External integrations are isolated behind contracts or explicit adapters when appropriate.
- Success and failure have distinct shapes when meaningfully different.
- Docblocks explain role and flow for non-trivial units.
- The code is more constrained after your change, not less.
- All cached reads have cache keys defined as named methods or constants on the owning class.
- All invalidation cases were identified before the cache was written.
- Invalidation is explicit and located in or near the write path that causes staleness.
- TTL is not used as a substitute for correctness.

---

## 17. Caching

Caching is not an optimization layer bolted on after the feature works.
It is a domain concern with the same structural requirements as any other part of the system.

When you cache something, you introduce a second source of truth.
That second source will diverge from the database unless you model the divergence explicitly and eliminate it through deliberate invalidation.

This is not optional hygiene.
It is correctness.

### 17.1 Plan invalidation before writing the cache

Before you write any cached read, answer these questions:

- what is the exact state this cache holds?
- what events, writes, or transitions can make that state stale?
- where in the codebase do those writes happen?
- are there multiple write paths that touch this data?

If you cannot answer all four, you are not ready to cache.

Do not cache first and plan invalidation later.
That pattern produces bugs that are invisible until production.

### 17.2 Cache keys belong to the class or pipeline they describe

A cache key is a contract.
It binds the writer, the reader, and the invalidator to the same identity.

Cache keys must be:

- defined as named constants or named static methods
- located on the class or pipeline step that owns the data they identify
- used by reference everywhere, never duplicated as raw strings

Bad:

```php
Cache::remember('user_profile_' . $userId, 3600, fn() => ...);
// elsewhere:
Cache::forget('user_profile_' . $userId);
```

Good:

```php
final class UserProfile
{
    public static function cacheKey(UserId $userId): string
    {
        return 'user_profile:' . $userId->value;
    }
}

Cache::remember(UserProfile::cacheKey($userId), 3600, fn() => ...);
Cache::forget(UserProfile::cacheKey($userId));
```

The key definition lives on the type it describes.
Every read and every invalidation uses the same method.
No coordination by memory required.

### 17.3 Cache key ownership must be obvious

A cache key belongs to the thing it caches.

- a key that describes a user profile belongs on `UserProfile` or a dedicated `UserProfileCache`
- a key that describes a pipeline step result belongs on that step class
- a key that describes a computed aggregate belongs on the logic unit that computes it

Do not put cache key construction in a catch-all helper or utility class.
That erases ownership and makes invalidation impossible to locate by inspection.

### 17.4 Invalidation must be deliberate and visible

Cache invalidation must happen in the same path as the write it corresponds to.

If creating an order invalidates a user order count cache, that invalidation belongs in the write path for order creation.
Not in a comment.
Not in a README.
Not deferred because "we can add it later."

Required rule:

When a write happens, the invalidation for all affected cache keys must be explicit, named, and located adjacent to or downstream of that write.

If a listener handles invalidation, it must be named after its specific purpose:

```php
final class InvalidateUserOrderCountCache
{
    public function handle(OrderCreated $event): void { ... }
}
```

Not a generic listener that happens to also clear some caches.

### 17.5 Distinguish TTL from correctness

TTL is not a substitute for explicit invalidation.

A short TTL is acceptable only when staleness for that duration is acceptable by design and that design decision is documented.

If stale data would cause incorrect behavior, TTL is not sufficient.
Explicit invalidation is required.

Do not set a short TTL as a workaround for missing invalidation logic and call it "safe enough."

### 17.6 Multi-key invalidation requires a defined contract

If one write invalidates multiple cache keys, define that contract explicitly in one place.

Options:

- a named invalidation class: `InvalidateUserCaches::for($userId)`
- a named method on the aggregate
- a small list of explicit calls in one visible location

Do not scatter multi-key invalidation silently across unrelated files or listeners.

### 17.7 Document the cache contract on the owning class

Any class or method that introduces a cache must state in its docblock:

- what is cached
- which key is used
- what invalidates the cache

```php
/**
 * Returns the user's public profile, cached by user ID.
 *
 * Cache key: UserProfile::cacheKey($userId)
 * Invalidated by: UpdateUserProfile on write, DeleteUser on deletion.
 */
public function find(UserId $userId): UserProfile { ... }
```

This makes the cache auditable by inspection.
A developer assigned to debug stale data should not need to grep the entire codebase to find all invalidation points.

---

## 18. The Standard

Parse at the boundary, model the domain with types strong enough to exclude nonsense, decompose behavior into tiny named units, cache deliberately with invalidation planned before the first line is written, and leave so little ambiguity in the code that bugs have no structural place to hide.
