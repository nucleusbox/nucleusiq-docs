# Starter path

A step-by-step learning sequence for new NucleusIQ users.

## 1. Install and run

- [Install NucleusIQ](../install.md) — Core + provider package (**OpenAI**, **Gemini**, **Anthropic**, **Groq**, **Ollama**, etc.)
- [Quickstart](../quickstart.md) — Run your first agent in minutes (includes **Anthropic**, **Groq**, **Ollama** sections)

## 2. Add tools

- [Tools overview](../tools/overview.md) — Three ways to create tools
- [`@tool` decorator](../tools/tool-decorator.md) — Create tools from plain functions (fastest path)
- [Built-in file tools](../tools/built-in.md) — FileRead, FileSearch, FileWrite, and more

## 3. Choose an execution mode

- [Execution modes](../execution-modes.md) — Direct, Standard, Autonomous
- Start with **STANDARD** (the default) — add tools and let the agent iterate
- Then [Autonomous mode](../guides/autonomous-mode.md) when you need Critic/Refiner, `Task.resources`, and a named stop

## 4. Add memory

- [Memory](../memory.md) — 5 strategies for conversation history
- Start with `SLIDING_WINDOW` for chat applications

## 5. Track usage and costs

- [Usage tracking](../usage-tracking.md) — Token counts by purpose and origin
- [Cost estimation](../observability/cost-estimation.md) — Dollar costs with built-in pricing

## 6. Try more backends

- [Provider portability](../providers.md) — Same agent code, different LLM
- [Gemini quickstart example](../examples/gemini-quickstart.md) — All three modes with Gemini
- [OpenAI-compatible quickstart](../examples/openai-compatible-quickstart.md) — Self-hosted / BYOM Chat Completions
- [Anthropic quickstart](../examples/anthropic-quickstart.md) — Claude Messages API
- [Groq quickstart](../examples/groq-quickstart.md) — Cloud inference
- [Ollama quickstart](../examples/ollama-quickstart.md) — Native **`/api/chat`**

## Next steps

Move on to the [Production path](production-path.md) when you are ready to ship.
