# Clay HTTP Enrichment Waterfall Guide (HireSignal)

Use HireSignal inside any Clay company table to inject live ATS hiring velocity, backend tech stack signals, executive hiring titles, and deterministic "Why Now" hooks into outbound campaigns.

## Option A: Single-Row Enrichment (`GET /v1/company/signals`)

1. Add an **HTTP API** enrichment column in Clay.
2. Method: `GET`
3. Endpoint: `https://hiresignal.dovafy.com/v1/company/signals?domain={{Domain}}`
4. Header: `Authorization: Bearer hs_live_YOUR_API_KEY`
5. Extract fields into Clay columns:
   - `company.intentScore` (0-100 lead routing score)
   - `company.whyNowSummary` (1-sentence outreach trigger)
   - `company.newJobs30d` (30-day hiring velocity)
   - `company.leadershipTitles` (open VP / Head / CISO titles)
   - `company.complianceSignals` (`soc2`, `hipaa`, `iso27001`, `fedramp`, `pci-dss`)
   - `company.newTechDetected30d` (tools newly introduced on ATS boards in last 30 days)

## Option B: Batch Enrichment (`POST /v1/batch/enrich`, up to 25 domains)

```bash
curl -X POST "https://hiresignal.dovafy.com/v1/batch/enrich" \
  -H "Authorization: Bearer hs_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domains": ["stripe.com", "linear.app", "ramp.com"]}'
```

## Option C: Zero-Code Browser CSV Export

Build any multi-tech + department + intent query at https://hiresignal.dovafy.com/explorer and download a Clay-ready CSV directly in your browser (5 rows free; 100/250/500 rows with Starter/Growth/Agency API key).
