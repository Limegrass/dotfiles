---
name: domain-documentation
description: >
  Writes agent-consumable domain references for a codebase -- the why
  (invariants, rationale, constraints) and cross-cutting structure (state
  machines, topology, flows) for services, libraries, CLIs, pipelines,
  infrastructure, and frontends. Use when asked to document a service,
  summarize domain logic, create a reference guide or onboarding docs, map a
  codebase, explain architecture, write domain docs, or produce a guide to how a
  system works for engineers. Distinct from decision-record, which records
  one decision and its alternatives, and invocation-path, which traces one call
  flow.
---

# Domain Documentation

## Process

1. Identify codebase type (service, library, CLI, pipeline, infra, frontend, hybrid).
2. Read entry points and domain boundaries.
3. Find governing rules: invariants, preconditions, ordering, coupling rationale.
   Bad: "UserService has methods create(), delete(), get()."
   Good: "User deletion must precede org-membership cleanup because FK cascade
   is disabled for audit retention. [user_service.ts L45-L52][ref]"
4. Map decisions: why X over Y? What breaks if changed?
5. Trace causal chains and cross-boundary structure (state machines, topology, flows).
   Complex call flows -> invoke `invocation-path` and summarize its result under Data Flow.
6. Load [skeleton][skeleton] and pick sections; consult Type Hints for codebase-specific guidance.
   Omit inapplicable sections; rename or add sections freely.
7. Resolve gaps: search code, trace references, infer from context.
   Present uncertain findings for confirmation. Leave blank only after exhausting research.
8. Write.
9. Delegate `adversarial-review` on the draft, run per `agentic-loop-design` Role Separation,
   with the draft's sources and the repositories and data it describes, targeting each domain
   rule, its "what breaks if violated", and invariants the draft misses. Fix or dismiss each
   finding with a reason; research each Question, and present one still open for confirmation as
   in step 7.

## Rules

- Every non-trivial claim: permalink with line ranges.
- Document WHY + cross-boundary structure. Exclude per-file WHAT.
  Why: agent reads code for WHAT. Only human context (design decisions, constraints) needs documenting.
- Domain Rules = core section. If one section survives, this one.
  Why: rules are the invisible knowledge most dangerous to violate unknowingly.
- Every domain rule must state "what breaks if violated."
  Why: without consequence, agent cannot assess risk of changes.
- Tables for structured data with short values. Long explanations (Why, Risk) use headings.
  Why: tables with long cells break readability; headings scale to explanation length.
- No unicode beyond natural language in output.
  Why: renders inconsistently across terminals, breaks grep, adds no information.
- One file per investigation path, not per source directory. Split when retrieval needs diverge.
  Why: agent investigating one process shouldn't load entire domain.
- Document boundaries and contracts, not implementation internals.
- Document current state only. Exclude: plans, TODOs, migration alternatives, desired state, action items.
- Declarative voice only. No iterative/conversational language.

## File Placement

1. Identify the repository's documentation root (e.g. `docs/`, `doc/`, repo root).
2. Place `domain/` folder there.

Within `domain/`, scale structure to content:

```
domain/{name}.md                          -- single process
domain/{name}/index.md + {process}.md     -- multiple processes
domain/{name}/{subdomain}/{process}.md    -- multiple subdomains
```

Each leaf file self-contained. Compress until removing more loses navigability.

## Type Hints

| Type     | Likely                          | Rarely                   |
| :------- | :------------------------------ | :----------------------- |
| Service  | All                             | Extension Points         |
| Library  | Rules, Entry Points, Extensions | Safety, Lifecycles       |
| CLI      | Entry Points, Config, Data Flow | Lifecycles, Validation   |
| Pipeline | Data Flow, Config, Safety       | Entry Points, Extensions |
| Infra    | Config, Rules, Known Failures   | Lifecycles, Validation   |
| Frontend | Entry Points, Data Flow, Config | Safety, Lifecycles       |

## Quality

- [ ] Non-trivial claims have permalink
- [ ] Domain Rules explain violation consequences
- [ ] Entry point format matches codebase type
- [ ] Each file serves one retrieval purpose
- [ ] Empty sections omitted
- [ ] Agent unfamiliar with codebase can make safe changes from this doc
- [ ] No WHAT-only content (method lists, file trees without rationale)

[skeleton]: assets/skeleton.md
