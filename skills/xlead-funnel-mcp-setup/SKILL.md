---
name: xlead-funnel-mcp-setup
description: >-
  Connect and verify the X Lead Funnel Cursor plugin MCP connection (OAuth
  sign-in, send-permission approval, dev vs prod, legacy API key fallback).
  Use when MCP tools are missing, authorization fails, or the user needs to
  connect mcp.xleadfunnel.com.
---

# X Lead Funnel MCP — setup

## Register (web only — not via MCP)

Users must have an X Lead Funnel account before MCP can work. There is no signup API in this plugin.

1. [https://xleadfunnel.com/signup](https://xleadfunnel.com/signup) — complete registration
2. Log in to the dashboard
3. Terms: [terms-of-service](https://xleadfunnel.com/terms-of-service) · Privacy: [privacy-policy](https://xleadfunnel.com/privacy-policy)

If the user has no account, direct them to signup first — do not attempt to create an account through MCP tools. AI credits included at sign-up are for AI features and cannot send SMS/MMS.

## Connect with OAuth (default)

No API key is needed. Do not ask the user to paste a key or token into chat or config.

1. Enable the **X Lead Funnel** MCP server in Cursor (**Settings → MCP**); Reload Window if prompted.
2. Cursor opens the browser to the X Lead Funnel sign-in page (`dashboard.xleadfunnel.com`). The user logs in, chooses the account to connect, and reviews permissions.
3. Advise approving only needed permissions: send permissions (`sms:send` / `mms:send` / `edm:send`) spend messaging points; `leads:delete` removes data. Read-only work needs only the read scopes.
4. Back in Cursor, verify with `account_info` (see **Verify**).

Tokens are stored by the MCP client. Connected apps can be reviewed and revoked in the dashboard; revocation takes effect immediately. If tools later return an authorization error, reconnect the server in **Settings → MCP** and complete sign-in again.

### Permissions and approval

- Read scopes (`account:read`, `leads:read`, `forms:read`, `audiences:read`, `reports:read`) work right after sign-in.
- **Send scopes require an approved Connect API application** for the account. If the user cannot grant send permissions, direct them to [https://dashboard.xleadfunnel.com/sms](https://dashboard.xleadfunnel.com/sms) → **申請 API Key / 測試點數**, submit the form, and wait for approval. There is no sandbox and approval timing cannot be promised. After approval, reconnect so send permissions are granted, and ensure messaging points are topped up on X Lead Funnel.

## Development MCP

| Item | Dev |
|------|-----|
| **MCP URL** | `https://mcp-dev2.clickcola.com/mcp` |
| **Authorization server** | `https://crm-dev2.clickcola.com` |
| **Cursor MCP server** | `xlead-funnel-wawk-dev` in `~/.cursor/mcp.json` |

Dev uses the same OAuth flow against the dev authorization server; sign in with a dev account. Do not mix prod and dev servers in one config entry.

## Local plugin test (before Marketplace)

```bash
mkdir -p ~/.cursor/plugins/local
ln -sfn "$PWD" ~/.cursor/plugins/local/xlead-funnel
```

1. **Cursor Settings → Plugins** → enable **X Lead Funnel** (local `0.2.x`).
2. **Reload Window** (required after symlink or manifest change).
3. **Cursor Settings → MCP** → enable **`xlead-funnel`** and complete browser sign-in. If a workspace or user config also defines the same server, enable only one entry to avoid confusion.
4. In agent chat: `GetDynamicTools` on namespace `user-xlead-funnel`.
5. Call **`account_info`**; expect account JSON.

## Verify

1. `GetDynamicTools` on the namespace that exposes `xlead-funnel` tools (e.g. `leads_list`, `account_info`).
2. Call `account_info` with no args; expect account JSON, not an authorization error.

## Legacy API key fallback

Existing users with an approved Connect API key may keep using the `x-api-key` header (`mcp.local.example.json`) or `XLEAD_MCP_API_KEY` with `mcp-remote` (`mcp.remote.example.json`), including the Main/Connect routing headers in those examples. Never commit keys or paste them into public issues or chat. New users should use OAuth above.

## Privacy and legal

- [Terms of Service](https://xleadfunnel.com/terms-of-service)
- [Privacy Policy](https://xleadfunnel.com/privacy-policy)
- MCP calls go to X Lead Funnel APIs under the user's authorized account; OAuth tokens stay in the MCP client's credential storage unless the user opts into cloud features that send data elsewhere.

## Errors

| Symptom | Fix |
|---------|-----|
| Sign-in window does not open | Reload Window; re-enable the server in **Settings → MCP**; check the server URL is `https://mcp.xleadfunnel.com/mcp` with no leftover API-key headers |
| Authorization error after connecting | Reconnect and complete browser sign-in again; check the correct account was chosen |
| Send permission cannot be granted | Account not yet approved for Connect API — apply via dashboard SMS page (see **Permissions and approval**) |
| `sms_send` fails on points | Top up messaging points on X Lead Funnel; AI credits cannot send SMS |
| Tools not listed | Reload Window; confirm plugin symlink or Marketplace install; enable only one server entry |
| Connection timeout / 403 | Check network access to `mcp.xleadfunnel.com`; retry from a network without restrictive proxy rules |

## Security

- Never commit API keys or tokens, or paste them into public issues or chat.
- Approve only the scopes needed; revoke connected apps in the dashboard when no longer used.