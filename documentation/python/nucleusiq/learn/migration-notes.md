# Migration notes

## Recommended pins

| Package | Version | Requires |
|---------|---------|----------|
| `nucleusiq` | **0.7.16** | Python ≥3.12 |
| `nucleusiq-openai-compatible` | **0.2.0** | `nucleusiq>=0.7.13`, Python ≥3.12 |
| `nucleusiq-openai` | **0.7.2** | `nucleusiq>=0.7.12`, `openai>=1.0,<4.0` |
| `nucleusiq-gemini` | **0.3.2** | `nucleusiq>=0.7.12` |
| `nucleusiq-anthropic` | **0.2.3** | `nucleusiq>=0.7.12`, `anthropic>=0.40,<2` |
| `nucleusiq-groq` | **0.1.2** | `nucleusiq>=0.7.12`, `groq>=1.2,<2` |
| `nucleusiq-ollama` | **0.2.3** | `nucleusiq>=0.7.12`, `ollama>=0.5,<1` |
| `nucleusiq-mcp` | **0.1.2** | `nucleusiq>=0.7.12`, `mcp>=1.30.0,<2` |

```bash
pip install --upgrade "nucleusiq>=0.7.16"
pip install --upgrade nucleusiq-openai nucleusiq-gemini nucleusiq-anthropic nucleusiq-groq nucleusiq-ollama nucleusiq-mcp
pip install "nucleusiq-openai-compatible>=0.2.0"   # only if you need self-hosted / Azure / Foundry
```

## From v0.7.15 to v0.7.16

v0.7.16 is **backward compatible** for existing `Agent` code. `WebSearchTool()` is still DuckDuckGo. String `provider="serpapi"` still works. Prefer `WebSearchProvider`.

### Packages

- **`nucleusiq` 0.7.16** — docs and examples prefer `WebSearchProvider`.
- **`nucleusiq-openai-compatible` 0.2.0** — Azure / Foundry v1 Chat Completions; optional `[azure]` extra for Entra ID.

```bash
pip install --upgrade "nucleusiq>=0.7.16"
pip install --upgrade "nucleusiq-openai-compatible>=0.2.0"
# Entra ID only:
# pip install --upgrade "nucleusiq-openai-compatible[azure]"
```

### Highlights

| Area | Change |
|------|--------|
| **Azure API key** | Pass `base_url=`, `model=` (deployment name), `api_key=`. No extra. |
| **Entra ID** | `entra_token_provider()` after installing `[azure]`. Role: Cognitive Services OpenAI User or Foundry User. |
| **Web search** | Use local `WebSearchTool` on Azure and vLLM. Hosted Foundry `web_search` is not in this package. |
| **`WebSearchProvider`** | Preferred enum. Strings still accepted. |

Azure / Foundry setup: [OpenAI-compatible provider](../guides/openai-compatible-provider.md#azure-openai-and-foundry).

[Release notes](../../../reference/release-notes/v0.7.16.md).

## From v0.7.14 to v0.7.15

v0.7.15 is **backward compatible** for existing `Agent` code. `WebSearchTool()` is still DuckDuckGo. The breaking change is the interpreter: **Python 3.12+**. Stay on v0.7.14 if you cannot upgrade Python yet.

### Packages

- **`nucleusiq` 0.7.15** — `WebSearchTool(provider="serpapi")`; `[http]` extra floors `urllib3>=2.8.0`.
- **`nucleusiq-openai` 0.7.2** — `openai<4.0`; `urllib3>=2.8.0`.
- **`nucleusiq-anthropic` 0.2.3** — `anthropic<2` (constraint only; not an SDK 2.x migration).
- **`nucleusiq-gemini` 0.3.2** — `urllib3>=2.8.0`, `pyasn1>=0.6.5`.
- **`nucleusiq-openai-compatible` 0.1.1** — `certifi>=2026.10.18`; tokenizer extra `filelock>=4.3.0`.
- **`nucleusiq-mcp` 0.1.2** — `mcp>=1.30.0`, `certifi>=2026.10.18`; `[oauth]` `pyjwt>=2.15.0`.
- **`nucleusiq-groq` 0.1.2** / **`nucleusiq-ollama` 0.2.3** — Python ≥3.12.

```bash
pip install --upgrade "nucleusiq>=0.7.15"
pip install --upgrade nucleusiq-openai nucleusiq-gemini nucleusiq-anthropic nucleusiq-groq nucleusiq-ollama nucleusiq-mcp nucleusiq-openai-compatible
```

### Highlights

| Area | Change |
|------|--------|
| **SerpApi** | `WebSearchTool(provider="serpapi")` — Google organic results, `SERPAPI_API_KEY` or `api_key=`. No CSE id. |
| **Security** | Runtime floors in published metadata. Upgrade the packages you install, not only core. |
| **Python** | **≥3.12** on every package. 3.10 / 3.11 are no longer supported. |

SerpApi usage: [Web search](../tools/overview.md#serpapi).

Upstream: **[CHANGELOG.md — 0.7.15](https://github.com/nucleusbox/NucleusIQ/blob/main/CHANGELOG.md#0715--2026-12-19)**. [Release notes](../../../reference/release-notes/v0.7.15.md).

## From v0.7.13 to v0.7.14

v0.7.14 is **backward compatible** for existing `Agent` code. New fields on `AgentResult` and `Task` are additive. Upgrade core for the hardened Autonomous / Standard harness; upgrade **`nucleusiq-ollama`** / **`nucleusiq-anthropic`** only if you use those providers.

### Packages

- **`nucleusiq` 0.7.14** — named `termination_reason`, always-on `diagnostics` (`RunReport`), enforced `response_format` (`result.parsed` / `result.schema_valid`), window-derived hand-off budgets, Critic/Refiner evidence parity, `Task.resources` + coverage follow-up, `WebSearchTool`.
- **`nucleusiq-ollama` 0.2.2** — multi-turn tool `arguments` as a mapping (official SDK).
- **`nucleusiq-anthropic` 0.2.2** — nested structured-output objects set `additionalProperties: false`.

```bash
pip install --upgrade "nucleusiq>=0.7.14"
pip install --upgrade nucleusiq-ollama nucleusiq-anthropic
```

### Highlights

| Area | Change |
|------|--------|
| **Stop reason** | Every run sets `result.termination_reason` (`completed`, `tool_budget`, `no_progress`, `deadline`, `schema_invalid`, …). |
| **Diagnostics** | `result.diagnostics` is always on (no task text). `explain()` / `redacted()` / `python -m nucleusiq.agents.diagnostics`. Independent of `enable_tracing`. |
| **Schema** | `response_format` is validated. Read `result.parsed`, not `result` itself. Prose synthesis is skipped when a schema is set. |
| **Coverage** | Declare `Task.resources`. Gate 4 + one follow-up on gaps. Optional abstain via `evidence_gate_enforce=True`. |
| **COMPLEX children** | Inherit parent window, remaining time, and a layered evidence view. Hidden 15-call plugin is gone. |
| **Critic (I-10)** | Partial evidence cannot FAIL an answer on its own (downgraded to UNCERTAIN). COMPLEX Critic sees the synthesizer's hand-off. |
| **Loop guards** | No-progress guard, `max_context_tool_calls`, write-back compaction, recall catalog, pinned task head. |
| **Timeouts** | `llm_call_timeout` / `step_timeout` are enforced **only when set explicitly**. `max_execution_time` (default 3600 s) is enforced. |

`result.output` / `str(result)` still return the raw text.

Why each change existed and how to use the new APIs: [Autonomous mode](../guides/autonomous-mode.md).

Upstream: **[CHANGELOG.md — 0.7.14](https://github.com/nucleusbox/NucleusIQ/blob/main/CHANGELOG.md#0714--2026-09-19)**. [Release notes](../../../reference/release-notes/v0.7.14.md).

## From v0.7.12 to v0.7.13

v0.7.13 is **backward compatible** for existing `Agent` code. Upgrade core when you adopt **`nucleusiq-openai-compatible`**, want Responses API usage accounting on OpenAI, or want the MCP security floor.

### Packages

- **`nucleusiq` 0.7.13** — `BaseLLM.PROVIDER_NAME`. `get_provider_from_llm()` reads the declaration first; class-name matching is only a fallback. Dead `supports_native_output()` removed (it was never a public export). **`OutputMode.AUTO` still resolves to NATIVE.**
- **`nucleusiq-openai-compatible` 0.1.0** — **new**. Requires **`nucleusiq>=0.7.13`** because the pre-0.7.13 class-name matcher would treat `OpenAICompatibleLLM` as `"openai"`.
- **`nucleusiq-openai` 0.7.1** — Responses API path maps `input_tokens` / `output_tokens` to `prompt_tokens` / `completion_tokens`.
- **`nucleusiq-mcp` 0.1.1** — `mcp>=1.28.1`.
- Other providers **0.x.1** — declare `PROVIDER_NAME` and the deps they actually import.

```bash
pip install --upgrade "nucleusiq>=0.7.13"
pip install nucleusiq-openai-compatible
```

### Highlights

| Area | Change |
|------|--------|
| **Self-hosted / BYOM** | New [OpenAI-compatible provider](../guides/openai-compatible-provider.md) — vLLM, SGLang, llama.cpp, LM Studio, Azure OpenAI **v1**. |
| **Provider identity** | Adapters declare `PROVIDER_NAME`. No application-code change. |
| **OpenAI usage** | Responses API runs no longer report 0 tokens / $0.00. |
| **MCP security** | Floor raised to `mcp>=1.28.1`. |

Do **not** point `BaseOpenAI(base_url=...)` at a self-hosted server. Use `OpenAICompatibleLLM`.

Azure is **v1 Chat Completions only** (`https://{resource}.openai.azure.com/openai/v1`). Classic deployment URLs and the `AzureOpenAI` SDK are not used.

Upstream: **[CHANGELOG.md — 0.7.13](https://github.com/nucleusbox/NucleusIQ/blob/main/CHANGELOG.md#0713--2026-09-05)**. [Release notes](../../../reference/release-notes/v0.7.13.md).

## Adopting Anthropic Claude (alpha)

Install **`nucleusiq-anthropic`** alongside **`nucleusiq>=0.7.10`**. Set **`ANTHROPIC_API_KEY`** (and optionally **`ANTHROPIC_MODEL`**). Use **`BaseAnthropic(..., async_mode=True)`** and **`await agent.initialize()`** before **`execute()`**.

- **[Anthropic provider](../guides/anthropic-provider.md)** — announcement, limits, structured-output caveats.
- **[Anthropic quickstart](../examples/anthropic-quickstart.md)** — DIRECT / STANDARD / AUTONOMOUS snippets.

```bash
pip install --upgrade "nucleusiq>=0.7.10" "nucleusiq-anthropic>=0.1.0a1"
```

Upstream notes: **[CHANGELOG.md — Unreleased](https://github.com/nucleusbox/NucleusIQ/blob/main/CHANGELOG.md#unreleased)**.

## From v0.7.9 to v0.7.10

v0.7.10 is **backward compatible** for typical **`Agent`** code. Upgrade core when you adopt **`nucleusiq-ollama`**, **`nucleusiq-anthropic`**, or want resolver / dependency hygiene fixes.

### Packages

- **`nucleusiq` 0.7.10** — optional **`nucleusiq[http]`**; structured-output **`get_provider_from_llm`** + **`OutputSchema`** wiring recognizes **Groq** / **Ollama** backends (**v0.7.10**); **`anthropic`** is returned when the LLM is **`BaseAnthropic`** (**install [`nucleusiq-anthropic`](#adopting-anthropic-claude-alpha)** — ships from upstream **Unreleased** until published). Dependency graph **`urllib3`** hardening (see upstream **Security** notes).
- **`nucleusiq-ollama` 0.1.0a1** — **new alpha** provider (**`nucleusiq>=0.7.10`**).

```bash
pip install --upgrade nucleusiq
pip install --upgrade "nucleusiq-ollama>=0.1.0a1"
```

### Highlights

| Area | Change |
|------|--------|
| **Anthropic** (**preview**) | **`nucleusiq-anthropic` 0.1.0a1** — **`BaseAnthropic`**, Messages API, tools, streaming, structured outputs (**alpha**); requires **`nucleusiq>=0.7.10`**. See **[Anthropic provider](../guides/anthropic-provider.md)** and [changelog Unreleased](https://github.com/nucleusbox/NucleusIQ/blob/main/CHANGELOG.md#unreleased). |
| **Ollama** | **`BaseOllama`**, **`OllamaLLMParams`** (`think`, `keep_alive`), tools, streaming, structured **`format`** — alpha quality; see **[Ollama provider](../guides/ollama-provider.md)**. |
| **Core** | **`nucleusiq[http]`** extra for **`requests`** / patched **`urllib3`** when you need that stack outside core imports. |

Upstream: **[CHANGELOG.md — 0.7.10](https://github.com/nucleusbox/NucleusIQ/blob/main/CHANGELOG.md#0710)**.

## From v0.7.8 to v0.7.9

v0.7.9 is **backward compatible** for everyday **`Agent`** usage (**`prompt`** unchanged).

### Packages

OpenAI **0.6.4**, Gemini **0.2.6**, and Groq **0.1.0b1** declare **`nucleusiq>=0.7.9`**. Upgrade **core + all installed providers** together:

```bash
pip install --upgrade nucleusiq nucleusiq-openai nucleusiq-gemini
pip install --upgrade "nucleusiq-groq>=0.1.0b1"
```

### Notable changes

| Area | What changed |
|------|----------------|
| **HTTP 429** | **`nucleusiq.llms.retry_policy`** centralizes **`Retry-After`** parsing + backoff; providers aligned (**Groq** streaming **open**, OpenAI, Gemini). |
| **Groq** | Public **beta** **`0.1.0b1`** (`Development Status :: 4 - Beta`); **`GroqLLMParams(strict_model_capabilities=…)`**; **`nucleusiq_groq.capabilities`** for **`parallel_tool_calls`** warnings vs strict **`InvalidRequestError`**. |
| **OpenAI** | Fewer spurious retries: **`NotFoundError`/`ConflictError`** map cleanly **before** generic **`APIError`**. |

See upstream **[CHANGELOG.md — 0.7.9](https://github.com/nucleusbox/NucleusIQ/blob/main/CHANGELOG.md#079)** and the docs **[Groq provider](../guides/groq-provider.md)**.

## From v0.7.5 to v0.7.6

v0.7.6 includes **breaking changes** to the prompt system and adds context window management.

### Breaking changes

| Change | Migration |
|--------|----------|
| `prompt` is now **mandatory** on `Agent` | Add `prompt=ZeroShotPrompt().configure(system="...")` to all agent constructors. |
| `narrative` field **removed** | Move content from `narrative=` to `prompt.system`. |
| `role` and `objective` are **labels only** | They are no longer sent to the LLM. Move any LLM instructions to `prompt.system`. |
| `MessageBuilder.build()` no longer accepts `role`, `objective`, `narrative` | If you call `MessageBuilder` directly, pass `prompt=` instead. |
| `ZeroShotPrompt` — `user` is now optional | Only `system` is required. The task objective provides the user query. |

### Before / After

**Agent creation:**

```python
# BEFORE (v0.7.5) — narrative was silently ignored, role/objective built the system message
agent = Agent(
    name="MyBot",
    role="Analyst",
    objective="Analyze data",
    narrative="You are a data analyst. Provide detailed analysis.",
    llm=llm,
)

# AFTER (v0.7.6) — prompt is mandatory and is the single source of truth
from nucleusiq.prompts.zero_shot import ZeroShotPrompt

agent = Agent(
    name="MyBot",
    role="Analyst",              # label only — NOT sent to LLM
    objective="Analyze data",    # label only — NOT sent to LLM
    prompt=ZeroShotPrompt().configure(
        system="You are a data analyst. Provide detailed analysis.",
    ),
    llm=llm,
)
```

**With tools and context management (new in v0.7.6):**

```python
# AFTER (v0.7.6) — full agent with context management
from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.agents.context import ContextConfig, ContextStrategy
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq_openai import BaseOpenAI

agent = Agent(
    name="researcher",
    prompt=ZeroShotPrompt().configure(
        system="You are a research analyst. Gather data, then write a comprehensive report.",
        user="Use all available tools to gather data before writing.",
    ),
    llm=BaseOpenAI(model_name="gpt-4.1-mini"),
    tools=[...],
    config=AgentConfig(
        execution_mode=ExecutionMode.STANDARD,
        context=ContextConfig(
            optimal_budget=50_000,
            strategy=ContextStrategy.PROGRESSIVE,
        ),
    ),
)

result = await agent.execute({"id": "t1", "objective": "Analyze annual report"})
print(result.output)

# New: context telemetry
if result.context_telemetry:
    print(f"Peak utilization: {result.context_telemetry.peak_utilization:.1%}")
```

**MessageBuilder (if you use it directly):**

```python
# BEFORE (v0.7.5)
messages = MessageBuilder.build(
    role="Analyst",
    objective="Analyze data",
    narrative="You are a data analyst.",
    memory_messages=memory_messages,
)

# AFTER (v0.7.6)
from nucleusiq.prompts.zero_shot import ZeroShotPrompt

prompt = ZeroShotPrompt().configure(system="You are a data analyst.")
messages = MessageBuilder.build(
    prompt=prompt,
    memory_messages=memory_messages,
)
```

### New features (non-breaking)

| Feature | What to do |
|---------|-----------|
| Context window management | Add `context=ContextConfig(...)` to `AgentConfig` for tool-heavy agents. Optional — no context management applied if omitted. |
| Synthesis pass | Enabled by default (`enable_synthesis=True`). Set `False` to disable. |
| `ObservabilityConfig` | Optional replacement for `verbose` + `enable_tracing`. Backward compatible. |
| `ContextStrategy` enum | Use `ContextStrategy.PROGRESSIVE`, `.TRUNCATE_ONLY`, or `.NONE`. |
| Context telemetry | `result.context_telemetry` available when context management is configured. |

### Package versions

*(Historical appendix — current pins live under **[Recommended pins](#recommended-pins)**.)*

| Package | Example pin when upgrading from §below | Requires |
|---------|---------|----------|
| `nucleusiq` | **0.7.10** | — |
| `nucleusiq-openai` | **0.6.4** | `nucleusiq>=0.7.9` |
| `nucleusiq-gemini` | **0.2.6** | `nucleusiq>=0.7.9` |
| `nucleusiq-anthropic` | **0.1.0a1** (alpha) | `nucleusiq>=0.7.10`, `anthropic>=0.40,<1` |
| `nucleusiq-groq` | **0.1.0b1** (beta) | `nucleusiq>=0.7.9`, `groq>=1.2,<2` |
| `nucleusiq-ollama` | **0.1.0a1** (alpha) | `nucleusiq>=0.7.10`, `ollama>=0.5,<1` |

Upgrade core + installed providers:

```bash
pip install --upgrade nucleusiq nucleusiq-openai nucleusiq-gemini
pip install --upgrade "nucleusiq-groq>=0.1.0b1"
pip install --upgrade "nucleusiq-ollama>=0.1.0a1"
pip install --upgrade "nucleusiq-anthropic>=0.1.0a1"
```

If you must stay on v0.7.6 for a short period, use `nucleusiq==0.7.6` with `nucleusiq-openai==0.6.2` and `nucleusiq-gemini==0.2.4`.

If you must stay on v0.7.7, pin `nucleusiq==0.7.7` and use provider versions that still declare `nucleusiq>=0.7.7` — upgrading core to **0.7.10** with latest providers is recommended.

## From v0.7.7 to v0.7.8

v0.7.8 is **backward compatible** for typical agent code: **`prompt`** stays mandatory as in v0.7.6+; no `Agent` constructor change is required to upgrade.

### Packages

Both **`nucleusiq-openai`** and **`nucleusiq-gemini`** raised their **`nucleusiq`** dependency floor to **`>=0.7.8`** while staying at package versions **0.6.3** and **0.2.5**. **`nucleusiq-groq` 0.1.0a1** (alpha) also targets **`nucleusiq>=0.7.8`**. Upgrade together:

```bash
pip install --upgrade nucleusiq nucleusiq-openai nucleusiq-gemini
# Optional:
pip install --upgrade nucleusiq-groq
```

### What is new (opt-in by usage)

| Area | Change |
|------|--------|
| **Run-local state** | Each **`execute()`** creates fresh **workspace**, **evidence dossier**, **lexical document corpus**, **phase controller**, **evidence gate**, and **`ContextStateActivator`**. Framework tools may be injected when you already have user tools; they **do not** count toward your external tool budget (`is_context_management_tool_name`). |
| **`Agent` accessors** | **`workspace`**, **`evidence_dossier`**, **`document_corpus`**, **`phase_controller`**, **`evidence_gate`**, **`build_synthesis_package()`** for inspection or custom pipelines. |
| **`AgentConfig`** | **`evidence_gate_required_tags`**, **`evidence_gate_enforce`**, **`context_tool_result_corpus_max_chars`** (default `500_000`; **`0`** disables corpus indexing), **`context_activation_ingest_min_chars`** (default **`200`**). See [Agent Config](../guides/agent-config.md). |
| **`AgentResult.metadata`** | May include **`workspace`**, **`evidence`**, **`document_search`**, **`phase_control`**, **`context_activation`**, **`synthesis_package`** when populated. See [Observability](../observability/index.md) and [Run-local context state](../run-local-context-state.md). |

### Behavioral changes (may affect tests or assumptions)

| Area | Change |
|------|--------|
| **Tool → transcript serialization** | **`str`** tool outputs are **no longer JSON-double-encoded** when appended to the visible context (standard/direct/base paths use **`tool_result_to_context_string`**). Assertions that expected wrapped strings should be updated. |
| **Autonomous Critic** | **`CriticRunner`** treats **any** critique-time exception as **`Verdict.UNCERTAIN`** with score **`0.0`** and explicit feedback — safer than an accidental pass. |
| **Autonomous trace after Refiner** | **`SimpleRunner`** refreshes **`agent._last_messages`** after a successful Refiner so the **next Critic** sees the revised trace. |

### Documentation

- **[Run-local context state](../run-local-context-state.md)** — architecture (L4–L6), tool lists, config knobs, metadata keys.

## From v0.7.6 to v0.7.7

v0.7.7 is **backward compatible** for typical agent code. No prompt or `Agent` constructor changes are required beyond staying on the v0.7.6 API (`prompt` mandatory, etc.).

### What changed (behavior you may notice)

| Area | Change |
|------|--------|
| **Context V2** | Stabilized compaction/masking pipeline; default `squeeze_threshold` remains **0.70**. Rehydration after masking now respects auto-detected model context windows. |
| **Tool budgets** | When `max_tool_calls` is **not** set, mode defaults are **25 / 80 / 300** (Direct / Standard / Autonomous) — higher than the early **5 / 30 / 100** values. Set `max_tool_calls` explicitly if you need a lower cap. Same value limits **tool invocations per run** and how many **user-registered** tools the agent may carry (framework recall tools excluded). |
| **Tools** | Optional **`idempotent=True`** on `@tool` / `BaseTool` — identical `(name, args)` replays can short-circuit. **Default is still `False`** (safe for APIs, DB, time-dependent tools). |
| **`AgentResult`** | Error paths and exhausted **tool-call limits** map to **`status=error`** (and `ToolCallLimitError` where applicable) instead of looking like success with a bare error string. |
| **Standard + synthesis** | When the **tool cap** is hit and **`enable_synthesis`** is on, the runtime runs a **final tools-off synthesis** so downstream autonomous validation can still run. |
| **Telemetry** | Finer breakdown of **tokens freed** (masker vs compactor) in compaction-related telemetry where exposed. |
| **Autonomous** | Critic/Refiner paths use **`extract_raw_trace`**-style rehydration from the content store when working from masked traces. |

### Optional: mark a tool idempotent

```python
from nucleusiq.tools.decorators import tool

@tool(idempotent=True)
def list_allowed_urls() -> str:
    """Static catalog — same args always same result."""
    return "https://a.example,https://b.example"
```

See [@tool decorator](../tools/tool-decorator.md#idempotent-tools-same-args-same-result).

## From v0.7.4 to v0.7.5

Key changes in v0.7.5:

| Change | Migration |
|--------|----------|
| Gemini native + custom tool mixing works transparently | No code changes needed. If you were working around the 400 error (separate agents, avoiding native tools), you can now simply pass all tools to a single agent. |
| `AgentResult` has new tracing fields | `result.plugin_events`, `result.memory_snapshot`, `result.autonomous` are available when `enable_tracing=True`. Empty/`None` when tracing is off — no breaking change. |
| `AgentResult.display()` enhanced | Shows plugin events, memory snapshot, and autonomous detail sections. Informational only. |
| `nucleusiq-gemini` 0.2.3 | Upgrade: `pip install --upgrade nucleusiq-gemini`. Contains `tool_splitter.py` and proxy mode. |
| `LLMCallRecord.prompt_technique` field | New optional field. Existing code unaffected. |

## From v0.6.0 to v0.7.x

Key changes in v0.7.x:

| Change | Migration |
|--------|----------|
| `agent.execute()` returns `AgentResult` not raw string | Use `result.output` for text, `str(result)` for string, `result.status` for outcome |
| New exception hierarchy | Replace `except ValueError` with `except ToolValidationError`, `except AgentExecutionError`, etc. |
| `from nucleusiq.agents.components.pricing import CostTracker` moved | Use `from nucleusiq.agents.usage import CostTracker` |
| `from nucleusiq.agents.components.usage_tracker import UsageTracker` moved | Use `from nucleusiq.agents.usage import UsageTracker` |
| `AgentConfig.enable_tracing` new field | Set `enable_tracing=True` to populate `AgentResult.tool_calls`, `.llm_calls`, `.warnings` |
| All errors now have structured attributes | `ToolError` carries `tool_name`, `AgentError` carries `mode`, etc. |

## From simpler chat wrappers

If you are migrating from direct API calls or thin wrappers:

1. Move from `prompt -> response` to `Agent + execute()`
2. Create a `ZeroShotPrompt().configure(system="...")` for your LLM instructions
3. Introduce tools gradually using the `@tool` decorator in STANDARD mode
4. Add memory with `MemoryFactory.create_memory(MemoryStrategy.SLIDING_WINDOW)`
5. Use `agent.last_usage` and `CostTracker` to monitor costs
6. Add plugins for guardrails: `ModelCallLimitPlugin`, `ToolGuardPlugin`

## From heavier workflow systems (LangChain, etc.)

If you are migrating from a heavier framework:

1. Start with one Agent + STANDARD mode — NucleusIQ's single-agent model covers most cases
2. Replace chain/graph abstractions with execution modes (Direct -> Standard -> Autonomous)
3. Add plugins for policy and retries instead of custom middleware
4. Introduce AUTONOMOUS mode only where Critic/Refiner verification loops are genuinely needed
5. Use provider portability to switch LLMs without rewriting agent logic

## From v0.5.0 to v0.6.0

Key changes in v0.6.0:

| Change | Migration |
|--------|----------|
| `max_tokens` -> `max_output_tokens` | Update `AgentConfig` and `LLMParams` usages |
| `nucleusiq-openai` now requires `nucleusiq>=0.6.0` | Upgrade core first: `pip install --upgrade nucleusiq` |
| New error types in `nucleusiq.llms.errors` | Replace bare `except Exception` with specific error catches |
| `@tool` decorator available | Optional — existing `BaseTool` subclasses still work |
| `CostTracker` available | Optional add-on for cost monitoring |

## See also

- [Changelog](../../../reference/changelog.md) — Full release history
- [Production path](production-path.md) — Production readiness checklist
