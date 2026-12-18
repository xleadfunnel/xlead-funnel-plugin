---
name: xlead-funnel-mcp-setup
description: >-
  Configure and verify the X Lead Funnel Cursor plugin MCP connection (API key,
  Main vs Connect API base URLs, dev vs prod). Use when MCP tools are missing,
  sms_send hits the wrong host, or the user needs an API key for mcp.xleadfunnel.com.
---

# X Lead Funnel MCP — setup

## Obtain `x-api-key` (apply — not self-issued)

Keys are approved by X Lead ops after a dashboard application.

### Production

1. Open [https://dashboard.xleadfunnel.com/sms](https://dashboard.xleadfunnel.com/sms)
2. Click **申請 API Key / 測試點數**
3. Complete the form and submit
4. Wait for the **approval email** with your API key (and test points if granted)
5. Set the key on MCP as header **`x-api-key`** (never commit to git)

### Development MCP (`mcp-server-xlead-funnel-dev`)

Use the **same approved key** from the production apply flow above.

| Item | Dev |
|------|-----|
| **Repo / workspace** | `mcp-server-xlead-funnel-dev` (Cursor: `mcp-server-xlead-funnel-dev-local`) |
| **Mutagen session** | `mcp-server-xlead-funnel-dev` → inhouse-dev |
| **MCP URL** | `https://mcp-dev2.clickcola.com/mcp` |
| **Cursor MCP server** | `xlead-funnel-wawk-dev` in `~/.cursor/mcp.json` |

## Prerequisites

1. An **approved Connect API key** (`x-api-key`) from the steps above.
2. Network access to **`https://mcp.xleadfunnel.com/mcp`** (production MCP). Marketplace users need a **public** MCP endpoint; IP-restricted deployments require separate onboarding.
3. Cursor **Reload Window** after changing MCP config.

## Required HTTP headers

| Header | Production value |
|--------|------------------|
| `x-api-key` | Your Connect API key (secret — never commit) |
| `x-xlead-main-api` | `https://api.main.xleadfunnel.com` |
| `x-xlead-connect-api` | `https://api.connect.xleadfunnel.com` |

SMS/MMS and other Connect routes use **`x-xlead-connect-api`**. If `sms_send` returns `Cannot POST /v1/sms/send`, the Connect base URL or key scope is wrong.

### Development MCP headers (`xlead-funnel-wawk-dev`)

| Header | Dev value |
|--------|-----------|
| MCP `url` | `https://mcp-dev2.clickcola.com/mcp` |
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
| Missing `x-api-key` | Apply via dashboard SMS page (see **Obtain x-api-key**); then set MCP HTTP header |
| `Cannot POST /v1/sms/send` | Set `x-xlead-connect-api` to Connect host, not Main |
| Connection timeout / 403 | MCP host may be IP-restricted; use approved egress or public MCP ingress |
| Tools not listed | Reload Window; confirm plugin symlink or Marketplace install |

## Security

- Never commit API keys or paste them into public issues.
- Keys grant access to the linked X Lead account; rotate if leaked.