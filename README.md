# X Lead Funnel — Cursor / Grok plugin

Marketplace-facing plugin for [X Lead Funnel](https://www.xleadfunnel.com) MCP (`wawk-mcp` + Connect API). Private MCP server code stays in `confettidc/mcp-server-xlead-funnel-*`; this repo is the installable plugin only.

## Structure

| Path | Purpose |
|------|---------|
| `.cursor-plugin/plugin.json` | Plugin manifest |
| `mcp.json` | Production MCP URL and non-secret headers |
| `mcp.local.example.json` | Local override template (includes `x-api-key` placeholder) |
| `skills/` | Agent setup and usage skills |

## Local install

```bash
git clone git@github.com:xleadfunnel/xlead-funnel-cursor-plugin.git
cd xlead-funnel-cursor-plugin
mkdir -p ~/.cursor/plugins/local
ln -sfn "$(pwd)" ~/.cursor/plugins/local/xlead-funnel
```

Reload Cursor. Configure your Connect API key per `skills/xlead-funnel-mcp-setup/SKILL.md`.

## Marketplace readiness

- MCP endpoint must be reachable by Cursor/Grok (not IP-locked) for public listing.
- Users authenticate with per-account **`x-api-key`** (Connect).
- Submit via Cursor plugins / partner channel when ready.

## License

MIT