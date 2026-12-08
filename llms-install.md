# Installing Markan (for AI coding assistants such as Cline)

Markan is a hosted remote MCP server. There is nothing to download, build or run, and no API key.

- Transport: Streamable HTTP
- URL: `https://api.markan.games/mcp`
- Authentication: none

Add it as a remote server named `markan`. For Cline, in `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "markan": {
      "type": "streamableHttp",
      "url": "https://api.markan.games/mcp",
      "disabled": false
    }
  }
}
```

Check it works by calling `search_games` with `{"query": "Hades"}`: it returns Hades (Steam ID 1145360).

Tools (all read-only): `find_games`, `search_games`, `get_games`, `estimate_sales`. Prompt: `reference_analysis`.
More: https://markan.games/developers/
