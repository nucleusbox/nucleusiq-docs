# AgentConfig guide

`AgentConfig` controls execution behavior, budgets, quality settings, context management, and observability.

## Key fields

```python
from nucleusiq.agents.config import AgentConfig, ExecutionMode

config = AgentConfig(
    execution_mode=ExecutionMode.STANDARD,
    max_tool_calls=80,
    llm_max_output_tokens=2048,
    max_retries=3,
    verbose=False,
)
```

`llm_call_timeout` and `step_timeout` have documented defaults (**90** / **60**) but are **enforced only when you set them explicitly**. Reasoning models routinely exceed 90 s; long tools keep working unless you opt in. `max_execution_time` (default **3600** s) is always enforced.

| Field | Default | Description |
|-------|---------|-------------|
| `execution_mode` | `STANDARD` | Direct, Standard, or Autonomous |
| `max_tool_calls` | Mode-based (**25** / **80** / **300**) | Maximum **business** tool invocations per run; also caps how many user tools you can register (recall tools excluded). Override with an explicit int. |
| `max_context_tool_calls` | `None` → `2 × max_tool_calls` | Separate cap for `recall_*` / workspace / evidence / corpus tools (v0.7.14). Exhaustion stops with `context_tool_budget`. |
| `max_execution_time` | `3600` | Wall-clock budget in seconds (`0` = unlimited). Always enforced. Children inherit the remainder. Stop reason: `deadline`. |
| `llm_max_output_tokens` | `2048` | Max output tokens per LLM call |
| `llm_call_timeout` | `90` | Timeout per LLM call (seconds). **Enforced only when set explicitly.** Expiry → `LLMTimeoutError` / `llm_timeout`. |
| `step_timeout` | `60` | Timeout per tool step (seconds). **Enforced only when set explicitly.** Expiry becomes a tool error; the loop continues. |
| `max_retries` | `3` | Retry count for failed operations |
| `max_iterations` | `10` | Max iterations (Autonomous mode) |
| `require_quality_check` | `False` | Enable Critic/Refiner (Autonomous) |
| `enable_decomposition` | `True` | Autonomous. `False` skips the classifier LLM call and still runs Critic/Refiner (v0.7.14). |
| `coverage_followup` | `True` | One bounded retry on unprocessed `Task.resources` (v0.7.14). No-op without resources. |
| `decomposition_max_owners_per_resource` | `1` | COMPLEX coverage contract: max children that may claim the same resource. |
| `decomposition_gather_first` | `False` | Opt-in gather child that fetches every resource before analysis children start. Requires `idempotent=True` tools. |
| `preflight_downgrade` | `True` | Unfit Autonomous working-token budget → run in Standard instead. |
| `verbose` | `False` | Print debug logs |
| `enable_tracing` | `False` | Enable ExecutionTracer (`llm_calls` / `tool_calls`). `result.diagnostics` is always on and does not require this. |
| `enable_synthesis` | `True` | Enable synthesis pass after multi-round tool loops (v0.7.6). Skipped when `response_format` is set (v0.7.14) so prose cannot overwrite JSON. From **v0.7.7**, when the **tool-call cap** is reached, Standard mode still runs a **tools-free synthesis** step if synthesis is enabled. |
| `context` | `None` | `ContextConfig` for context window management (v0.7.6; **v0.7.7** stabilizes V2 compaction/masking — see [Context management](../context-management.md)) |
| `observability` | `None` | `ObservabilityConfig` for unified tracing/logging (v0.7.6) |
| `evidence_gate_required_tags` | `()` | Tags the **`EvidenceGate`** expects on dossier items before synthesis-related phases; empty tuple disables tag requirements |
| `evidence_gate_enforce` | `False` | If **`True`**, missing required tags **or** a residual resource gap **block** the gate (`ABSTAINED` / `coverage_incomplete`); if **`False`**, outcomes are recorded without blocking |
| `context_tool_result_corpus_max_chars` | `500_000` | Max characters of each **business** tool result text auto-indexed into the run-local corpus (L5); **`0`** disables indexing |
| `context_activation_ingest_min_chars` | `200` | Minimum text length for **light ingest** (workspace + corpus) when output is not evidence-shaped; **`0`** allows any non-empty text |

## Context window management

*New in v0.7.6*

Add context management to prevent context overflow in tool-heavy agents:

```python
from nucleusiq.agents.context import ContextConfig, ContextStrategy

config = AgentConfig(
    context=ContextConfig(
        optimal_budget=50_000,
        strategy=ContextStrategy.PROGRESSIVE,
    ),
)
```

See [Context management](../context-management.md) for configuration options and telemetry.

## Synthesis pass

*New in v0.7.6*

After multiple rounds of tool calls, the agent makes one final LLM call **without tools** to produce the full deliverable. This prevents the "mode inertia" problem where the model keeps calling tools instead of writing the final answer.

```python
config = AgentConfig(
    enable_synthesis=True,  # Default: True
)
```

Set `enable_synthesis=False` to disable.

## ObservabilityConfig

*New in v0.7.6*

Unified observability configuration that replaces the separate `verbose` and `enable_tracing` fields:

```python
from nucleusiq.agents.config.observability_config import ObservabilityConfig

config = AgentConfig(
    observability=ObservabilityConfig(
        tracing=True,
        verbose=True,
        log_level="DEBUG",
        log_llm_calls=True,
        log_tool_results=True,
    ),
)
```

| Field | Default | Description |
|-------|---------|-------------|
| `tracing` | `False` | Enable execution tracing |
| `verbose` | `False` | Enable debug logging |
| `log_level` | `"INFO"` | Logger level |
| `log_llm_calls` | `False` | Log LLM call details |
| `log_tool_results` | `False` | Log tool execution results |

When `observability` is set, it takes precedence over the legacy `verbose` and `enable_tracing` fields. You can use either approach — they are backward compatible.

## LLM parameter overrides

Use typed provider params for advanced control:

=== "OpenAI"

    ```python
    from nucleusiq_openai import OpenAILLMParams

    config = AgentConfig(
        llm_params=OpenAILLMParams(
            temperature=0.2,
            reasoning_effort="low",
        ),
    )
    ```

=== "Gemini"

    ```python
    from nucleusiq_gemini import GeminiLLMParams, GeminiThinkingConfig

    config = AgentConfig(
        llm_params=GeminiLLMParams(
            temperature=0.5,
            thinking_config=GeminiThinkingConfig(thinking_budget=2048),
        ),
    )
    ```

## Execution tracing

Enable tracing to populate detailed execution data in `AgentResult`:

```python
config = AgentConfig(
    execution_mode=ExecutionMode.STANDARD,
    enable_tracing=True,
)

result = await agent.execute(task)

for tool_call in result.tool_calls:
    print(f"{tool_call['name']}: {tool_call['duration_ms']}ms")

# Context telemetry (v0.7.6)
if result.context_telemetry:
    print(f"Peak utilization: {result.context_telemetry.peak_utilization:.1%}")
```

Tracing is zero-overhead when disabled (the default).

## Per-task overrides

Override parameters for a single execution without changing the agent config:

```python
from nucleusiq_openai import OpenAILLMParams

result = await agent.execute(
    {"id": "agent-config-1", "objective": "Generate a precise summary"},
    llm_params=OpenAILLMParams(temperature=0.0),
)
```

## Timeouts (v0.7.14)

```python
config = AgentConfig(
    max_execution_time=3600,   # always enforced; 0 = unlimited
    llm_call_timeout=120,      # set this line to enforce it
    step_timeout=90,           # set this line to enforce it
)
```

Leaving `llm_call_timeout` / `step_timeout` at their defaults does **not** start a timer. Passing the same numbers explicitly does.

## Mode-sensitive tool budget

If `max_tool_calls` is not set, defaults are mode-based:

| Mode | Default tool limit |
|------|--------------------|
| DIRECT | 25 |
| STANDARD | 80 |
| AUTONOMOUS | 300 |

```python
effective = config.get_effective_max_tool_calls()
```

## See also

- [v0.7.14 release notes](../../../reference/release-notes/v0.7.14.md) — harness knobs and `termination_reason`
- [Autonomous mode](autonomous-mode.md) — harness guide and current examples
- [Autonomous workflow](../examples/autonomous-workflow.md) — invoice extraction with coverage
- [Run-local context state](../run-local-context-state.md) — v0.7.8 workspace/evidence/corpus and `AgentResult.metadata`
- [Context management](../context-management.md) — Full context window management guide
- [Execution modes](../execution-modes.md) — Mode behavior and selection
- [Observability](../observability/index.md) — Tracing, usage, and cost
- [Models](../models.md) — Provider-specific parameters
- [Providers](../providers.md) — Provider portability
