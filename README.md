# TopSMS MCP server

SMS MCP server for Claude, ChatGPT and AI agents — send SMS, OTP verification and bulk messages in the EU via TopSMS.

TopSMS is an SMS gateway for businesses, operated from Prague, with two sites:

- [topsms.eu](https://topsms.eu) – English, German, Italian, Spanish and Portuguese; accounts in EUR; for Germany, Austria and the EU.
- [www.topsms.cz](https://www.topsms.cz) – Czech and Slovak; accounts in CZK.

Both sites share one API: REST API, Verify (OTP) API, webhooks with delivery reports, and test API keys that send nothing and cost nothing. Prepaid credit, no monthly fee, no setup fee, credit never expires.

There are two ways to connect:

- **Hosted remote MCP server** `https://topsms.eu/api/mcp` – nothing to install; sign in with OAuth (custom connector in Claude or ChatGPT) or send an API key in the `Authorization` header. Setup page: https://topsms.eu/mcp
- **This npm package `topsms-mcp`** – a local stdio server for clients that start MCP servers as a command.

## Quick start

1. Create an account at [topsms.eu](https://topsms.eu/#register) (EUR) or [www.topsms.cz](https://www.topsms.cz/?registrace) (CZK).
2. Connect your AI client:
   - **Hosted connector (OAuth, no install):** in Claude go to Settings → Connectors → Add custom connector and enter `https://topsms.eu/api/mcp`; in ChatGPT create a connector in Developer mode with the same URL. Sign in to TopSMS and click Allow.
   - **npm package (API key):** add `npx -y topsms-mcp` to your MCP client with `TOPSMS_CLIENT_ID` and `TOPSMS_SECRET` (see [Option B](#option-b-npm-package-stdio)).
3. Ask: *"How much credit do I have?"*

> **Live key:** the hosted connector (OAuth) always uses a live key, so every `send_*` call really sends and is paid from your credit. To try sending without cost, use the npm package or the remote endpoint with a **test API key** in the `Authorization` header.

## Tools

| Tool | What it does |
|---|---|
| `send_sms` | Send one SMS (number, text, optional sender name, optional `send_at` to schedule, optional idempotency key) |
| `send_bulk_sms` | Same text to up to 500 numbers; over 50 recipients it is queued and returns a `jobId` |
| `get_message_status` | Delivery status of a message (queued, sent, delivered, failed, expired) |
| `list_messages` | Sent messages, newest first, filtered by period, status, recipient, sender or bulk job |
| `get_bulk_job` | Progress of a queued or scheduled send |
| `cancel_scheduled` | Cancel a scheduled send (the price is returned to credit) |
| `verify_send` | Send a one-time verification code (OTP) by SMS |
| `verify_check` | Check the code the user entered |
| `get_credit` | Credit balance and price per SMS in the account currency (EUR or CZK) |
| `get_pricing` | Public price list (no credentials needed) |
| `list_whatsapp_templates` | Approved WhatsApp templates (beta; hosted server only, WhatsApp must be enabled on the account) |

The npm package provides the first ten tools; the hosted server provides all eleven.

## Example prompts

- "Text +49 151 12345678: Hello, your order 1024 is ready for pickup."
- "Tomorrow at 8:00 send these three numbers a reminder: Your appointment is tomorrow at 10:00."
- "Has that message been delivered yet? If not, why?"
- "Cancel the scheduled reminder for tomorrow."
- "Send a verification code for the app Booking to +43 664 1234567, then check the code 123456."
- "How much credit do I have, and what does an SMS to Austria cost?"

## Setup

1. Create an account at [topsms.eu](https://topsms.eu/#register) (EUR account, €0.50 sign-up credit, about 5 SMS) or [www.topsms.cz](https://www.topsms.cz/?registrace) (CZK account, 10 test SMS).
2. Connect your AI client, either to the remote server (option A) or with the npm package (option B).

For development, create a **test API key** in the dashboard: every tool works, but nothing is sent and nothing is charged.

### Option A: remote server (OAuth, nothing to install)

Endpoint: `https://topsms.eu/api/mcp` (Streamable HTTP). Accounts created on www.topsms.cz may also use `https://www.topsms.cz/api/mcp`.

- **Claude (claude.ai, desktop and mobile apps):** Settings → Connectors → Add custom connector, URL `https://topsms.eu/api/mcp`, leave the OAuth client ID and secret empty, Connect, sign in to TopSMS and allow access. Custom connectors depend on your Claude plan and organisation settings.
- **ChatGPT:** Settings → Apps & Connectors, enable Developer mode (advanced settings, available on some plans), create a connector with the URL `https://topsms.eu/api/mcp` and OAuth authentication, sign in to TopSMS and allow access.
- **Claude Code:** `claude mcp add --transport http topsms https://topsms.eu/api/mcp`, then run `/mcp` and sign in in the browser.
- **Cursor and other clients without OAuth:** send an API key in the header `Authorization: Bearer CLIENT_ID:SECRET`:

```json
{
  "mcpServers": {
    "topsms": {
      "url": "https://topsms.eu/api/mcp",
      "headers": { "Authorization": "Bearer CLIENT_ID:SECRET" }
    }
  }
}
```

Each OAuth connection appears in the TopSMS dashboard as an API key named "OAuth: <app name>"; revoke it there to disconnect. OAuth connections are live keys (messages are really sent and charged); for a dry run use a test key with Option B or the header described below.

### Option B: npm package (stdio)

In the dashboard open **API access** (**API přístup** on topsms.cz), create a key with the scopes `send` and `read`, and copy the Client ID and Secret. Requires Node.js 18 or newer.

Claude Desktop, Cursor, Windsurf, VS Code and other stdio clients:

```json
{
  "mcpServers": {
    "topsms": {
      "command": "npx",
      "args": ["-y", "topsms-mcp"],
      "env": {
        "TOPSMS_CLIENT_ID": "your-client-id",
        "TOPSMS_SECRET": "your-secret",
        "TOPSMS_BASE_URL": "https://topsms.eu"
      }
    }
  }
}
```

Claude Code: `claude mcp add topsms -e TOPSMS_CLIENT_ID=... -e TOPSMS_SECRET=... -- npx -y topsms-mcp`

The API key decides the account and its currency; the same package works for topsms.eu and topsms.cz accounts. `TOPSMS_BASE_URL` is optional: the example above uses `https://topsms.eu` (EUR accounts); for a topsms.cz account use `https://www.topsms.cz` or leave it out. Since 1.1.3, without `TOPSMS_BASE_URL` the `get_pricing` tool returns the price list in your account currency.

## Pricing

In short: from €0.061 per SMS in the EU (EUR accounts) and 0,99 Kč per SMS in the Czech Republic and Slovakia (CZK accounts), prepaid, no monthly fee, credit does not expire.

Prices as of 17 November 2026. All prices are final; no VAT is added.

- **EUR accounts (topsms.eu):** price per SMS segment by country:
  - €0.061: Austria, Poland, Portugal
  - €0.074: Italy, Spain, United Kingdom, Denmark, Norway, Greece, Romania, Lithuania, Latvia, Estonia
  - €0.089: Germany and the rest of the EU zone (Belgium, Bulgaria, Cyprus, Finland, France, Croatia, Hungary, Ireland, Luxembourg, Malta, Netherlands, Sweden, Slovenia, Switzerland, Iceland, Liechtenstein)
  - Prices change; the live list is at https://topsms.eu/pricing and https://topsms.eu/pricing.json. Czech and Slovak numbers: €0.038–0.041 by monthly volume.
- **CZK accounts (www.topsms.cz):** 0,99 Kč per SMS to Czech and Slovak numbers; 0,96 Kč from 5 000 Kč monthly spend; 0,93 Kč from 15 000 Kč.
- No monthly fee, no setup fee. Credit never expires; unused credit is not refunded.
- Own alphanumeric sender name: on topsms.eu no fee for most EU countries (country rules apply, for example Austria's RTR register, Spain's CNMC registry, Italy's AGCOM registration for Italian VAT holders; France may require registration). On CZK accounts 500 Kč one-off for Czech and Slovak operators, no monthly fee.

Current prices: https://topsms.eu/pricing (EUR) · https://www.topsms.cz/cenik (CZK) · machine-readable https://topsms.eu/pricing.json · per country https://topsms.eu/countries. The `get_pricing` tool returns the current price list, so an assistant does not need to rely on this README.

## Notes

- Every `send_*` call spends real credit (except with a test key). AI clients usually ask for confirmation before calling tools; keep that enabled.
- 160 characters in the GSM-7 alphabet (which includes German umlauts) = 1 SMS; 70 characters with other diacritics or emoji. Longer texts are split into segments of 153 or 67 characters; each segment is billed as one SMS.

## Links

- MCP server setup: https://topsms.eu/mcp (English) · https://topsms.eu/de/mcp (Deutsch) · https://www.topsms.cz/api-integrace/mcp (česky)
- Guides: https://topsms.eu/blog/sms-mcp-server-claude-chatgpt · https://topsms.eu/blog/sms-mcp-server-ai-agents-eu
- API docs: [SMS API documentation](https://topsms.eu/docs) (English) · [SMS-API Dokumentation](https://topsms.eu/de/docs) (Deutsch) · [SMS API](https://www.topsms.cz/api-integrace/rest-api) (česky) · OpenAPI: https://topsms.eu/openapi.yaml
- Pricing: https://topsms.eu/pricing · https://www.topsms.cz/cenik · https://topsms.eu/pricing.json
- npm: https://www.npmjs.com/package/topsms-mcp
- Support: info@topsms.eu

## License

MIT
