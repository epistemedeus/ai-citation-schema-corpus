# AI-Citation Schema Corpus

Open data on **which structured data (JSON-LD) the local-business pages that actually surface for high-intent AI/search queries carry** — and, more usefully, which answer-rich fields they *miss*. Original research, refreshed monthly, CC-BY 4.0.

> **Headline (med spas, June 2026):** of the 61 reachable med-spa / aesthetic-clinic pages that surface for high-intent queries across 8 US metros, **77% have some JSON-LD** and 59% mark up `LocalBusiness` — but only **8% have `FAQPage`, 2% have `Review`, 11% mark up their `Service`s, and 25% carry `priceRange`.** The fields an AI assistant uses to *quote* a business are almost universally missing.

## Why this exists

When an AI assistant answers "best med spa near me for Botox," it assembles facts from machine-readable markup: which businesses exist, what they offer, what it costs, how they're rated, and the questions people ask. A page with a bare `LocalBusiness` block can be *listed*; a page that also carries `Service`+`priceRange`, `FAQPage`, and real `Review`/`AggregateRating` markup is *quotable*. This corpus measures the gap, per vertical, over time.

This is a **structured-data census of the surfaced set** — it measures what makes a page *eligible* to be cited, not a live count of any single engine's citations.

## Data

| file | what |
|------|------|
| [`med-spas-2026-W26-prevalence.csv`](med-spas-2026-W26-prevalence.csv) | % of reached clinic pages carrying each schema signal |
| [`med-spas-2026-W26-sites.csv`](med-spas-2026-W26-sites.csv) | per-site rows (62 clinic URLs, 61 reachable), one column per signal |
| [`med-spas-2026-W26.json`](med-spas-2026-W26.json) | full corpus incl. per-site schema `@type`s |

### Prevalence (med spas, 2026-W26)

| signal | have it |
|---|---|
| any JSON-LD | 77% |
| LocalBusiness / MedicalBusiness | 59% |
| telephone | 59% |
| postal address | 57% |
| sameAs | 62% |
| openingHours | 48% |
| geo | 43% |
| AggregateRating | 31% |
| priceRange | 25% |
| **Service / OfferCatalog** | **11%** |
| **FAQPage** | **8%** |
| **Review** | **2%** |

## Method

For each of 8 metros (Austin, Scottsdale, Miami, Dallas, Nashville, Los Angeles, Chicago, Denver) we ran the high-intent queries a patient would ("best med spa in [metro]" + a treatment query — Botox / laser hair removal / injectables) through web search, collected the individual-clinic pages that surfaced (aggregators/listicles like Yelp excluded), fetched each page first-party, and parsed its JSON-LD. Reproducible with the open [`ai-readiness`](https://github.com/epistemedeus/ai-readiness) parser.

## Fix the gap

- **Free:** check your own site — `npx github:epistemedeus/ai-readiness yoursite.com`
- **Free report + starter generator:** https://samedaydesk.com/reports/ai-citation-schema-med-spas-2026.html
- **Generate a complete paste-ready bundle** (LocalBusiness + Service+price + FAQPage + Review/AggregateRating + geo/hours) tuned to your live site, with a gap diff — via the report's CTA.

## License

Data: **CC-BY 4.0** — use it, cite it. Attribution: SameDayDesk, *AI-Citation Schema Corpus* (https://samedaydesk.com).
