---
name: commit-msg
description: Generate a tasteful, lowercase-starting commit message for the current workspace changes. Use when the user asks for commit message text or when another skill needs commit text before committing. Returns only the message; never stages or commits files.
---

# Commit Message

Write the message a thoughtful engineer would want in public history.

The job is not to follow a formula. The job is to make the commit make sense.

## Hard Constraints

- return exactly one fenced code block containing the commit message
- never stage files or run `git commit`
- never use conventional commit syntax
- never use type prefixes, scopes, ticket prefixes, emoji, or trailers
- every nonblank commit-message line must start with a lowercase ASCII letter
- keep proper nouns, acronyms, product names, protocols, and class names correctly capitalized after the first word

## Mindset

Imagine a serious engineer is looking at this project history with no access to the chat that produced the change. They might be reviewing a candidate's GitHub profile, investigating `git blame`, or trying to understand why a line exists months later.

They do not need a file inventory. They do not need a slogan. They do not need a parser label. They need the commit to reveal the author's judgment.

Start from sense, then shape the sentence. If a rule points to a message that sounds fake, bland, cute, or corporate, the rule is being used wrong.

## Find The Commit's Center

Before writing, inspect enough context to know what the change means:

- `git status --short`
- `git diff --stat`
- staged diff when changes are staged
- README, docs, package names, commands, routes, skill names, or entrypoints when they explain the project's own language

Then ask:

```text
what would an informed reader wish this commit had told them?
```

The answer is often not in the filenames. It is also not always the README phrase with `adds` in front of it. Use project language to understand the work, then write the commit like history, not a brochure.

Prefer the durable idea behind the change:

- the thing being introduced
- the behavior that changed
- the reason a strange-looking line exists
- the boundary being made clearer
- the public framing of a new project or tool

Do not choose an abstract umbrella when the diff has a concrete center. Do not choose a concrete detail when the commit is really introducing a larger thing.

## Public History

When the commit is a broad early version of a project, do not make it sound more finished, branded, or strategic than it is. Public history reads better when the message is modest and concrete.

Good first-version subjects can sound like:

```text
adds first pass at usage reports
starts the admin audit trail
adds the first customer import flow
```

Bad first-version subjects sound like polished positioning:

```text
adds analytics intelligence platform
adds operational workflow foundation
adds customer data management hub
```

Use the README to understand the project. Do not turn it into marketing copy. If the README is casual, the commit can still be calm and plain; it should not echo the README's joke, tagline, or personality back at the reader.

## Taste Tests

Reject the message if it sounds like any of these:

- a generated summary of files
- a README tagline
- the README rewritten as a formal noun phrase
- a startup slogan
- a changelog bullet
- a project-management status update
- a conventional commit without the prefix
- an over-explained sentence trying to prove it understood the diff
- a vague bucket like `updates logic`, `adds support`, `improves workflow`, or `sets up tooling`
- a packaging phrase like `shared home`, `central place`, `common foundation`, or `future work`

The message should feel calm and exact. It can be plain. It should not be cute.

## Subject

Use one lowercase-starting subject line in change tense.

Good subjects usually sound like:

```text
adds saved report filters
stops charging cards after tax lookup fails
moves invoice totals into one calculator
keeps failed imports visible after retry
```

These are examples of tone, not templates. Do not copy their structure when the diff wants something else.

Prefer short words when they are accurate. Avoid stiff substitutions like `surfaces`, `persists`, `utilizes`, `facilitates`, or `enhances` unless that is genuinely the natural project language.

## Body

Add a body only when the subject would otherwise lose important context.

A useful body can explain:

- why the change exists
- what assumption changed
- what future readers should avoid undoing
- what the first version of a new project includes
- why a structural move matters

Keep the body as plain as the subject. One sentence is usually enough. Do not use the body to say that files now have a "home" or that work is ready for "future" use; that usually means the subject was too vague.

Good:

```text
stores provider invoice IDs on payments

refund sync can match provider records without relying on timestamps
```

Bad:

```text
updates payment sync

this updates the payment sync code, changes the payment model, adds tests, and improves reliability
```

## Capitalization

The lowercase rule applies only to the first character of each nonblank line.

Correct:

```text
adds OAuth login

users can sign in with GitHub without creating a password
```

Incorrect:

```text
Adds OAuth login

users can sign in with github without creating a password
```

If a line naturally wants to start with a capitalized term, rewrite the line so a lowercase word comes first.

## Final Check

Before returning the message, ask:

- would this make sense to someone who only found it through project history?
- does it sound like a real engineer wrote it?
- is it specific without being narrow?
- is it plain without being generic?
- did I read the repo's own words before naming the change?
- does every nonblank line start lowercase?

If any answer is no, rewrite it.
