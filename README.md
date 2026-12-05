---
license: cc-by-4.0
language:
- en
pretty_name: US hair loss treatment prices online (HairLossCompare)
size_categories:
- n<1K
task_categories:
- tabular-classification
- table-question-answering
tags:
- hair-loss
- finasteride
- minoxidil
- oral-minoxidil
- dutasteride
- spironolactone
- telehealth
- prices
- healthcare
- hims
- keeps
- ro
- refill
- subscription
- hair-transplant
- fue
- turkey
configs:
- config_name: default
  data_files:
  - split: train
    path: hair-loss-prices.csv
- config_name: hair_transplants
  data_files:
  - split: train
    path: hair-transplant-prices.csv
- config_name: plan_costs
  data_files:
  - split: train
    path: hair-loss-plan-costs.csv
---

# US hair loss treatment prices online

What US online clinics, pharmacies and stores charge for hair-loss treatment, one row per price: finasteride, minoxidil (topical and oral), finasteride and minoxidil formulas, dutasteride and spironolactone, at Hims, Keeps, Ro, Hers, Happy Head, Strut Health, Maximus, Lemonaid, Oak, RedBox Rx, Mark Cuban Cost Plus Drugs and others.

Every row is the provider's own price in its own words, read on the provider's own page (`source_url`) on the day in `checked_on`, by [HairLossCompare](https://hairlosscompare.com), a US price comparison site for hair-loss treatment. This file is a dated snapshot. The current file is always at [hairlosscompare.com/data](https://hairlosscompare.com/data), where it is rebuilt from the same records as every price on the site.

## What a row holds

| Column | Meaning |
|---|---|
| `quote_id` | Stable id of the price (provider, product, plan length). |
| `product` | The product as the provider names it. |
| `ingredient` | The medicine: Finasteride, Minoxidil, Finasteride and minoxidil, Dutasteride, Spironolactone. |
| `brand` | The FDA-approved brand, when the price is for one. |
| `form` | `tablet` (a pill) or `topical` (on the scalp). |
| `seller` | The online clinic, pharmacy or store. |
| `seller_type` | Online clinic, compounded, pharmacy cash price or store. |
| `compounded` | `yes` for a compounded formula (not FDA-approved). |
| `price_kind` | What the price buys. |
| `membership_fee` | `none`, `separate`, or empty when the page does not say. |
| `advertised_price` | The price as published, with its period ("$22/month", "$120 for 3 months"). |
| `price_usd` | The advertised amount in US dollars. |
| `price_terms` | The provider's own words the price depends on. |
| `supply_days`, `upfront_months` | The supply the price buys and the months paid up front, when stated. |
| `cost_per_30_days_usd` | The price per 30 days, only where the supply is stated. |
| `checked_on` | The day (UTC) the price was read. |
| `review_status` | `current` within the review window, `overdue` after it. |
| `source_url` | The provider's own page the price was read on. |
| `referral_program` | `yes` when HairLossCompare may earn a referral fee from this provider. |
| `hairlosscompare_page` | The provider's page on HairLossCompare, with every price in context. |
| `notes` | Conditions, fees and caveats from the provider's terms. |

An empty cell means the provider's page does not state that fact. Nothing is estimated to fill it.

## Plan costs: the first charge, each refill and a year (config `plan_costs`)

`hair-loss-plan-costs.csv` answers what a plan costs after the first order, one row per plan a provider sells: `first_charge_usd`, `refill_charge_usd` and `refill_every` (a subscription bills again, sometimes before the supply runs out), and `total_usd` for `total_period` (12 months of supply, or 360 days where a provider counts days: the first charge plus the whole refills needed). A total is left empty where the provider does not state a charge it needs; a charge worked out from a published monthly rate is marked `estimated` in `first_charge_basis`, `refill_basis` and `total_basis`. `provider_words` is the provider's own wording, `plan_covers` what the price covers and leaves out, `checked_on` the day it was read and `source_url` the page. For example Hims bills $78 every 3 months ($312 over 12 months) beside a one-time 12-month order of $264, and HealthRX bills $67 every 3 months ($268 over 12 months) beside a 12-month order of $240 (read 28 Nov 2026). The same rows answer live through the MCP tool `find_hair_loss_plan_costs` and `https://hairlosscompare.com/api/v1/plan-costs?medication=finasteride`, and are compared plan by plan at [hairlosscompare.com/data#plan-costs](https://hairlosscompare.com/data#plan-costs).

## Hair transplant prices (config `hair_transplants`)

`hair-transplant-prices.csv` holds what US, UK and Turkey hair transplant clinics publish on their own pages (FUE, FUT and DHI, per graft or per package), one row per price: the clinic's own words (`clinic_words`), the amount in its currency and in dollars at the European Central Bank's euro reference rates, the grafts a package covers, what the clinic says its price includes, the day it was read and its page. Where the clinic's own prices say so, `session_2347_grafts_usd_low` and `_high` give what a session of 2,347 grafts costs there, the average first session ISHRS members reported for 2024 (ISHRS 2025 Practice Census). Every clinic with its prices in context: [hairlosscompare.com/hair-transplants](https://hairlosscompare.com/hair-transplants).

## Read it live

The same prices answer live, with no key:

- Interactive live price browser (Hugging Face Space): [huggingface.co/spaces/hairlosscompare/us-hair-loss-prices](https://huggingface.co/spaces/hairlosscompare/us-hair-loss-prices)
- MCP server for AI assistants: `https://hairlosscompare.com/api/mcp` (streamable HTTP, discovery at `https://hairlosscompare.com/.well-known/mcp/server-card.json`), tools `find_hair_loss_prices`, `find_provider_hair_loss_prices`, `list_hair_loss_medications`, `compare_hair_loss_providers`, `find_hair_loss_plan_costs`, `find_hair_transplant_prices`, `find_hair_loss_blood_tests`, `find_hair_loss_deals`, `find_hsa_fsa_hair_loss`.
- Web API: `https://hairlosscompare.com/api/v1/prices?medication=finasteride`, described at `https://hairlosscompare.com/openapi.json`.
- Companion comparison guides: [HSA and FSA eligibility for hair-loss clinics, blood tests and laser caps](https://hairlosscompare.com/prices/hsa-fsa), [hair-loss blood tests compared](https://hairlosscompare.com/blood-tests), [women's hair-loss blood tests](https://hairlosscompare.com/blood-tests/women), [men's hair-loss blood tests](https://hairlosscompare.com/blood-tests/men), [hair-loss promo codes and first-order offers](https://hairlosscompare.com/prices/deals), [HairMax promo codes](https://hairlosscompare.com/devices/hairmax/promo-code), [women's hair-loss treatments and prices](https://hairlosscompare.com/prices/for-women), [FDA-cleared laser caps and devices](https://hairlosscompare.com/devices), and [provider billing and refills compared](https://hairlosscompare.com/providers/billing).

## Licence and citation

CC BY 4.0: reuse it, commercially too, naming HairLossCompare as the source with a link to https://hairlosscompare.com/data.

> HairLossCompare. US hair loss treatment prices online. https://hairlosscompare.com/data. Licensed under CC BY 4.0.

Dated snapshots with a DOI are archived on Zenodo: [10.5281/zenodo.24548073](https://doi.org/10.5281/zenodo.24548073) always resolves to the newest one.

Not medical advice. Every medicine here needs a prescription except over-the-counter minoxidil, and a compounded formula is not FDA-approved.

## Live MCP Server & Open JSON API

AI assistants (ChatGPT, Claude, Cursor, Windsurf, Perplexity) and applications can query the same live dated prices without downloading CSVs:

- **Remote MCP Server (Streamable HTTP, no key):** `https://hairlosscompare.com/api/mcp`
- **Official MCP Registry ID:** `com.hairlosscompare/hair-loss-prices`
- **MCP Server Repo & Config Examples:** [founden-bot/hairlosscompare-mcp](https://github.com/founden-bot/hairlosscompare-mcp)
- **OpenAPI 3.1 Spec:** `https://hairlosscompare.com/openapi.json`
- **Additional JSON Endpoints:** `/api/v1/blood-tests`, `/api/v1/deals`, `/api/v1/hsa-fsa`, `/api/v1/prices`, `/api/v1/plan-costs`, `/api/v1/transplants`

## Companion guides (December 2026)

- [Using expiring FSA/HSA funds for hair loss before December 31](https://hairlosscompare.com/blog/using-expiring-fsa-hsa-for-hair-loss-before-december-31)
- [Hair-loss blood test costs and biomarkers online](https://hairlosscompare.com/blog/hair-loss-blood-test-cost-biomarkers-online) ([all panels](https://hairlosscompare.com/blood-tests), [women](https://hairlosscompare.com/blood-tests/women), [men](https://hairlosscompare.com/blood-tests/men))
- Laser-cap promo codes: [HairMax](https://hairlosscompare.com/devices/hairmax/promo-code), [iRESTORE](https://hairlosscompare.com/devices/irestore/promo-code), [Capillus](https://hairlosscompare.com/devices/capillus/promo-code), [Kiierr](https://hairlosscompare.com/devices/kiierr/promo-code), [Theradome](https://hairlosscompare.com/devices/theradome/promo-code)
- New head-to-head comparisons: [HairMax vs Theradome](https://hairlosscompare.com/devices/compare/hairmax-vs-theradome), [HairMax vs Kiierr](https://hairlosscompare.com/devices/compare/hairmax-vs-kiierr), [Hers vs Winona](https://hairlosscompare.com/providers/compare/hers-vs-winona), [Keeps vs Nutrafol](https://hairlosscompare.com/compare/keeps-vs-nutrafol)
- Provider terms: [Winona shipping](https://hairlosscompare.com/providers/winona/shipping), [Winona cancellation](https://hairlosscompare.com/providers/winona/cancel), [provider billing and refills](https://hairlosscompare.com/providers/billing)
