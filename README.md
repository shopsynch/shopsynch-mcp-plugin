# ShopSynch plugin

One repo that connects ShopSynch's hosted MCP server to Claude, Cursor, Codex and Antigravity.

- MCP endpoint: `https://api.shopsynch.com/mcp` (Streamable HTTP)
- Auth: OAuth 2.1 with PKCE and dynamic client registration. The client opens a ShopSynch sign-in page the first time. Fallback for scripts: `X-MerchantApiKey` header.
- Docs: https://docs.shopsynch.com/mcp

## Layout

| File | Used by |
| --- | --- |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude Code plugin |
| `plugin.json`, `mcp_config.json` | Antigravity |
| `plugin.json`, `mcp.json` | Cursor, OpenAI Codex / ChatGPT |
| `server.json` | Official MCP Registry |
| `skills/`, `rules/AGENTS.md`, `assets/logo.svg` | shared by all |

## Test locally

- Claude Code: `/plugin marketplace add shopsynch/shopsynch-mcp-plugin`, then `/plugin install shopsynch@shopsynch`
- Antigravity: symlink this folder to `~/.gemini/config/plugins/shopsynch/`

## Publish

1. MCP Registry: `mcp-publisher login dns` (for `com.shopsynch`), then `mcp-publisher publish`.
2. Claude: submit the endpoint as a connector and this repo as a plugin at claude.ai/directory/manage.
3. Cursor: submit the public repo for marketplace review.
4. OpenAI: zip `plugin.json`, `mcp.json`, `skills/` and upload in the developer portal.
5. Antigravity: submit as a partner plugin.

Keep the version in `plugin.json`, `.claude-plugin/plugin.json` and `server.json` in step.
