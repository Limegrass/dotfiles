---
name: code-guidelines
description: >
  Coding standards for writing or changing code -- strict types, explicit
  interfaces and arguments, naming and comment placement, error messages,
  commit hygiene, and the understand-spec-test-build-review order -- with
  per-language supplements. Use whenever code may be produced or changed:
  implementing a feature, fixing a bug, refactoring, updating or modifying
  code, or checking code against these standards in review. Distinct from
  code-review, which runs a review pass over a diff against its own rule set.
---

# Code Guidelines

Language supplements: read `references/{language}.md` for the language being changed. No
supplement for it -> Language Fallback.

## Rules

- No code without domain understanding (can explain why current approach exists)
- No implementation without spec
- Tests added or changed before implementation; edge cases understood and handled
- Types encode constraints -- push validation to compile time; runtime validation at external data boundaries
- Atomic single-purpose commits
- Readability and extensibility default; performance on request with trade-off disclosure
- Declarative artifacts -- code standalone without context of conversation

## Strict Types

Narrow types. No catch-all types (dynamic, top, or untyped map and collection types).
Untrusted boundary input enters as an unvalidated type and is narrowed by runtime checks.
Explicit nullability.
No type casting. Refactor to narrowing checks, pattern matching, or redesign.
Casts bypass compiler guarantees; treat as code smell.
If unavoidable, justify with inline comment.

## Explicit Interfaces

Make misuse hard, not merely avoidable -- encode constraints in types (newtypes, branded types, enums over booleans).
Be explicit at the boundary: bound expensive/unbounded operations (pagination, caps);
declare weak guarantees (eventual consistency, partial results) and failure modes (typed errors, error enums), never implicit.

## Self-Documenting Code

Names and structure self-document. Comments only when code cannot express intent
(magic numbers, external constraints, non-obvious invariants).

- Descriptive names over documentation
  - Descriptive names over single letters, generic parameters included (TItem over T).
  - Avoid abbreviations. Common words like `ID` are ok, but qualify with type `userId`.
- Extract named/documented functions over commenting
- Function docs: context/rationale good; restating signature bad

### Inline Comments

Inline comments: 1-5 words, on the line they explain. Longer comments go in
the docstring of the enclosing item, or extract a named item to carry one.
Exception: a deliberately omitted option gets a standalone comment at the
call site (Explicit Arguments).

```rust
// Good: short comment on the line it explains
let offset = raw + 10; // legacy protocol header padding
```

```rust
// Good: longer rationale moves to a doc comment on a named item
/// Legacy protocol header: 10 bytes of bit flags precede the payload.
const HEADER_PADDING: usize = 10;
let offset = raw + HEADER_PADDING;
```

## Error Handling

Error messages: what happened -> expected -> what to do.

```rust
// Good: "Failed to connect to database at localhost:5432. Expected running. Start: docker-compose up db"
// Bad: "Connection failed"
```

## Root-Cause Analysis

Fix general class, not immediate symptom.
Symptom -> why? -> fix pattern -> check sibling cases.

## Commit Hygiene

1 change type per commit; refactors and fixes before features. Message format: `commit-message` skill.

```
# bad: fix(auth): null check and add session timeout config
# good: two commits -- fix(auth): null check | feat(auth): session timeout
```

## Draft Before Code

Commit message per commit and review description for the set, both drafted before the work. The
draft bounds scope: work it does not describe belongs to a later commit, and the draft never grows
to absorb what the work picked up.

Formats: `commit-message` and `review-description` skills.

## Information Placement

One fact, one home. Route by the question it answers. This file governs what code and its comments
carry; each other artifact is governed by its own skill.

- `Code`: what happens. Names and structure carry it; no prose needed.
- `Doc comment`: why this shape -- invariants, external constraints, caller obligations,
  alternatives that must stay rejected. Readable without diff, history, or review tool.
- `Commit message`: why this delta. `commit-message` skill.
- `Code review description`: how to review. `review-description` skill.
- `Code review comment`: what helps a reviewer understand what the change introduces at these lines
  -- the decision behind it, a question about it, where to look first. Sits where the reviewer meets
  the code, so they read it against what it describes rather than hunting for it. Ends at merge.

Routing test:

- needed while reading current code -> `Doc comment`
- needed while bisecting -> `Commit message`
- useless after merge, attachable to file:line -> `Code review comment`
- useless after merge, spanning change -> `Code review description`

`review-description` routes comment versus description; both review homes end at merge.

No conversation history in any of them -- state conclusions, not the path taken.
Change narration belongs to the message, never to code (`// now handles empty input`).

## Universal Style

- Tests: naming, mocking, property tests, and structure follow the `unit-test-standards` skill.
- No linter overrides without justification

## Language Fallback

Languages without supplement: use strongest type system features, prefer immutable
data, follow community canonical formatter/linter.

## Implementation

Order: understand -> plan -> prove -> build -> review.

1. Invoke `spec-driven-development` skill -- research and spec before code; its research step
   decides when `domain-documentation` runs
2. Invoke `unit-test-development` skill -- tests before implementation
3. Implement
4. Invoke `self-review-loop` skill -- loop a delegated reviewer until no finding remains

Each phase gates the next. Step 3 is not the end -- unreviewed work is
not finished work.

## Parameterization

No magic constants buried in logic. Functions accept arguments; scripts accept
flags/env vars. If a value could change across environments or use cases,
parameterize it.

## Explicit Arguments

Specify optional parameters. Unspecified = "whatever dependency decides next release":
upstream default change becomes silent behavior change, no diff to review, no test to fail.
Explicit values pin behavior to tested version and make intent auditable.

Covers every implicit default: optional args, builder/constructor options, config keys,
infrastructure resource properties, CLI flags, API request fields.

Omit only when inheriting future change is the intent -- hardened-defaults libraries where
tightened defaults should apply on upgrade. Document omission and what governs it;
undocumented omission reads as oversight.

```rust
// Bad: silent behavior change when library default shifts
let client = Client::builder().build();

// Good: pinned
let client = Client::builder().timeout(SECONDS_5).max_retries(3).build();

// Good: deliberate inheritance
// Cipher suites unset -- inherit hardened defaults as library tightens them.
let client = Client::builder().timeout(SECONDS_5).max_retries(3).build();
```

Adding a supplement: copy `assets/language-template.md`.
