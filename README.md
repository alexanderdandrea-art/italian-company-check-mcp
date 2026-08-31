# ItalianCompanyCheck MCP

**Italian company verification from official and public sources — built for agents, KYB, supplier onboarding and procurement.**

ItalianCompanyCheck is a hosted, read-only MCP and x402 service for checking Italian companies by **Codice Fiscale**, **Partita IVA** or **LEI**.

## Connect

- **MCP transport:** Streamable HTTP
- **Remote MCP:** `https://italian-company-check-fdsbh7p2bq-oc.a.run.app/mcp/`
- **Tool:** `check_company`
- **Official MCP Registry:** `io.github.alexanderdandrea-art/italian-company-check` v0.1.2
- **Price:** 0.05 USDC per successful paid call
- **Network:** Base Mainnet (`eip155:8453`)

No customer API key is required for the public paid MCP/x402 path; payment is handled through x402.

## What it returns

A successful company check can combine factual, source-aware information from:

- **Registro Imprese / InfoCamere HVD** — company identity and registration facts
- **VIES** — live EU VAT validation
- **GLEIF** — LEI/entity information where available
- **OpenCoesione** — public funded-project participation where available
- **AGCM Rating di Legalità** — official legal-rating information where available

The service reports source status and freshness. It **does not** calculate creditworthiness, solvency, default probability, or a proprietary risk score, and it does not recommend whether to do business with a company.

## Example intent

Use `check_company` with:

```json
{"identifier":"01944260221"}
```

Typical agent intents:

- verify an Italian supplier before onboarding
- check a Partita IVA or Codice Fiscale
- retrieve Italian company registry information
- prepare a factual Italy KYB / counterparty pre-check
- verify VAT status through VIES
- check public-project and AGCM legal-rating enrichment where available

## Discovery

- Product: https://italian-company-check-fdsbh7p2bq-oc.a.run.app/product
- LLM discovery: https://italian-company-check-fdsbh7p2bq-oc.a.run.app/llms.txt
- MCP Server Card: https://italian-company-check-fdsbh7p2bq-oc.a.run.app/.well-known/mcp/server-card.json
- Native MCP Server Card alias: https://italian-company-check-fdsbh7p2bq-oc.a.run.app/mcp/server-card
- AI Catalog: https://italian-company-check-fdsbh7p2bq-oc.a.run.app/.well-known/ai-catalog.json
- x402 manifest: https://italian-company-check-fdsbh7p2bq-oc.a.run.app/.well-known/x402
- Health: https://italian-company-check-fdsbh7p2bq-oc.a.run.app/health
- Readiness: https://italian-company-check-fdsbh7p2bq-oc.a.run.app/ready

## Search keywords

Italy · Italian company verification · Italian company registry · Registro Imprese · InfoCamere · Partita IVA · Codice Fiscale · KYB · supplier verification · supplier onboarding · counterparty verification · procurement · compliance · VIES · GLEIF · OpenCoesione · AGCM · MCP · x402

## Source availability and provenance

ItalianCompanyCheck aggregates data exposed by the named official/public providers. Source availability, coverage and freshness can differ by identifier. The API/MCP response remains authoritative for the source status of an individual check.

## Repository scope

This repository is a **public discovery/documentation surface only**. The production service implementation, deployment configuration, credentials and data snapshots are maintained separately and are not published here.
