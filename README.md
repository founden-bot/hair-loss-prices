---

## Jan 2, 2027 US Refill-Shock & Clinic Switcher Benchmark (`v2027.01.02`)

- **Interactive Clinic Switcher (127 verified plans, 21 US clinics, 110 non-lock-in):** [hairlosscompare.com/switch-or-upgrade-hair-loss-plan](https://hairlosscompare.com/switch-or-upgrade-hair-loss-plan?utm_source=github&utm_medium=readme&utm_campaign=jan2027_rx_refill_offsite)
- **Standalone Interactive Calculator (GitHub Pages):** [jan2-2027-us-rx-refill-switcher.html](https://founden-bot.github.io/2027-hair-loss-annual-cost-benchmark/jan2-2027-us-rx-refill-switcher.html) · **Hugging Face Space:** [jan2-2027-us-rx-refill-switcher.html](https://hairlosscompare-us-hair-loss-prices.static.hf.space/jan2-2027-us-rx-refill-switcher.html)
- **Verified Jan 2 Benchmarks:** Oral Finasteride 1 mg from $16.00/mo (Ro $192/yr; Strut Health $49/90d flat, no lock-in; Hims $264/yr or $78/3mo; Ro 3-mo jumps $21 → $60/3mo) · Oral Minoxidil from $12.00/mo (Wisp women $36/3mo; Happy Head $202/yr; Ro doubles $144 → $288/yr on renewal) · Dutasteride from $45.00/mo (DoctorAdam $135/3mo; RxSpan MD $59/mo; Happy Head jumps $49 → $201/3mo = 4.1×).
- **Direct Pages:** [Finasteride Prices](https://hairlosscompare.com/prices/finasteride?utm_source=github&utm_medium=readme&utm_campaign=jan2027_rx_refill_offsite) · [Minoxidil Prices](https://hairlosscompare.com/prices/minoxidil?utm_source=github&utm_medium=readme&utm_campaign=jan2027_rx_refill_offsite) · [Dutasteride Prices](https://hairlosscompare.com/prices/dutasteride?utm_source=github&utm_medium=readme&utm_campaign=jan2027_rx_refill_offsite) · [Billing Terms](https://hairlosscompare.com/providers/billing?utm_source=github&utm_medium=readme&utm_campaign=jan2027_rx_refill_offsite) · [Release v2027.01.02](https://github.com/founden-bot/hair-loss-prices/releases/tag/v2027.01.02)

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
- laser-cap
- lllt
- red-light-therapy
- fda-510k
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
- config_name: oral_vs_topical_2027
  data_files:
  - split: train
    path: oral-vs-topical-2027-cash-prices.csv
- config_name: annual_costs_2027
  data_files:
  - split: train
    path: 2027-annual-costs.csv
- config_name: blood_tests
  data_files:
  - split: train
    path: hair-loss-blood-tests.csv
- config_name: uk_telehealth_2027
  data_files:
  - split: train
    path: uk-hair-loss-telehealth-prices-2027.csv
- config_name: laser_devices
  data_files:
  - split: train
    path: hair-loss-devices.csv
- config_name: deals_price_check_2027
  data_files:
  - split: train
    path: hair-loss-deals-price-check-2027.csv
- config_name: dermatologist_costs_2027
  data_files:
  - split: train
    path: dermatologist-hair-loss-costs.csv
---

# US hair loss treatment prices online

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/founden-bot/hair-loss-prices/blob/main/2027-us-finasteride-minoxidil-dutasteride-cash-pay-calculator.ipynb) **Interactive 2027 US Finasteride, Oral Minoxidil & Dutasteride Cash-Pay Calculator** (pulls live CSV pricing & 12-month first-charge vs. refill totals).
- **2027 US Oral Minoxidil, Dutasteride & 2-in-1 Combo Cash-Pay Benchmark (HTML + FAQPage JSON-LD):** [founden-bot.github.io/hair-loss-prices/2027-us-oral-minoxidil-dutasteride-prices.html](https://founden-bot.github.io/hair-loss-prices/2027-us-oral-minoxidil-dutasteride-prices.html) · [Zenodo Archival PDF + 288-Row CSV (DOI 10.5281/zenodo.25901695)](https://doi.org/10.5281/zenodo.25901695)

What US online clinics, pharmacies and stores charge for hair-loss treatment, one row per price: finasteride, minoxidil (topical and oral), finasteride and minoxidil formulas, dutasteride and spironolactone, at Hims, Keeps, Ro, Hers, Happy Head, Strut Health, Maximus, Lemonaid, Oak, RedBox Rx, Mark Cuban Cost Plus Drugs and others.

Every row is the provider's own price in its own words, read on the provider's own page (`source_url`) on the day in `checked_on`, by [HairLossCompare](https://hairlosscompare.com), a US price comparison site for hair-loss treatment. This file is a dated snapshot. The current file is always at [hairlosscompare.com/data](https://hairlosscompare.com/data), where it is rebuilt from the same records as every price on the site.

## US cash prices for January 2027

- [Ro finasteride](https://hairlosscompare.com/ro-finasteride-review?utm_source=github&utm_medium=referral&utm_campaign=jan1_2027_cash_pay&utm_content=finasteride). About $21 for the first three months, then $60 every three months. That comes to about $201 in year one or $192 if you prepay for a year.
- [Ro oral minoxidil](https://hairlosscompare.com/ro-oral-minoxidil-review?utm_source=github&utm_medium=referral&utm_campaign=jan1_2027_cash_pay&utm_content=oral_minoxidil). The annual plan is about $144 for the first year and $288 at renewal. [Compare women’s plans](https://hairlosscompare.com/prices/for-women?utm_source=github&utm_medium=referral&utm_campaign=jan1_2027_cash_pay&utm_content=women), including Wisp at $36 every three months.
- [Oral dutasteride](https://hairlosscompare.com/cheapest/dutasteride?utm_source=github&utm_medium=referral&utm_campaign=jan1_2027_cash_pay&utm_content=dutasteride). Maximus lists $34.99 a month on a three-month plan. Strut Health lists $39 for a 30-day supply.
- [Ferritin testing](https://hairlosscompare.com/blood-tests/ferritin-iron?utm_source=github&utm_medium=referral&utm_campaign=jan1_2027_cash_pay&utm_content=ferritin). A single Ulta Lab Tests order costs $35.90 including collection, or $31.31 with HLC20 if accepted. [Compare panels](https://hairlosscompare.com/blood-tests/hair-loss-panel?utm_source=github&utm_medium=referral&utm_campaign=jan1_2027_cash_pay&utm_content=panels) separately from medication.
- [Dermatologist visits without insurance](https://hairlosscompare.com/dermatologist-cost-for-hair-loss?utm_source=github&utm_medium=referral&utm_campaign=jan1_2027_cash_pay&utm_content=dermatologist). Across 18 US dermatology practices that print self-pay rates (`dermatologist-hair-loss-costs.csv`), a first visit is $95 to $400 ($200 median), follow-ups are $65 to $300 ($150 median), and skin biopsies are $120 to $175 plus $100 to $200 pathology. Online dermatologist visits start at $59, and [2027 HSA & FSA limits](https://hairlosscompare.com/prices/hsa-fsa-2027?utm_source=github&utm_medium=referral&utm_campaign=jan1_2027_cash_pay&utm_content=hsa_fsa_2027) are $4,500 self / $9,000 family HSA and $3,500 Health FSA.

Ro estimates come from its monthly rates and the supply bought each time. The checkout schedule can change the charge. Each file gives the date each price was checked. Prescriptions require clinician approval. Ulta is unavailable in NY, NJ, RI and WY.

Some of the links are from our partners. We might earn a commission if you click one.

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

`hair-loss-plan-costs.csv` answers what a plan costs after the first order, one row per plan a provider sells: `first_charge_usd`, `refill_charge_usd` and `refill_every` (a subscription bills again, sometimes before the supply runs out), and `total_usd` for `total_period` (12 months of supply, or 360 days where a provider counts days: the first charge plus the whole refills needed). A total is left empty where the provider does not state a charge it needs; a charge worked out from a published monthly rate is marked `estimated` in `first_charge_basis`, `refill_basis` and `total_basis`. `provider_words` is the provider's own wording, `plan_covers` what the price covers and leaves out, `checked_on` the day it was read and `source_url` the page. For example Hims bills $78 every 3 months ($312 over 12 months) beside a one-time 12-month order of $264, and HealthRX bills $67 every 3 months ($268 over 12 months) beside a 12-month order of $240 (read 27 Dec 2026). The same rows answer live through the MCP tool `find_hair_loss_plan_costs` and `https://hairlosscompare.com/api/v1/plan-costs?medication=finasteride`, and are compared plan by plan at [hairlosscompare.com/data#plan-costs](https://hairlosscompare.com/data#plan-costs).

## Compare a local quote for finasteride 1 mg tablets

If you help someone budget for a prescription they have chosen, [open the US worksheet in Excel](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Ffounden-bot.github.io%2Fhair-loss-prices%2Ffinasteride-costs%2Fcompare-a-quote.xlsx%3Fv%3D2). Compare one annual payment with two six-month orders at Happy Head and HealthRX. [Download the worksheet, three reusable replies and a printable card](https://github.com/founden-bot/hair-loss-prices/tree/main/finasteride-costs). The card’s QR code opens the current options on a personal phone without sharing a quote. Examples checked January 1, 2027.

## Hair transplant prices (config `hair_transplants`)

`hair-transplant-prices.csv` holds what US, UK and Turkey hair transplant clinics publish on their own pages (FUE, FUT and DHI, per graft or per package), one row per price: the clinic's own words (`clinic_words`), the amount in its currency and in dollars at the European Central Bank's euro reference rates, the grafts a package covers, what the clinic says its price includes, the day it was read and its page. Where the clinic's own prices say so, `session_2347_grafts_usd_low` and `_high` give what a session of 2,347 grafts costs there, the average first session ISHRS members reported for 2024 (ISHRS 2025 Practice Census). Every clinic with its prices in context: [hairlosscompare.com/hair-transplants](https://hairlosscompare.com/hair-transplants).

## 2027 annual costs and hair-loss blood tests (configs `annual_costs_2027` and `blood_tests`)

- `2027-annual-costs.csv` compiles verified 2027 12-month cash totals across US online hair-loss prescriptions (finasteride, oral and topical minoxidil, finasteride + minoxidil combos, dutasteride, women's formulas), diagnostic blood tests, and FDA-cleared laser caps, with state coverage rules and HSA/FSA eligibility. Live price board: [hairlosscompare.com/prices](https://hairlosscompare.com/prices).
- `hair-loss-blood-tests.csv` lists verified cash prices, biomarkers (ferritin, iron + TIBC, thyroid TSH/T4/T3/TPO, zinc, vitamin D, DHT LC/MS/MS, hormones), collection methods, and HSA/FSA acceptance for online blood panels at Ulta Lab Tests (`HLC20` 20% off), Walk-In Lab, Labcorp OnDemand, Private MD Labs (`HAIRLOSS15` 15% off), Vitals Vault, Everlywell, Home Test Box, and myLAB Box.
- `uk-hair-loss-telehealth-prices-2027.csv` holds GBP cash prices at GPhC- and CQC-regulated UK online clinics and pharmacies, each read on the seller's own page (Hightown Pharmacy, Cured Pharmacy, Courier Pharmacy, Chemist4U, UK Meds, medino, Click Pharmacy, Dr Fox, Oxford Online Pharmacy, Simple Online Pharmacy, The Care Pharmacy, SimplyMeds Online, myChemistPlus, Manual, Voy, Numan, Sons, LloydsPharmacy Online Doctor, Boots Online Doctor, Superdrug Online Doctor) covering generic finasteride 1 mg, off-label oral minoxidil 2.5 mg / 5 mg, off-label dutasteride 0.5 mg, topical combination sprays, 3- and 6-month refills, and the promo codes the sellers' own pages state. Live UK comparison hubs: [hairlosscompare.com/uk](https://hairlosscompare.com/uk), [UK hair-loss blood tests (GBP)](https://hairlosscompare.com/uk/blood-tests), [best laser caps UK](https://hairlosscompare.com/laser-cap-uk), and [female hair loss treatment UK](https://hairlosscompare.com/uk/female-hair-loss).
- `hair-loss-deals-price-check-2027.csv` holds dated same-seller, same-formulation, same-quantity New Year vs December price checks across US hair-loss prescriptions (Happy Head, Alloy), OTC minoxidil packs (MDhair 5% and 2%), FDA-cleared laser devices (Folliq, Luxuel, iRESTORE Elite, Kiierr, HairMax), live US cart promo-code verifications, and missing-baseline disclosures (Surna Health, Rex MD). Interactive checkout comparator and evidence notes: [hairlosscompare.com/hair-loss-deals-price-check](https://hairlosscompare.com/hair-loss-deals-price-check).
- `dermatologist-hair-loss-costs.csv` holds published self-pay dermatologist visit, follow-up, skin biopsy, and pathology fees read across 18 US practices in 12 states ($95 to $400 new-patient visit, $200 median), each quoted verbatim with source URL and read date (`2027-01-01`). Side-by-side first-year out-of-pocket totals (in-person dermatologist + pharmacy vs online dermatologist + pharmacy vs all-in online clinic + blood tests) and 2027 deductible-reset rules: [hairlosscompare.com/dermatologist-cost-for-hair-loss](https://hairlosscompare.com/dermatologist-cost-for-hair-loss).

## Read it live

The same prices answer live, with no key:

- Live price comparison board & AI search: [hairlosscompare.com](https://hairlosscompare.com)
- Full LLM benchmark reference (`/llms-full.txt`): [hairlosscompare.com/llms-full.txt](https://hairlosscompare.com/llms-full.txt)
- Interactive live price browser (Hugging Face Space): [huggingface.co/spaces/hairlosscompare/us-hair-loss-prices](https://huggingface.co/spaces/hairlosscompare/us-hair-loss-prices)
- MCP server for AI assistants: `https://hairlosscompare.com/api/mcp` (streamable HTTP, discovery at `https://hairlosscompare.com/.well-known/mcp/server-card.json`), tools including `calculate_hair_loss_treatment_cost`, `find_hair_loss_prices`, `find_provider_hair_loss_prices`, `list_hair_loss_medications`, `compare_hair_loss_providers`, `find_hair_loss_plan_costs`, `compare_mens_2027_annual_costs`, `find_womens_hair_shedding_options`, `find_hair_transplant_prices`, `find_hair_loss_blood_tests`, `find_hair_loss_devices`, `find_uk_hair_loss_prices`, `find_hair_loss_deals`, `find_hsa_fsa_hair_loss`, and `find_hair_loss_and_ed_pills`.
- Web API: `https://hairlosscompare.com/api/v1/treatment-cost?treatment=finasteride` (or `?who=women`), `https://hairlosscompare.com/api/v1/prices?medication=finasteride`, `https://hairlosscompare.com/api/v1/mens-2027-annual-costs?regimen=all`, `https://hairlosscompare.com/api/v1/womens-shedding?trigger=all`, and `https://hairlosscompare.com/api/v1/devices`, described at `https://hairlosscompare.com/openapi.json`.
- **Interactive Hair-Loss Treatment Cost Calculator (Men & Women):** [hairlosscompare.com/hair-loss-treatment-cost-calculator](https://hairlosscompare.com/hair-loss-treatment-cost-calculator): calculates what every listed US online clinic charges today (first order), at each refill, over the first 3 months, and over 12 months (360 days for 25-day bottles) across finasteride, oral minoxidil, topical finasteride + minoxidil sprays, two-in-one pills, dutasteride, and women's minoxidil/spironolactone/serum plans, plus online dermatologist/doctor visits (Sesame, DrHouse, PlushCare). Live JSON API: `https://hairlosscompare.com/api/v1/treatment-cost`; MCP tool: `calculate_hair_loss_treatment_cost`.
- **Ro reviews and switching medicines:** [Ro finasteride review](https://hairlosscompare.com/ro-finasteride-review), [Ro oral minoxidil review](https://hairlosscompare.com/ro-oral-minoxidil-review), [Ro hair loss products](https://hairlosscompare.com/ro-hair-loss-products) and [switching from finasteride to dutasteride](https://hairlosscompare.com/switching-from-finasteride-to-dutasteride) (the 2014 study by Jung and others, and what FDA's labels say on half-life, PSA tests and blood donation).
- **What a year costs men, first year and after:** [hairlosscompare.com/mens-2027-hair-loss-cost](https://hairlosscompare.com/mens-2027-hair-loss-cost) sets the first year beside every later one for oral minoxidil, topical finasteride with minoxidil and dutasteride at the online clinics, with [local pharmacy prices](https://hairlosscompare.com/finasteride-at-costco-walmart-cvs) beside them. JSON: `https://hairlosscompare.com/api/v1/mens-2027-annual-costs`.
- **Women's Hair Shedding Decision Guide (Postpartum, Perimenopause & GLP-1 Weight Loss):** [hairlosscompare.com/womens-hair-shedding](https://hairlosscompare.com/womens-hair-shedding): side-by-side safety rules, ferritin & thyroid blood panels ([hairlosscompare.com/blood-tests/women](https://hairlosscompare.com/blood-tests/women)), US women's telehealth clinics ([hairlosscompare.com/prices/for-women](https://hairlosscompare.com/prices/for-women)), GLP-1 FDA label rates ([hairlosscompare.com/glp-1-hair-loss](https://hairlosscompare.com/glp-1-hair-loss)), and FDA-cleared laser caps for women ([hairlosscompare.com/laser-cap-for-women](https://hairlosscompare.com/laser-cap-for-women)).
- At-home laser caps & FDA 510(k) device clearances (config `laser_devices`, `hair-loss-devices.csv`): caps, helmets, headbands and combs with diode counts, wavelengths, FDA 510(k) numbers, MAUDE records, guarantees and HSA/FSA wording: live comparison at [hairlosscompare.com/devices](https://hairlosscompare.com/devices), [do laser caps work?](https://hairlosscompare.com/do-laser-caps-work), [FDA-cleared laser caps](https://hairlosscompare.com/fda-cleared-laser-caps), [best laser cap for hair loss](https://hairlosscompare.com/best-laser-cap-for-hair-loss), [laser cap side effects & safety](https://hairlosscompare.com/laser-cap-side-effects), [red light therapy for hair loss](https://hairlosscompare.com/red-light-therapy-for-hair-loss), [laser caps for women](https://hairlosscompare.com/laser-cap-for-women), [laser cap vs minoxidil](https://hairlosscompare.com/laser-cap-vs-minoxidil), [laser cap vs finasteride](https://hairlosscompare.com/laser-cap-vs-finasteride), [laser cap vs PRP](https://hairlosscompare.com/laser-cap-vs-prp), [laser cap vs laser comb](https://hairlosscompare.com/laser-cap-vs-laser-comb), [are laser caps FSA or HSA eligible?](https://hairlosscompare.com/laser-cap-fsa-hsa-eligible), [Kiierr 148 vs 272 vs 302](https://hairlosscompare.com/devices/compare/kiierr-148-vs-272), [iRESTORE Essential vs Pro vs Elite](https://hairlosscompare.com/devices/compare/irestore-essential-vs-professional-vs-elite), [Kiierr promo codes](https://hairlosscompare.com/devices/kiierr/promo-code), [iRESTORE promo codes](https://hairlosscompare.com/devices/irestore/promo-code), [HairMax promo codes](https://hairlosscompare.com/devices/hairmax/promo-code), [best laser caps UK](https://hairlosscompare.com/laser-cap-uk), and FDA 510(k) evidence pages ([does Kiierr work](https://hairlosscompare.com/does-kiierr-work), [does iRESTORE work](https://hairlosscompare.com/does-irestore-work), [does Capillus work](https://hairlosscompare.com/does-capillus-work), [does HairMax work](https://hairlosscompare.com/does-hairmax-work), [does Theradome work](https://hairlosscompare.com/does-theradome-work), [does illumiflow work](https://hairlosscompare.com/does-illumiflow-work), [does CurrentBody work](https://hairlosscompare.com/does-currentbody-work), [does HigherDOSE work](https://hairlosscompare.com/does-higherdose-work), [does REVIAN work](https://hairlosscompare.com/does-revian-work), [does Blueprint laser cap work](https://hairlosscompare.com/does-blueprint-laser-cap-work)).
- OTC, microneedling, protocols & topical formulas: [over-the-counter minoxidil](https://hairlosscompare.com/over-the-counter/minoxidil), [minoxidil foam vs liquid](https://hairlosscompare.com/minoxidil-foam-vs-liquid), [microneedling & derma rollers for hair loss](https://hairlosscompare.com/microneedling-for-hair-loss), [Vegamour vs minoxidil](https://hairlosscompare.com/compare/vegamour-vs-minoxidil), [Vegamour vs Nutrafol](https://hairlosscompare.com/compare/vegamour-vs-nutrafol), [Bryan Johnson hair protocol](https://hairlosscompare.com/bryan-johnson-hair-protocol), [Huberman hair loss protocol](https://hairlosscompare.com/huberman-hair-loss-protocol), [finasteride + minoxidil + ketoconazole spray](https://hairlosscompare.com/finasteride-minoxidil-ketoconazole-spray), [minoxidil with tretinoin](https://hairlosscompare.com/minoxidil-with-tretinoin), [topical spironolactone & minoxidil](https://hairlosscompare.com/topical-spironolactone-and-minoxidil), [dutasteride & minoxidil](https://hairlosscompare.com/dutasteride-and-minoxidil), and [topical melatonin for hair loss](https://hairlosscompare.com/topical-melatonin-for-hair-loss).
- Companion 2027 comparisons & buyer decision guides: [best online hair loss treatment services compared](https://hairlosscompare.com/best-online-hair-loss-treatment), [2027 HSA & FSA eligibility and IRS limits](https://hairlosscompare.com/prices/hsa-fsa-2027), [finasteride after a hair transplant](https://hairlosscompare.com/finasteride-after-hair-transplant), [finasteride and minoxidil together](https://hairlosscompare.com/finasteride-and-minoxidil-together), [UK online hair-loss clinics compared (GBP)](https://hairlosscompare.com/uk), [UK hair-loss blood tests (GBP)](https://hairlosscompare.com/uk/blood-tests), [female hair loss treatment UK](https://hairlosscompare.com/uk/female-hair-loss), [cheapest finasteride online UK](https://hairlosscompare.com/uk/finasteride-price), [Manual vs Numan (UK)](https://hairlosscompare.com/uk/manual-vs-numan), [Manual vs Sons (UK)](https://hairlosscompare.com/uk/manual-vs-sons), [Boots vs LloydsPharmacy vs Oxford Online Pharmacy (UK)](https://hairlosscompare.com/uk/boots-vs-lloyds-vs-oxford-online-pharmacy), [online dermatologist visit costs for hair loss (7 services)](https://hairlosscompare.com/online-dermatologist-hair-loss), [every provider's billing and refills compared](https://hairlosscompare.com/providers/billing), [90-day hair-loss refill costs: first order vs renewals (2027)](https://hairlosscompare.com/blog/90-day-hair-loss-refill-cost-first-order-vs-renewal-prices-2027), [best online oral minoxidil clinics shortlist (2027)](https://hairlosscompare.com/blog/best-online-oral-minoxidil-clinics-2027-cost-refill-shortlist), [best online dutasteride clinics shortlist (2027)](https://hairlosscompare.com/blog/best-online-dutasteride-clinics-2027-cost-refill-shortlist), [best FDA-cleared laser caps shortlist (2027)](https://hairlosscompare.com/blog/best-fda-cleared-laser-caps-hair-growth-2027-cost-shortlist), [best hair-loss blood test panels shortlist (2027)](https://hairlosscompare.com/blog/best-hair-loss-blood-test-panels-2027-walk-in-lab-private-md-labs-vitals-vault), [hair-loss telehealth & laser-cap promo codes (Jan 2027)](https://hairlosscompare.com/blog/hair-loss-telehealth-promo-codes-january-2027-real-discounts), [cheapest online finasteride prescription (2027)](https://hairlosscompare.com/blog/cheapest-online-finasteride-prescription-2027-cost-comparison), [oral vs topical minoxidil (2027)](https://hairlosscompare.com/blog/oral-vs-topical-minoxidil-2027-cost-efficacy-prescription-guide), [dutasteride vs finasteride (2027)](https://hairlosscompare.com/blog/dutasteride-vs-finasteride-2027-cost-online-prescription-guide), [dutasteride vs spironolactone for female hair loss (2027)](https://hairlosscompare.com/blog/dutasteride-vs-spironolactone-female-hair-loss-2027-guide), [Keeps vs Locklab vs Hims (2027)](https://hairlosscompare.com/blog/keeps-vs-locklab-vs-hims-2027-chew-pill-subscription-cost), [Ozempic, Wegovy, Mounjaro & Zepbound hair loss (2027)](https://hairlosscompare.com/blog/glp-1-ozempic-wegovy-mounjaro-hair-loss-treatment-cost-2027), [biotin, saw palmetto & pumpkin seed oil vs prescription hair-loss treatment (2027)](https://hairlosscompare.com/blog/biotin-saw-palmetto-pumpkin-seed-oil-vs-rx-hair-loss-2027), [finasteride + minoxidil combos: sprays vs chews vs pills (2027)](https://hairlosscompare.com/blog/finasteride-minoxidil-combo-sprays-vs-chews-vs-pills-2027), [how to switch or cancel a hair-loss subscription (2027)](https://hairlosscompare.com/blog/how-to-switch-or-cancel-hair-loss-subscriptions-save-money-2027), and [hair transplant (Turkey vs US) vs telehealth meds 5-year cost (2027)](https://hairlosscompare.com/blog/hair-transplant-turkey-vs-us-vs-telehealth-meds-5-year-cost-2027).

## 2027 Public Data Briefs (Zenodo DOIs)

- Telehealth Billing, Renewal & Cancellation Index: [10.5281/zenodo.25146289](https://doi.org/10.5281/zenodo.25146289)
- Oral vs. Topical Minoxidil Cash Price & Safety Brief: [10.5281/zenodo.25146291](https://doi.org/10.5281/zenodo.25146291)
- GLP-1 Hair Loss FDA Label & Diagnostic Cost Brief: [10.5281/zenodo.25146293](https://doi.org/10.5281/zenodo.25146293)
- OTC Hair Supplements vs. Prescription Cost Brief: [10.5281/zenodo.25146298](https://doi.org/10.5281/zenodo.25146298)
- Hair Transplant (Turkey vs. US vs. UK) & 5-Year Meds TCO Benchmark: [10.5281/zenodo.25146302](https://doi.org/10.5281/zenodo.25146302)
- HSA/FSA Hair-Loss Eligibility & Clinic Policy Index: [10.5281/zenodo.25146304](https://doi.org/10.5281/zenodo.25146304)


## Where to start

- **Official MCP Server:** `https://hairlosscompare.com/api/mcp` (`com.hairlosscompare/hair-loss-prices`, read-only tools covering the 12-month hair-loss treatment cost calculator, US & UK clinics, 2027 US men's 12-month renewal switching math, women's hair shedding options, dual hair-loss and ED pills, laser and LED devices with their FDA 510(k) records, blood panels, HSA/FSA rules, plan refills, verified reader promo codes and transplants; SEP-1649 card at `https://hairlosscompare.com/.well-known/mcp/server-card.json` and repo at [founden-bot/hairlosscompare-mcp](https://github.com/founden-bot/hairlosscompare-mcp)).
- **Top US telehealth clinic comparisons:** [Hims vs Ro](https://hairlosscompare.com/hims-vs-ro), [HealthRX prices](https://hairlosscompare.com/providers/healthrx), [Ro prices](https://hairlosscompare.com/providers/ro), [Happy Head prices](https://hairlosscompare.com/providers/happy-head), [MyDrHank vs Ro](https://hairlosscompare.com/providers/compare/mydrhank-vs-ro), and [all clinic billing & refills side by side](https://hairlosscompare.com/providers/billing).
- **Clinics that treat women:** [every online clinic that sells women hair-loss treatment](https://hairlosscompare.com/prices/for-women), with each one's own price.
- **Diagnostic blood tests & 2027 HSA/FSA:** Standalone DHT LC/MS/MS, ferritin, thyroid (TSH, Free T4, Free T3) and hormone panels on [hairlosscompare.com/blood-tests](https://hairlosscompare.com/blood-tests) (including Private MD Labs 15% reader discount code `HAIRLOSS15` across 46 US states) and 2027 IRS HSA/FSA limits ($4,500 self HSA / $3,500 Health FSA) at [hairlosscompare.com/prices/hsa-fsa-2027](https://hairlosscompare.com/prices/hsa-fsa-2027).
- **UK GPhC clinics & UK blood panels:** [hairlosscompare.com/uk](https://hairlosscompare.com/uk) (including Click Pharmacy UK, Dr Fox, Oxford Online Pharmacy, Manual and Numan in GBP) and [hairlosscompare.com/uk/blood-tests](https://hairlosscompare.com/uk/blood-tests).

## Licence and citation

CC BY 4.0: reuse it, commercially too, naming HairLossCompare as the source with a link to https://hairlosscompare.com/data.

> HairLossCompare. US hair loss treatment prices online. https://hairlosscompare.com/data. Licensed under CC BY 4.0.

Dated snapshots with a DOI are archived on Zenodo: [10.5281/zenodo.24548073](https://doi.org/10.5281/zenodo.24548073) always resolves to the newest one.

Not medical advice. Every medicine here needs a prescription except over-the-counter minoxidil, and a compounded formula is not FDA-approved.

## 2027 US & UK Live Clinic Comparisons, Exclusive Codes & Embeddable Tables

Live comparisons and script-free embeddable tables maintained by [HairLossCompare.com](https://hairlosscompare.com):

- **US Telehealth Clinic Comparisons & 2027 No-Membership-Fee Plans:** [2027 Men's 12-Month Renewal Costs](https://hairlosscompare.com/mens-2027-hair-loss-cost) · [12-Month Cost Calculator](https://hairlosscompare.com/hair-loss-treatment-cost-calculator) · [Clinics With No Membership Fee](https://hairlosscompare.com/prices/no-membership-fee) · [Gimme Care (50 States, $0 Fee)](https://hairlosscompare.com/providers/gimme-care) · [Hims vs Ro](https://hairlosscompare.com/hims-vs-ro) · [Oral Minoxidil vs Topical Finasteride](https://hairlosscompare.com/oral-minoxidil-vs-topical-finasteride) · [Switching Finasteride to Dutasteride](https://hairlosscompare.com/switching-from-finasteride-to-dutasteride) · [HealthRX](https://hairlosscompare.com/providers/healthrx) · [Happy Head](https://hairlosscompare.com/providers/happy-head) · [Precios en Español (EE. UU.)](https://hairlosscompare.com/es)
- **US Women's Shedding, Postpartum, Perimenopause, GLP-1 & Spironolactone:** [Women's Hair Shedding Hub](https://hairlosscompare.com/womens-hair-shedding) · [All Women's Hair-Loss Clinics](https://hairlosscompare.com/prices/for-women) · [Spironolactone Prices](https://hairlosscompare.com/prices/spironolactone) · [Oral Minoxidil & Spironolactone](https://hairlosscompare.com/oral-minoxidil-and-spironolactone) · [GLP-1 Hair Loss](https://hairlosscompare.com/glp-1-hair-loss) · [Women's Blood Tests](https://hairlosscompare.com/blood-tests/women) · [Women's FDA-Cleared Laser Caps](https://hairlosscompare.com/laser-cap-for-women)
- **Visual 2027 Price-Gap Charts (CC BY 4.0 PNGs & RSS):** [17 Live 1000×1500 PNG Charts](https://hairlosscompare.com/data#visual-charts) · RSS image feed `https://hairlosscompare.com/pin/feed.xml`
- **US Hair-Loss Blood Panels & Laser Caps:** [Blood Tests Hub](https://hairlosscompare.com/blood-tests) ([Ferritin & Iron](https://hairlosscompare.com/blood-tests/ferritin-iron) · [Thyroid](https://hairlosscompare.com/blood-tests/thyroid) · [DHT & Hormones](https://hairlosscompare.com/blood-tests/dht-hormone) · [Complete Panels](https://hairlosscompare.com/blood-tests/hair-loss-panel); `HLC20` 20% off Ulta Lab Tests, `HAIRLOSS15` 15% off Private MD Labs) · [All Laser Caps](https://hairlosscompare.com/devices) · [Do Laser Caps Work?](https://hairlosscompare.com/do-laser-caps-work) · [FDA-Cleared Laser Caps](https://hairlosscompare.com/fda-cleared-laser-caps) · [Best Laser Cap](https://hairlosscompare.com/best-laser-cap-for-hair-loss) · [2027 HSA & FSA Guide](https://hairlosscompare.com/prices/hsa-fsa-2027)
- **OTC Minoxidil & At-Home Microneedling:** [OTC Minoxidil](https://hairlosscompare.com/over-the-counter/minoxidil) · [Minoxidil Foam vs Liquid](https://hairlosscompare.com/minoxidil-foam-vs-liquid) · [Microneedling & Derma Rollers](https://hairlosscompare.com/microneedling-for-hair-loss)
- **UK GPhC Clinics & Blood Tests (GBP):** [All UK Clinics](https://hairlosscompare.com/uk) (Dr Fox, Oxford Online Pharmacy, Manual, Numan, Sons, Boots, Lloyds, Click Pharmacy UK) · [UK Blood Tests](https://hairlosscompare.com/uk/blood-tests) (`HAIRLOSSCOMPARE` for 10% off London Health Company) · [UK Laser Caps](https://hairlosscompare.com/laser-cap-uk)
- **Verified Deals & Reader Codes:** [All Deals](https://hairlosscompare.com/prices/deals) (`HAIRLOSSCOMPARE25` $25 off Luxuel Laser Cap 272; `HAIRLOSSCOMPARE10` 10% off Folliq caps; `HLC20` 20% off Ulta Lab Tests; `hairlosscompare50` $50 off Vital Step; `HAIRLOSS15` 15% off Private MD Labs; `HAIRLOSSCOMPARE` 10% off London Health Company UK)
- **Live Embeddable Price Tables (CC BY 4.0 iframes):** `https://hairlosscompare.com/embed/finasteride`, `https://hairlosscompare.com/embed/uk`, `https://hairlosscompare.com/embed/blood-tests` ([Embed docs](https://hairlosscompare.com/data#embed))
- **Remote MCP Server (no auth):** `https://hairlosscompare.com/api/mcp` · **Interactive 2027 Web Guide:** https://founden-bot.github.io/2027-hair-loss-annual-cost-benchmark/
