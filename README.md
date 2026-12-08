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
