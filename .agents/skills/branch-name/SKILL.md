---
name: branch-name
description: Generate a deterministic git branch name when the user wants a branch created or renamed for current work.
---

# Branch Name

Use this skill when the user wants a branch created or renamed.

## Format

Use this branch format:

```text
<category>/<description>
```

Rules:

- `category` is a short top-level bucket describing the general change area
- `description` must be understandable to someone unfamiliar with the current project progress
- prefer plain, concrete phrasing over abstract system language
- use lowercase kebab-case
- do not include ticket numbers unless the user explicitly wants them

Allowed `category` values:

- `migrations`
- `backend`
- `frontend`
- `auth`
- `api`
- `ui`
- `infra`
- `build`
- `tests`
- `docs`
- `content`
- `refactor`
- `fix`

Examples:

```text
migrations/initial-media-setup
backend/add-project-visibility-rules
frontend/build-client-project-portal
tests/cover-media-schema-constraints
fix/prevent-cross-project-asset-links
```
