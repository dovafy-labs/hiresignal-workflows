# HireSignal Outbound Workflows (n8n, Clay & Slack)

[![Live Explorer](https://img.shields.io/badge/Live%20Explorer-hiresignal.dovafy.com-1E3A5F)](https://hiresignal.dovafy.com/explorer)
[![License: MIT](https://img.shields.io/badge/License-MIT-047857.svg)](./LICENSE)

MIT-licensed starter templates connecting [HireSignal](https://hiresignal.dovafy.com) live B2B hiring intent, backend tech stack detection (235+ tools across Greenhouse, Lever & Ashby), executive hiring windows, and disclosed USD salary signals to **n8n**, **Clay**, and **Slack**.

## Why Teams Use HireSignal in Clay & n8n

- **Backend stacks frontend crawlers miss**: Detect `Snowflake`, `Databricks`, `dbt`, `Kubernetes`, `Terraform`, `Kafka`, `LangGraph`, `Okta`, and `SOC 2` directly from official ATS hiring requirements.
- **[Monthly plans](https://hiresignal.dovafy.com/pricing)** start at $19. You can also pay per call with [x402 on Base](https://hiresignal.dovafy.com/.well-known/x402), starting at $0.005 in USDC. Try the [free Sandbox](https://hiresignal.dovafy.com/account) before subscribing and review the [refund and cancellation terms](https://hiresignal.dovafy.com/legal).
- **Zero-login preview**: Filter live accounts and download a free 5-row sample CSV anytime at [hiresignal.dovafy.com/explorer](https://hiresignal.dovafy.com/explorer).

## Included Templates

- [`n8n-weekly-intent.json`](./n8n-weekly-intent.json): Every Monday at 08:00 UTC, fetch US/EU companies using Snowflake + HubSpot that opened Sales roles in the last 14 days (Intent >= 65) and post an actionable digest to Slack.
- [`clay-waterfall-guide.md`](./clay-waterfall-guide.md): Step-by-step HTTP API column mapping for enriching up to 25 company domains per call in Clay (`POST /v1/batch/enrich`) with `intentScore`, `whyNowSummary`, `leadershipTitles`, and `complianceSignals`.

## Quick Links

- Live Explorer & Free 5-Row CSV Sample: https://hiresignal.dovafy.com/explorer
- Live Buying Intent Radar: https://hiresignal.dovafy.com/signals
- Weekly B2B Hiring Intent Brief: https://hiresignal.dovafy.com/digest
- State of B2B Hiring Benchmark Report: https://hiresignal.dovafy.com/reports/state-of-b2b-hiring
- Compare vs TheirStack / BuiltWith / Clay Enrichment: https://hiresignal.dovafy.com/compare/clay-hiring-intent
- OpenAPI 3.1 Spec: https://hiresignal.dovafy.com/openapi.json
- Remote MCP Server (Claude / Cursor): `https://hiresignal.dovafy.com/mcp` (`npx -y hire-signal-mcp`)
- Pricing & Self-Serve API Keys: https://hiresignal.dovafy.com/pricing

## License

MIT - Dovafy Labs (`support@dovafy.com`).
