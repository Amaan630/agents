---
name: code-review
description: Fresh-instance end-of-task code review against this repo's PR review standard. Use after implementing a feature, bug fix, refactor, or other meaningful code change and before sending the final response. Review the current working tree using the standard derived from .github/workflows/claude_pr_review.yml, require PHPStan level 8 to pass before moving on, surface findings first with file and line references, and fix straightforward issues before replying when appropriate.
---

# Code Review

Run this skill after completing meaningful code changes and before sending the final user response.

This skill is for local review of the current workspace changes.
It is not for reviewing an already-open GitHub PR unless the user explicitly asks for PR review work.

## Review Standard

Read [references/review-standard.md](references/review-standard.md) before reviewing.
That file contains the review rubric extracted from `.github/workflows/claude_pr_review.yml`.

Apply that standard locally with these translations:

- "top-level comment" means the opening summary in your review output
- "inline comment" means a concrete finding with a file path, line reference, issue, and suggested fix
- GitHub-specific tooling requirements do not apply unless the user explicitly asks for PR comment automation

## Workflow

1. Confirm the task is in scope.

Run this skill when:

- you wrote or substantially changed code
- you are about to send the final response
- the work merits a review pass

Usually skip it when:

- no code changed
- the task was purely explanatory
- the task was documentation-only and not code-adjacent
- the user explicitly asks you not to do a review pass

2. Gather the review surface.

Inspect:

- `git status --short`
- `git diff --stat`
- `git diff -- <changed files>` or equivalent focused diffs

Prefer reviewing only the files touched by the current task plus any closely coupled tests or config changes.

3. Prefer a fresh-agent pass.

If subagent delegation is available and permitted, spawn a fresh agent for the review instead of reviewing only in-thread.
Do not pass your conclusions.
Pass only the task-local context needed to inspect the changes.

Use a prompt in this shape:

```text
Use $code-review at /Users/amaanali/code/reprise/.agents/skills/code-review.
Use $code-review at .agents/skills/code-review.
Review the current workspace changes using that skill.
Read references/review-standard.md, inspect the current git diff, and produce findings only.
Order findings by severity, include file/line references, and include suggested fixes where useful.
Do not modify files.
```

4. If fresh-agent review is unavailable, run the review locally.

Use the same rubric.
Do not weaken the standard just because the fallback is local.

5. Act on findings before replying.

If the review finds straightforward defects:

- fix them before the final response when feasible
- re-check the affected diff

If the review finds larger concerns you should not silently change:

- report them in the final response as residual issues or open risks

6. Run the PHPStan gate.

Before moving on from code review, run:

```text
phpstan analyse app -l 8 --memory-limit=1G
```

Do not hand off to `commit-msg`, publish a PR, or send the final response until PHPStan level 8 passes.

If PHPStan level 8 fails:

- fix the failures when feasible
- re-run the command after fixes
- stop and report the blocker only when the failures cannot be resolved safely in the current task

7. Final-response rule.

When the review finds issues, lead with findings or the fixes you made because of the review.
If the review finds no issues, state that explicitly and mention any remaining testing or coverage gaps.

8. Hand off to commit-msg.

After the review pass (and any resulting fixes) is complete, run the `commit-msg` skill before sending the final response. The fixed end-of-task chain is:

```
task done  →  code-review  →  commit-msg  →  final response
```

Skip commit-msg only when there are no code changes worth committing or the user explicitly opted out.

## Review Output Shape

Use this structure for the review itself:

1. Short summary of what changed
2. Findings ordered by severity
3. Open questions or residual risks
4. Brief note on testing gaps if relevant

Each finding should include:

- severity
- file path
- line reference when available
- issue
- suggested fix

## Constraints

- Focus on issues that exist in the current changed code
- Do not invent problems outside the review surface
- Do not spend review budget on praise unless the user explicitly asked for a broad review summary
- Prefer concrete defects, regressions, missing tests, broken patterns, security issues, and performance risks

## Important Limitation

This skill improves consistency, but it does not create a guaranteed automatic hook by itself.
If the user wants this review to happen on every coding task without exception, the runtime instructions also need to require invoking this skill before the final response.
