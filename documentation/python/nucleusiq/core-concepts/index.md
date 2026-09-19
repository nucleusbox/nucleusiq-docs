# Core Concepts

Core mental model and architecture for NucleusIQ.

- [Agents](../agents.md)
- [Tasks](tasks.md) — `Task.resources` + rendered `context` (v0.7.14)
- [Production architecture](production-architecture.md)
- [Execution modes](../execution-modes.md) — Gearbox + v0.7.14 harness guarantees
- [Autonomous mode](../guides/autonomous-mode.md) — why the harness changed, what improved, examples
- [LLM and providers](llm.md)
- [Models](../models.md)
- [Providers](../providers.md)
- [Prompts](../prompts.md)
- [Context Management](../context-management.md) — Transcript compaction & masking (v0.7.6+; V2 stable in v0.7.7)
- [Context stack (L0–L7)](../context-stack-layers.md) — **Unified glossary**: L0–L3 compaction tiers, L4–L6 run-local state, L7 synthesis/`AgentResult`
- [Run-local context state](../run-local-context-state.md) — Per-run workspace, evidence, lexical corpus, phase telemetry (**v0.7.8**)
- [Runtime components](runtime-components.md)
- [Memory](../memory.md)
- [Streaming](../streaming.md)
- [Structured output](../structured-output.md) — `result.parsed` / `result.schema_valid` (never treat `AgentResult` as the schema)
- [Attachments](../attachments.md)
- [Plugins overview](../plugins/overview.md)
- [Error handling](error-handling.md)
