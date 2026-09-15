# akta.pro REST API

**Private company data, real-time news signals, and list generation for AI agents.**

akta.pro is a **private company data, news, and signals API** built for AI agents and the teams that deploy them. It gives developers, product teams, GTM teams, investors, consultants, risk teams, and talent teams structured intelligence on 20M+ public and private companies, with 70+ data points per company. 
Its news layer covers companies, 30K+ sub-sectors, and open-ended topics using real-time and historical news enriched with entity resolution, de-duplication, AI summaries, sentiment, event classification, and source attribution. 
List Generation builds targeted company lists using structured filters or natural-language queries, with optional enrichment where the selected plan supports it. 
Alternative signals include headcount trends, website traffic, job posts, social posts, employee reviews, and product reviews. 
Data is delivered through API, MCP, CLI, or bulk data using compact payloads and deterministic schemas designed for agentic workflows. Pricing options include pay-as-you-go, subscription, and enterprise plans.. Built by [Wokelo AI](https://wokelo.ai).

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

### Supporting APIs (free — 0 credits)

| Method | Path | Summary | Credits |
|---|---|---|---|
| GET | `/api/v1/company/search/` | Resolve a company by name, website, or UUID | Free |
| GET | `/api/v1/industry/search/` | Resolve free-text industry query into industry codes | Free |
| POST | `/api/v1/company/addition-requests/` | Submit a new company not yet in the akta.pro database | Free |
| GET | `/api/v1/status/{request_id}/` | Check the status of an asynchronous request | Free |

### Company Data (per requested section)

| Method | Path | Summary | Credits |
|---|---|---|---|
| GET | `/api/v1/company/enrichment/` | Structured company data — firmographic, business model, financials, management, product, industry, technology, and more | Per section (Enterprise sections: `funding_detail`, `mna_and_investment`) |

### Alternative Signals

| Method | Path | Summary | Credits |
|---|---|---|---|
| GET | `/api/v1/company/headcount-trends/` | LinkedIn-sourced headcount, monthly history, 6/12/24-mo growth, and function breakdown | ~2.5 |
| GET | `/api/v1/company/website-traffic/` | Engagement metrics, monthly visits, and traffic sources | ~1.5 |
| GET | `/api/v1/company/employee-reviews/` | Overall + dimension-level Glassdoor ratings and individual reviews | ~1.5 |
| GET | `/api/v1/company/product-reviews/` | G2 product catalog, ratings, pros/cons, pricing, and individual reviews (catalog is free) | Catalog free; ~1.5 with reviews |
| GET | `/api/v1/company/jobs/` | Live LinkedIn/Indeed job listings with USD-normalized salary and extracted key skills | Per call |
| GET | `/api/v1/company/posts/` | Company social posts with engagement metrics, AI classification, and mentions | Per call |

### News Signals

| Method | Path | Summary | Credits |
|---|---|---|---|
| GET | `/api/v1/news/` | News articles with AI summaries, event types, sentiment, industry tags, company mentions, and named entities | Per call |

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

## OpenAPI spec

- This repo: [`./openapi.json`](./openapi.json)
- Hosted: [https://docs.akta.pro/openapi.json](https://docs.akta.pro/openapi.json)

## Links

- Website: [akta.pro](https://akta.pro)
- Docs: [docs.akta.pro](https://docs.akta.pro)
- Pricing: [akta.pro/pricing](https://akta.pro/pricing)
- Changelog: [docs.akta.pro/changelog](https://docs.akta.pro/changelog)
- Contact: [docs.akta.pro/contact](https://docs.akta.pro/contact)
- LinkedIn: [linkedin.com/company/akta-pro](https://www.linkedin.com/company/akta-pro)
- X: [@akta_pro](https://x.com/akta_pro)

## Compliance & trust

- SOC 2 Type II certified
- ISO 27001 compliant
- End-to-end encrypted in transit and at rest
- No customer data used to train AI models

---

© 2026 Wokelo AI. All Rights Reserved.
