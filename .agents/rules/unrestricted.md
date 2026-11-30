# Unrestricted usage

Rules for environments without token cost concerns.

## Rules

Determine acceptance criteria first,
then design validation loops that verifies satisfying those
conditions before implementation.

### Spec-driven development

Before implementing, invoke spec-driven-development skill.
Store specs alongside plans. Contents, naming, and approval belong to that skill.

### Type understanding

Resolve full schema of types being modified before implementation.
Search workspace, remote repos, or ask user if not found.
Prevents misuse of fields, wrong nullability, missed constraints.

### Self-review

Implementation complete, before the CR -> invoke self-review-loop skill.
Loop mechanics, termination, and rule selection belong to that skill.

### Maintainability, correctness, performance

For logic changes, delegate three planning perspectives.
Each invokes a skill: plan-for-maintainability, plan-for-correctness, plan-for-performance.
Proposed changes only, no modifications.
Use Claude Opus as model if available.
