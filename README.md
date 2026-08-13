# akta.pro REST API

**Private company data & real-time news signals API for developers and AI agents.**

akta.pro gives AI agents, developers, and enterprise teams structured access to private company data and real-time market signals — deduplicated, entity-resolved, and purpose-built for intelligence workflows. The platform covers **20M+ private companies** with **75+ data points** each, monitors company mentions and **30K+ sub-sectors**, and supports custom topic feeds defined in natural language. Every signal is scored for impact and sentiment, with **~80% of news noise filtered** before delivery, and backed by historical archives reaching 15+ years. Pay-as-you-go pricing. Built by [Wokelo AI](https://wokelo.ai).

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

## Related tools

- **Postman collection** — _coming soon_
- **RapidAPI listing** — _coming soon_
- **MCP server** — [github.com/akta-pro/akta.pro-MCP](https://github.com/akta-pro/akta.pro-MCP). The MCP server exposes 14 tools, some of which (e.g. `account_status`, `news_types`, `news_detail`, `company_data_concise`) are MCP-only wrappers and do not have direct REST equivalents in this spec.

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
