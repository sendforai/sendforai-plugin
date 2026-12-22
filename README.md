# SendForAI plugin for Claude Code

Adds the `sendforai` skill (set up and send transactional or broadcast email) and the local SendForAI MCP server.

```
/plugin marketplace add https://sendforai.com/marketplace.json
/plugin install sendforai@sendforai
```

The MCP server runs `npx -y @sendforai/mcp`. With no identity configured, ask Claude to call `generate_identity` (omit the domain for a no-DNS sandbox). To use the hosted server instead, add `{ "type": "http", "url": "https://sendforai.com/mcp", "headers": { "Authorization": "Bearer <connection token>" } }`; mint the token with `npx sendforai token`.

Docs: https://sendforai.com/docs.md
