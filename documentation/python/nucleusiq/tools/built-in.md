# Built-in Tools

NucleusIQ ships five file-oriented built-ins, sandboxed to a `workspace_root`, plus first-class **`WebSearchTool`** (v0.7.14; SerpApi backend in v0.7.15):

- `FileReadTool`
- `FileWriteTool`
- `FileSearchTool`
- `DirectoryListTool`
- `FileExtractTool`
- `WebSearchTool` — public web search; DuckDuckGo by default (no API key). Paid backends include Google CSE, Brave, Tavily, Serper, and **SerpApi** (`provider="serpapi"`, v0.7.15)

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

`WebSearchTool` is also exported from `nucleusiq.tools`. See [Web search](overview.md#web-search) for `provider=`, the [SerpApi backend](overview.md#serpapi), allowlists, and how it differs from provider-hosted search.

## Web search backends

Default is DuckDuckGo (no API key). v0.7.15 adds SerpApi for Google organic results with an API key only — no Programmable Search Engine id.

```python
from nucleusiq.tools import WebSearchTool

# Free default
tools = [WebSearchTool()]

# v0.7.15 — set SERPAPI_API_KEY, or pass api_key=
tools = [WebSearchTool(provider="serpapi")]
```

Get a key at [serpapi.com/nucleusiq](https://serpapi.com/nucleusiq). Full backend table, env vars, and allowlists: [Web search](overview.md#web-search).
