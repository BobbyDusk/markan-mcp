# Markan: Steam market data for AI assistants

<img src="logo.png" alt="Markan" width="96" align="right">

**Markan** is a free remote [MCP](https://modelcontextprotocol.io) server with Steam data for indie game market
research. Ask your AI assistant to find games like yours, compare their reviews and prices, and estimate how many
copies they sold and what they earned.

- **Server URL:** `https://api.markan.games/mcp` (Streamable HTTP)
- **No account, no API key.** All tools are read-only.
- About 200,000 Steam games and DLC, refreshed daily.
- Official MCP Registry: `games.markan/markan` · [Glama](https://glama.ai/mcp/connectors/games.markan/markan)
- Docs: <https://markan.games/developers/> · Privacy: <https://markan.games/privacy/> · Contact: <https://markan.games/contact/>

This repository holds only the configuration and documentation for the hosted server. Markan is made by
[Edge of Dusk](https://markan.games), the indie studio behind the free Markan add-ins for Google Sheets and Excel.

## Example questions

- "Find five cozy farming sims released since 2022 and estimate how many copies each sold."
- "Compare the reviews and prices of Luma Island, Roots of Pacha and Grimshire."
- "Roughly how much did Dome Keeper earn after Steam's cut?"

## Tools

| Tool | What it does |
|---|---|
| `find_games` | Games by Steam tags, price, release date and number of reviews |
| `search_games` | Games and DLC by title or Steam ID |
| `get_games` | Details for up to 50 games: reviews, price, tags, release date, developers, publishers, the stores selling it, players who also play it, official merch, and sales figures the developer, publisher or press reported |
| `estimate_sales` | Lifetime sales and net revenue (low/medium/high) from Markan's sales model, calibrated on real sales figures, plus the simpler estimate the spreadsheet add-ins use |
| `revenue_breakdown` | Where a Steam game's money goes, step by step: regional prices and discounts, sales tax, refunds, Steam's tiered cut, engine royalty, a publisher deal with recoup and withholding tax, down to what reaches the developer |
| `console_ports` | How often Steam games like a given one are also on Nintendo Switch, PlayStation and Xbox, and how long after the Steam launch the console versions came. Filter by tags, price band and Steam review band |

Prompt: **`reference_analysis`** walks you through picking reference games for your own game and ends with a
`Steam IDs: …` line you can paste into the Markan add-in for Google Sheets or Excel to build a full analysis sheet.

## Add it to your assistant

**Claude (claude.ai, desktop):** Settings → Connectors → *Add custom connector*, name "Markan", URL
`https://api.markan.games/mcp`.

**Claude Code:**
```sh
claude mcp add --transport http markan https://api.markan.games/mcp
```

**ChatGPT:** Settings → Apps & Connectors → Advanced → turn on Developer mode, then create a connector with the URL
above (no authentication).

**Cursor:** `~/.cursor/mcp.json` (this repo's [`.mcp.json`](.mcp.json) has the same):
```json
{ "mcpServers": { "markan": { "url": "https://api.markan.games/mcp" } } }
```

**VS Code (GitHub Copilot):** `.vscode/mcp.json`:
```json
{ "servers": { "markan": { "type": "http", "url": "https://api.markan.games/mcp" } } }
```

**Gemini CLI:** install this repo as an extension (it has a [`gemini-extension.json`](gemini-extension.json)):
```sh
gemini extensions install https://github.com/BobbyDusk/markan-mcp
```
or add `"mcpServers": { "markan": { "httpUrl": "https://api.markan.games/mcp" } }` to `~/.gemini/settings.json`.

**Cline:** MCP Servers → Remote Servers → name `markan`, URL above, transport Streamable HTTP.

**Windsurf:** `~/.codeium/windsurf/mcp_config.json`:
```json
{ "mcpServers": { "markan": { "serverUrl": "https://api.markan.games/mcp" } } }
```

**Zed:** in `settings.json`:
```json
{ "context_servers": { "markan": { "url": "https://api.markan.games/mcp" } } }
```

**Goose:** `goose configure` → Add Extension → Remote Extension (Streamable HTTP) → URL above.

**Mistral Le Chat:** Connectors → Add connector → Custom MCP connector → URL above (no authentication).

## Skill

[`skills/reference-games/SKILL.md`](skills/reference-games/SKILL.md) is the same workflow as the `reference_analysis`
prompt, as an agent skill (for Claude Code, Codex and other clients that load skills): describe your game, get
comparable Steam games with sales estimates, and end with a `Steam IDs: …` line for the Markan add-in.

## Files

- [`server.json`](server.json): the entry in the official MCP Registry.
- [`.mcp.json`](.mcp.json): config for Cursor and other clients that read it.
- [`gemini-extension.json`](gemini-extension.json): Gemini CLI extension manifest.
- [`llms-install.md`](llms-install.md): install notes for AI coding assistants (Cline).

## License

The files in this repository are MIT licensed. The data served by Markan comes from public Steam store pages; see
the [privacy policy](https://markan.games/privacy/).
