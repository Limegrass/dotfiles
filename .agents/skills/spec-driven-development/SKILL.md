---
name: spec-driven-development
description: >
  Writes a spec before implementation -- current state with code references
  and evidence, desired state as a before/after delta, testable acceptance
  criteria, edge cases, and affected components. Use when asked to write a
  spec, spec out a change, plan a feature or fix, define requirements or
  acceptance criteria, or before implementing a feature, fix, or refactor.
  Distinct from design-document, which compares several viable approaches for
  an open problem; a spec commits to one approach and makes it testable.
---

# Spec-Driven Development

## Process

1. Resolve types/schemas involved. Read definitions, search codebase.
   If types unavailable: ask the user.
2. Research current state:
   - Trace invocation paths (`invocation-path` skill). Read source.
   - Query APIs/data if accessible. Capture actual output as evidence.
   - Find existing tests covering the area.
3. If research reveals undocumented system invariants/flows:
   invoke `domain-documentation` for current-state knowledge.
   Spec references resulting doc; plans stay in spec.
4. Identify at least one rejected alternative.
5. Write spec to file. TODOs acceptable -- draft > blocking.
6. Resolve unknowns: search, query, infer. Research first; only mark
   `[TODO: user to provide]` after exhausting available tools.
7. Delegate `adversarial-review`, run per `agentic-loop-design` Role Separation, with the
   spec's sources and the repositories and data it describes, targeting the premise and acceptance
   criteria that would pass while the problem remains. Fix or dismiss each finding with a reason;
   resolve each Question as in step 6.
8. Present for review. Tests and code wait for approval.

## Rules

- Spec is declarative artifact. No iterative language.
  "Per feedback, changed X" -> state X. History lives in git.
- Feedback: edit in place; git records what changed.
- Rejected approach in feedback: archive as `spec-{slug}-v{n}-rejected.md`, start fresh.
- Unresolved disagreement: document both positions, mark `[DECISION NEEDED]`.
- Never delete specs. Superseded specs retain historical context.
- plan-for-* findings against an approved spec are advisory; the spec remains source of truth.

## Output

File: `spec-{ticket-id}.md` when a ticket exists, else `spec-{feature-slug}.md`

Template: [`spec-template.md`][spec-template]. Adapt sections.

After approval: `unit-test-development` against Acceptance Criteria (TDD -- tests before code).

## Calibration

### Bad (vague, unanchored):

> ## Problem
>
> "The API is slow and needs to be faster."
>
> ## Delta
>
> "Improve performance."
>
> ## Edge Cases
>
> "Handle edge cases properly."

Why bad: no code refs, no measurements, no specific behavior change, no evidence.

### Good (anchored, testable):

> ## Problem
>
> `POST /api/orders` returns 500 when `items` array is empty. 43 occurrences in
> last 7 days per CloudWatch Logs Insights query. Clients retry, amplifying load.
>
> ## Acceptance Criteria
>
> - [ ] Empty items array returns 400 with `{"error": "items required", "code": "EMPTY_ITEMS"}`
> - [ ] Existing test suite passes without modification
> - [ ] CloudWatch alarm for 500s on /api/orders drops to 0 within 24h of deploy
>
> ## Current State
>
> Code: [`OrderService.java L44-L52`][ref-order-handler] -- iterates `items`
> without empty check. L47 calls `items.get(0)` unconditionally.
>
> ## Delta
>
> | Aspect      | Before             | After                | Why                       |
> | :---------- | :----------------- | :------------------- | :------------------------ |
> | Empty items | 500 NPE            | 400 structured error | Client-correctable        |
> | Retry storm | Clients retry 500s | 400 stops retries    | Stops retry amplification |
>
> ## Alternatives
>
> Return 200 with empty order -- rejected. Violates domain invariant
> (order must have items). Downstream systems assume non-empty.

## Quality

- [ ] Problem has measurable impact (numbers, not adjectives)
- [ ] Every Acceptance Criterion testable by automation or observation
- [ ] Observability defines specific metric/query (not "add monitoring")
- [ ] Risks separate likelihood from impact
- [ ] Rollback strategy concrete (revert commit, feature flag, etc.)

## Traps

- Inventing code references. Never fabricate file:line links. Exhaust search before marking `[TODO: locate]`.
- Skipping Alternatives. "Only one way" almost never true. Push past first solution.
- Vague Acceptance Criteria. "Should work correctly" not testable. State specific observable behavior.
- Evidence from imagination. Can't query system? Say so. Don't invent JSON responses.
- Copying template prose. Replace ALL placeholder text. `{description}` in output = failure.
- Missing code refs. Every claim about current behavior needs permalink evidence.

[spec-template]: assets/spec-template.md
[ref-order-handler]: permalink
