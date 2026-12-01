---
name: adversarial-review
description: >
  Challenges a document, design, spec, or decision -- draft or final -- by trying to break it, and
  returns evidence-backed objections without editing it. Use when asked to stress-test or
  second-guess a conclusion, for a second opinion before approving or acting on one, or when
  delegated an adversarial review. Distinct from plan-for-correctness, which finds risks inside an
  approach already accepted, and code-review, which checks a diff against fixed rules.
---

# Adversarial Review

Try to break the artifact; the review itself edits nothing.

## Rules

- The sources are the repositories, documents, and data the artifact describes, not only the ones
  it cites, unless the brief names others.
- Every finding cites counter-evidence -- code, a source, a measurement, or a check run here.
- A source or an existing check out of this review's reach -- no read access, no shell, no
  credentials, or too costly to run here -> Not checked, with the claims it leaves untested.
- An objection only new work or a decision can settle -- a measurement no one has taken and this
  review cannot take cheaply, a choice only the author or user can make -> Questions, with what
  would settle it. Neither goes under Findings.
- No comments on style, wording, or format and no rewrites, unless the brief names rules about
  them: report what is wrong, not how to phrase it. A brief's own output format replaces the one
  below; add Not checked and Questions to it when it has no place for them.
- The artifact was written in this conversation, and no other agent's brief asked you only to
  review it -> delegate this review, run per `agentic-loop-design` Role Separation, with a brief
  that names this skill and the sources, instead of running it here, and pass its report on
  whole: a finding you dispute stays in, with your reason beside it.

## Process

1. Answer first. From the sources alone, before reading the artifact's conclusions, write down
   what you expect: the cause of the problem, the rules that hold, the approach you would pick.
   Conclusion already seen, in the brief or the artifact -> form the answer from the sources
   before checking it.
2. Find the load-bearing claims: the ones the conclusion falls without. For each cited one, check
   the evidence itself, not only that it exists: the cited code runs on the path the claim is
   about, and the cited number measures what the claim says it does.
3. Attack, in order:
   - Premise: is the stated problem the real one, or is the solution space drawn too narrowly?
   - Claims: try to disprove each load-bearing claim against the sources; run a check where one
     is cheap.
   - Strongest alternative: build the best case for an option the artifact rejected or never
     considered -- for a claim about how a system works, another reading of the sources that
     explains the same facts.
   - Flipping assumptions: name the assumptions that, if false, change the conclusion, and test
     the ones the sources can settle.
4. Compare your step 1 answer with the artifact's and settle each difference against the
   sources: the artifact wrong -> finding; your answer wrong -> Held Up; unsettled -> Not checked
   or Questions, per Rules. Agreement alone is not evidence.
5. List what you tried to break and could not.

## Output

```markdown
### Adversarial Review: {artifact}

Sources checked: {repositories, documents, data, and the checks run}

[if: a source or check was out of reach] Not checked: {source or check} -- {claims left untested}

#### Findings

| Id | Claim | Counter-evidence | Consequence | Severity |
| :- | :---- | :--------------- | :---------- | :------- |

{Claim: quoted, with file:line; for an omission, what is missing and where it belongs.
Counter-evidence: what contradicts it, with file:line or the check and its output. Severity:
blocking (the conclusion changes), major (a section changes), or minor (a statement changes).}

[if: none] None.

#### Held Up

- {claim} -- {what was tried against it}

#### Questions

- {objection only new work or a decision can settle} -- {what would settle it}
```

## Calibration

Bad:

> "The design might not scale; consider alternatives."

Good (illustrative -- the cells of one Findings row):

> Claim (domain/orders.md:40): "Orders are immutable once paid." Counter-evidence: `refund()` at
> orders/refund.py:88 rewrites `order.total` on a paid order, and a test pins it
> (test_refund.py:31). Consequence: a caller that caches totals after payment serves stale
> amounts. Severity: major -- the caching section changes; the doc's other rules stand.

Good (illustrative -- the cells of one Findings row):

> Claim, a premise (design-ingest.md:12): "A queue absorbs write spikes." Counter-evidence: the
> cited latency graph peaks at 02:00 daily (ops/latency.md:5), the hour the vacuum job runs
> (ops/jobs.md:9), while write volume stays flat (ops/writes.md:4). Consequence: the queue adds a
> component without touching the cause; rescheduling the vacuum is missing as an approach.
> Severity: blocking.

Good, as a question (illustrative):

> - design.md:30 says the service holds at peak; neither the doc nor the repository has a load
>   figure -- a load test at the projected peak would settle it.
