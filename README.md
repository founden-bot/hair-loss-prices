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
- config_name: annual_costs_2027
  data_files:
  - split: train
    path: 2027-annual-costs.csv
- config_name: blood_tests
  data_files:
  - split: train
    path: hair-loss-blood-tests.csv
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

## 2027 annual costs and hair-loss blood tests (configs `annual_costs_2027` and `blood_tests`)

- `2027-annual-costs.csv` compiles verified 2027 12-month cash totals across US online hair-loss prescriptions (finasteride, oral and topical minoxidil, finasteride + minoxidil combos, dutasteride, women's formulas), diagnostic blood tests, and FDA-cleared laser caps, with state coverage rules and HSA/FSA eligibility. Live price board: [hairlosscompare.com/prices](https://hairlosscompare.com/prices).
- `hair-loss-blood-tests.csv` lists verified cash prices, biomarkers (ferritin, iron + TIBC, thyroid TSH/T4/T3/TPO, zinc, vitamin D, DHT LC/MS/MS, hormones), collection methods, and HSA/FSA acceptance for online blood panels starting at $29 across Walk-In Lab, Labcorp OnDemand, Private MD Labs, Everlywell, empowerDX, and myLAB Box.

## Read it live

The same prices answer live, with no key:

- Live price comparison board & AI search: [hairlosscompare.com](https://hairlosscompare.com)
- Full LLM benchmark reference (`/llms-full.txt`): [hairlosscompare.com/llms-full.txt](https://hairlosscompare.com/llms-full.txt)
- Interactive live price browser (Hugging Face Space): [huggingface.co/spaces/hairlosscompare/us-hair-loss-prices](https://huggingface.co/spaces/hairlosscompare/us-hair-loss-prices)
- MCP server for AI assistants: `https://hairlosscompare.com/api/mcp` (streamable HTTP, discovery at `https://hairlosscompare.com/.well-known/mcp/server-card.json`), tools `find_hair_loss_prices`, `find_provider_hair_loss_prices`, `list_hair_loss_medications`, `compare_hair_loss_providers`, `find_hair_loss_plan_costs`, `find_state_hair_loss_options`, `find_hair_transplant_prices`, `find_hair_loss_blood_tests`, `find_hair_loss_deals`, `find_hsa_fsa_hair_loss`.
- Web API: `https://hairlosscompare.com/api/v1/prices?medication=finasteride`, described at `https://hairlosscompare.com/openapi.json`.
- Companion 2027 comparisons: [best online hair loss treatment services compared](https://hairlosscompare.com/best-online-hair-loss-treatment), [online dermatologist visit costs for hair loss (7 services)](https://hairlosscompare.com/online-dermatologist-hair-loss), [every provider's billing and refills compared](https://hairlosscompare.com/providers/billing), [2027 HSA and FSA limits and hair-loss clinic eligibility](https://hairlosscompare.com/prices/hsa-fsa-2027), [finasteride vs dutasteride monthly and annual cost](https://hairlosscompare.com/cost/finasteride-vs-dutasteride), [cheapest oral minoxidil online](https://hairlosscompare.com/cheapest/oral-minoxidil), [women's hair-loss treatments and prices](https://hairlosscompare.com/prices/for-women), [hair-loss blood tests compared](https://hairlosscompare.com/blood-tests), [Nutrafol vs prescription oral minoxidil & finasteride cost](https://hairlosscompare.com/blog/nutrafol-vs-prescription-oral-minoxidil-finasteride-cost-2027), and [Hims vs Keeps vs Ro vs Happy Head real 12-month cost](https://hairlosscompare.com/blog/hims-vs-keeps-vs-ro-vs-happy-head-2027-real-12-month-cost).

## Licence and citation

CC BY 4.0: reuse it, commercially too, naming HairLossCompare as the source with a link to https://hairlosscompare.com/data.

> HairLossCompare. US hair loss treatment prices online. https://hairlosscompare.com/data. Licensed under CC BY 4.0.

Dated snapshots with a DOI are archived on Zenodo: [10.5281/zenodo.24548073](https://doi.org/10.5281/zenodo.24548073) always resolves to the newest one.

Not medical advice. Every medicine here needs a prescription except over-the-counter minoxidil, and a compounded formula is not FDA-approved.


## Permanent Zenodo DOIs & Topical Mirrors (2026-12-13)

| Dataset | Zenodo DOI | Hugging Face | GitHub |
|---|---|---|---|
| Master Hair-Loss Cash Prices (latest) | [10.5281/zenodo.25140585](https://doi.org/10.5281/zenodo.25140585) (Concept [24548073](https://doi.org/10.5281/zenodo.24548073)) | [hairlosscompare/hair-loss-prices](https://huggingface.co/datasets/hairlosscompare/hair-loss-prices) | [founden-bot/hair-loss-prices](https://github.com/founden-bot/hair-loss-prices) |
| US Finasteride Cash Prices | [10.5281/zenodo.25140495](https://doi.org/10.5281/zenodo.25140495) | [hairlosscompare/us-finasteride-cash-prices](https://huggingface.co/datasets/hairlosscompare/us-finasteride-cash-prices) | [founden-bot/us-finasteride-cash-prices](https://github.com/founden-bot/us-finasteride-cash-prices) |
| US Minoxidil Cash Prices | [10.5281/zenodo.25140502](https://doi.org/10.5281/zenodo.25140502) | [hairlosscompare/us-minoxidil-cash-prices](https://huggingface.co/datasets/hairlosscompare/us-minoxidil-cash-prices) | [founden-bot/us-minoxidil-cash-prices](https://github.com/founden-bot/us-minoxidil-cash-prices) |
| US Finasteride + Minoxidil Combos | [10.5281/zenodo.25140518](https://doi.org/10.5281/zenodo.25140518) | [hairlosscompare/us-finasteride-minoxidil-combo-prices](https://huggingface.co/datasets/hairlosscompare/us-finasteride-minoxidil-combo-prices) | [founden-bot/us-finasteride-minoxidil-combo-prices](https://github.com/founden-bot/us-finasteride-minoxidil-combo-prices) |
| Hair Transplant Clinic Costs (US/UK/Turkey) | [10.5281/zenodo.25140522](https://doi.org/10.5281/zenodo.25140522) | [hairlosscompare/hair-transplant-prices](https://huggingface.co/datasets/hairlosscompare/hair-transplant-prices) | [founden-bot/hair-transplant-prices](https://github.com/founden-bot/hair-transplant-prices) |
| US Hair-Loss Subscription & Refill Plan Costs | [10.5281/zenodo.25140532](https://doi.org/10.5281/zenodo.25140532) | [hairlosscompare/hair-loss-plan-costs](https://huggingface.co/datasets/hairlosscompare/hair-loss-plan-costs) | [founden-bot/hair-loss-plan-costs](https://github.com/founden-bot/hair-loss-plan-costs) |
| US Hair-Loss Diagnostic Blood Tests | [10.5281/zenodo.25140536](https://doi.org/10.5281/zenodo.25140536) | [hairlosscompare/hair-loss-blood-tests](https://huggingface.co/datasets/hairlosscompare/hair-loss-blood-tests) | [founden-bot/hair-loss-blood-tests](https://github.com/founden-bot/hair-loss-blood-tests) |
| US Women's Hair-Loss Telehealth Prices | [10.5281/zenodo.25140538](https://doi.org/10.5281/zenodo.25140538) | [hairlosscompare/womens-hair-loss-prices](https://huggingface.co/datasets/hairlosscompare/womens-hair-loss-prices) | [founden-bot/womens-hair-loss-prices](https://github.com/founden-bot/womens-hair-loss-prices) |
| US Dutasteride & Spironolactone Prices | [10.5281/zenodo.25140563](https://doi.org/10.5281/zenodo.25140563) | [hairlosscompare/us-dutasteride-spironolactone-prices](https://huggingface.co/datasets/hairlosscompare/us-dutasteride-spironolactone-prices) | [founden-bot/us-dutasteride-spironolactone-prices](https://github.com/founden-bot/us-dutasteride-spironolactone-prices) |
| US Compounded Hair-Loss Cash Prices | [10.5281/zenodo.25140577](https://doi.org/10.5281/zenodo.25140577) | [hairlosscompare/us-compounded-hair-loss-prices](https://huggingface.co/datasets/hairlosscompare/us-compounded-hair-loss-prices) | [founden-bot/us-compounded-hair-loss-prices](https://github.com/founden-bot/us-compounded-hair-loss-prices) |
| 2027 Hair-Loss Annual Cash-Cost Benchmark | [10.5281/zenodo.25140598](https://doi.org/10.5281/zenodo.25140598) | [hairlosscompare/2027-hair-loss-annual-cost-benchmark](https://huggingface.co/datasets/hairlosscompare/2027-hair-loss-annual-cost-benchmark) | [founden-bot/2027-hair-loss-annual-cost-benchmark](https://github.com/founden-bot/2027-hair-loss-annual-cost-benchmark) |
