# MatchWiser Proxy

This is the self-hosted proxy server template for [MatchWiser](https://matchwiser.com) — the AI lead qualification widget.

The proxy sits between your widget and your LLM provider. It holds your API key, validates widget requests, runs the qualification conversation, and stores lead data on your own infrastructure. No visitor data ever passes through MatchWiser's servers.

---

## Deploy on Railway

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template?template=https://github.com/raonicaselli/matchwiser-proxy)

1. Click the button above
2. Set the required environment variables (see below)
3. Railway assigns you a public HTTPS URL — paste it as `llm.proxyUrl` in your widget config

---

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `WIDGET_TOKEN_SECRET` | **Yes** | Secret used to verify widget JWTs. Must match the value from your MatchWiser onboarding. |
| `ANTHROPIC_API_KEY` | If using Anthropic | Your Anthropic API key — [console.anthropic.com](https://console.anthropic.com) |
| `OPENAI_API_KEY` | If using OpenAI | Your OpenAI API key — [platform.openai.com](https://platform.openai.com) |
| `GEMINI_API_KEY` | If using Gemini | Your Google AI API key |
| `ALLOWED_ORIGINS` | Recommended | Comma-separated allowed CORS origins, e.g. `https://yoursite.com` |
| `SESSION_STORE` | No | `memory` (default) or `redis`. Use `redis` for persistence across restarts. |
| `REDIS_URL` | If using Redis | Redis connection string |
| `SESSION_TTL_SECONDS` | No | How long sessions are kept. Default: `3600` (1 hour) |
| `LEADS_WEBHOOK_URL` | No | URL to POST lead events to (CRM, Slack, Airtable, etc.) |
| `LEADS_WEBHOOK_SECRET` | No | HMAC secret for webhook signature verification |
| `ENRICHMENT_PROVIDER` | No | `clearbit`, `zoominfo`, or `none` (default) |
| `CLEARBIT_API_KEY` | If using Clearbit | Clearbit API key |
| `ZOOMINFO_CLIENT_ID` | If using ZoomInfo | ZoomInfo client ID |
| `ZOOMINFO_CLIENT_SECRET` | If using ZoomInfo | ZoomInfo client secret |
| `LOG_LEVEL` | No | `info` (default), `debug`, `warn`, `error` |
| `RATE_LIMIT_MAX` | No | Max requests per window per IP. Default: `60` |
| `RATE_LIMIT_WINDOW_MS` | No | Rate limit window in ms. Default: `60000` (1 min) |

Copy `.env.example` to `.env` for local development.

---

## Local development

```bash
# 1. Copy env file and fill in your values
cp .env.example .env

# 2. Run with Docker
docker run --env-file .env -p 3001:3001 ghcr.io/raonicaselli/matchwiser-proxy:latest

# 3. Or with docker-compose
docker compose up
```

---

## Lead webhook payload

When `LEADS_WEBHOOK_URL` is set, the proxy posts this JSON on qualification and CTA click:

```json
{
  "event": "lead.qualified" | "lead.converted",
  "timestamp": "2026-01-01T00:00:00.000Z",
  "widgetId": "...",
  "sessionId": "...",
  "company": {
    "name": "Acme Inc.",
    "domain": "acme.com",
    "industry": "Software",
    "employeeCount": 120,
    "country": "US",
    "technologies": ["React", "Salesforce"]
  },
  "qualification": {
    "fitResult": "qualified" | "unqualified" | "unknown",
    "matchedSignals": ["company size", "industry"],
    "missingSignals": []
  }
}
```

If `LEADS_WEBHOOK_SECRET` is set, each request includes an `X-MatchWiser-Signature` header (HMAC-SHA256 of the raw body).

---

## Support

- Documentation: [matchwiser.com/docs](https://matchwiser.com/docs)
- Contact: [matchwiser.com/contact](https://matchwiser.com/contact)
