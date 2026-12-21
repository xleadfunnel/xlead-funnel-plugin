# X Lead Funnel — Cursor / Grok plugin

Connect [X Lead Funnel](https://www.xleadfunnel.com) to Cursor or Grok via MCP (Connect API): leads, forms, SMS/MMS/email, audiences, and campaigns.

## Structure

| Path | Purpose |
|------|---------|
| `.cursor-plugin/plugin.json` | Plugin manifest |
| `mcp.json` | Production MCP URL + non-secret headers (no API key in repo) |
| `mcp.local.example.json` | Example `type: http` with `x-api-key` |
| `mcp.remote.example.json` | Example `mcp-remote` + `XLEAD_MCP_API_KEY` env |
| `skills/` | Setup and usage skills for agents |

## Install

### From Marketplace

Install **X Lead Funnel** in Cursor, then follow `skills/xlead-funnel-mcp-setup/SKILL.md`.

### Local test (before publish)

```bash
git clone https://github.com/xleadfunnel/xlead-funnel-plugin.git
cd xlead-funnel-plugin
mkdir -p ~/.cursor/plugins/local
ln -sfn "$(pwd)" ~/.cursor/plugins/local/xlead-funnel
```

Reload Cursor → **Settings → Plugins** → enable **X Lead Funnel** → Reload again.

## Getting started

### 1. Register an account

MCP does not create accounts. Sign up on the web first:

1. Open [https://xleadfunnel.com/signup](https://xleadfunnel.com/signup)
2. Complete registration and verify your email if prompted
3. Log in to the customer dashboard

By signing up you agree to the [Terms of Service](https://xleadfunnel.com/terms-of-service) and [Privacy Policy](https://xleadfunnel.com/privacy-policy).

### 2. Apply for a Connect API key

1. Open [dashboard.xleadfunnel.com/sms](https://dashboard.xleadfunnel.com/sms)
2. Click **申請 API Key / 測試點數** → submit the form
3. Wait for the **approval email** with your Connect API key

### 3. 設定 MCP

1. **核准後依 README / setup skill 把 `x-api-key` 填進 MCP**（HTTP header，或 `mcp-remote` 的 `XLEAD_MCP_API_KEY`）。
2. 同時設定 `x-xlead-main-api`、`x-xlead-connect-api`（見下方表格或範例檔）。
3. 完成後 **Reload Window**，在 MCP 設定中啟用 X Lead Funnel server。

詳見 `skills/xlead-funnel-mcp-setup/SKILL.md`、`mcp.local.example.json`、`mcp.remote.example.json`。

## MCP endpoint and headers

Production endpoint: `https://mcp.xleadfunnel.com/mcp`

Required headers (see examples in this repo):

| Header | Production value |
|--------|------------------|
| `x-api-key` | Your approved Connect API key (secret) |
| `x-xlead-main-api` | `https://api.main.xleadfunnel.com` |
| `x-xlead-connect-api` | `https://api.connect.xleadfunnel.com` |

SMS/MMS use **Connect** (`x-xlead-connect-api`), not Main.

If Cursor shows two entries named like your MCP server (global vs project), enable only the one where you set your API key.

## Verify

After Reload Window: run **`account_info`** on the X Lead MCP server. You should see your account details, not `Missing required x-api-key`.

## Changelog

### 0.1.1

- Terms and privacy URLs in manifest
- Signup, API key application, and MCP setup documentation

### 0.1.0

- Initial plugin manifest, `mcp.json`, skills, and logo

## Privacy and terms

| Document | URL |
|----------|-----|
| Terms of Service | https://xleadfunnel.com/terms-of-service |
| Privacy Policy | https://xleadfunnel.com/privacy-policy |

Your Connect API key stays in your Cursor configuration; do not commit it to git. Data is handled under X Lead Funnel's terms and privacy policy.

## License

MIT