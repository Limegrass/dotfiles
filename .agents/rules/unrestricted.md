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

### Session delegation

Work that should outlive the current turn, needs a context window of its own, or runs as several
workers in parallel -> invoke session-delegation skill.
Choosing a separate session or in-session delegation belongs to that skill.

### Work log

At each checkpoint -- a task or research question finished, a commit or review raised,
a decision made, or work handed back to the user -- append an entry to
`~/.agents/logs/{repository}.md`, where `{repository}` is the repository root's directory name,
or outside a repository the working directory path with `/` replaced by `-`. Start the day with
its date heading when the file's last date heading is not today. Never edit earlier entries.

Summarize in your own words: no copied prompts, secrets, or personal data. Time comes from
the system clock. Only the agent talking to the user writes; delegates do not.

```markdown
## {YYYY-MM-DD} [if: first entry of the day]

### {HH:MM} {short title}

{What was asked, and what was done or found.}

{Why: the reasoning, the trade-offs weighed, and the alternatives set aside -- as long as
it needs to be.}

Links: {commit, review, plan, or spec} [if: any]
```
