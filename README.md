# 2026 FranchisorMap US Franchise FDD & SBA Loan Dataset

- **Publisher:** FranchisorMap (https://franchisormap.com)
- **Author:** Amos Weiskopf (amos@franchisormap.com)
- **Release Date:** 2026-12-07
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Canonical Reference:** https://franchisormap.com/studies

## Overview

This open public-record dataset compiles structured disclosures from official US state Franchise Disclosure Document (FDD) filings (2022 to 2026) paired with matched federal SBA 7(a) and 504 FOIA franchise loan outcomes across **1,989 US franchise systems** (`4,280` canonical FDD filings, `35,217` matched SBA loans, `1,965` charge-offs, and `282,238` geocoded US outlets aggregated at city/state/ZIP level).

Zero personal franchisee contact data (names, phone numbers, emails, or street addresses) is collected or published.

## Included Files

| File | Rows | Description |
| --- | ---: | --- |
| `brands_2026_full.csv` | 1,989 | Full US franchise brand ledger: Item 20 outlets and 3Y turnover, Item 5/6/7 fees and investment ranges, Item 19 disclosure flag, Item 21 audited equity and net income, going-concern and state fee-escrow flags, SBA loan counts and charge-off rates, editorial Filing Risk Score, and official state filing URLs. |
| `going_concern_2026.csv` | 22 | Every indexed US franchise system whose Item 21 audited financial statements carry an auditor going-concern emphasis paragraph. |
| `state_fee_escrow_orders_2026.csv` | 318 | All US franchise brands subject to state-mandated fee deferral, escrow/impound, or surety bond conditions in registration-state addenda. |
| `opening_target_hit_rate_2026.csv` | 758 | Multi-year Say vs Do execution comparing prior-year Item 20 Table 5 projected franchised openings against next-year Item 20 Table 3 actual openings (median 68.2% hit rate). |
| `sba_charge_off_leaders_2026.csv` | 512 | Historical federal SBA 7(a) and 504 franchise loan cohorts for every US brand with 10 or more matched FOIA loans. |
| `private_equity_rollups_2026.csv` | 142 | Ownership map and combined SBA/FDD performance across 15 major private equity and public multi-brand franchise rollup platforms. |

## Attribution & Legal Notice

Please cite as: **Weiskopf, A. (2026). 2026 FranchisorMap FDD & SBA Index: US Franchise Disclosure Document & SBA Loan Dataset. FranchisorMap (https://franchisormap.com).**

Compiled strictly from official US state franchise registries and public federal SBA FOIA datasets. Editorial Risk Scores are opinions derived from disclosed filings, not legal, tax, or financial advice. Item 19 disclosures are historical figures, not earnings projections. FranchisorMap is not a franchise broker, seller, or lender.

## December 2026 Study Additions

- `sba_bank_lending_2026.csv` - SBA 7(a) & 504 Franchise Bank Lending League Table across 1,751 US banks and 35,217 loans ($21.05B gross approvals, top 10 banks hold 36.3%): https://franchisormap.com/studies/sba-bank-lending-2026
- `item_8_supply_chain_2026.csv` - FDD Item 8 Supply-Chain Revenue & Vendor Rebate Study across 726 filings (323 brands with quantified supply-chain revenue share alongside headline Item 6 royalties): https://franchisormap.com/studies/item-8-supply-chain-2026

## Commercial Buyer & Lender Ranking Hubs

- SBA Franchise Directory Certified Brands (870 systems): https://franchisormap.com/rankings/sba-directory-certified
- Zero SBA Loan Charge-Off Brands (159 systems with 10+ loans): https://franchisormap.com/rankings/zero-sba-charge-offs
- Food & Beverage Under $250K: https://franchisormap.com/rankings/food-under-250k
- Home & Commercial Services Under $250K: https://franchisormap.com/rankings/home-services-under-250k
- Fitness & Wellness Under $500K: https://franchisormap.com/rankings/fitness-under-500k
- Item 19 Disclosed Under $250K: https://franchisormap.com/rankings/item-19-under-250k

## Public APIs, SQL Sandbox & Remote MCP Server

- **Remote MCP Server (Streamable HTTP, zero auth):** `https://franchisormap.com/mcp` (6 read-only tools covering FDD brand search, SBA lender bankability, Item 8 rebates, and 5D ZIP territory fit)
- **Public Read-Only SQL Sandbox:** https://franchisormap.com/sql
- **Zero-Retention FDD PDF X-Ray:** https://franchisormap.com/xray
- **SBA Franchise Bankability Screener (870 certified brands):** https://franchisormap.com/sba-bankability
- **JSON & Markdown Brand Dossiers (CORS `*`):** `https://franchisormap.com/brand/{slug}.json` and `https://franchisormap.com/brand/{slug}.md`
- **Zenodo Academic Archive (`v2026.12.2`):** https://doi.org/10.5281/zenodo.25311210

## Mirrors & Entity Links

- **Hugging Face Dataset (CC BY 4.0):** https://huggingface.co/datasets/amoswskpf/us-franchise-fdd-sba-dataset
- **Kaggle Dataset (Version 2):** https://www.kaggle.com/datasets/weiskopf/2026-us-franchise-fdd-and-sba-loan-dataset
- **Zenodo Permanent DOI (v2026.12.2):** https://doi.org/10.5281/zenodo.25311210
- **Figshare Permanent DOI:** https://doi.org/10.6084/m9.figshare.35363914
- **Wikidata Entity:** https://www.wikidata.org/wiki/Q142572672
- **Crunchbase Profile:** https://www.crunchbase.com/organization/franchisormap

## Interactive Tools & Embed APIs

- **Franchise Cost & 5-Year Fee Comparator (2026 11-Sector FDD Study):** https://franchisormap.com/tools/franchise-cost-comparison/
- **4-Brand Comparator Standalone Iframe Embed (`frame-ancestors *`):** https://franchisormap.com/embed/tools/franchise-cost-comparison
- **1,989-Brand Cost & Fee Study CSV / JSON (CC BY 4.0):** https://franchisormap.com/tools/franchise-cost-comparison/data.csv and https://franchisormap.com/tools/franchise-cost-comparison/data.json
- **SBA Franchise Loan Default & Risk Calculator:** https://franchisormap.com/tools/sba-default-calculator/
- **SBA Calculator Standalone Iframe Embed (`frame-ancestors *`):** https://franchisormap.com/embed/tools/sba-default-calculator
- **Open Calculator JSON Feed (CC BY 4.0):** https://franchisormap.com/api/v1/tools/sba-default-calculator.json
- **Buyer FDD Pass, Lender Pro & PE Data Feed:** https://franchisormap.com/pricing
