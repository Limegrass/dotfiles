---
name: plan-for-correctness
description: >
  Analyzes a spec, plan, or change for correctness risks -- boundary conditions,
  error propagation, type tightness, invariants, trust boundaries, idempotency,
  concurrency -- and returns findings, proposed changes, and edge cases to test,
  without editing code. Use when delegated the correctness perspective on a logic
  change or an approved spec. Distinct from code-review, which checks a finished
  diff against fixed rules, and unit-test-development, which writes the tests.
---

# Planning for Correctness

Produce findings and proposed changes; edit no files. The delegating agent reconciles
them with the other perspectives and the spec before any code changes.

## Analysis

For each affected component, identify:

1. `Boundary conditions`: empty, null, max, negative, zero, off-by-one.
   Cite specific fields/params. Include closed vs open ranges (< vs <=).
2. `Error propagation`: trace each failure path. Caller sees it?
   Recoverable vs fatal. Forced on the caller by the signature (checked exception, Result type) or invisible to it.
3. `Type tightness`: can invalid states compile? Prefer sum types over boolean flags and enums or
   unions over strings for closed value sets. Wire or persisted fields need an
   enum that tolerates unknown values: a closed enum rejects values a newer
   producer adds.
4. `Invariant preservation`: pre/post conditions. Atomic state transitions.
   Document implicit invariants that code assumes but doesn't enforce.
5. `Trust boundaries`: user input, network responses, file I/O, cross-service.
   Validate at boundary, trust internally; validating again inside puts each rule, and its bugs, in two places.
6. `Idempotency`: retryable operations produce same result on re-execution.
   Side effects guarded by deduplication or conditional writes.
7. `Concurrency safety`: shared mutable state, check-then-act without atomicity (TOCTOU: "if exists, read"),
   visibility across threads, non-atomic compound operations.
   Locks, CAS, or immutability -- pick one explicitly.

## Traps

- "Works in tests" != correct. Tests skip: concurrency, partial failure, resource exhaustion.
- Swallowed errors (empty catch, ignored return).
- Partial failure leaving inconsistent state needs rollback/compensation -- not just logging.
- Optional/nullable return without forcing caller to handle absence -- the null dereference moves to the caller instead of going away.
- Defensive copy missing on mutable inputs: caller mutates after passing, receiver sees corruption.

## Scope

Deprioritize: startup-only code, internal single-caller boundaries, paths already validated upstream.

Prioritize: public APIs, data persistence, concurrent access, distributed calls.

## Output

```markdown
### Correctness Analysis

#### Findings
{What's wrong, where (file:line or type), priority: high (change the plan), medium (fix in this change), or low (note only)}
[if: none] None. Checked: {components and paths examined}

#### Proposed Changes
{File + code-level changes. Before/after snippets.}

#### Edge Cases Requiring Tests
{Concrete scenarios. Each traces to a code path.}

#### Trade-offs
{Cost to simplicity or performance.}
```

## Calibration

Bad:
> "Make sure to handle all edge cases and add proper error handling."

Good (illustrative):
> "`processOrder(order)` at OrderService.java:47 assumes `order.items` non-empty.
> Empty list causes NPE at line 52 in `calculateTotal()`.
> Fix: guard clause returning `Result.empty()` before iteration.
> Test: `processOrder(Order.builder().items(List.of()).build())` -> empty result."

Good (illustrative):
> "`reserve_stock(sku, qty)` at inventory/reserve.py:88 reads `available`, then writes
> `available - qty` in a second statement. Two orders for the last unit both read 1 and both succeed.
> Fix: one conditional update -- `UPDATE stock SET available = available - :qty
> WHERE sku = :sku AND available >= :qty`; zero rows updated -> out of stock.
> Test: two concurrent `reserve_stock(sku, 1)` calls with `available = 1` -> exactly one succeeds."
