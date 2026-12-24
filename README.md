# X Lead Funnel — Cursor / Grok plugin

Connect [X Lead Funnel](https://www.xleadfunnel.com) to Cursor or Grok via MCP: leads, forms, SMS/MMS/email, audiences, and campaigns.

Sign-in uses **OAuth**: install the plugin, connect, and approve access in your browser. No API key to copy or paste.

## Structure

| Path | Purpose |
|------|---------|
| `.cursor-plugin/plugin.json` | Plugin manifest |
| `mcp.json` | Production MCP URL (OAuth; no secrets in repo) |
| `mcp.local.example.json` | Legacy fallback: `type: http` with `x-api-key` header |
| `mcp.remote.example.json` | Legacy fallback: `mcp-remote` + `XLEAD_MCP_API_KEY` env |
| `skills/` | Setup and usage skills for agents |

## Install

### From Marketplace

Install **X Lead Funnel** in Cursor, then follow the steps below. The setup skill (`skills/xlead-funnel-mcp-setup/SKILL.md`) walks agents through the same flow.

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

### 2. Connect and sign in (OAuth)

1. Enable the **X Lead Funnel** MCP server in Cursor (**Settings → MCP**) and reload the window if prompted.
2. Cursor opens your browser to the X Lead Funnel sign-in page. Log in, choose the account to connect, and review the requested permissions.
3. Approve only the permissions you need. Sending SMS/MMS/email spends messaging points, and delete permissions remove data — leave those off if you only need to read.
4. Return to Cursor. The connection is ready; there is no key to paste into your config.

You can review or revoke connected apps at any time in the dashboard. Revoking takes effect immediately.

### 3. Sending messages requires approval

Reading leads, forms, audiences, and reports works right after sign-in. **Sending SMS/MMS/email requires an approved Connect API application** for the account:

1. Open [dashboard.xleadfunnel.com/sms](https://dashboard.xleadfunnel.com/sms)
2. Click **申請 API Key / 測試點數** and submit the form
3. After approval, reconnect (or re-approve permissions) so the send permissions are granted, and make sure the account has messaging points topped up on X Lead Funnel

Note: AI credits included at sign-up are for AI features and cannot send SMS/MMS. There is no sandbox; approval timing cannot be promised.

## MCP endpoint

Production endpoint: `https://mcp.xleadfunnel.com/mcp`

Authentication is OAuth 2.1 (authorization code + PKCE). MCP clients discover the authorization server from the endpoint's Protected Resource Metadata — no manual configuration is needed. Tokens are stored by your MCP client, never in this repo.

### Legacy API key fallback

Existing users with an approved Connect API key can keep using the `x-api-key` header (see `mcp.local.example.json` / `mcp.remote.example.json`). Never commit your key to git. New users should use OAuth sign-in above.

If Cursor shows two entries named like your MCP server (global vs project), enable only one to avoid confusion.

## Verify

After connecting, run **`account_info`** on the X Lead MCP server. You should see your account details. If you see an authorization error, reconnect the server in **Settings → MCP** and complete the browser sign-in again.

## Changelog

### 0.2.0

- OAuth sign-in is now the default: connect in the browser, no API key to paste
- Send permissions require an approved Connect API application
- API key configuration kept as a legacy fallback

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

OAuth tokens stay in your MCP client's credential storage. Data is handled under X Lead Funnel's terms and privacy policy.

## License

MIT