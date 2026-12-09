# Uwear MCP Server

[![Uwear MCP connector](https://glama.ai/mcp/connectors/ai.uwear/uwear/badges/score.svg)](https://glama.ai/mcp/connectors/ai.uwear/uwear)

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[Uwear](https://uwear.ai)** — AI fashion photography and visual production for clothing brands.

Turn flat-lays, packshots, and ghost mannequins into consistent on-model catalog photos and short product videos directly from Claude, Claude Code, ChatGPT, Codex, Cursor, or VS Code.

- **Remote Endpoint (Streamable HTTP):** `https://api.uwear.ai/mcp`
- **Official MCP Registry:** [`ai.uwear/uwear`](https://registry.modelcontextprotocol.io/?search=uwear)
- **Authentication:** OAuth 2.1 (uses your Uwear account and credit pool)
- **Docs & Install Guide:** [uwear.ai/mcp](https://uwear.ai/mcp)
- **REST API & OpenAPI:** [uwear.ai/api](https://uwear.ai/api) · [`openapi.json`](https://api.uwear.ai/public/openapi.json) · [`apis.json`](https://uwear.ai/apis.json)
- **Shopify Integration:** [uwear.ai/integrations/shopify](https://uwear.ai/integrations/shopify)

## Quick Install

### Claude Code
```bash
claude mcp add --transport http uwear https://api.uwear.ai/mcp
```
Then run `/mcp` inside Claude Code and complete the OAuth login with your Uwear account.

### Cursor, VS Code & Generic MCP Clients (`mcp.json`)
```json
{
  "mcpServers": {
    "uwear": {
      "url": "https://api.uwear.ai/mcp"
    }
  }
}
```

### ChatGPT & Codex
Search for **Uwear** in the ChatGPT Plugin / Connector directory (or connect `https://api.uwear.ai/mcp` directly) and sign in with your Uwear account.

## What You Can Run From Chat

- Upload and organize garment references (flat-lays, packshots, ghost mannequins)
- Select or create saved AI fashion models and locked art directions for full collections
- Run single looks or batch catalog shoots with automatic garment-accuracy QA checks
- Generate short on-model product videos from approved stills
- Inspect outputs, retry drifted garments, and export production assets

## Inspect Tools Online

Browse Uwear's MCP tool definitions, inspect endpoint health, and test the connector in the browser via the [Glama MCP connector listing](https://glama.ai/mcp/connectors/ai.uwear/uwear).

## Support & Security

- Support: `support@uwear.ai`
- Privacy Policy: [uwear.ai/legal/privacy](https://uwear.ai/legal/privacy)
- Terms of Service: [uwear.ai/legal/terms](https://uwear.ai/legal/terms)
- Agent docs: [`llms.txt`](https://uwear.ai/llms.txt) · [`UWEAR.md`](https://uwear.ai/UWEAR.md) · [Agent Skills](https://uwear.ai/skills)

## License

MIT
