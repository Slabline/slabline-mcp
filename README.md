<img src="logo.png" alt="Slabline" width="96" height="96">

# Slabline MCP server

Slabline values graded and raw trading cards (sports cards, Pokémon and other TCGs) from recorded sales, at the exact grade across PSA, BGS, SGC and CGC. This server lets any MCP client ask "what is this card worth?" and get Slabline's current value with a link to the card's page.

- **Endpoint:** `https://slabline.ai/mcp` (Streamable HTTP)
- **Auth:** none. Free and read-only; no account or API key.
- **Official MCP Registry:** `ai.slabline/slabline`
- **Server card:** https://slabline.ai/mcp/server-card
- **Setup guide:** https://slabline.ai/ai · **Privacy:** https://slabline.ai/privacy · **Terms:** https://slabline.ai/terms

This repository holds only client configuration files and docs. The server is hosted by Slabline; there is no code to run.

## Tools

All tools are read-only (`readOnlyHint: true`).

| Tool | What it returns |
| --- | --- |
| `search_cards` | Up to 10 matching cards (player or character, set, year, grade) with their current Slabline value and a slug for `value_card` |
| `value_card` | One card's graded market value at its grade and its raw (ungraded) value |
| `search` / `fetch` | The same data in the standard search/fetch shape |
| `where_to_sell` | Estimated amount a seller keeps after each venue's fees (eBay, Whatnot, Fanatics Collect, Goldin, Alt, MySlabs, Heritage), with each venue's fee page and check date |
| `buy_below_value` | The Slabline value for one card at its grade, with an eBay search link for that card (no listing data) |
| `set_checklist` | A set's base checklist with raw and PSA 10 values and the summed cost to complete it |
| `market_index` | A Slabline market index level with its 1-week, 1-month and 1-year change (past movement, not a forecast) |
| `top_sales` | The highest recorded sales in a category over the last 7 or 30 days |

`set_checklist`, `market_index` and `top_sales` may not appear in every client.

`raw_value` is the price of an ungraded copy, not the graded value. `market_value: null` means no graded value is published for that grade. Individual sale rows are not returned.

## Install

Every client uses the same address, `https://slabline.ai/mcp`, but spells the config key differently. Don't copy one client's config into another.

### Claude (desktop and web)
Open **Settings → Connectors**, search **Slabline** and connect. To add it by hand, choose **Add custom connector** and paste `https://slabline.ai/mcp`.

### Claude Code
```
claude mcp add --transport http slabline https://slabline.ai/mcp
```

### ChatGPT
Open **Apps**, search **Slabline** and add it. Or turn on **developer mode** and create a connector with the URL `https://slabline.ai/mcp` and authentication **No authentication**.

### Cursor
[Add Slabline to Cursor](https://cursor.com/install-mcp?name=slabline&config=eyJ1cmwiOiJodHRwczovL3NsYWJsaW5lLmFpL21jcCJ9) (one-click link). The equivalent `cursor://` deeplink:
```
cursor://anysphere.cursor-deeplink/mcp/install?name=slabline&config=eyJ1cmwiOiJodHRwczovL3NsYWJsaW5lLmFpL21jcCJ9
```
Or add this to `~/.cursor/mcp.json`:
```json
{ "mcpServers": { "slabline": { "url": "https://slabline.ai/mcp" } } }
```

### VS Code
Add to `.vscode/mcp.json` (or your user `mcp.json`):
```json
{ "servers": { "slabline": { "type": "http", "url": "https://slabline.ai/mcp" } } }
```

### Cline
`type` must be `streamableHttp`. See [llms-install.md](llms-install.md), or run:
```
cline mcp add slabline https://slabline.ai/mcp --transport http --yes
```

### Gemini CLI
```
gemini extensions install https://github.com/Slabline/slabline-mcp
```

### Antigravity CLI
```
agy plugin install https://github.com/Slabline/slabline-mcp
```

### LobeHub
Once Slabline is listed in the LobeHub MCP marketplace (https://lobehub.com/mcp), search **Slabline** there and install it.

### Perplexity
Add a custom remote connector with the URL `https://slabline.ai/mcp` and authentication **None**. Organisation members may need an admin to allow custom connectors.

### Other MCP clients
Add a remote MCP server with the address `https://slabline.ai/mcp`, transport Streamable HTTP, no auth.

## Try it

- "What is a PSA 8 1986 Fleer Michael Jordan #57 worth?"
- "What is a PSA 10 2021 Evolving Skies Umbreon VMAX #215 worth?"
- "What is a PSA 10 2003 Topps Chrome LeBron James #111 worth, and what's an ungraded copy worth?"
- "If I sold a PSA 8 1986 Fleer Michael Jordan #57, where would I keep the most after fees?"

## Disclaimer

Slabline values are estimates from recorded comparable sales, updated daily. They are not appraisals, offers, or financial advice. Check the linked card page before relying on any figure. The tool is free with a daily usage limit; if a limit is reached it says so and resets the next day (UTC).

Questions or a value that looks wrong: support@slabline.ai.

## License

The files in this repository (configuration and docs) are released under the [MIT License](LICENSE). The licence does **not** cover the Slabline service, its data or its values, which are governed by the Slabline Terms at https://slabline.ai/terms. Slabline™ is a trademark; the licence grants no trademark rights.
