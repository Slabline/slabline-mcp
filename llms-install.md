# Installing Slabline in Cline

Slabline is a hosted, remote MCP server. There is nothing to clone, build or install, and no API key.

Add this entry to `cline_mcp_settings.json` under `mcpServers`:

```json
"slabline": {
  "type": "streamableHttp",
  "url": "https://slabline.ai/mcp",
  "disabled": false,
  "autoApprove": []
}
```

`type` must be `streamableHttp`. If it is omitted, Cline falls back to the legacy SSE transport, which Slabline does not use.

Or from the Cline CLI:

```
cline mcp add slabline https://slabline.ai/mcp --transport http --yes
```

To check it works, ask: "What is a PSA 8 1986 Fleer Michael Jordan #57 worth?" Cline should call `search_cards` or `value_card` and reply with a Slabline value and a slabline.ai card link.
