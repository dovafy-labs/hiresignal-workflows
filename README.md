# HireSignal Outbound Workflows (n8n, Clay & Slack)

MIT-licensed starter templates connecting [HireSignal](https://hiresignal.dovafy.com) live B2B hiring intent, backend tech stack detection, and executive hiring signals to **n8n**, **Clay**, and **Slack**.

## Included Templates

- [`n8n-weekly-intent.json`](./n8n-weekly-intent.json): Every Monday at 08:00 UTC, fetch US/EU companies using Snowflake + HubSpot that opened Sales roles in the last 14 days (Intent >= 65) and post an actionable digest to Slack.
- [`clay-waterfall-guide.md`](./clay-waterfall-guide.md): Step-by-step HTTP API column mapping for enriching up to 25 company domains per call in Clay (`POST /v1/batch/enrich`) with `intentScore`, `whyNowSummary`, `leadershipTitles`, and `complianceSignals`.

## Quick Links

- Live Explorer & Free 5-Row CSV Sample: https://hiresignal.dovafy.com/explorer
- Live Buying Intent Radar: https://hiresignal.dovafy.com/signals
- OpenAPI 3.1 Spec: https://hiresignal.dovafy.com/openapi.json
- Remote MCP Server (Claude / Cursor): `https://hiresignal.dovafy.com/mcp` (`npx -y hire-signal-mcp`)
- Pricing & Self-Serve API Keys: https://hiresignal.dovafy.com/pricing

## License

MIT - Dovafy Labs (`support@dovafy.com`).
