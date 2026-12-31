# Tools

Tools let the agent interact with external systems — files, APIs, databases — by calling functions you define.

NucleusIQ provides **four** ways to create tools:

1. **`@tool` decorator** — create tools from plain functions (recommended for most cases)
2. **`BaseTool` subclass** — full control with custom initialization and execution
3. **Provider native tools** — server-side tools from OpenAI and Gemini (**Anthropic**, Groq, and **Ollama** route tool calls through **`@tool`** / function tools in Phase A — see [Tool integration patterns](integration.md))
4. **MCP tool adapter (beta)** — connect any [Model Context Protocol](https://modelcontextprotocol.io/) server (GitHub, Slack, Postgres, Stripe, your own) as native `BaseTool` instances via **`nucleusiq-mcp`** — works across **every** LLM provider; supports stdio + Streamable HTTP + SSE transports and OAuth 2.1 / Bearer / Env / custom auth. See the [MCP integration guide](../guides/mcp-integration.md).

## @tool decorator (v0.6.0+)

The fastest way to create tools:

```python
from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq.tools.decorators import tool
from nucleusiq_openai import BaseOpenAI

@tool
def get_weather(city: str, unit: str = "celsius") -> str:
    """Get current weather for a city.

    Args:
        city: City name to look up.
        unit: Temperature unit (celsius or fahrenheit).
    """
    return f"Weather in {city}: 22°{unit[0].upper()}"

agent = Agent(
    name="weather-tool",
    prompt=ZeroShotPrompt().configure(system="You are a helpful assistant."),
    llm=BaseOpenAI(model_name="gpt-4.1-mini"),
    tools=[get_weather],
    config=AgentConfig(execution_mode=ExecutionMode.STANDARD),
)
```

The decorator auto-generates a JSON schema spec from type hints and docstring. Both sync and async functions are supported.

See the full [`@tool` decorator guide](tool-decorator.md) for all forms, type mapping, Pydantic validation, and docstring parsing.

## Web search {#web-search}

*New in v0.7.14. SerpApi backend added in v0.7.15. v0.7.16 docs prefer `WebSearchProvider`.* `WebSearchTool` is a first-class core tool. Default backend is **DuckDuckGo** (no API key; `ddgs` is a core dependency). Results are title / URL / snippet only — no page fetch. Public `http(s)` URLs only (blocks `javascript:`, `file:`, localhost, private IPs).

Prefer `WebSearchProvider` for built-in engines so a typo cannot select the wrong backend. String names still work for backward compatibility and custom adapters.

```python
from nucleusiq.tools import WebSearchProvider, WebSearchTool
# also: from nucleusiq.tools.builtin import WebSearchTool

# Free, no key
tools = [WebSearchTool()]

# Docs-only allowlist (hostname suffix match)
tools = [WebSearchTool(allowed_domains=["docs.python.org", "peps.python.org"])]

# Paid / official engines
# WebSearchTool(provider=WebSearchProvider.GOOGLE, api_key="...", search_engine_id="...")
# WebSearchTool(provider=WebSearchProvider.BRAVE, api_key="...")
# WebSearchTool(provider=WebSearchProvider.TAVILY, api_key="...")
# WebSearchTool(provider=WebSearchProvider.SERPER, api_key="...")
# WebSearchTool(provider=WebSearchProvider.SERPAPI, api_key="...")  # Google results, API key only
# WebSearchTool(provider=WebSearchProvider.BING)  # free Bing index via ddgs
```

The model calls `web_search` with `query` (and optional `max_results`). Constructor-only `allowed_domains` / `blocked_domains` filter hostnames. Custom adapters register with `WebSearchBackendFactory.register`.

This is a **local** tool (`executed_by="local"`). It works on every provider, including Azure / Foundry and vLLM. Provider-hosted search (OpenAI `OpenAITool.web_search()`, Anthropic `AnthropicTool.web_search()`, Gemini `GeminiTool.google_search()`) is separate — see [Native server tools](../guides/native-server-tools.md). Azure / Foundry hosted `web_search` needs the Responses API; `nucleusiq-openai-compatible` stays on Chat Completions and uses this local tool instead.

DuckDuckGo can fail on some networks with a bot challenge. If `WebSearchTool()` returns no results, use `WebSearchProvider.BING` (still no key) or a paid backend.

### Backends

| `provider=` | Engine | Credentials | Notes |
|-------------|--------|-------------|-------|
| *(default)* / `WebSearchProvider.DUCKDUCKGO` | DuckDuckGo via `ddgs` | none | Free. Default. Some networks challenge the scraper. |
| `WebSearchProvider.BING` | Bing index via `ddgs` | none | Free. Official Bing Web Search API was retired in 2025. |
| `WebSearchProvider.GOOGLE` | Google Programmable Search | `api_key` + `search_engine_id`, or `GOOGLE_API_KEY` / `GOOGLE_CSE_API_KEY` + `GOOGLE_CSE_ID` | Official Google CSE. |
| `WebSearchProvider.BRAVE` | Brave Search | `api_key` or `BRAVE_API_KEY` | |
| `WebSearchProvider.TAVILY` | Tavily | `api_key` or `TAVILY_API_KEY` | |
| `WebSearchProvider.SERPER` | Serper (`serper.dev`) | `api_key` or `SERPER_API_KEY` | Google results, API key only. **Not** SerpApi. |
| `WebSearchProvider.SERPAPI` | SerpApi (`serpapi.com`) | `api_key` or `SERPAPI_API_KEY` | **v0.7.15.** Google organic results, API key only — no CSE id. **Not** Serper. |

Paid adapters use stdlib HTTP. No extra package is required. Serper and SerpApi are different companies. Their keys are not interchangeable: a SerpApi key in `SERPER_API_KEY` returns `403 Unauthorized`.

### SerpApi {#serpapi}

*New in v0.7.15.* Use SerpApi when you want **Google organic results** and you do **not** want to create a Programmable Search Engine.

```python
from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq.tools import WebSearchProvider, WebSearchTool
from nucleusiq_openai import BaseOpenAI

# Prefer the environment so the key never lands in source:
#   export SERPAPI_API_KEY=...
# NucleusIQ also loads a project-root .env automatically.
tools = [WebSearchTool(provider=WebSearchProvider.SERPAPI)]
# Or pass the key explicitly:
# tools = [WebSearchTool(provider=WebSearchProvider.SERPAPI, api_key="...")]

agent = Agent(
    name="researcher",
    prompt=ZeroShotPrompt().configure(
        system="Search the web when you need current facts. Cite titles and URLs.",
    ),
    llm=BaseOpenAI(model_name="gpt-4.1-mini"),
    tools=tools,
    config=AgentConfig(execution_mode=ExecutionMode.STANDARD),
)
```

- Get a key at [serpapi.com/nucleusiq](https://serpapi.com/nucleusiq).
- Missing key raises at construction and names `SERPAPI_API_KEY`.
- The adapter requests `engine=google` and maps `organic_results` to title / URL / snippet.
- A search that ran but matched nothing returns an empty list (not an error).
- Combine with `allowed_domains` / `blocked_domains` the same way as every other backend.

`WebSearchProvider.GOOGLE` is still the official CSE path when you already have a search-engine id. `WebSearchProvider.SERPER` is the other Google-without-CSE option. Do not put a SerpApi key in `SERPER_API_KEY`.

## Built-in file tools

NucleusIQ includes 5 file tools, sandboxed to a `workspace_root` directory, plus `WebSearchTool`:

| Tool | Description |
|------|-------------|
| `FileReadTool` | Read file content with optional line ranges, encoding auto-detection |
| `FileWriteTool` | Write or append text files with backup-on-overwrite |
| `FileSearchTool` | Text/regex search across files with extension filtering |
| `DirectoryListTool` | List directory with glob filtering and max entries |
| `FileExtractTool` | Structured extraction (CSV, JSON, YAML, XML, TOML, JSONL) |

```python
from nucleusiq.tools.builtin import (
    DirectoryListTool,
    FileExtractTool,
    FileReadTool,
    FileSearchTool,
    FileWriteTool,
    WebSearchTool,
)

tools = [
    FileReadTool(workspace_root="./data", max_lines=500),
    FileWriteTool(workspace_root="./data", backup=True),
    FileSearchTool(workspace_root="./data", include_extensions=[".py", ".md"]),
    DirectoryListTool(workspace_root="./data", max_entries=200),
    FileExtractTool(workspace_root="./data"),
    WebSearchTool(),
]
from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq_openai import BaseOpenAI

agent = Agent(
    name="file-tools",
    prompt=ZeroShotPrompt().configure(system="You are a helpful assistant."),
    llm=BaseOpenAI(model_name="gpt-4.1-mini"),
    tools=tools,
    config=AgentConfig(execution_mode=ExecutionMode.STANDARD),
)
```

## Custom tools (BaseTool)

For tools that need custom initialization or complex logic, subclass `BaseTool`:

```python
from nucleusiq.tools import BaseTool

class DatabaseQueryTool(BaseTool):
    def __init__(self, connection_string: str):
        super().__init__(name="query_db", description="Query the database")
        self._conn_str = connection_string

    async def initialize(self) -> None:
        self._pool = await create_pool(self._conn_str)

    async def execute(self, sql: str) -> str:
        result = await self._pool.fetch(sql)
        return str(result)

    def get_spec(self):
        return {
            "name": self.name,
            "description": self.description,
            "parameters": {
                "type": "object",
                "properties": {
                    "sql": {"type": "string", "description": "SQL query to execute"},
                },
                "required": ["sql"],
            },
        }
```

## Provider native tools

### OpenAI native tools

```python
from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq_openai import BaseOpenAI, OpenAITool

agent = Agent(
    name="openai-native",
    prompt=ZeroShotPrompt().configure(system="You are a helpful assistant."),
    llm=BaseOpenAI(model_name="gpt-4.1-mini"),
    tools=[
        OpenAITool.web_search(),         # Web search
        OpenAITool.code_interpreter(),   # Code execution
        OpenAITool.file_search(),        # File search
    ],
    config=AgentConfig(execution_mode=ExecutionMode.STANDARD),
)
```

### Gemini native tools

```python
from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq_gemini import BaseGemini, GeminiTool

agent = Agent(
    name="gemini-native",
    prompt=ZeroShotPrompt().configure(system="You are a helpful assistant."),
    llm=BaseGemini(model_name="gemini-2.5-flash"),
    tools=[
        GeminiTool.google_search(),    # Google Search grounding
        GeminiTool.code_execution(),   # Python sandbox
        GeminiTool.url_context(),      # Fetch and understand web pages
        GeminiTool.google_maps(),      # Location-aware grounding
    ],
    config=AgentConfig(execution_mode=ExecutionMode.STANDARD),
)
```

## MCP tool adapter (`nucleusiq-mcp`)

The **universal MCP adapter** turns any Model Context Protocol server into native `BaseTool` instances during **`Agent.initialize()`**. It works across **every** provider — OpenAI, Anthropic, Gemini, Groq, Ollama.

```python
import os
from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq_anthropic import BaseAnthropic
from nucleusiq_mcp import MCPTool

agent = Agent(
    name="github-researcher",
    prompt=ZeroShotPrompt().configure(system="Use the MCP tools when you need GitHub data."),
    llm=BaseAnthropic(model_name="claude-haiku-4-5", async_mode=True),
    tools=[
        # Transport auto-detected (stdio); env vars forwarded
        MCPTool(
            "npx -y @modelcontextprotocol/server-github",
            auth=os.environ["GITHUB_PERSONAL_ACCESS_TOKEN"],
        ),
    ],
    config=AgentConfig(execution_mode=ExecutionMode.STANDARD, enable_tracing=True),
)

await agent.initialize()           # discover and connect MCP tools
result = await agent.execute(...)

for tc in result.tool_calls:
    print(tc.name, "<-", tc.source)   # e.g. "list_issues  <-  mcp://server=github (path=A)"
```

See the **[MCP integration guide](../guides/mcp-integration.md)** for transports (stdio, Streamable HTTP, SSE), auth strategies (Bearer, OAuth 2.1, Env, Custom), filtering/renaming, graceful degradation, and the **[MCP quickstart](../examples/mcp-quickstart.md)** for copy-paste patterns.

## Mixing tool types

All tool types can be mixed in a single agent:

```python
from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq.tools.decorators import tool
from nucleusiq.tools.builtin import FileReadTool
from nucleusiq_gemini import BaseGemini, GeminiTool

@tool
def calculate(expression: str) -> str:
    """Evaluate a math expression."""
    return str(eval(expression))

llm = BaseGemini(model_name="gemini-2.5-flash")
agent = Agent(
    name="mixed-tool-types",
    prompt=ZeroShotPrompt().configure(system="You are a helpful assistant."),
    llm=llm,
    tools=[
        calculate,                                  # @tool decorator
        FileReadTool(workspace_root="./data"),       # Built-in file tool
        GeminiTool.google_search(),                  # Provider native tool
    ],
    config=AgentConfig(execution_mode=ExecutionMode.STANDARD),
)
```

## See also

- [`@tool` decorator guide](tool-decorator.md) — Full decorator documentation
- [Built-in tools](built-in.md) — File tools + `WebSearchTool`
- [File handling guide](../guides/file-handling.md) — Attachment vs Tool vs Both
- [MCP integration guide](../guides/mcp-integration.md) — Universal Model Context Protocol adapter (**beta**)
- [MCP quickstart](../examples/mcp-quickstart.md) — Copy-paste MCP patterns across providers
- [Anthropic provider](../guides/anthropic-provider.md) — Claude Messages API (**alpha**)
- [Tool integration patterns](integration.md) — Advanced patterns (includes MCP + **Anthropic** alpha)
- [Ollama provider](../guides/ollama-provider.md) — Capability matrix for local inference (**alpha**)
- [Attachments](../attachments.md) — File-as-context for prompts
