---
name: publish-pr-comment-fixes
description: Use when the user asks to commit, push, reply to, and resolve already-addressed GitHub PR review comments. Splits each independent fix into its own commit, pushes, replies to addressed inline comments with the specific fixing commit, and resolves those review threads with gh.
---

# Publish PR Comment Fixes

Use this skill after PR review comments have already been addressed locally and the user asks to publish the fixes.
This skill commits, pushes, replies to the relevant PR comments with their fixing commits, and resolves their review threads.

## Inputs

- GitHub PR URL or PR number
- The local changes that address PR review comments
- Optional mapping of comment IDs to response text

## Preconditions

Before committing or resolving anything:

- inspect `git status --short`
- identify which changed files belong to the PR-comment fixes
- identify how the local changes split into independent fixes
- do not include unrelated user changes
- confirm the branch is the PR branch or a branch the user intends to push

If unrelated changes are mixed with the addressed fixes and cannot be safely separated, stop and ask.

## Workflow

1. Fetch unresolved review threads.

Use the GitHub CLI:

```bash
gh api repos/<owner>/<repo>/pulls/<pr>/comments
gh api graphql -f owner=<owner> -f repo=<repo> -F number=<pr> -f query='query($owner:String!, $repo:String!, $number:Int!) { repository(owner:$owner, name:$repo) { pullRequest(number:$number) { reviewThreads(first:100) { nodes { id isResolved path line comments(first:50) { nodes { databaseId body author { login } } } } } } } } }'
```

2. Match local fixes to review threads.

For each thread you plan to resolve, know:

- review thread ID
- original comment database ID
- terse response text
- local change that addressed it
- intended commit grouping

Do not resolve comments that were not addressed.

3. Split fixes into commit groups.

Each independent review-comment fix must become its own commit. Several comments may map to the same commit only when the exact same code change addressed all of them.

If independent fixes are mixed in the same file, use selective staging to commit only the hunks for one fix at a time.
If selective staging is not safe because unrelated fixes are inseparable, stop and ask before committing.

4. Generate a commit message for each group.

Use the `commit-msg` skill separately for each commit group.
Base each message only on the files/hunks in that group.

Do not use PR title wording unless it independently satisfies the commit standard.

5. Stage and commit each group.

For each group:

- stage only the files or hunks for that specific fix
- commit with the exact message generated for that group
- do not add `Co-Authored-By`
- do not add generated trailers
- record the full and short commit SHA

Do not batch unrelated comment fixes into one commit.

6. Push.

Push the current branch to its upstream.
If no upstream exists, use the normal explicit upstream form:

```bash
git push -u origin <branch>
```

7. Reply to each addressed inline comment.

Replies must be:

- lowercase
- terse but not unnatural
- include the specific fixing commit SHA or GitHub commit URL
- specific to how it was addressed

Examples:

```text
i added the guard in 1a2b3c4
2b3c4d5 renames the event variable
addressed, uses a shared helper in 3c4d5e6
fixed by 4d5e6f7
```

Use:

```bash
gh api --method POST repos/<owner>/<repo>/pulls/<pr>/comments/<comment_id>/replies -f body='<terse lowercase response>'
```

8. Resolve each addressed review thread.

Use GraphQL:

```bash
gh api graphql -f threadId='<thread_id>' -f query='mutation($threadId:ID!) { resolveReviewThread(input:{threadId:$threadId}) { thread { id isResolved } } }'
```

9. Confirm final state.

Fetch review threads again and confirm the intended threads have `isResolved: true`.

Final response should state:

- pushed branch
- fixing commits used
- number of comments replied to
- number of threads resolved

## Constraints

- Never resolve a thread before replying to it
- Never resolve an unaddressed thread
- Never include Co-Authored-By lines or trailers
- Never include unrelated files in a fix commit
- Never batch unrelated comment fixes into one commit
- Never reply to a comment without citing its specific fixing commit
- Never use verbose PR-review prose in response comments
