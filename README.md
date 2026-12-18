# X Lead Funnel — Cursor / Grok plugin

Marketplace plugin for [X Lead Funnel](https://www.xleadfunnel.com) MCP (Connect API). Private `wawk-mcp` server and bootstrap live in **`confettidc/mcp-server-xlead-funnel-*`** — not in this repo.

## Structure

| Path | Purpose |
|------|---------|
| `.cursor-plugin/plugin.json` | Plugin manifest |
| `mcp.json` | HTTP MCP URL + non-secret headers (no API key in repo) |
| `mcp.local.example.json` | Copy for `type: http` with `x-api-key` |
| `mcp.remote.example.json` | Copy for `mcp-remote` + `XLEAD_MCP_API_KEY` env |
| `skills/` | Agent setup and usage skills |

## Clone and local test

```bash
git clone https://github.com/xleadfunnel/xlead-funnel-plugin.git
cd xlead-funnel-plugin
mkdir -p ~/.cursor/plugins/local
ln -sfn "$(pwd)" ~/.cursor/plugins/local/xlead-funnel
```

Reload Cursor. Obtain **`x-api-key`** on the dashboard SMS page (**申請 API Key / 測試點數** → submit → approval email). **核准後依 README / setup skill 把 `x-api-key` 填進 MCP**（`skills/xlead-funnel-mcp-setup/SKILL.md`、`mcp.local.example.json` 或 `mcp.remote.example.json`）。

| Apply for `x-api-key` | [dashboard.xleadfunnel.com/sms](https://dashboard.xleadfunnel.com/sms) (**申請 API Key / 測試點數**) |
| Dev MCP repo / workspace | `mcp-server-xlead-funnel-dev` / `mcp-server-xlead-funnel-dev-local` → `mcp-dev2.clickcola.com` |

### Cursor MCP (recommended for prod)

Use **user** `~/.cursor/mcp.json` entry **`xlead-funnel-wawk-prod`** (`mcp-remote` + `XLEAD_MCP_API_KEY` + Main/Connect headers). See `mcp.remote.example.json`.

If you also open **`mcp-server-xlead-funnel-prod`**, Cursor may show **two** servers named `xlead-funnel-wawk-prod` (global vs workspace). Enable **only the global** row with your key; leave the workspace row **disabled** (workspace `.cursor/mcp.json` keeps an empty key placeholder on purpose).

**Smoke test** (after Reload Window):

1. MCP **`account_info`** — expect your account (e.g. trial **X Lead Demo**).
2. Optional **`sms_send`** — HK needs a registered **sender** on that account (e.g. **`XLeadDemo`** for Demo); dev tests often use skill defaults `852` / `62859697` and sender **`dummy`** on `mcp-dev2`.

Daily engineering on bootstrap/WASM still uses **`xlead-funnel-wawk-dev`** in `~/.cursor/mcp.json`, not the Marketplace plugin id **`xlead-funnel`**.

## Git remotes (maintainers)

**HTTPS** (uses `gh` credential helper):

```bash
git remote set-url origin https://github.com/xleadfunnel/xlead-funnel-plugin.git
gh auth switch -u xleadfunnel
git push origin main
gh auth switch -u confettidc   # optional
```

**SSH** (`~/.ssh/config` host `github.com-xleadfunnel` → `id_rsa`):

```bash
ssh-add --apple-use-keychain ~/.ssh/id_rsa
ssh -T git@github.com-xleadfunnel
git remote set-url origin git@github.com-xleadfunnel:xleadfunnel/xlead-funnel-plugin.git
git push origin main
```

The same `id_rsa.pub` must be registered on the GitHub account that owns **xleadfunnel** org access.

## Marketplace checklist

| Item | Status |
|------|--------|
| Plugin manifest + skills + `mcp.json` | Done |
| Canonical repo `xleadfunnel/xlead-funnel-plugin` | Done |
| MIT `LICENSE` + logo | Done |
| **GitHub repo visibility = Public** | **You** — required for public listing |
| **`x-api-key` user docs** | Done — dashboard apply flow in README + setup skill; Marketplace setup field still **pending** (partner) |
| **MCP ingress not IP-locked** (`mcp.xleadfunnel.com`) | **Infra** — nginx allowlist blocks arbitrary Cursor/Grok egress |
| Cursor **plugins / partner** submission | **You** — affiliation / review |
| Retire `confettidc/xlead-funnel-cursor-plugin` | Done (archived) |
| Plugin local verify loop (Plugins + MCP + `account_info`) | Documented in setup skill |
| Workspace `mcp.cursor.example.json` (prod/dev server repos) | Done |
| Terms + privacy URLs in manifest | Done (`0.1.1`) |
| Prod MCP smoke test (`account_info` + Connect SMS) | Done internally (X Lead Demo) |
| Cursor **plugin** `xlead-funnel` end-to-end | Optional — global `xlead-funnel-wawk-prod` is enough for prod MCP |

## Changelog

### 0.1.2 (unreleased)

- README: global vs workspace duplicate MCP, prod smoke test, Demo sender note

### 0.1.1

- Terms: [xleadfunnel.com/terms-of-service](https://xleadfunnel.com/terms-of-service)
- Privacy: [xleadfunnel.com/privacy-policy](https://xleadfunnel.com/privacy-policy)
- Dashboard **申請 API Key / 測試點數** flow documented; dev MCP tied to `mcp-server-xlead-funnel-dev-local`
- Plugin verification checklist in setup skill; workspace MCP examples in prod/dev server repos

### 0.1.0

- Initial plugin manifest, `mcp.json`, skills, logo, MIT license

## Privacy and terms

| Document | URL |
|----------|-----|
| Terms of Service | https://xleadfunnel.com/terms-of-service |
| Privacy Policy | https://xleadfunnel.com/privacy-policy |

This plugin connects Cursor/Grok to X Lead Funnel **MCP** and **Connect API**. Your **Connect API key** is configured in Cursor (headers or env); do not commit it. Account and CRM data are processed per X Lead Funnel's terms and privacy policy.

## License

MIT