---
name: address-pr-comments
description: Use when the user gives a GitHub PR URL and asks to address PR review comments locally. Fetches review comments with gh, validates each claim against local code, treats comments as defect-class signals, fixes valid issues locally, and does not commit, push, reply, or resolve threads.
---

# Address PR Comments

Use this skill when the user asks to address review comments on a GitHub PR locally.
This skill edits the workspace only. It does not commit, push, reply to comments, or resolve threads.

## Inputs

- GitHub PR URL or PR number
- Optional instruction limiting the scope to specific comments or files

## Workflow

1. Fetch PR review context with `gh`.

Use the GitHub CLI, not browser scraping.

Fetch:

- PR metadata
- issue comments
- inline review comments
- review thread IDs and resolved status

Useful commands:

```bash
gh pr view <pr> --repo <owner>/<repo> --json title,body,reviews,comments
gh api repos/<owner>/<repo>/issues/<pr>/comments
gh api repos/<owner>/<repo>/pulls/<pr>/comments
gh api graphql -f owner=<owner> -f repo=<repo> -F number=<pr> -f query='query($owner:String!, $repo:String!, $number:Int!) { repository(owner:$owner, name:$repo) { pullRequest(number:$number) { reviewThreads(first:100) { nodes { id isResolved path line comments(first:50) { nodes { databaseId body author { login } } } } } } } } }'
```

2. Build a comment worklist.

For each unresolved inline comment, record:

- original comment database ID
- review thread ID
- file path
- reviewer claim
- suggested fix, if any

Ignore purely informational bot summaries unless they reveal a concrete risk worth checking.

3. Validate each claim.

Do not assume reviewer comments are correct.
Inspect the relevant local files and decide whether each claim is:

- valid and should be fixed
- valid but intentionally not fixed, with reason
- invalid, with reason
- already fixed

4. Treat every valid comment as a defect-class signal.

For each valid comment:

- identify the pattern that allowed the issue
- search the code changed by the PR for sibling instances
- fix every sibling instance introduced or touched by the current work
- if the comment reveals weak abstraction, duplicated boundary handling, unclear ownership, or repeated conditional logic, refactor the surrounding code until the pattern is harder to repeat

Do not stop at the commented line when the defect class exists nearby.

5. Patch locally.

Keep edits scoped to:

- files touched by the PR
- tests for the changed behavior
- closely coupled shared helpers

Do not revert unrelated user changes.

6. Verify.

Run focused checks for the files changed by this remediation.
Use existing project commands when available.
If a command cannot run because dependencies are missing, record that plainly.

7. Preserve publish-time commit mapping.

Do not commit here. However, structure and report the local changes so `publish-pr-comment-fixes` can commit them correctly later.

For each addressed comment, record:

- comment database ID
- review thread ID
- files changed for that fix
- whether this fix should be its own commit, or shares the exact same code change with another comment

Keep independent fixes separable in the working tree whenever practical. If several comments require unrelated fixes in the same file, clearly report the intended split so publishing can stage each fix separately.

8. Final response.

Report:

- each comment addressed
- whether the claim was valid
- files changed for each fix
- intended publish-time commit grouping for each fix
- any adjacent unreviewed issue found and fixed
- checks run
- any checks that could not run

If the user later asks to publish PR comment fixes, `publish-pr-comment-fixes` must commit each independent fix separately and cite the specific fixing commit in each PR reply.

## Constraints

- Do not commit
- Do not push
- Do not stage files unless explicitly asked
- Do not reply to GitHub comments
- Do not resolve review threads
- Do not use Co-Authored-By trailers
