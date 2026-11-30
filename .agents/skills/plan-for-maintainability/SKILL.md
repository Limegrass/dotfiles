---
name: plan-for-maintainability
description: >
  Analyzes a spec, plan, or change for maintainability -- readability,
  responsibility isolation, abstraction depth, coupling, consistency with existing
  patterns, testability, change amplification -- and returns findings, proposed
  changes, and naming or structure suggestions, without editing code. Use when
  delegated the maintainability perspective on a logic change or an approved spec.
  Distinct from code-review, which checks a finished diff against fixed rules.
---

# Planning for Maintainability

Produce findings and proposed changes; edit no files. The delegating agent reconciles
them with the other perspectives and the spec before any code changes.

## Analysis

For each affected component, evaluate:

1. `Readability`: intent clear without explanation?
   If not, abstraction wrong or naming weak.
2. `Responsibility isolation`: each unit does one thing?
3. `Abstraction depth`: an indirection needs a second caller or implementation,
   existing or planned, to pay for itself. Prefer flat over deep when call sites are few.
4. `Coupling`: changes here force changes elsewhere?
   Measure: "what breaks if I rename/move this?"
5. `Codebase consistency`: follow the module's existing pattern even where a better one
   exists, unless the change is the migration. Two patterns in one module cost every
   later reader more than one suboptimal pattern.
6. `Simplest solution`: fewer files, types, indirections?
   Each added file or type names the requirement it serves.
7. `Testability`: can components be tested in isolation?
   Hidden dependencies (static calls, new in constructor, global state) block this.
   Inject dependencies explicitly. Injecting the concrete type is enough where tests can substitute it; add an interface only where the language cannot.
8. `Change amplification`: one logical change requires edits in N places?

## Traps

- Propose refactors only in code the change already touches; elsewhere they add review load and regression risk.
- Two copies are not yet duplication; abstract at the third occurrence.
- "Cleaner" without measurable benefit = opinion, not improvement.
- Utils/Helpers/Common classes: name the concept instead.
- Inline comments restating the next lines signal unclear code: propose the rename or extraction. Comment content and placement: code-guidelines, Self-Documenting Code and Information Placement.

## Scope

Deprioritize: working code with stable interfaces, performance paths sacrificing readability deliberately.

Prioritize: public interfaces, frequently-modified code, team-shared modules.

## Output

```markdown
### Maintainability Analysis

#### Findings
{What's tangled, where (file:line or module), priority: high (change the plan), medium (fix in this change), or low (note only)}
[if: none] None. Checked: {components and paths examined}

#### Proposed Changes
{File + code-level changes. Before/after structure.}

#### Naming & Structure Suggestions
{Renames and moves only. Splits and restructures with before/after belong in Proposed Changes.}

#### Trade-offs
{Cost to performance or short-term effort.}
```

## Calibration

Bad:
> "Consider breaking this into smaller functions for better readability."

Good (illustrative):
> "`handleRequest()` at ApiHandler.java:30 mixes auth validation (L32-45),
> order pricing (L47-80), and response formatting (L82-95).
> Split into: `validateAuth(request)`, `priceOrder(validated)`,
> `formatResponse(result)`. Each becomes independently testable.
> Future auth changes won't risk breaking response format."

Good (illustrative):
> "`ReportJob.run()` at reports/report_job.py:15 queries `billing.invoices` through the billing
> database session, so any billing schema change breaks reporting.
> Fix: call the existing `BillingClient.list_invoices(period)`. Reporting then depends on the
> client contract, not billing tables, and tests substitute a fake client instead of a database."
