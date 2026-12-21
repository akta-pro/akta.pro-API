# akta.pro REST API

**Private company data, real-time news signals, and list generation for AI agents.**

akta.pro is a **pay-as-you-go API for private company data, news, and signals**, built for AI agents and used by financial services and GTM teams.

- **Company data:** Structured profiles on 20M+ companies with 74 data points each, covering firmographics, business model, financials, management, product offering, industry codes, technology stack, and funding & M&A.
- **News layer:** Real-time and historical news on any company, industry, or topic across 77 event types, enriched with entity resolution, de-duplication, AI summaries, sentiment, event classification, and source attribution.
- **List generation:** Targeted company lists using 40+ structured filters or natural-language queries, with optional enrichment.
- **Alternative signals:** Headcount trends, website traffic, job posts, social posts, employee reviews, and product reviews.

Data is delivered through API, MCP, CLI, or bulk data using compact payloads and deterministic schemas designed for agentic workflows. Built by [Wokelo AI](https://wokelo.ai).

## Base URL

```
https://api.akta.pro
```

## Authentication

All endpoints require an API key sent as the `x-api-key` header.

- Sign up: [playground.akta.pro/signup](https://playground.akta.pro/signup)
- Manage keys: [playground.akta.pro/dashboard/manage/api-keys](https://playground.akta.pro/dashboard/manage/api-keys)

```
x-api-key: YOUR_API_KEY
```

## Endpoints

### Supporting APIs (free, 0 credits)

| Method | Path | Summary | Credits |
|---|---|---|---|
| GET | `/api/v1/company/search/` | Resolve a company by name, website, or UUID | Free |
| GET | `/api/v1/industry/search/` | Resolve free-text industry query into industry codes | Free |
| POST | `/api/v1/company/addition-requests/` | Submit a new company not yet in the akta.pro database. Not available on Pay-as-you-go or Starter (returns 403). | Free |
| GET | `/api/v1/status/{request_id}/` | Check the status of an asynchronous request | Free |

### Company Data (per requested section)

| Method | Path | Summary | Credits |
|---|---|---|---|
| GET | `/api/v1/company/enrichment/` | Structured company data: firmographic, business model, financials, management, product, industry, technology, and more. `funding_detail` and `mna_and_investment` require a Starter, Build, Growth or Enterprise plan; on Pay-as-you-go they return a 403. | 0.5 to 5 per section |

### List Generation

| Method | Path | Summary | Credits |
|---|---|---|---|
| POST | `/api/v1/list/generate/companies/` | Build a company list from structured filters or a natural-language query, with optional enrichment. Pay-as-you-go: max 50 companies per request (`limit` + `offset` <= 50), no enrichment. Starter, Build, Growth: `limit` + `offset` <= 1000. | 0.1 per call + 0.01 per company; +2.5 with `query`; enrichment sections billed per company |
| POST | `/api/v1/list/filter-builder/` | Convert a natural-language description into structured filters | 2.5 per run |
| GET | `/api/v1/filters/list/` | List all available filters and their value formats | Free |
| POST | `/api/v1/filters/options/` | Get the allowed values for specific filters | Free |

### Alternative Signals

Monthly and per-minute caps vary by plan. See [rate limits](https://docs.akta.pro/getting-started/rate-limits).

| Method | Path | Summary | Credits |
|---|---|---|---|
| GET | `/api/v1/company/headcount-trends/` | LinkedIn-sourced headcount, monthly history, 6/12/24-mo growth, and function breakdown | 2.5 |
| GET | `/api/v1/company/website-traffic/` | Engagement metrics, monthly visits, and traffic sources | 1.5 |
| GET | `/api/v1/company/employee-reviews/` | Overall + dimension-level Glassdoor ratings and individual reviews | 1.5 per 50 records |
| GET | `/api/v1/company/product-reviews/` | G2 product catalog, ratings, pros/cons, pricing, and individual reviews | 1.5 per 50 records; 0.5 without `products` |
| GET | `/api/v1/company/jobs/` | Live LinkedIn/Indeed job listings with USD-normalized salary and extracted key skills | 4 per 10 records |
| GET | `/api/v1/company/posts/` | Company social posts with engagement metrics, AI classification, and mentions | 1 per 10 records |

### News Signals

| Method | Path | Summary | Credits |
|---|---|---|---|
| GET | `/api/v1/news/` | News articles with AI summaries, event types, sentiment, industry tags, company mentions, and named entities. Non-Enterprise plans are limited to a 6-month lookback. | 0.1 per call + 0.01 per article |

## Quick start

### Resolve a company

```bash
curl "https://api.akta.pro/api/v1/company/search/?query=canva.com" \
  -H "x-api-key: $AKTA_API_KEY"
```

### News for that company

```bash
curl "https://api.akta.pro/api/v1/news/?company=canva.com&limit=10" \
  -H "x-api-key: $AKTA_API_KEY"
```

### Enrich a company

```bash
curl "https://api.akta.pro/api/v1/company/enrichment/?company=canva.com&sections=firmographic,business_model,financial_estimate" \
  -H "x-api-key: $AKTA_API_KEY"
```

## Plans and limits

Plans: Pay-as-you-go (50 free credits every month, then top up as needed), Starter, Build, Growth and Enterprise.

- Credit costs: [docs.akta.pro/getting-started/pricing](https://docs.akta.pro/getting-started/pricing)
- Rate limits by plan: [docs.akta.pro/getting-started/rate-limits](https://docs.akta.pro/getting-started/rate-limits)
- Plans: [akta.pro/pricing](https://akta.pro/pricing)

## OpenAPI spec

- This repo: [`./openapi.json`](./openapi.json)
- Hosted: [https://docs.akta.pro/openapi.json](https://docs.akta.pro/openapi.json)

## Security & privacy

- End-to-end encrypted in transit and at rest
- No customer data is used to train AI models

## Links

- Website: [akta.pro](https://akta.pro)
- Docs: [docs.akta.pro](https://docs.akta.pro)
- Pricing: [akta.pro/pricing](https://akta.pro/pricing)
- Changelog: [docs.akta.pro/changelog](https://docs.akta.pro/changelog)
- Contact: [docs.akta.pro/contact](https://docs.akta.pro/contact)
- LinkedIn: [linkedin.com/company/akta-pro](https://www.linkedin.com/company/akta-pro)
- X: [@akta_pro](https://x.com/akta_pro)

---

© 2026 Wokelo AI. All Rights Reserved.
