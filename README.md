# Red Center Studio agent plugin

[![GitHub stars](https://img.shields.io/github/stars/Red-Center-Studio/red-center-studio-plugin?style=flat)](https://github.com/Red-Center-Studio/red-center-studio-plugin/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-remote%20HTTPS-6b7280)](https://modelcontextprotocol.io)

Eight remote MCP servers, one install. Website audits, Bubble to Cloudflare migration, small business website publishing, domain monitoring and security questionnaire filling, in Google Antigravity, Claude Code, Cursor or OpenCode.

No build step, no local process, no binaries. Every tool is a hosted HTTPS endpoint.

## Add it in one paste

Claude Desktop, claude.ai and mobile:

1. Open Settings, then Connectors, then Add custom connector.
2. Paste `https://redcenterstudio.com/api/tools/mcp` and save.
3. Turn it on in a chat and ask for an audit.

OpenCode, Cursor and any other MCP client: copy the `mcp` block from `opencode.json.example` into the client config. The full walkthrough is in `docs/opencode.md`.

Google Antigravity: `agy plugin install .` from a checkout, or the Marketplace install once listed.

## What is included

| Component | Server | URL | Auth |
| --- | --- | --- | --- |
| Website checks | website-checks | https://redcenterstudio.com/api/tools/mcp | None |
| App Mover (Bubble to Cloudflare) | app-mover | https://nc.redcenterstudio.com/mcp | None |
| Tollbooth | tollbooth | https://tollbooth.redcenterstudio.com/mcp | None |
| Diagnostics (x402) | diagnostics-x402 | https://redcenterstudio.com/api/x402/v1/mcp | None, paid per call |
| WebDesk | webdesk | https://mcp.redcenterstudio.com/mcp | OAuth, handled by the client |
| Site Watch | site-watch | https://mcp.redcenterstudio.com/sitewatch/mcp | OAuth, handled by the client |
| VaultSheet | vaultsheet | https://mcp.redcenterstudio.com/vaultsheet/mcp | OAuth, handled by the client |
| WebDesk for agents | webdesk-agents | https://redcenterstudio.com/api/webdesk/mcp | Bearer key, prompted on install |

## Install

### Google Antigravity

Once the plugin is listed in the partner marketplace:

```
agy plugin install red-center-studio@antigravity-plugins-partners
```

From a local checkout, validate and install it directly:

```
agy plugin validate --strict .
agy plugin install .
```

### Manual install

Copy this folder into `.agents/plugins/` in a workspace, or into `~/.gemini/config/plugins/` for every workspace. Antigravity reads `plugin.json` and `mcp_config.json` from the plugin folder.

### Other clients

Claude Code, Cursor and OpenCode all speak MCP over HTTP. Point the client at the URLs in the table above; `mcp_config.json` and `opencode.json.example` show the exact shape. No build step is needed. See `docs/opencode.md` for the OpenCode walkthrough.

## Authentication

The three servers on `mcp.redcenterstudio.com` (WebDesk, Site Watch, VaultSheet) handle sign in through OAuth. They implement Dynamic Client Registration and Client ID Metadata Documents with PKCE using S256, so no client ID or secret is stored in this repository and there is nothing to register by hand. The client opens a browser, registers itself, and the token stays on your machine.

Scopes requested:

- `account:read`
- `sites:read`
- `sites:write`
- `leads:read`
- `sitewatch:read`
- `sitewatch:write`
- `vault:read`
- `vault:write`

The four servers that do not require OAuth are open. `diagnostics-x402` is paid per call by the server itself. `webdesk-agents` needs a prepaid WebDesk key that starts with `wd_`, passed as a bearer token; Antigravity prompts for it on install through the `variables` block in `mcp_config.json`.

## Tools

A few things you can ask once the servers are connected:

- "Audit example.com for AI search readiness and tell me if ChatGPT and Claude are allowed to crawl it."
- "Move my Bubble app to my own Cloudflare account. Start with the free audit and show me the price before anything runs."
- "Watch my site and tell me what will break first."

## License

MIT. Copyright (c) 2026 Red Center Studio. See `LICENSE`.

## What it is not

- It is not an SDK and it ships no code that runs on your machine.
- It does not read your files, your environment or your prompts. The servers only see the arguments of the tool call you make.
- It does not bundle a client secret. The three OAuth servers register the client dynamically at sign-in time.

If this saves you time, a star helps the next person find it: [star the repository](https://github.com/Red-Center-Studio/red-center-studio-plugin/stargazers).
