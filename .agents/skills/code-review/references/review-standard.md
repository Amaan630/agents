# Review Standard

Source: extracted from `.github/workflows/claude_pr_review.yml`

Use this as the review rubric for local end-of-task code review.

## Local Translation

The original workflow is GitHub PR-oriented.
For local skill use, translate it as follows:

- "top-level comment" => the opening review summary
- "inline comment" => a finding with file path, line reference, issue, and suggested fix
- GitHub-specific comment tooling is not required

## Required Feedback Shape

Always prefer findings over general commentary.

Use the opening summary only for:

- what changed
- functionality flow
- overall assessment

Use findings for code-specific issues.

Each finding should include:

- file path
- line number or closest relevant reference
- clear explanation of the issue
- suggested fix, including code when useful

Only flag issues that exist in the current changed code.
Do not repeat old feedback that the current changes already fixed.

## Review Focus Areas

### 1. Code Quality and Patterns

- DRY: identify duplicated business logic, validation, or transformations that should be shared
- Unused or dead code: newly added or modified functions, branches, variables, and imports that are never used
- Unnecessary complexity: over-engineered abstractions, deep nesting, premature edge-case handling
- Function and module size: methods or components doing too much and needing focused splits
- Naming and intent clarity: ambiguous names, misleading comments
- Pattern consistency: deviations from established project patterns
- Abstraction boundaries: bypassing existing shared abstractions without reason
- Error handling quality: swallowed exceptions, overly broad catches, missing context
- Side effects and state safety: hidden side effects, unintended mutations, race-prone ordering
- Testability and coverage gaps: hard-to-test logic, missing or weak tests for critical paths

### 2. Security

- RBAC and ACL enforcement, especially server-side
- Authorization boundaries and IDOR-style access
- Input validation and sanitization
- Injection risks
- Secrets and sensitive data exposure
- Privilege escalation paths

### 3. Performance

- Hot-path awareness
- Caching strategy
- Synchronous vs async work
- Resource lifecycle cleanup
- Algorithmic complexity

### 4. Database Access

- Query efficiency and N+1 patterns
- Index coverage for new filters, joins, sort keys, and lookups
- Query and result shaping, including pagination and payload size
- Prefer Django ORM over raw SQL, especially in migrations
- If a PR includes a new migration, database migrations must be separated from code changes and merged first

### 5. UI and Design System

- Use design tokens correctly from `reprise-design-system/DESIGN_TOKENS.md`
- Use composite typography utility classes like `title-xl`, `title-lg`, `title-md`, `title-sm`, `body-md`, `body-sm`
- Do not use hardcoded colors
- Do not introduce new Quasar components or features unless absolutely necessary

### 6. Legacy Reprise Areas

- Treat `snap/`, `extension/`, older Quasar-based patterns, and compatibility code with extra scrutiny
- Require rationale when preserving or extending legacy behavior
- Prefer safe deletion over silent preservation when code is no longer referenced
- Do not spread legacy conventions into modern areas without explicit migration constraints
- Keep legacy and modern boundaries clear

### 7. Playwright Testing in `testing-ts/`

- Flag changed user flows without impacted test updates
- Prefer readiness gates over timing hacks
- Use resilient visibility checks and eventual-consistency handling
- Prefer stable selectors and page-object helpers
- Flag flake-prone anti-patterns like broad timeouts and race-prone navigation assumptions
- Cover both allowed and denied paths when auth or workspace scoping changes
- Keep tests deterministic and isolated
- Make failures diagnosable

## Opening Summary Requirements

Before findings, provide:

1. What changed
2. Functionality flow, including relevant function names and how they connect
3. Overall assessment

## Finding Format

Use this structure:

```text
Severity: <high|medium|low>
File: path/to/file
Line: 123

Issue: Clear description of the defect or risk.

Suggested fix:
~~~language
// example fix
~~~
```

## Review Priorities

Prioritize:

1. correctness bugs
2. security issues
3. regressions
4. missing tests on critical paths
5. performance problems in hot paths
6. weak abstractions and maintainability problems

Do not spend review budget on praise unless the user explicitly asks for broad review commentary.
