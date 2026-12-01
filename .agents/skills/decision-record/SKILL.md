---
name: decision-record
description: >
  Records one decision -- what was chosen, the alternatives rejected, the consequences accepted,
  and how hard it is to undo -- as a one-page document kept with the code, from a design doc, a
  decision just made, or rationale reverse-engineered from code and commits. Use when asked to
  record or document a decision, write an ADR, capture why something was chosen, or supersede an
  earlier decision. Distinct from design-document, which compares approaches before deciding, and
  domain-documentation, which documents how a codebase works across many rules.
---

# Decision Record

Written for a reader about to accept or reverse the decision without knowing why.

## When to Write

Write a record only when both hold:

- no single code site or change holds the reason: the decision spans files or services
- the reason matters later: undoing it is costly, it is likely to be proposed again, or the design
  doc behind it is long or lives outside the repository

Otherwise route the reason:

| Scope of the reason                | Home                                                  |
| :--------------------------------- | :---------------------------------------------------- |
| One code site                      | Doc comment (`code-guidelines` Information Placement) |
| One change                         | Commit message (`commit-message`)                     |
| Current-state rule across a domain | `domain-documentation`                                |
| Options still open                 | `design-document`                                     |

A decision a test or lint rule can check also gets the check; the record keeps the why. Asked for
a record that fails this gate -> name the home the reason belongs in, and write the record only if
the user still wants one.

## Sources

- Prospective -- a design doc exists or the decision was just made: take context, alternatives,
  consequences, and reversibility from the design doc and link it. Record the outcome, not the
  comparison.
- Retrospective -- reverse-engineer from code, commits, review threads, and tickets. Review
  descriptions and threads carry rationale more often than commit messages; read every revision.
  No evidence of alternatives -> write "No record of alternatives found." instead of inventing some.

## Write

Fill `assets/template.md`. One page; link supporting material instead of copying it.

- Every factual claim links its source: permalink, commit, review, or design doc section.
  A claim no source states is marked `[inferred]`; one only the user stated, `[from user]`.
  Before marking claims `[inferred]`, delegate one `adversarial-review` on all of them, run per
  `agentic-loop-design` Role Separation, with the sources this record draws on (Sources) and the
  repositories and data the decision covers: an inference a finding contradicts stays out of the
  record, unless the finding is dismissed with a reason.
- State the decision, not the deliberation.

## Place

- Use the repository's existing decisions directory and naming. None -> ask the user, proposing
  `docs/decisions/{YYYY-MM-DD}-{decision-title}.md`.
- Name the file after the decision: the directory listing plus each record's first sentence is
  the decision log, so no index is kept.

## Status

- A new record is `proposed`. Only the user sets `accepted`.
- An accepted record is not edited. A changed decision gets a new record whose `supersedes` names
  the old file; the old record's only edit is `status: superseded by {new file}`.

## Calibration

Bad:

> Chose DynamoDB because it's fast. Considered Postgres but went with Dynamo.

Good (illustrative -- match the depth, not the domain):

> PostgreSQL with three read replicas stores orders. Reversibility: two-way -- a dump and restore
> migrates out.
>
> ## Context
> Order reads need under 50 milliseconds at 10,000 requests per second; payments need
> transactional integrity ([design][order-design]).
>
> ## Alternatives
> - Managed key-value store -- rejected: no cross-item transactions, so payments need a saga
>   (+2 weeks) ([design][order-design]).
>
> ## Consequences
> - Operability: three years of team experience with PostgreSQL ([review][order-review]).
> - Reliability: replica lag serves stale reads under write spikes; failover takes about 30 seconds.
> - Cost: about $2k/month at projected load `[inferred]`.
>
> [order-design]: https://example.com/design-order-store.md#storage
> [order-review]: https://example.com/reviews/1234567

## Appendix: References

- [Documenting Architecture Decisions][nygard] -- the original format and its one-to-two-page bar
- [Architecture Decision Record][fowler] -- brevity, status, superseding instead of editing
- [Lightweight Architecture Decision Records][thoughtworks-radar] -- keep records in source control
- [MADR][madr] -- minimal and full templates, with optional fields marked
- [ADR organization][adr-github] -- templates and the one-sentence Y-statement
- [When Should I Write an Architecture Decision Record][spotify] -- when a record is worth writing
- [ADR process][aws-adr] -- lifecycle, immutability, and scope of significant decisions

[nygard]: https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
[fowler]: https://martinfowler.com/bliki/ArchitectureDecisionRecord.html
[thoughtworks-radar]: https://www.thoughtworks.com/radar/techniques/lightweight-architecture-decision-records
[madr]: https://adr.github.io/madr/
[adr-github]: https://adr.github.io/
[spotify]: https://engineering.atspotify.com/2020/04/when-should-i-write-an-architecture-decision-record
[aws-adr]: https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html
