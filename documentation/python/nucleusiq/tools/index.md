# Tools

Tools enable agent actions over files, APIs, and external systems.

- [Overview](overview.md) — All four tool types (decorator, BaseTool, provider-native, MCP) and how to choose
- [`@tool` decorator](tool-decorator.md) — Create tools from plain functions
- [Built-in tools](built-in.md) — FileRead, FileWrite, FileSearch, DirectoryList, FileExtract, **WebSearchTool** (v0.7.14; SerpApi in v0.7.15; `WebSearchProvider` in v0.7.16)
- [Web search / SerpApi](overview.md#serpapi) — DuckDuckGo by default; v0.7.15 adds Google organic results via `WebSearchProvider.SERPAPI`
- [File tools detail](file-tools.md) — Deep dive into file tool features
- [Integration patterns](integration.md) — Combining tools with agents (custom + native + MCP)
- [MCP integration guide](../guides/mcp-integration.md) — Universal **Model Context Protocol** tool adapter (**beta** `nucleusiq-mcp`)
- [MCP quickstart](../examples/mcp-quickstart.md) — Copy-paste MCP patterns across providers
