---
name: xlead-funnel-mcp-setup
description: >-
  Configure and verify the X Lead Funnel Cursor plugin MCP connection (API key,
  Main vs Connect API base URLs, dev vs prod). Use when MCP tools are missing,
  sms_send hits the wrong host, or the user needs an API key for mcp.xleadfunnel.com.
---

# X Lead Funnel MCP — setup

## Prerequisites

1. An **X Lead Funnel account** with a **Connect API key** (`x-api-key`).
2. Network access to **`https://mcp.xleadfunnel.com/mcp`** (production MCP). Marketplace users need a **public** MCP endpoint; IP-restricted deployments require separate onboarding.
3. Cursor **Reload Window** after changing MCP config.

## Required HTTP headers

| Header | Production value |
|--------|------------------|
| `x-api-key` | Your Connect API key (secret — never commit) |
| `x-xlead-main-api` | `https://api.main.xleadfunnel.com` |
| `x-xlead-connect-api` | `https://api.connect.xleadfunnel.com` |

SMS/MMS and other Connect routes use **`x-xlead-connect-api`**. If `sms_send` returns `Cannot POST /v1/sms/send`, the Connect base URL or key scope is wrong.

### Development (optional)

| Header | Dev value |
|--------|-----------|
| `url` | `https://mcp-dev2.clickcola.com/mcp` |
| `x-xlead-main-api` | `https://api-dev2.clickcola.com` |
| `x-xlead-connect-api` | `https://connect-dev2.clickcola.com` |

Copy `mcp.local.example.json` and merge `x-api-key` into your local test config. Do not commit keys.

## Local plugin test (before Marketplace)

```bash
mkdir -p ~/.cursor/plugins/local
ln -sfn "$PWD" ~/.cursor/plugins/local/xlead-funnel
```

Reload Cursor, open MCP settings, and ensure the plugin server is enabled. If the shipped `mcp.json` cannot store your key, add an override in **user** `~/.cursor/mcp.json` for the same URL and headers (see `mcp.local.example.json`).

## Verify

1. `GetDynamicTools` on namespace that exposes `xlead-funnel` tools (e.g. `leads_list`, `account_info`).
2. Call `account_info` with no args; expect account JSON, not `Missing required x-api-key`.

## Errors

| Symptom | Fix |
|---------|-----|
| Missing `x-api-key` | Set Connect API key on MCP HTTP headers |
| `Cannot POST /v1/sms/send` | Set `x-xlead-connect-api` to Connect host, not Main |
| Connection timeout / 403 | MCP host may be IP-restricted; use approved egress or public MCP ingress |
| Tools not listed | Reload Window; confirm plugin symlink or Marketplace install |

## Security

- Never commit API keys or paste them into public issues.
- Keys grant access to the linked X Lead account; rotate if leaked.