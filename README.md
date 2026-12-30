# Saudi Real Estate Open Data (بيانات العقار المفتوحة)

<p align="center">
  <a href="https://rega.gov.sa"><img src="assets/logos/rega-logo.png" height="50" alt="REGA - Real Estate General Authority (الهيئة العامة للعقار)"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://moj.gov.sa"><img src="assets/logos/moj-logo.png" height="50" alt="MOJ - Ministry of Justice (وزارة العدل)"></a>
</p>

[![License: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Data: KSA Open Data License](https://img.shields.io/badge/data-KSA%20Open%20Data%20License-green.svg)](LICENSE-DATA.md)
[![Last Updated](https://img.shields.io/badge/data%20updated-2026--12--30-orange.svg)](CHANGELOG.md)

🌐 [النسخة العربية](README-AR.md)

Consolidated open data from Saudi Arabia's **Ministry of Justice (MOJ; وزارة العدل)**, **Real Estate General Authority (REGA; الهيئة العامة للعقار)**, **KAPSARC**, **GASTAT**, **CMA** and **SAMA (Saudi Central Bank)**, covering **15.7 million** rows across **1,174 CSV files**. Sale records run from 2020 to September 2026.

Saudi real estate data is scattered across multiple government portals, published in inconsistent formats with Arabic-only headers and undocumented schema changes. This project consolidates it into one place with clean documentation, a self-describing metadata registry, quality audits, and initial analysis — making it usable for researchers, analysts, investors, and developers.

This is an experiment in progress. I'm exploring what use cases, correlations, and insights this data can support. If you find it useful or have ideas, I'd like to hear about it.

**Keywords:** Saudi Arabia real estate data, Saudi property market, MOJ transactions, REGA indicators, Saudi housing data, Riyadh property prices, Saudi rental data, Ejar, open data Saudi Arabia, بيانات عقارية سعودية, سوق العقار السعودي

---

## Table of Contents

- [Data Summary](#data-summary)
- [Quick Context — How Saudi RE Data Works](#quick-context--how-saudi-re-data-works)
- [Sample Charts](#sample-charts)
- [Repository Structure](#repository-structure)
- [Documentation Guide](#documentation-guide)
- [Known Limitations](#known-limitations)
- [Analysis Ideas](#analysis-ideas)
- [Data Access Patterns](#data-access-patterns)
- [Data Sources & Update Cadence](#data-sources--update-cadence)
- [How We Handle Changes at the Source](#how-we-handle-changes-at-the-source)
- [Legal Status](#legal-status)
- [Related Resources](#related-resources)
- [Stay Updated](#stay-updated)
- [Contributing](#contributing)

---

## Data Summary

| Source | Category | Files | Rows | Period | Description |
|--------|----------|-------|------|--------|-------------|
| **MOJ** | Sales transactions | 27 | 1,504,700 | 2020 – Q3 2026 | Individual sale records: price, area, location, classification, reference number |
| **MOJ** | RE operations (35 types) | 247 | 9,732,000 | 2024 – Q3 2026 | Mortgages, seizures, transfers, real-estate POAs, enforcement, grants, compensation, deed updates, mergers, divisions |
| **MOJ** | Monthly files | 87 | 2,791,000 | 2023 – Oct 2026 | Monthly operation counts, POAs issued and annulled (`moj/monthly/`) |
| **MOJ** | Market indices | 13 | 16,200 | 2018–2021 | Historical price indices by region, city, district |
| **MOJ** | POA (non-RE) | 38 | 1,127,000 | 2024–2026 | Power-of-attorney datasets outside the real-estate taxonomy: courts, banks, vehicles and others (`moj/poa-other/`) |
| **REGA** | Sales indicators | 81 | 22,100 | 2024 – Q1 2026 | Aggregate sales by region: avg/min/max price per m², deed counts (`rega/quarterlies/sales/`) |
| **REGA** | Rental indicators | 65 | 96,500 | 2025 – Q1 2026 | Rental market by district for all 13 administrative regions (`rega/quarterlies/rental/`) |
| **REGA** | Monthly bulletin series | 1 | 877 | Jan – Nov 2026 | Sales, rental, brokerage and advertising indicators read from the monthly bulletins (`rega/bulletins/`) |
| **REGA** | Other | 15 | 52,700 | 2019–2025 | Earlier rental files, gender registration stats, consolidated quarterly report |
| **REGA** | Charts | 8 | — | 2024–2025 | Infographic visualizations |
| **KAPSARC** | RE price indices | 4 | 2,867 | 2014–2024 | National + regional RE price index (2014=100 and 2023=100 base years) |
| **KAPSARC** | Construction | 1 | 449 | 2014–2024 | Construction cost index by sector and section |
| **KAPSARC** | Open Data Portal datasets | 11 | 31,300 | 1987–2026 | Housing conditions, household income & expenditure, construction cost series, REPI refreshes — `kapsarc/ods/` (Public Domain) |
| **CMA** | Statistical bulletins + register | 133 | 4,600 | 2007–2026 | 7 CMA statistical bulletins, 2024 statistical appendix, institutions under CMA supervision, fund tables (`cma/`) |
| **GASTAT** | Consumer prices, monthly | 1 | 190,600 | 2013 – Nov 2026 | National and regional CPI (2023=100). National housing rents from 2013, regional rents from August 2025 (`gastat/GASTAT-CPI-Monthly-2023base/`) |
| **GASTAT** | Other | 32 | 21,900 | 2014–2025 | Real estate price index, 2022 census housing tables, earlier CPI tables |
| **SAMA** | Finance & mortgage tables | 10 | 1,200 | 2009–2025 | Bank RE loans, new mortgages by type, finance company exposure, REDF lending, CPI housing |
| **SAMA** | Full monthly bulletins | 408 | 110,500 | Feb, Aug, Sep, Oct 2026 editions | Every sheet of the bulletin as CSV, 102 per edition |
| | **Total** | **1,174 CSVs** | **~15,700,000** | | Not counting `data/` |

### Key Numbers

- **1.50 million** sale transactions (2020 – Q3 2026) across all 13 Saudi regions
- **SAR 1,469.6 billion** (~$392B USD) total transaction value over 2020–2025
- **86% residential**, 10% commercial, 4% agricultural, <0.1% industrial
- **Riyadh Region** leads: 33% of all transactions, 53% of total value over 2020 – Q3 2026. Riyadh city is almost absent from the 2026 files (see [Known Limitations](#known-limitations), point 13)
- **Top 5 cities:** Riyadh (334K deals), Jeddah (180K), Buraydah (65K), Madinah (58K), Makkah (58K)
- **35 transaction categories** beyond sales: mortgages, seizures, property divisions, POAs, enforcement (3 sub-types), grants, compensation, ownership rates, monthly aggregates, and more

---

> **These numbers were corrected in December 2026.** Earlier versions left out all of 2023 Q1 (44,091 deals), because that file names its columns differently. The 2025 Q2 file itself was wrong from 9 April 2026. See [How We Handle Changes at the Source](#how-we-handle-changes-at-the-source).

## Quick Context — How Saudi RE Data Works

Saudi Arabia has two main entities publishing real estate data:

**MOJ** registers all property transactions through notary offices (كتابات العدل). Every sale, mortgage, seizure, transfer, and deed change goes through MOJ. This is **transaction-level data** — individual records with exact prices, areas, dates, and reference numbers. It's the richest source.

**REGA** regulates the market and publishes **aggregate indicators** — average prices per m², transaction counts, and rental metrics by region and quarter. Less granular than MOJ, but includes rental data and property-type breakdowns that MOJ doesn't have.

**KAPSARC** (King Abdullah Petroleum Studies and Research Center) publishes **real estate price indices** from GASTAT data — national and regional, quarterly, going back to 2014. Also construction cost indices and building permits. Free API, no auth needed.

**SAMA** (Saudi Central Bank) publishes the **Monthly Statistical Bulletin** — an XLSX workbook of about 100 sheets with bank mortgage data, new residential mortgages by type (houses/apartments/land), finance company RE exposure, REDF lending, and the CPI housing component. Quarterly data going back to 2009.

**Ministry of Municipal, Rural Affairs and Housing (MOMAH; وزارة الشؤون البلدية والقروية والإسكان)** administers zoning, the White Land Tax (رسوم الأراضي البيضاء), and housing policy. Not a direct data source in this repo, but relevant context for regulatory overlay analysis. **Etimad** (the government procurement portal) publishes construction and RE tenders — tracked by the monitor for market supply signals.

MOJ and REGA data is published through the [Saudi National Open Data Portal](https://open.data.gov.sa). KAPSARC data via [data.kapsarc.org](https://data.kapsarc.org). SAMA data via [sama.gov.sa](https://www.sama.gov.sa). See the [Glossary](GLOSSARY.md) for definitions of all Arabic terms.

### MOJ vs REGA — What Each Provides

| Aspect | MOJ | REGA |
|--------|-----|------|
| **Data level** | Individual transactions | Aggregate indicators |
| **Has exact price per deal** | Yes | No (avg/min/max per m²) |
| **Has exact area per deal** | Yes | No (totals per group) |
| **Has reference numbers** | Yes | No |
| **Has rental data** | No | Yes (all 13 regions) |
| **Has property type (land/villa/apartment)** | Only 2023 Q1-Q3 | Yes (in indicator files) |
| **Date range** | 2020 – Q3 2026 (sales), 2024 – Q3 2026 (operations) | 2024 – Q1 2026 (sales), 2019 – Q1 2026 (rental) |
| **Regional coverage** | All 13 regions | 6 regions (sales), 13 (rental) |

---

## Sample Charts

Generated from the [analysis notebooks](notebooks/) using the MOJ sales data. The charts were not regenerated for the December 2026 release: they stop at 2025 and do not include its corrections, so 2023 and 2025 can differ from the numbers above.

### Transaction Volume (2020–2025)
![Transaction Volume](notebooks/chart_transaction_volume.png)
*Quarterly transaction count showing the 2023 dip and 2024 recovery*

### Annual Deal Value
![Annual Value](notebooks/chart_annual_value.png)
*Total transaction value in Billions SAR by year*

### Price per m² Trends by Region
![Price per m²](notebooks/chart_price_per_m2.png)
*Median price per square meter for top 4 regions over time*

### Property Classification
![Classification](notebooks/chart_classification.png)
*Distribution of transactions by property classification (residential/commercial/agricultural)*

### Regional Breakdown
![Regional Breakdown](notebooks/chart_regional_breakdown.png)
*Quarterly transactions by top 5 regions*

### Region × Year Heatmap
![Region Year](notebooks/chart_region_year_heatmap.png)
*Annual transaction volume for top 10 regions*

See [notebooks/](notebooks/) for the full code and analysis.

---

## Repository Structure

```
├── moj/                              # Ministry of Justice data
│   ├── sales/                        # 27 quarterly sales files + 13 historical index files (2018–2026)
│   ├── real-estate/                  # 247 files across 35 operation categories (2024–2026)
│   ├── monthly/                      # 87 monthly files (operation counts + POAs, 2023–2026)
│   └── poa-other/                    # 38 power-of-attorney files outside real estate
├── rega/                             # Real Estate General Authority data
│   ├── quarterlies/                  # Regional quarterly sales + rental indicators
│   ├── bulletins/                    # Monthly bulletin series + source PDFs
│   ├── charts/                       # 8 infographic visualizations
│   ├── complementary/                # Supplementary rental data
│   ├── Open-Data-Toolkit-EN.pdf      # REGA open data methodology guide
│   ├── User-Manual-AR.pdf            # REGA portal user manual (Arabic)
│   └── User-Manual-EN.pdf            # REGA portal user manual (English)
├── kapsarc/                          # KAPSARC open data (data.kapsarc.org)
│   ├── KAPSARC-RE-Price-Index-*.csv  # National RE price index (2014=100 and 2023=100)
│   ├── KAPSARC-RE-Index-Regions-*.csv # Regional RE price index
│   └── KAPSARC-Construction-Cost-Index.csv # Construction cost index by sector
├── sama/                             # Saudi Central Bank (SAMA)
│   ├── SAMA-Monthly-Bulletin-*/      # Full monthly bulletin, one CSV per sheet
│   └── SAMA-Table-*.csv             # Parsed RE sheets: mortgage loans (12e/12f),
│                                     #   finance company RE exposure (2-1/2-3/2-4/2-7),
│                                     #   REDF lending (4-2/4-3), CPI housing (8-1)
├── data/
│   ├── region_mapping.csv            # 33 region spelling variants → 13 canonical names
│   ├── schema.json                   # Compact schema per category (for AI tools)
│   ├── registry.json                 # Full metadata catalog as JSON
│   ├── registry_files.csv            # Metadata for every CSV (from registry)
│   ├── registry_fields.csv           # Field catalog: types, nulls, min/max, samples
│   └── registry_enums.csv            # Enum values for categorical fields
├── docs/                             # Research, audits, and deep-dives (see below)
├── scripts/
│   ├── build_registry.py             # Metadata registry builder
│   ├── validate_release.py           # Release check
│   └── convert_xlsx_to_csv.py        # XLSX to CSV conversion
├── notebooks/                        # Sample analyses with charts
│   ├── 01-transaction-trends.ipynb   # Volume, regional, annual value charts
│   └── 02-market-indicators.ipynb    # Price/m², classification, heatmap
├── GLOSSARY.md                       # Arabic RE terms → English definitions
├── CHANGELOG.md                      # Data update history
├── LICENSE                           # MIT (scripts & tools)
├── LICENSE-DATA.md                   # KSA Open Data License & attribution
└── DISCLAIMER.md                     # Not official, not investment advice
```

> **Clone size:** ~910 MB (data-heavy repo). For faster clone: `git clone --depth 1 https://github.com/civillizard/Saudi-Real-Estate-Data.git`

---

## Documentation Guide

This repo includes extensive research and audit documentation. Here's what each file covers and why it matters:

### Core Reference

| Document | Summary | Why it matters |
|----------|---------|---------------|
| [**GLOSSARY.md**](GLOSSARY.md) | 50+ Arabic real estate terms with English translations, grouped by category: entities, property types, transaction types, classifications, regulatory terms | Start here if you're new to Saudi RE terminology |
| [**docs/DATA_DICTIONARY.md**](docs/DATA_DICTIONARY.md) | Complete field catalog: 41 canonical fields mapped from Arabic, all 26 categories with schemas, enum values with translations, formatting notes | The definitive reference for understanding what each column means across all files |
| [**docs/MOJ-DATA.md**](docs/MOJ-DATA.md) | Complete MOJ data documentation: API endpoints for downloading, schema for all 18+ operation categories, transactions broken down by region/year/city, data quality notes | The definitive reference for working with MOJ data |
| [**data/region_mapping.csv**](data/region_mapping.csv) | Maps all 33 known Arabic spelling variants to 13 canonical region names (Arabic + English) | Essential for any cross-file aggregation — apply before grouping |

### Data Quality Audits

| Document | Question it answers | Key finding |
|----------|-------------------|-------------|
| [**docs/SURVEY_REPORT.md**](docs/SURVEY_REPORT.md) (4,127 lines) | What's in each of the 159 CSV files? | File-by-file scan: encoding, row/column counts, header analysis, type inference, formatting quirks for every CSV |
| [**docs/AUDIT_REPORT.txt**](docs/AUDIT_REPORT.txt) | Is the REGA data complete? | Rental: 100% (all 13 regions). Sales: only 6/13 regions have indicator data. 70 quarter-region combos still missing |
| [**docs/ASSET_TYPE_AUDIT.md**](docs/ASSET_TYPE_AUDIT.md) | Can we tell land from buildings? | Only via `نوع العقار` in 2023 Q1-Q3 sales + REGA indicators. The `تصنيف العقار` column only gives sector (residential/commercial), not property type |
| [**docs/REFERENCE_NUMBER_AUDIT.md**](docs/REFERENCE_NUMBER_AUDIT.md) | Can reference numbers link assets across categories? | No. Zero cross-category overlap across 1.55M records. Two separate numbering pools (27M–32M for notary, 14M–17M for enforcement). Dead end for lifecycle tracking |
| [**docs/PROPERTY_IDENTITY_AUDIT.md**](docs/PROPERTY_IDENTITY_AUDIT.md) | Do Property Identity files bridge transactions? | No. They're digital service registration logs with constant region/city values — not a property registry |

### Research & Ideas

| Document | What it contains |
|----------|-----------------|
| [**docs/ANALYSIS_IDEAS.md**](docs/ANALYSIS_IDEAS.md) | 44 analysis ideas scored by feasibility, uniqueness, and commercial potential. Covers market dynamics, regulatory impact, rental-vs-sale, distressed assets, and more |
| [**docs/API_RESEARCH.md**](docs/API_RESEARCH.md) | 13 Saudi RE-related APIs rated HIGH/MEDIUM/LOW: Wathq Deeds (property-level lookup), National Address (geocoding), KAPSARC (price indices), SAMA (mortgage stats), Etimad (procurement tenders) |
| [**docs/WHITE_LAND_TAX_RESEARCH.md**](docs/WHITE_LAND_TAX_RESEARCH.md) | Full regulatory timeline of the White Land Tax: 2015 law, 2025 overhaul (0–10% tiered zones), Riyadh Tier 1 neighborhoods, vacant building fees (coming May 2026) |

### Tools

| Tool | Purpose |
|------|---------|
| [**scripts/build_registry.py**](scripts/build_registry.py) | Scans every `.csv` + `.csv.gz` in the repo and builds the data registry: 5 CSV files + 2 JSON files + a (gitignored) SQLite DB. Consumer-facing docs in [`data/REGISTRY.md`](data/REGISTRY.md). Format details + decompression instructions for `.csv.gz` there too. |
| [**scripts/validate_release.py**](scripts/validate_release.py) | Audits the release state — flags unaccepted file formats, large uncompressed CSVs, missing READMEs in `/data/`, and stale registry CSVs. Run before publishing or rely on the CI gate ([`.github/workflows/registry-check.yml`](.github/workflows/registry-check.yml)). |

---

## Known Limitations

We've audited the data thoroughly and documented what it **can't** do — so you don't have to discover the same dead ends:

1. **No property lifecycle tracking.** Reference numbers are per-transaction, not per-property. You can't follow a property from purchase → mortgage → seizure → sale. ([Details](docs/REFERENCE_NUMBER_AUDIT.md))

2. **No land vs. building distinction** except in 2023 Q1–Q3 and REGA aggregates. The standard `تصنيف العقار` (property classification) column only tells you residential/commercial/agricultural — not whether it's a plot of land or a built villa. ([Details](docs/ASSET_TYPE_AUDIT.md))

3. **Property Identity files are service logs**, not a property registry bridge. Despite the promising name, they contain constant region/city values and no deed or parcel numbers. ([Details](docs/PROPERTY_IDENTITY_AUDIT.md))

4. **33 region name variants** — the same region appears with different Arabic spellings across files. Use [`data/region_mapping.csv`](data/region_mapping.csv) to normalize before aggregation.

5. **Date format inconsistency** — most files use `YYYY/MM/DD`, some 2024 monthly files use `M/D/YYYY`. Dual Gregorian + Hijri dating in most files.

6. **Comma-formatted numbers** — price and area fields use comma thousands separators (`1,800,000`). Remove commas before numeric operations.

7. **REGA sales coverage gaps** — only 6 of 13 regions have REGA sales indicator data. 7 regions (Asir, Qassim, Al Jouf, Northern Borders, Najran, Tabuk, Jazan) have zero REGA sales files. MOJ data covers all 13 regions.

8. **2023 Q1 has a different layout** — 13 columns instead of 10, with other column names (the price column is `السعر بالريال السعودي`, the date is `M/D/YYYY`). Code written for the standard names (`تاريخ الصفقة ميلادي`, `السعر`) loses the whole quarter without an error. Earlier versions of this README did that and reported 140K deals for 2023; the right number is **183,788**. 2023 is still the lowest full year since 2020, down from 281,883 in 2021.

9. **~~MOJ Transfers Q2/Q3 row count anomaly~~** — *Resolved Apr 9, 2026.* The portal originally uploaded Q2/Q3 as ~93 KB stubs (~800 rows). They were silently replaced with full data (23–28 MB, matching Q1's scale). The corrected files are now in this repo.

10. **Enforcement Sale schema change** — Q1 has 6 columns (includes Hijri date `تاريخ القرارهجري`), while Q2–Q4 have 5 columns (Hijri date dropped). Account for this when merging across quarters.

11. **Blank rows inside two seizure files** — `MOJ-Seizure-2025-Q3-Part1.csv.gz` ends with 174,047 empty rows and `MOJ-Seizure-2026-Q1-Part1.csv.gz` with 158,283. They come from the portal and we keep the files as published. Drop empty rows before you count. The row counts in this README leave them out.

12. **Known gaps** — MOJ POAs issued are missing for June to September 2023 and Property Identity for 2025 Q2: the portal lists these datasets but no longer serves the files. `MOJ-Transfer-Will-No-Ownership-2026-Q2.csv` is empty, because the portal's file for it holds other data (see [below](#how-we-handle-changes-at-the-source)). The same type has not been published for 2026 Q3.

13. **Riyadh city has left the MOJ sales files.** REGA and MOJ announced on 19 May 2026 that property transactions in Riyadh city run only through the Real Estate Registry (السجل العقاري). Other cities are to follow. Riyadh city deals in these files: 15,626 in 2025 Q1, 4,828 in 2025 Q4, 2,889 in 2026 Q1, 1,676 in 2026 Q2 and 1 in 2026 Q3. **Do not read a national or Riyadh trend from these files without this.** We have no deal-level source for the Registry.

14. **Two MOJ series stored under two names, and five files removed.** Until 30 December 2026 five files here had a title that did not match the content: `MOJ-Ownership-Men-2025-Q1` to `Q3` held the women's figures (same content as `MOJ-Ownership-Rate-Women`), `MOJ-RE-Operations-2025-Q1.csv` was the Grant-Alternative file and `MOJ-RE-Operations-2025-Q3.csv` was the Compensation file. We removed them; the correctly named files stay. MOJ published these files under the wrong titles. The men's owner counts and rates are in `MOJ-Ownership-Rate-Men`. Two series are stored under two names: Enforcement-Sale and Enforcement-Sell-Property for 2025, and `real-estate/MOJ-RE-Operations-YYYY-MNN` and `monthly/MOJ-Monthly-Operations-YYYY-MM`. Count each once. The file and row counts in this README include both copies.

---

## Analysis Ideas

We've brainstormed [44 analysis ideas](docs/ANALYSIS_IDEAS.md). Highlights with the highest potential:

| Idea | Feasibility | Uniqueness | Commercial Value |
|------|-------------|------------|-----------------|
| **Price per m² by district** (2020→2025) | Medium | High — nobody publishes district-level trends | High — developers, investors, banks |
| **Emerging cities** — low base, high growth | High | High — no public ranking exists | High — early-mover advantage |
| **Regulatory impact** — White Land Tax vs. transaction volumes | Medium | High — district-level overlay | High — policy analysis |
| **Seizure pipeline** — aggregate seizure → release → enforcement trends | High | High | Medium — distressed asset investors |
| **Rental yield estimation** — REGA rents ÷ MOJ sale prices | Medium | High | High — yield-seeking investors |
| **Seasonal patterns** — quarter-over-quarter with Ramadan/Hajj adjustment | High | Medium | Medium — timing guidance |
| **Deal size trends** — are lots shrinking? Units smaller? | High | High | Medium — market structure |

Full list with data requirements, challenges, and workarounds: [docs/ANALYSIS_IDEAS.md](docs/ANALYSIS_IDEAS.md)

---

## Data Access Patterns

### Direct CSV Access

```python
import pandas as pd
from pathlib import Path

# Load all MOJ sales
frames = []
# "*.csv*" also matches the .csv.gz files (2020 Q4, 2021 Q1)
for f in sorted(Path("moj/sales").glob("MOJ-Sales-*.csv*")):
    df = pd.read_csv(f)
    # 2023 Q1 uses other column names (one has a space at the end)
    df = df.rename(columns={
        "السعر بالريال السعودي": "السعر",
        "المساحة ": "المساحة",
        "التاريخ": "تاريخ الصفقة ميلادي",
        "رقم مرجعي": "الرقم المرجعي للصفقة",
    })
    frames.append(df)
sales = pd.concat(frames, ignore_index=True)

# Clean price column (remove comma thousands separators)
sales['السعر'] = sales['السعر'].astype(str).str.replace(',', '').astype(float)
sales['المساحة'] = sales['المساحة'].astype(str).str.replace(',', '').astype(float)
```

### Region Normalization

Apply the mapping before any cross-file aggregation:

```python
mapping = pd.read_csv("data/region_mapping.csv")
variant_to_canonical = dict(zip(mapping['variant'], mapping['canonical_en']))
sales['region_en'] = sales['المنطقة'].map(variant_to_canonical)
```

### Registry Queries

The metadata registry catalogs every CSV's schema, field types, enum values, and sample rows. CSV exports are available in `data/registry_*.csv` for use without SQLite — see the [Data Dictionary](docs/DATA_DICTIONARY.md) for field definitions and enum translations.

```bash
# Rebuild the registry after adding new data
python3 scripts/build_registry.py

# What files have price data?
sqlite3 registry.db "SELECT f.filename, fi.canonical_name
  FROM files f JOIN fields fi ON f.id = fi.file_id
  WHERE fi.canonical_name = 'price';"

# What property classifications exist?
sqlite3 registry.db "SELECT ev.value, sum(ev.count)
  FROM enum_values ev JOIN fields f ON ev.field_id = f.id
  WHERE f.canonical_name = 'property_classification'
  GROUP BY ev.value ORDER BY sum(ev.count) DESC;"

# List all canonical field names
sqlite3 registry.db "SELECT DISTINCT canonical_name FROM fields
  WHERE canonical_name IS NOT NULL ORDER BY canonical_name;"
```

---

## Data Sources & Update Cadence

| Source | Portal | Frequency | Detection |
|--------|--------|-----------|-----------|
| MOJ Sales & Operations | [open.data.gov.sa](https://open.data.gov.sa) | Quarterly (~2–4 weeks after quarter end) | Automated daily monitor |
| REGA Sales Indicators | [open.data.gov.sa](https://open.data.gov.sa) | Quarterly, per region | Automated daily monitor |
| REGA Rental Indicators | [rentalrei.rega.gov.sa](https://rentalrei.rega.gov.sa) | Irregular (typically annual) | Automated daily monitor |
| KAPSARC RE Indices | [data.kapsarc.org](https://data.kapsarc.org) | Quarterly (GASTAT source) | API metadata hash check |
| SAMA Mortgage & Finance | [sama.gov.sa](https://www.sama.gov.sa/en-US/EconomicReports/) | Monthly bulletin (~2 month lag) | Page change detection |
| Etimad Construction Tenders | [tenders.etimad.sa](https://tenders.etimad.sa) | Continuous (new tenders daily) | Record count tracking |
| MOJ News (SharePoint API) | [moj.gov.sa](https://www.moj.gov.sa) | As published | Hash change detection |
| NHC News (Drupal API) | [nhc.sa](https://nhc.sa) | As published | Hash change detection |

We check the sources every day for new files and for changes to files that are already here. The collection code is not part of this repository.

All data was obtained from public, unauthenticated government APIs and portal downloads. No API keys, credentials, or special access were required. The download URL pattern is predictable (`/odp-public/{ORG_ID}/{DATASET_ID}/v{N}/{RESOURCE_NAME}.csv`), so when the resources API returned empty responses for some datasets, we reconstructed the URLs from working sibling datasets in the same category. This recovered 4 of 5 broken files — the technique and results are documented in [docs/MOJ-DATA.md](docs/MOJ-DATA.md#recovery-of-missing-files).

Updates to this repository are tagged by date (e.g., `v2026-03-24`). See [CHANGELOG.md](CHANGELOG.md) for the full history.

---

## How We Handle Changes at the Source

Government portals change files after they publish them: a corrected file replaces the old one, a series moves, or a file is uploaded under the wrong title. In 2026 we found that some of these changes had not reached this repository, and that one update in April had replaced a good file with a wrong one. This is what we do now.

| What changed at the source | What we do now | Effect here |
|---|---|---|
| **The MOJ portal puts a corrected file at a new address (`/v2/`)** and the old address keeps the old file | We read the address from the portal's own listing. A replaced file is held for review and does not overwrite ours on its own. Limit: a correction that keeps the same file ID and the same size is not seen | 3 enforcement files for 2026 Q1 corrected |
| **A file holds another period or another dataset than its title says** | Every MOJ file is checked before we accept it: do the dates match the period in the name, and is the content the same as another file? A file that fails is held back | Sales 2025 Q2 and Release-Seizure 2025 Q2 corrected. The 2026 Q2 "will transfers" upload holds canceled POAs and was not adopted. The 2026 Q2 sales came as a file under the "endowment transfers" title and are stored here as sales |
| **The same content published under two names** | We compare the content after unzipping, not the file name | 2 duplicate files removed. Older pairs are still here (Known Limitations, point 14) |
| **MOJ writes part numbers in words** ("الجزء الثاني") instead of digits | Both forms are read | Seizure 2026 Q3 is complete here: `MOJ-Seizure-2026-Q3.csv.gz` is part 1 and `-Part2` is part 2 |
| **Riyadh city transactions moved to the Real Estate Registry** (REGA and MOJ notice, 19 May 2026) | We publish the MOJ files as they are and state the gap | Riyadh city falls to 1 deal in 2026 Q3 (Known Limitations, point 13) |
| **SAMA uploads a corrected bulletin under the same title** | We compare the modified date as well as the title, and replace only the sheets that changed | The October 2026 bulletin here is the corrected version of 1 December |
| **REGA revises the previous month in its next bulletin** | The newest published value is kept. A bulletin section that fails its cross-checks is left out | `rega_bulletin_timeseries.csv` covers January to November 2026 |
| **REGA's regional quarterly files stop at 2026 Q1** on the portal (checked 30 December 2026) | We follow the monthly bulletins until the quarterly files return. The two are not the same measure, so do not join them into one series | No Q2 or Q3 2026 files in `rega/quarterlies/` |
| **GASTAT publishes the CPI with base 2023=100**, one workbook per month | The 16 monthly editions are merged into one table with one value per item, region and month. All-items indices start in 2013, regional indices by category start in August 2025 | `gastat/GASTAT-CPI-Monthly-2023base/` |

If you used this repository before December 2026, check whether you used one of the [corrected files](docs/release-notes-v2026-12-30.md#corrections).

---

## Legal Status

The MOJ and REGA CSV files are **unmodified government open data**. SAMA, CMA and GASTAT publish Excel workbooks, which we convert to CSV without changing values, and the REGA bulletin series is read from PDF bulletins. All of it is published under the [KSA Open Data License](https://open.data.gov.sa/en/pages/policies/license).

**Summary:**
- **Redistribution:** Allowed with attribution
- **Derivative works:** Allowed — *"freedom in distributing, producing, and transforming works regarding datasets, as well as building upon them"*
- **Commercial use:** Not explicitly prohibited (no NC clause)
- **Attribution:** Required — cite MOJ / REGA as the data source
- **Modification caveat:** MOJ requires their raw data to be *"preserved without modification."* Raw CSVs in this repo are unmodified. Analyses and derived works are clearly labeled as ours, not government data.

See [LICENSE-DATA.md](LICENSE-DATA.md) for full details including exact policy quotes, attribution requirements, and the raw-vs-derived distinction.

Scripts and tools: [MIT License](LICENSE). Not investment advice: [DISCLAIMER.md](DISCLAIMER.md).

---

## Related Resources

### Government Portals
- [Saudi National Open Data Portal](https://open.data.gov.sa) — primary data source for MOJ and REGA
- [REGA Rental Indicators Portal](https://rentalrei.rega.gov.sa) — rental market API (Ejar data)
- [MOJ Open Data](https://www.moj.gov.sa/ar/opendata/Pages/reports.aspx) — MOJ data catalog
- [White Land Tax Portal](https://idlelands.momah.gov.sa) — vacant land zone maps and regulations
- [Saudi National Data Bank](https://data.gov.sa) — CKAN-based portal with 11K+ government datasets

### APIs for Enrichment
- [Wathq Developer Portal](https://developer.wathq.sa) — paid API for deed-level property lookups
- [National Address API](https://api.address.gov.sa) — free geocoding for Saudi addresses
- [KAPSARC Data Portal](https://data.kapsarc.org) — real estate price index timeseries (free)
- [SAMA Open Data](https://www.sama.gov.sa/en-us/EconomicReports/) — central bank mortgage and lending statistics

Full API research with 13 sources rated by relevance: [docs/API_RESEARCH.md](docs/API_RESEARCH.md)

---

## For AI Agents & Automated Tools

This repository is structured for automated consumption:

- **`data/region_mapping.csv`** — machine-readable region normalization table
- **`data/schema.json`** — compact schema for each category: fields, types, enums, date formats (80 KB, ideal for AI tools)
- **`data/registry.json`** — full metadata catalog as JSON: every file, every field, sample values (478 KB)
- **`data/registry_files.csv`**, **`data/registry_fields.csv`**, **`data/registry_enums.csv`** — same metadata as CSV ([documentation](docs/DATA_DICTIONARY.md#csv-exports))
- **`registry.db`** — same metadata as SQLite (rebuild with `python3 scripts/build_registry.py`)
- **`rega/datasets.json`** — REGA dataset catalog in JSON format
- **`GLOSSARY.md`** — structured Arabic↔English term mapping
- **All CSVs** use UTF-8 encoding (most with BOM), comma delimiters, CRLF line endings

### Structured Data Summary (for LLM context)

```
Dataset: Saudi Real Estate Open Data
Coverage: 2020 to 2026 Q3 (sales), 13 administrative regions
Sources: MOJ, REGA, KAPSARC, GASTAT, CMA, SAMA
Records: ~15,700,000 rows across 1,174 CSV files
Categories: Sales (1.50M), 35 real-estate operation types (9.73M),
  monthly operations and POAs (2.79M), non-real-estate POAs (1.13M)
Formats: CSV (UTF-8-BOM, comma-delimited), SQLite registry, JSON catalog
Language: Arabic headers with English canonical mappings in registry
License: KSA Open Data License (redistribution + derivatives allowed with attribution)
Update frequency: Quarterly (MOJ/REGA sales), monthly (MOJ operations)
Known gaps: No property-level IDs, land/building type only in 2023 Q1-Q3,
  33 region spelling variants (mapping file provided),
  2023 Q1 sales use other column names, some large files are .csv.gz
```

---

## Stay Updated

New data is published quarterly by MOJ and REGA. This repo tracks it with automated monitoring.

- **Watch this repo** — click **Watch → Custom → Releases** (top right) to get notified when new data is added
- **Discussions** — join the [Announcements](https://github.com/civillizard/Saudi-Real-Estate-Data/discussions) for update summaries
- **Changelog** — see [CHANGELOG.md](CHANGELOG.md) for a full history of data additions

---

## Contributing

If you spot data quality issues, have analysis ideas, or want to contribute notebooks — issues and pull requests are welcome.

Possible contributions:
- Additional analysis notebooks (rental trends, mortgage patterns, regional deep-dives)
- Data cleaning scripts (region normalization, date parsing, price formatting)
- Visualizations and dashboards
- Translations of documentation to Arabic
- Integration with external APIs (KAPSARC price indices, National Address geocoding)

## Author & Contact

**Mamdoh AlOqiel** — Riyadh, Saudi Arabia

- **Email:** [mao@6ra3.com](mailto:mao@6ra3.com)
- **Issues & feedback:** [GitHub Issues](https://github.com/civillizard/Saudi-Real-Estate-Data/issues)
- **Contributions:** Pull requests welcome — open an issue first to discuss bigger changes

Open to collaboration on Saudi real estate data analysis, government open data projects, and market research.
