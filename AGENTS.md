Anytime you are writing backend code, read .agents/BACKEND_CODE_STYLE.md.

Anytime you are writing frontend code, read .agents/FRONTEND_CODE_STYLE.md.

Do not write page copy that exposes implementation details, developer design requests, or internal UI mechanics. User-facing copy should describe the user's task or state in plain product language.

Before starting any task on a user-facing application feature, run `ls docs` from the repo root. Treat the filenames as the feature map, then scan the top keyword lines of likely docs and choose the doc whose user-facing name or keywords match the user's request. Read the matching doc before editing. Choose by product experience language, not by technical layer.

When a task is complete, update the relevant feature doc in `docs/` so the next fresh agent can understand the changed flow without rediscovering it from source. If the task creates a new isolated user-facing feature, add one new feature doc for that experience. Do not add overview docs, README files, or implementation-layer docs to `docs/`.
