---
name: xlead-funnel-mcp
description: >-
  Operate X Lead Funnel via MCP — leads, forms, tags, audiences, SMS/MMS/EDM,
  campaigns, usage reports, resources, and prompts. Use when the user mentions
  X Lead Funnel CRM, wawk MCP, Connect API, or funnel marketing automation.
---

# X Lead Funnel MCP

Setup and auth: see **xlead-funnel-mcp-setup** first if tools are unavailable. New users: [signup](https://xleadfunnel.com/signup) → connect the MCP server and sign in with OAuth in the browser (no API key to paste). Sending SMS/MMS/email additionally requires an approved Connect API application (dashboard SMS **申請 API Key / 測試點數**) and messaging points. MCP cannot register accounts.

## Tool groups

| Area | Tools |
|------|--------|
| Leads | `leads_list`, `leads_get`, `leads_create`, `leads_update`, `leads_delete`, `leads_find`, `leads_search` |
| Forms | `forms_create`, `forms_clarify`, `forms_confirm`, `forms_list_responses` |
| Segmentation | `tags_list`, `audiences_list` |
| Messaging | `sms_send`, `mms_send`, `edm_send` |
| Reporting | `sms_usage_report`, `mms_usage_report`, `campaigns_list`, `account_info` |
| Resources | `resources_read` (URIs like `xlead-funnel://account/status`) |

## MCP prompts (templates)

`funnel_new_lead_onboarding`, `funnel_reengage_leads`, `funnel_mass_messaging`, `funnel_tag_strategy`, `funnel_campaign_planner`, `funnel_phone_validator`, `funnel_audience_builder`, `funnel_lead_scoring`, `funnel_report_generator`

## SMS send notes

- Hong Kong SMS requires a valid **`sender`** (registered sender ID).
- Prefer **`send_also_ofca_registers`** when the plugin supports it (dev deduct / test numbers).
- Sending requires the matching send scope (`sms:send` / `mms:send` / `edm:send`), an approved Connect API application, and enough messaging points. If a send tool returns a permission error, direct the user to the setup skill's approval steps instead of retrying.

## Workflow

1. `GetDynamicTools` for the active `xlead-funnel` namespace.
2. `account_info` for quotas and account context when planning campaigns.
3. `leads_find` / `leads_search` before create to avoid duplicates.
4. For broadcasts, use audiences + prompts or explicit `sms_send` / `edm_send` per user intent.

## Related repos (private ops)

Server bootstrap and WASM plugin live in **`mcp-server-xlead-funnel-prod`** (not this Marketplace shell). This repo is only the Cursor/Grok **plugin manifest + skills + MCP URL**.