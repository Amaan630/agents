---
name: publish-pr
description: Use when the user asks to publish current work as a GitHub PR. Commits uncommitted changes using the commit-msg skill, pushes the branch, opens or updates a PR with gh, and writes a terse reviewer-oriented title and description. For feature branches, optionally appends a flow-specific file reading order.
---

# Publish PR

Use this skill when the user asks to publish the current branch as a GitHub PR.
This skill may commit, push, and open or update a PR.

## Inputs

- Optional base branch
- Optional PR title
- Optional linked issue URL
- Optional draft vs ready-for-review preference

## Preconditions

Before committing or opening a PR:

- inspect `git status --short`
- identify unrelated user changes
- confirm the current branch is not the base branch
- confirm whether the branch already has an upstream
- confirm whether a PR already exists for the current branch

If unrelated changes are mixed with the work and cannot be safely separated, stop and ask.

## Workflow

1. Gather branch and PR state.

Useful commands:

```bash
git status --short
git branch --show-current
git rev-parse --abbrev-ref --symbolic-full-name @{u}
gh pr view --json url,title,body,state
```

If the upstream command fails, that only means no upstream is configured.

2. Commit uncommitted changes if needed.

If there are uncommitted changes that belong to the PR:

- use the `commit-msg` skill to generate the commit message
- stage only files that belong to the PR
- commit with that exact message
- do not add `Co-Authored-By`
- do not add generated trailers
- do not stage unrelated files

If there are no uncommitted changes, do not create an empty commit.

3. Push the branch.

If upstream exists:

```bash
git push
```

If upstream does not exist:

```bash
git push -u origin <branch>
```

4. Build the PR title.

PR titles are not commit messages.
Use plain English aimed at reviewers.

Rules:

- no `<type>(<scope>): ...`
- no ticket-prefix boilerplate unless the user explicitly wants it
- 6-12 words when possible
- name the visible behavior or main system change

Examples:

```text
Hide recovered AI tool errors from chat
Stabilize skipped Data Studio tests
Add shared-data field tools to AI chat
```

5. Build the terse PR description.

The description is short sentence-style prose, not a default file list.

Rules:

- use one or two short paragraphs by default
- explain what changed and where the reviewer should orient
- keep it terse
- do not include verification sections by default
- do not write release notes or implementation diary
- do not list files unless adding the optional read order section

Good:

```text
This keeps recovered AI tool failures out of the user-visible chat while still giving the LLM the failed tool result so it can recover.

It also splits shared-data field linking and unlinking out of field filling so schema-only requests do not invoke AI row generation.
```

Bad:

```text
- `file_a.py` - changed backend
- `file_b.ts` - changed frontend
```

6. Optionally append a feature-branch read order.

Use this only when the branch introduces a feature, workflow, or multi-file behavior where GitHub's alphabetical file order makes review harder.

Append it after the terse description:

```text
<short prose description>

---

1. `<file>`: <what this file owns and why to read it first>
2. `<file>`: <what this file owns and why to read it next>
3. `<file>`: <what this file owns and why to read it next>
```

The order should follow the behavior flow, not directory order.

Prefer this ordering logic:

- boundary or entrypoint first
- core policy or domain decision next
- write-side service or state transition next
- UI adapter or rendering next
- tests last, grouped by the behavior they prove

Each line should explain why a reviewer should read that file at that point.

Example:

```text
This keeps recovered AI tool failures out of the user-visible chat while still giving the LLM the failed tool result so it can recover.

It also splits shared-data field linking and unlinking out of field filling so schema-only requests do not invoke AI row generation.

---

1. `backend/app/ai_services/chatbot/chatbot_service.py`: streams tool results through the presentation policy, so read this first to see where visibility is decided.
2. `backend/app/ai_services/chatbot/chat_tool_presentation.py`: owns the rule for hiding recovered failures and surfacing final unresolved failures.
3. `backend/app/ai_services/data_studio/dataset_tools.py`: exposes the explicit link and unlink tools that keep shared-data schema changes out of field filling.
4. `reprise-common/ai-chat/default-tool-handler.ts`: renders only tool results the backend marked as user-visible.
5. `backend/app/ai_services/tests/test_chat_tool_presentation.py`: covers recovered failures, final failures, and non-object tool results.
```

7. Open or update the PR.

If no PR exists:

```bash
gh pr create --title "<title>" --body "<body>"
```

If a PR already exists and the user asked to update it:

```bash
gh pr edit --title "<title>" --body "<body>"
```

Use `--draft` only when the user asks for a draft PR or the work is clearly not ready for review.

8. Final response.

Report:

- PR URL
- commit message used, if a commit was created
- pushed branch

Keep the final response brief.

## Constraints

- Never open a PR from the base branch
- Never stage unrelated files
- Never include Co-Authored-By lines or trailers
- Never use commit-message format as the PR title
- Never include a default verification section in the PR body
- Never replace the terse prose description with a file list
- Never include a feature read order when it would be noise
