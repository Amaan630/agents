# How to write

Keywords: docs, documentation, feature docs, how to write docs, feature map, product experience docs, runtime path, state, extension notes, agent handoff.

Read this when the task mentions creating or updating feature docs, documenting a product flow, choosing the right doc shape, or explaining what sections a `docs/` file should cover.

## What these docs are for

Each file in `docs/` describes one user-facing product experience. The filename is part of the feature map that future agents use before editing the application, so name files after the product area or task the user would recognize.

The goal is to help a fresh agent understand the flow without rediscovering it from source. Prefer product language first, then point to the code paths, routes, controllers, components, services, state rules, and extension constraints that matter for safe changes.

## General sections

Start with a plain feature title. Use the same wording a user or operator would use for the experience.

Add a `Keywords:` line near the top. Include product names, common user phrases, route-adjacent terms, and important state names that would help an agent choose the right doc from `ls docs`.

Add a `Read this when...` paragraph. This should say when the doc applies in product terms, not just technical layer terms.

Use `## Runtime path through the feature` for the main source walkthrough. Follow the user journey from route entry to page/component behavior, request validation, services, persistence, external APIs, jobs, polling, redirects, and downloads as relevant.

Add one or more state sections when the feature has meaningful branch behavior. Existing docs use names like `## State that matters`, `## State transitions to preserve`, or `## Where each branch goes next`. Choose the heading that best matches the experience.

End with `## How to extend without making it messy`. Capture the boundaries future changes should preserve: where orchestration belongs, which validation contracts matter, which caches or derived files need updates, and which coupling is intentional.

## Writing rules

Keep the doc scoped to one user-facing experience. If a task creates a new isolated experience, add one new file for that experience instead of expanding an unrelated doc.

Do not write overview docs, README-style architecture maps, or implementation-layer inventories in `docs/`. The docs are selected by user-facing feature language.

Write enough source detail that another agent can make a change safely, but avoid copying large code blocks. Prefer naming the route, controller, component, service, request object, cache, or data object that owns the behavior.

Update the relevant doc when a completed task changes the feature flow, state model, user journey, or extension constraints. The doc should reflect the product behavior after the change, not the reason the change was requested.
