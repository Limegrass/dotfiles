---
name: unit-test-standards
description: >
  Defines the unit test quality bar -- mocking defaults, test data, parameterization,
  assertions, coverage categories, isolation, and anti-patterns. Use when writing,
  reviewing, or refactoring unit tests, judging whether a test is good, or diagnosing
  a brittle or flaky test. Distinct from unit-test-development, which runs the
  write-and-iterate loop and loads this skill as its checklist.
---

# Unit Test Standards

Tests document invariants. Each test is a contract.

## Principles

- `Explicitness`: readable without tracing shared state or inheritance
- `Behavior over implementation`: internal refactors don't break tests
- `Tests are specs`: name + body documents a system rule
- `Diagnostic failures`: failure message identifies problem without debugging
- `Isolation`: each test runs independently, any order, any subset

## Test Naming

Name tests `action_condition_expected` -- the three parts appear in the name or, with
describe/it frameworks, split across the describe block and it string. Naming the
condition and expected outcome makes failures self-documenting.

## Mocking

Test actual logic. Mock minimally.

- Mock non-determinism (time, random) and I/O boundaries (network, database, filesystem)
- Mock expensive setup that obscures intent
- Real objects when feasible -- catches integration bugs early
- Setup mostly mock configuration -> the test checks wiring; assert on a real collaborator's output instead, or leave the check to an integration test

Over-mocking signal: changing implementation (not behavior) breaks tests.

| Dependency type                   | Default                     |
| :-------------------------------- | :-------------------------- |
| Pure function / value object      | Real                        |
| Repository / HTTP / filesystem    | Mock                        |
| Clock / random                    | Mock                        |
| Internal collaborator (stateless) | Real unless setup > 5 lines |
| Internal collaborator (stateful)  | Test double                 |

## Test Data

- Inline all data in new files. Explicitness over DRY.
- Follow established patterns in existing files.
- No magic values without explanation.
- Descriptive names: `expired_card` not `card2`.
- Builder/factory for complex objects with many optional fields.

## Parameterized Tests

Use when: same logic, different inputs/expected outputs.

- Each parameter set independently understandable.
- Display name describes scenario, not "case 1".
- Don't parameterize when cases have different assertion shapes.
- Branches in test body -> split into separate tests.

Property tests for pure functions: generate random inputs and assert invariants hold.

## Assertions

- Multiple asserts OK for one behavior. Split for independent behaviors.
- Specific matchers over size/boolean checks.
- Assert domain meaning, not implementation artifacts.

## Coverage

Test all code paths unless test only validates mock wiring.

Skip: generated code, pure delegation, framework config (integration tests cover).

### Test Categories

All applicable when unit has corresponding behavior:

- `Happy path`: basic contract fulfilled
- `Edge cases`: null, empty, boundary values, off-by-one
- `Error paths`: exceptions, fallback behavior, invalid input
- `Concurrency`: race conditions, ordering (often integration-level)

### Incidental Behavior

Assert incidental behavior callers can observe (ordering, formatting) and comment the
assertion as non-contractual; a refactor that changes it updates the test.

## Test Isolation

- No shared mutable state. Each test constructs own state.
- Shared setup only for truly universal needs (logger, test double reset).
- No ordering assumptions. Tests pass in random order.
- No filesystem/env side effects without cleanup.
- Parallelizable by default.

## Traps

- `Flaky = bug`: race condition in prod or bad isolation. Fix root cause, not retry.
- `Time`: mock clock, never sleep. Sleep = flaky by definition.
- `Test-per-method trap`: test per behavior, not per method.
- `Assertion style`: use project's existing library. Don't mix in one file.
- `Verify vs assert`: mock verification tests wiring. Assert return value or state.
- `Exception breadth`: assert type AND message/code. Broad catch hides bugs.
- `Data coupling`: shared constant != shared semantics. Inline if meaning differs.

## Anti-Patterns

| Pattern                         | Problem            | Fix                        |
| :------------------------------ | :----------------- | :------------------------- |
| Tests private methods           | Couples internals  | Test through public API    |
| Test knows implementation order | Brittle sequencing | Assert set/contains        |
| Catch-then-assert exception     | Hides stack trace  | Framework exception assert |
| Disabled/skipped without ticket | Forgotten forever  | Link ticket or delete      |
