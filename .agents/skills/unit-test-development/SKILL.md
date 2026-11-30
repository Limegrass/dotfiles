---
name: unit-test-development
description: >
  Writes unit tests and iterates until every applicable test category is covered, no
  unit-test-standards finding stays open, and the suite runs green -- or, test-first,
  until the new tests fail for the missing behavior. Use when writing tests for new or
  existing code, adding or raising coverage, or writing tests before implementation (TDD).
  Distinct from unit-test-standards, which holds the quality bar this loop checks against.
---

# Unit Test Development

Write tests. Validate against standards. Iterate until compliant.

Load `unit-test-standards` first; Phases 2 and 4 use it.

## Phase 1: Behavior Inventory

Read the unit under test. List distinct behaviors, one line per observable behavior, not
per method. Illustrative:

```
Unit: OrderService.submit()
Behaviors:
- Submits valid order successfully
- Rejects empty cart
- Applies discount when eligible
- Handles payment gateway timeout
- Validates shipping address
```

```
Unit: parse_duration(text)
Behaviors:
- Parses "90s" and "1h30m" to seconds
- Rejects empty and negative input
```

Each behavior gets at least one test.
Complex behaviors may need multiple (happy + edge).

## Phase 2: Category Mapping

For each behavior, mark each category in `unit-test-standards` Test Categories as
covered, missing, or N/A with its reason. Illustrative:

```
Behavior: Rejects empty cart
[x] Happy path
[ ] Edge cases
[x] Error paths
[N/A] Concurrency -- no shared state
```

Missing check = write test.

## Phase 3: Write

Write tests for gaps identified in Phase 2.

## Phase 4: Validate

Run the suite. Delegate a read-only judge the written tests and `unit-test-standards`; it
reports each violation as test name + rule, and checks the unit's code paths against the
standards' Coverage section. Fix failures and violations, or dismiss a violation with a
recorded reason. No new criteria here -- `unit-test-standards` is the source of truth.

## Phase 5: Iterate

Invoke `agentic-loop-design` before the first cycle; it owns roles, guards, dismissal,
and the ledger.

Here the `unit-test-standards` judge is the judgement check and the suite run is the
mechanical gate.

Termination:

- Every applicable category has a test, N/A marked with a reason
- No code path lacks a test, outside the skips in `unit-test-standards` Coverage
- Zero actionable standards findings (raised minus dismissed with a recorded reason)
- Suite green

## Variants

`Test-first` [if: the unit is not implemented yet -- spec-driven-development and
code-guidelines invoke this skill before implementation]:

- Phase 1 lists behaviors from the spec's Acceptance Criteria; there is no source to read.
- Stub the unit's signatures so each new test compiles and fails on its assertion -- a
  compile or import error proves nothing about the behavior.
- Phase 4 fixes only failures that are not assertion failures on the missing behavior.
- Phase 5 ends with every new test failing on its assertion and the standards conditions
  met; suite green becomes the implementation's gate.

## Rules

- Existing tests stay out of the fix loop: validate them against `unit-test-standards`
  and report findings, then change them only on request -- they encode intent the source
  may not show. A requested change keeps the behavior each test asserts.
