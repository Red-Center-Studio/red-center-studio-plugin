# Using Red Center Studio tools in OpenCode

## Add the servers

Copy the `mcp` block from `opencode.json.example` into your `opencode.json`. Keep it at project level for one workspace, or put the same block in `~/.config/opencode/opencode.json` to have the servers everywhere. Restart OpenCode, or reload the config, after saving.

## Authentication

The three servers on `mcp.redcenterstudio.com` (WebDesk, Site Watch, VaultSheet) use OAuth. OpenCode starts the browser sign in the first time it connects to one of them, and the token is cached locally so later sessions reuse it. Nothing is stored in this repository.

`webdesk-agents` is different. It reads `WEBDESK_API_KEY` from the environment and sends it as a bearer token. Set it in your shell profile so it is available to OpenCode, and never commit it or paste it into a config file. The key starts with `wd_`.

## What the tools are called

OpenCode shows each tool as `<server>_<tool>`, for example `website-checks_geo_audit` or `site-watch_watch_add`. Use those names in prompts when you want a specific server, or just describe the task and let the agent pick. The `diagnostics-x402` server is the only one that charges per call, so the agent should confirm with the user before running it.

## Troubleshooting

A 401 usually means the OAuth sign in did not finish. Reconnect the server from the MCP panel in OpenCode, complete the browser flow, and try again.

A 402 from `diagnostics-x402_*` means the server charges per call and the wallet behind it is empty. Top up or drop that server from your config; the other servers are unaffected.

`app-mover` paid stages need the job token that the free audit tool returns. Run the free audit first, then pass the returned token to the paid stage. Without it the paid tools refuse to run.
