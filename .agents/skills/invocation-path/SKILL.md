---
name: invocation-path
description: >
  Traces how code executes from an entry point -- which methods call which,
  where it branches, and where it writes -- as a flow overview plus a
  detailed trace with source links. Use when asked how a request, event, or
  job flows through code, what calls a method, where a side effect happens,
  or to analyze, explain, or investigate code behavior, including the
  current-state research of a spec or ticket. Distinct from
  domain-documentation, which records invariants and architecture across a
  codebase, and invocation-path-to-mermaid, which diagrams a finished trace.
---

# Invocation Path

Dual-output: Flow Overview (shape) + Detailed Trace (depth).

## Flow Overview

```markdown
## Flow Overview

Stage 1: RequestHandler (entry point)
  Handler.handle(event)
    |-- Validator.validate(request)
    |-- Service.process(id)
    |   |-- Repository.fetch(id)
    |   `-- Transformer.apply(entity) -> [WRITE: database]
    `-- Publisher.emit(event) -> [WRITE: queue]

Stage 2: EventProcessor (async consumer)
  Processor.onEvent(message)
    `-- Notifier.send(notification) -> [WRITE: external API]
```

- `-> [WRITE: {target}]` marks each side effect; each matches a `SIDE EFFECT` annotation in the Detailed Trace
- Shape only -- no links, no explanations

## Detailed Trace

```markdown
### Stage 1: RequestHandler (entry point)

Entry: HTTP POST /resource

- `Handler.handleRequest(Event)`
  [Handler.java L30-L45][handler-l30]
  Entry point. Deserializes event, loops over records.

  - `Service.processItem(itemId)` -- BRANCH: type == UPDATE; KEY: missing validation
    [Service.java L60-L80][service-l60]
    Dispatches based on event type.

    - `Repository.save(entity)` -- SIDE EFFECT: database write
      [Repository.java L45-L55][repository-l45]

    - `Publisher.emit(event)` -- SIDE EFFECT: queue publish
      [Publisher.java L20-L25][publisher-l20]

- Trigger: HTTP request
- Effects: database write, queue publish
- Skips: empty payload

[handler-l30]: {permalink}#L30-L45
[service-l60]: {permalink}#L60-L80
[repository-l45]: {permalink}#L45-L55
[publisher-l20]: {permalink}#L20-L25
```

### Conventions

- `Stage header`: `### Stage N: Name (purpose)` + `Entry:` line. Group by logical boundary.
- `Bullet format`: method signature -> source link -> explanation (when required: Rules).
- `Annotations`: append `-- TYPE: detail` on method line. Chain: `-- TYPE: x; TYPE: y`
- `Annotation types`: `SIDE EFFECT` (write outside the process), `BRANCH` (condition selecting the path), `KEY` (behavior central to the question traced), `SKIP` (early exit or filter), `CATCH` (error handled or swallowed)
- `Source links`: reference links -- `[File.java L50-L60][file-l50]` on the bullet, `[file-l50]: {permalink}#L50-L60` after the stage summary. Pin to a commit.
- `Stage summary`: `Trigger` / `Effects` / `Skips` block at end of each stage.

## Rules

- Overview before detail. Readers orient on shape, then drill into specifics.
- Source link on every method in detailed trace.
- Explanation required for entry points and key behaviors. Simple delegation self-documents via method name.
- Annotations on method line, not in explanation. Keeps them scannable when skimming bullets.
- Overview omits trivial methods -- getters, constructors, pass-through delegation -- unless they branch.
- Stop at code outside the repository (libraries, frameworks, external services): record the call and its effect, not its internals.
- Adapt freely. Skip stages if single-component. Merge overview into trace if flow is <5 methods.
