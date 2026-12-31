# Built-in Tools

NucleusIQ ships five file-oriented built-ins, sandboxed to a `workspace_root`, plus first-class **`WebSearchTool`** (v0.7.14; SerpApi backend in v0.7.15; `WebSearchProvider` preferred in v0.7.16):

- `FileReadTool`
- `FileWriteTool`
- `FileSearchTool`
- `DirectoryListTool`
- `FileExtractTool`
- `WebSearchTool` — public web search; DuckDuckGo by default (no API key). Paid backends include Google CSE, Brave, Tavily, Serper, and **SerpApi** (`WebSearchProvider.SERPAPI`, v0.7.15)

## Typical setup

```python
from nucleusiq.tools.builtin import (
    FileReadTool,
    FileWriteTool,
    FileSearchTool,
    DirectoryListTool,
    FileExtractTool,
    WebSearchTool,
)

tools = [
    FileReadTool(workspace_root="./workspace"),
    FileWriteTool(workspace_root="./workspace"),
    FileSearchTool(workspace_root="./workspace"),
    DirectoryListTool(workspace_root="./workspace"),
    FileExtractTool(workspace_root="./workspace"),
    WebSearchTool(),
]
```

`WebSearchTool` is also exported from `nucleusiq.tools`. See [Web search](overview.md#web-search) for `WebSearchProvider`, the [SerpApi backend](overview.md#serpapi), allowlists, and how it differs from provider-hosted search.

## Web search backends

Default is DuckDuckGo (no API key). v0.7.15 adds SerpApi for Google organic results with an API key only — no Programmable Search Engine id. Prefer the enum:

```python
from nucleusiq.tools import WebSearchProvider, WebSearchTool

# Free default
tools = [WebSearchTool()]

# v0.7.15 — set SERPAPI_API_KEY, or pass api_key=
tools = [WebSearchTool(provider=WebSearchProvider.SERPAPI)]
```

String names such as `provider="serpapi"` still work. Serper (`SERPER_API_KEY`) and SerpApi (`SERPAPI_API_KEY`) are different companies.

Get a key at [serpapi.com/nucleusiq](https://serpapi.com/nucleusiq). Full backend table, env vars, and allowlists: [Web search](overview.md#web-search).
