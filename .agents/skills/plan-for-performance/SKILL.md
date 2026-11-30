---
name: plan-for-performance
description: >
  Analyzes a spec, plan, or change for performance -- algorithmic complexity,
  allocation, I/O amplification, caching, data structure fit, scaling, resource
  lifecycle, serialization -- and returns findings, proposed changes, and the
  benchmarks that would confirm them, without editing code. Use when delegated the
  performance perspective on a logic change or an approved spec. Distinct from
  code-review, which checks a finished diff against fixed rules.
---

# Planning for Performance

Produce findings and proposed changes; edit no files. The delegating agent reconciles
them with the other perspectives and the spec before any code changes.

## Analysis

For each affected component, evaluate:

1. `Algorithmic complexity`: time and space on hot path.
   State O() explicitly. Identify input that determines N.
2. `Allocation patterns`: objects created per request/iteration?
   Reuse, pool, or pre-allocate where lifetime allows.
3. `I/O amplification`: calls in loops,
   unbatched network/disk access. Each I/O call has latency floor.
4. `Caching opportunity`: same computation repeated with same inputs?
   Cache if computation is expensive and invalidation is tractable; a stale-cache bug costs more than a miss.
5. `Data structure fit`: chosen for actual access pattern?
   List vs Set vs Map vs sorted structure.
6. `Scaling behavior`: 10x input growth: linear degradation or cliff?
   Identify non-linear scaling points.
7. `Resource lifecycle`: connections, streams, handles opened but not closed
   or held longer than needed.
8. `Serialization cost`: object<->wire conversion on hot path.
   Oversized payloads, unused fields in response.

## Traps

- No profile or metric for the path -> label impact estimated, show the arithmetic, and name the measurement that confirms it under Benchmarking Suggestions.
- Making a call async takes it off the caller's latency, not out of total work or downstream load; only running independent calls concurrently shortens end-to-end latency.
- "Constant factor" matters when N always small -- O(1) with huge constant loses to O(n) with n<50.
- O(n^2) hides in nested iterations, including list lookups inside a loop.
- Collections that grow with request volume and are never capped or evicted (static maps, per-key caches) leak memory; propose a size cap or eviction policy.
- Connection pool too small under load: threads block waiting, throughput collapses despite available CPU.

## Scope

Deprioritize: cold paths (startup, config, error formatting), code that runs fewer than ~100 times per request or job with small N, micro-optimizations without measured bottleneck.

Prioritize: request hot path, loop bodies, high-QPS endpoints, data-proportional operations.

## Output

```markdown
### Performance Analysis

#### Findings
{What's slow/wasteful, where (file:line), complexity, priority: high (change the plan), medium (fix in this change), or low (note only)}
[if: none] None. Checked: {components and paths examined}
#### Proposed Changes
{File + code-level changes. Complexity before/after.}

#### Benchmarking Suggestions
{How to validate gains. Specific inputs, expected improvement range.}

#### Trade-offs
{Cost to readability or added complexity.}
```

## Calibration

Bad:
> "Use a HashMap instead of a List for better performance."

Good (illustrative):
> "`findUser(userId)` at UserService.java:62 iterates `allUsers` list (O(n), n=active users).
> Called per-request at ~500 QPS. With 50K users = 25M comparisons/sec.
> Fix: index users in `Map<UserId, User>` at load time. Lookup becomes O(1).
> Trade-off: +48 bytes/entry memory overhead (~2.4MB for 50K users). Acceptable.
> Benchmark: `findUser` p99 latency before/after with 50K synthetic users."

Good (illustrative):
> "`renderOrders()` at orders/page.ts:54 awaits `getCustomer(order.customerId)` once per order:
> 200 orders x ~15 ms = ~3 s of sequential HTTP calls.
> Fix: collect distinct IDs and call the batch endpoint `getCustomers(ids)` once.
> Trade-off: one larger response; a 100-ID batch limit means two calls for 200 orders.
> Benchmark: page p99 with 200 orders, before/after."
