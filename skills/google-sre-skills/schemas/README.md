# Schemas

JSON Schema (2020-12) shapes for structured planning output. Use them when a team wants machine-checkable artifacts.

- `experiment-plan.schema.json`: a chaos or game-day plan. `execution_authorized` must be `false`.
- `evidence-record.schema.json`: one fact or dependency edge with class, source, freshness, and confidence.

Validate with any JSON Schema tool. The schemas describe documents; they do not grant permission for anything.
