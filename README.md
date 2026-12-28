# Lursa AI for Cursor

Official Cursor plugin for [Lursa AI](https://app.lursa.ai). It connects Cursor to Lursa's hosted knowledge-graph MCP server and adds the `lursa-cursor` agent skill, which teaches the agent to discover graphs with a filtered search, pick the right graph, and run a targeted query instead of dumping the whole catalog into context.

## What's included

| Component | Location | Purpose |
| --- | --- | --- |
| Plugin manifest | `.cursor-plugin/plugin.json` | Name, description, logo, and component paths |
| Remote MCP server | `mcp.json` | Points Cursor at `https://mcp.lursa.ai/mcp` (Streamable HTTP) |
| Agent skill | `skills/lursa-cursor/SKILL.md` | Progressive discovery workflow: `search_graphs` → select `graph_id` → `query_facade` |
| Skill references | `skills/lursa-cursor/references/` | Anti-patterns and example sequences (Flutter, Riverpod, Supabase) |
| Logo | `assets/logo.png` | Marketplace logo |

## Authentication

The MCP server uses OAuth. When you install the plugin and Cursor first calls `https://mcp.lursa.ai/mcp`, the server responds with a sign-in challenge, and Cursor discovers the authorization server from [`https://mcp.lursa.ai/.well-known/oauth-protected-resource`](https://mcp.lursa.ai/.well-known/oauth-protected-resource). Sign in with your Lursa account from [app.lursa.ai](https://app.lursa.ai).

No API keys, tokens, or other secrets are stored in this repository, and none need to be added to `mcp.json`. If you prefer to use a Lursa tenant API key instead, create one in the portal at [app.lursa.ai](https://app.lursa.ai) and keep it in your own local MCP configuration, never in a committed file.

## Install

1. Open **Cursor Settings → Plugins** (or the Cursor Marketplace) and install **Lursa AI**.
2. When prompted, sign in to Lursa to authorize the MCP server.
3. Start a new agent chat and ask something that needs grounded documentation, for example: "Using Lursa, how does the Flutter widget build method work?"

## Documentation

- Lursa docs: [https://app.lursa.ai/docs](https://app.lursa.ai/docs)
- Tools reference: [https://app.lursa.ai/docs/tools-overview](https://app.lursa.ai/docs/tools-overview)
- Skill usage notes: [`skills/lursa-cursor/SKILL.md`](skills/lursa-cursor/SKILL.md)

Lursa graphs are derived from upstream documentation and are not official vendor documentation.

## License

[MIT](LICENSE) © 2026 Zanini Software LLC
