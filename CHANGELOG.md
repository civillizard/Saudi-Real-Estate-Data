# Changelog

<p align="center">
  <a href="https://rega.gov.sa"><img src="assets/logos/rega-logo.png" height="50" alt="REGA - Real Estate General Authority (الهيئة العامة للعقار)"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://moj.gov.sa"><img src="assets/logos/moj-logo.png" height="50" alt="MOJ - Ministry of Justice (وزارة العدل)"></a>
</p>

All notable updates to this dataset are documented here.

Format: date-based versions. Each entry lists new data added, corrections, and documentation changes.

---

## 2026-12-30 (second update) — Five mis-titled MOJ files removed

- **Removed** from `moj/real-estate/`: `MOJ-Ownership-Men-2025-Q1.csv`, `-Q2.csv` and `-Q3.csv` (they held the women's figures), `MOJ-RE-Operations-2025-Q1.csv` (the Grant-Alternative file) and `MOJ-RE-Operations-2025-Q3.csv` (the Compensation file). MOJ published them under the wrong titles.
- **No data is lost:** each one was byte for byte the same as a correctly named file that stays: `MOJ-Ownership-Rate-Women-2025-Q1` to `Q3`, `MOJ-Grant-Alternative-2025-Q1` and `MOJ-Compensation-2025-Q3`.
- The files are still in release `v2026-12-30`, which was made before this change.

## 2026-12-30 — Corrected MOJ files · MOJ 2026 Q3 · SAMA Aug to Oct 2026 · GASTAT monthly CPI

Full details: [docs/release-notes-v2026-12-30.md](docs/release-notes-v2026-12-30.md)

### Corrections

- **`moj/sales/MOJ-Sales-2025-Q2.csv`** held 2024 Q2 deals since the 9 April 2026 update, which this changelog called a "minor correction". It is now the right file: 42,518 deals (was 47,518).
- **`moj/real-estate/MOJ-Release-Seizure-2025-Q2.csv.gz`** held seizure records since the same update. Now 145,647 release records (was 240,655).
- **Three `MOJ-Enforcement-*-2026-Q1.csv` files** held 2025 Q4. Replaced with the corrected files from MOJ.
- **Removed two duplicates:** `MOJ-Seizure-2025-Q3.csv.gz` (same as Part1) and `MOJ-RE-Operations-2025-Q2.csv.gz` (same as Transfers 2025 Q2).
- **README numbers:** 2023 has 183,788 deals, not 139,697, and the 2020–2025 value is SAR 1,469.6 billion, not 1,426.8. The 2023 Q1 file had been left out.
- **Riyadh city:** the MOJ sales files hold almost no Riyadh city deals in 2026 (1 in Q3), after the move to the Real Estate Registry. See the release notes.

### Data

- **MOJ, 43 new files (3,349,418 rows):** 31 real-estate files for 2026 Q3, sales for 2026 Q2 and Q3, monthly files for August to October 2026, and POAs issued for January, February, March and May 2023.
- **SAMA:** full monthly bulletins of August, September and October 2026 (102 sheets each). October is SAMA's corrected version of 1 December.
- **GASTAT:** `gastat/GASTAT-CPI-Monthly-2023base/`, monthly CPI 2013 to November 2026, national and regional, with housing rents.
- **REGA:** `rega_bulletin_timeseries.csv` now covers January to November 2026 (877 rows, was 113) and has two new columns.

### How we follow the sources

- Corrected files at a new portal address are found, and held for review before they replace anything.
- MOJ files are checked for dates that match their name and for content that repeats another file.
- See "How We Handle Changes at the Source" in the README.

## 2026-09-14 — MOJ through July 2026 · REGA Q1-2026 rental · KAPSARC ODS datasets · CMA statistical bulletins

### Data

- **MOJ — 75 new files (2,984,000 rows):**
  - `moj/real-estate/` — 64 files: the 2026 Q1 + Q2 real-estate
    operation datasets (seizure / release, transfers, deed updates,
    registrations, property identity, POA real-estate + white-land
    fee, and the rest of the 36-type taxonomy). 2,907,145 rows; files
    above 10 MB are gzip-compressed (`.csv.gz`).
  - `moj/monthly/` — 10 files: POA issued / annulled monthly
    aggregates March–July 2026 (44,298 rows).
  - `moj/sales/MOJ-Sales-2026-Q1.csv` — 32,587 individual sale records,
    the first 2026 quarter of the transaction series.
- **REGA — 16 new quarterly indicator files:**
  - `rega/quarterlies/rental/` — the full **Q1 2026** rental set for
    all 13 regions (20,146 district-level rows).
  - `rega/quarterlies/sales/` — Eastern Province Q4 2025, Jazan Q1 and
    Q2 2025 (previously missing from the series).
- **KAPSARC — new `kapsarc/ods/` directory (11 datasets, ~31,300 rows,
  Public Domain):** the KAPSARC Open Data Portal series behind the
  existing `kapsarc/` indices, refreshed as of 2026-09-14 — real estate
  price indices (2014 and 2023 bases, national + regional), construction
  cost indices (by sector, by section, national series), household
  environment statistics, household income & consumption expenditure
  survey, housing electricity consumption by season/region, and the
  1987–2019 municipal building-permit series (also in
  `data/permits/csv/permits_historical.csv.gz`).
- **CMA — new `cma/` collections (131 files, ~9,300 lines / ~4,600 data rows):** the seven
  CMA statistical bulletins (securities offerings, equities, sukuk &
  bonds, mutual funds incl. the REIT tier, CMIs, corporate governance,
  fintech), the 2024 statistical appendix, and the register of
  institutions under CMA supervision. CSV sheets as published by CMA
  (bilingual headers), gzip-compressed. The two `cma/portal/` tables
  are unchanged.

### Corrections

- Removed `gastat/REPI-2023-Q4.csv` — the file was mislabeled; its
  content is a SWCC (water) series, not the GASTAT real-estate price
  index. The REPI series continues in `gastat/REPI-2024-Q4.csv` … `REPI-2025-Q3.csv`.

### Infrastructure

- Registry artifacts (`data/registry_*.csv`, `registry.json`,
  `schema.json`) rebuilt for the new files; `scripts/build_registry.py`
  and `scripts/validate_release.py` updated (deterministic ordering,
  `.jsonl` no longer accepted as a data format).
- `docs/` — four reference docs refreshed (analysis ideas, API research,
  open-data API notes, Saudi Open Data Portal guide).

## 2026-05-23 — REGA Q1-Q4 2025 quarterlies + CMA funds tier + SAMA Table 12d

### Data

- **REGA — 99 new quarterly indicator files** under a new
  `rega/quarterlies/` subdirectory:
  - `rega/quarterlies/rental/` — 52 rental-indicator files covering
    all 13 regions × 4 quarters of 2025. District-level (الحي)
    granularity with average rent + average rent per sqm.
  - `rega/quarterlies/sales/` — 78 sales-transaction-indicator files
    (31 existing files relocated from `rega/` root, plus 47 new
    covering 2024–Q1 2026). Adds Q4 2025 quarterly results for all
    regions and the first Q1 2026 reads.
  - Sourced via the Saudi Open Data Portal API; full enumeration of
    REGA's 148 published datasets identified 99 not previously in
    this release.
  - 4 portal stubs (zero-row files for EP Q3 2025, EP Q4 2025,
    Madinah Q2 2024, "the EP Q 2024") were excluded — the public
    repo already carries populated versions of three of those
    datasets and clobbering them would have dropped 965 rows.

- **CMA — new `cma/portal/` directory** (first appearance of Capital
  Market Authority data in this release):
  - `Table7-NumberOfPublicFunds-byType-2007-2024.csv` — annual count
    of public funds by type. The REITs column traces the sector's
    introduction: 0 (2007–2015) → 1 (2016) → 20 (2024).
  - `Table20-PublicFundsAUM-byType-2013H1-2021Q2.csv` — AUM by fund
    type, semi-annual then quarterly. CMA stopped publishing this
    series to its open-data portal in Q3 2021; later AUM data
    requires Tadawul direct.

- **SAMA — `sama/SAMA-Table-12d.csv`** (Bank Credit Classified by
  Economic Activity, monthly 2018→2025). Promoted to the top-level
  `sama/` tier alongside the existing 12e and 12f tables. Bilingual
  AR/EN, 18 economic sectors with an explicit "Real Estate
  Activities" column.

### Infrastructure

- `scripts/build_registry.py`: expanded SAMA-Table-12[ef] match to
  12[def] for 12d; added two CMA classification rules
  (`public_funds_count` and `public_funds_aum`).

- Registry rebuilt: 605 files indexed (was 503; +102 = 99 REGA +
  2 CMA + 1 SAMA Table 12d).

### Notes

- Existing public files at `rega/` root that match the
  `Rental-indicators-for-cities-*` pattern (13 cumulative
  city-level rental files) were left in place; only the quarterly
  sales series was relocated under `rega/quarterlies/`.

---

## 2026-05-22 — Saudi Building Permits Dataset (first release)

### Data
- **New `data/permits/` directory** — first release of the consolidated
  Saudi building permits dataset. Supply-side counterpart to the
  existing transaction data in `rega/`.
- **`data/permits/csv/`** — 6 gzip-compressed CSVs (17 MB compressed,
  ~192 MB plain):
  - `permits_raw.csv.gz` — 191,063 per-permit records (1971–2026)
    from 14 amana publishers + KAPSARC
  - `permits_aggregate.csv.gz` — 16,591 quarterly/annual rollups
    (2014–2025)
  - `permits_historical.csv.gz` — 14,276 rows of KAPSARC's 33-year
    cross-region series (1987–2019, 14 regions × 8 building types × 6
    indicators)
  - `subdivisions_aggregate.csv.gz` — 215 subdivision plot creations
    (land-development pipeline indicator)
  - `known_permit_resources.csv.gz` — 113 source resources audited
    (provenance + parser detection state)
  - `rega_annual_metrics.csv.gz` — 24 hand-verified headline metrics
    from REGA Annual Reports (2018–2024): Wafi off-plan licenses,
    practitioner counts, platform adoption, rental contract figures
- **`data/permits/pdfs/`** — 7 REGA Annual Report PDFs (2018–2024, 49 MB
  total) cached as sources for `rega_annual_metrics`.

### Sources
- Saudi Open Data Portal — pipeline configured for 14 amana publishers
  (Riyadh, Eastern Province, Madinah, Makkah, Qassim, Asir, Tabuk,
  Hail, Northern Borders, Jazan, Najran, Al Bahah, Al Jouf, Sakaka)
  + KAPSARC. **7 of 14 produce substantial data in this release**
  (Medina, Tabuk, Eastern Province, Al-Bahah, Qassim, Al-Jouf, Al-Ahsa).
- KAPSARC 1987–2019 historical series — universal 13-region coverage.
- alriyadh.gov.sa Riyadh municipality 2024 weekly permit summaries
  (2 rows in this release).
- REGA Annual Reports 2018–2024 (`rega.gov.sa`).

### Coverage realities
- **Strong modern coverage:** Medina (67K), Tabuk (39K), Eastern
  Province (29K, 2025 only), Al-Bahah (21K), Qassim (13K), Al-Jouf
  (12K), Al-Ahsa (9K).
- **Weak/absent modern coverage:** Riyadh (1,022 KAPSARC rows + 2
  alriyadh-news rows, no 2020–2026 per-permit data), Makkah, Jeddah
  (4 rows), Asir (2 rows), Hail, Northern Borders, Jazan, Najran,
  Sakaka.
- **Long-horizon historical (1987–2019):** all 13 admin regions
  covered via KAPSARC.

### Documentation
- New `data/permits/README.md` with full schema, sources, use cases,
  region-by-region Coverage table, and limitations across all six
  tables.
- New `docs/release-notes-v2026-05-22.md`.

### Known limitations
- 48,605 `permits_raw` rows have NULL `issued_date` (month-bucket
  aggregates from upstream).
- **Riyadh has no useful modern coverage in this release** — only
  KAPSARC pre-2020 + 2 alriyadh-news 2024 aggregates.
- Eastern Province modern coverage starts in 2025; no deep backfill.
- 2 rows show `year=2064` (Hijri/Gregorian transcription errors).
- `permits_aggregate` and `permits_raw` can double-count if joined
  naively — pick one per (region, period) query.

---

## 2026-04-30 — Patch: corrected January 2026 bulletin timeseries

### Corrections
- **`rega/bulletins/rega_bulletin_timeseries.csv`** — fixed mis-labeled
  rows for January 2026 introduced in v2026-04-28. REGA reordered
  pages between the January and February 2026 issues; the v1 parser
  assumed a fixed page → section mapping, so January's rental,
  residential-breakdown counts, and residential-breakdown averages
  were silently rotated by one section. 30 of 38 January 2026 rows
  had the correct value but the wrong label, plus 6
  `avg_txn_value` rows were missing.
- After this release, all 113 rows in the CSV carry the correct label
  and value pulled from the matching section of the source PDF.
- Sales rows (all months) and February/March 2026 rows were correct
  in v2026-04-28 and are unchanged.
- Source PDFs unchanged — the bug was in the parsing step, not the
  inputs.

### Verification
Plausibility checks pass: `avg_area` for `apartment` is 163 m² in all
three months; residential rental `transaction_value` lands in the
multi-billion-SAR range; residential rental `contract_count` is
180K–280K per month. See `docs/release-notes-v2026-04-30.md` for
detail.

### Row count
107 → 113 (+6, all in January 2026 `avg_txn_value`).

---

## 2026-04-28 — REGA Monthly Bulletins (5 PDFs + parsed timeseries)

### Data
- **5 new REGA-published PDFs** (24.2 MB) under new `rega/bulletins/pdfs/`:
  - `2026-01-monthly-bulletin.pdf` (1.9 MB) — January 2026 monthly bulletin (النشرة الشهرية للسوق العقاري)
  - `2026-02-monthly-bulletin.pdf` (1.7 MB) — February 2026 monthly bulletin
  - `2026-03-monthly-bulletin.pdf` (1.7 MB) — March 2026 monthly bulletin
  - `2026-01-indicators-report.pdf` (13.8 MB) — January 2026 quarterly indicators report (تقرير مؤشرات القطاع العقاري)
  - `2026-02-indicators-report.pdf` (6.5 MB) — February 2026 indicators report
- **Parsed timeseries** at `rega/bulletins/rega_bulletin_timeseries.csv` — 108 rows × 14 columns covering sales transaction count, sales value, MoM/YoY percentages by region and segment (residential, non-residential), extracted from the 5 PDFs above. Schema: `month, publication_date, section, indicator, segment, sub_type, region, region_rank, metric, value, unit, mom_pct, yoy_pct, source_pdf`.

### Source
REGA's Real Estate General Authority publishes monthly bulletins and quarterly indicator reports on rega.gov.sa. PDFs sourced from the original publication URLs; the timeseries CSV is a parsed extraction of the headline indicators in machine-readable form.

### Notes
- Original Arabic publication titles preserved in the bulletins themselves; English filenames used for predictability.
- Indicator report sizes vary (Q1 includes a much larger geographic breakdown than monthly bulletins).
- Timeseries currently covers only the headline national + regional indicators surfaced in the bulletins, not every figure published. A fuller extraction is planned for a later release.

---

## 2026-04-11 — Opportunistic Recovery + New Taxonomy (138 files, +2.0M rows)

### Data
- **138 new MOJ files recovered** (60 CSV, 78 XLSX) from the Apr 7 monitor findings that our discovery-time capture path had silently dropped.
- **`moj/opportunistic/`** — 108 files (54 CSV + 54 XLSX, ~222 MB, ~1.5 M rows) covering MOJ datasets that don't fit the main real-estate taxonomy:
  - **Non-RE Power-of-Attorney sub-categories** — POAs issued in courts, banks, traffic authority, civil status, government offices, foreign affairs (تصديق الوكالات الخارجية), Ministry of Commerce, boat/fishing licenses, university rewards, and more. Each POA sub-category is published as a standalone quarterly dataset.
  - **Annulled POAs (الوكالات المفسوخة)** — 4 monthly files (2024-02, 2025-01, 02, 11, 2026-02).
  - **REGA regional sales indicators** — 10 quarterly files for Riyadh (Q1/Q2/Q3 2025), Makkah (Q3 2024), Madinah (Q1/Q2 2024), Al-Baha (Q1/Q3 2025), Hail (Q3 2025), Eastern Province (Q3 2025).
  - **Makkah rental indicators** — city-level rental indicators for Makkah region.
- **`moj/real-estate/`** — 14 new XLSX siblings for existing quarterly sub-categories (Compensation, Compensation-Ruins, Deed-Define-Divide, Divide, Grant-Alternative, Merge-Deed Q2–Q4, Mortgage-Release, Ownership, POA-Ejar Q2+Q3, POA-RE-Fund, Transfers).
- **`moj/monthly/`** — 14 new XLSX siblings (Monthly-Operations 2024-05/11, 2025-06/07/09/10/11, 2026-01; POA-Issued 2024-01/06/09, 2025-05/10, 2026-02).
- **`moj/sales/`** — RE-Index Cities + Districts 2018-2021 XLSX siblings.
- **Total:** 360 CSVs (was 312) + 85 XLSX, ~9.49 M rows, 1.07 GB. The net CSV delta is lower than the raw file count because 11 REGA "new" resources turned out to be byte-exact duplicates of existing files under new Arabic names — they were removed rather than double-tracked.

### Reclassification — English-slug taxonomy
- **New `moj/poa-other/` directory** (76 files = 38 × CSV + XLSX) for non-RE Power-of-Attorney quarterly sub-categories: Agricultural-Dev-Fund, Agricultural-Grants, Banks, Boat-Fishing-Licenses, Civil-Affairs, Claims-Courts, Commercial-Records, Companies, Compensation-Aid, Court-Completions, Foreign-POA-Attest, Gov-Authorities, Gov-Institutions, Housing-Grants, Labor-Recruitment, Municipalities, Post, Recruitment-Office, Salaries-Dues, Service-Requests, Social-Dev-Bank, Social-Security, Telecom-Companies, Traffic, University-Rewards, Vehicles.
- **5 monthly `MOJ-POA-Annulled-*` files** added to `moj/monthly/` (2024-02, 2025-01, 2025-02, 2025-11, 2026-02). 8-column schema with dissolution reason + hijri date.
- **11 REGA XLSX siblings** merged alongside existing canonical CSVs in `rega/` with their original English slug names.
- `moj/opportunistic/` staging directory fully drained and removed.

### Tools / infrastructure
- **`scripts/portal_client.py`** (new) — shared Saudi Open Data client with full stealth bundle from request 1: Safari UA, warmup cookies, per-segment URL encoding, `downloadUrl` field used directly, `NO DATA FOUND` sentinel, retry for flaky `/data/api/datasets/resources` endpoint.
- **`scripts/grab_new_findings.py`** (new) — reusable opportunistic recovery downloader. Sweeps `monitor/monitor_state.db` by `--since` date, dedups against all existing repo files by MD5 before writing, falls back to a staging dir for unrecognised titles. `--no-dedup` to override.
- **`scripts/reclassify_opportunistic.py`** (new) — one-shot Arabic→English slug mover with git mv, guards against destination conflicts.
- **`scripts/icloud_materialize.py`** (new) — force-downloads iCloud-backed files before batch reads. The repo lives in iCloud Drive and cold-cache files stall batch scripts at 0% CPU in `_bufferedreader_fill_buffer` with no error. Registry builder and the hash-index walk both call this at startup.
- **`monitor/re_data_monitor.py`** — `_try_capture_resource()` rewritten to use the shared portal client. Verified working: fresh monitor run captured 53 files against the live portal (gitignored to `monitor/captured/`).
- **`scripts/build_registry.py`** — `kapsarc/KAPSARC-Building-Permits.csv` (1.7 GB, gitignored), derived `data/registry_*.csv`, and `monitor/` dir all excluded from the scan.
- **`docs/saudi-open-data-portal.md`** (new) — full portal playbook. Read before writing any script that talks to the portal.
- **`monitor/monitor_state.db`** schema fix: `check_log.api_changes` column added via `ALTER TABLE` so post-run summary INSERTs stop failing.

### Tools
- **`scripts/portal_client.py`** — new shared Saudi Open Data portal client. Every script that talks to the portal must use this helper instead of hand-rolling an HTTP path. Full stealth bundle from request 1: Safari User-Agent + warmup GET to `/en` to collect `dm2`, `BPfffdc833146`, `BP407814ff` cookies, per-segment URL encoding (portal now publishes files with spaces such as `Doc Attorney CSV.csv`), `downloadUrl` field used directly instead of reconstructed, `NO DATA FOUND` sentinel treated as data-withdrawn, retry with exponential backoff for the flaky `/data/api/datasets/resources` endpoint.
- **`scripts/grab_new_findings.py`** — one-shot recovery downloader. Sweeps `monitor/monitor_state.db` for datasets first discovered after `--since`, uses `parse_dataset()` from the main downloader for known RE categories and a slug fallback (`moj/opportunistic/`) for unrecognised titles. Handles dedup, WAF, NO DATA FOUND, and portal flakiness.
- **`monitor/re_data_monitor.py`** — `_try_capture_resource()` now delegates to the shared portal client. The previous implementation was broken: it reconstructed URLs manually instead of using the API's `downloadUrl` field, did not URL-encode spaces, and did not warm up the WAF cookies. Apr 7 run silently captured zero files.
- **`docs/saudi-open-data-portal.md`** — full playbook of every operational lesson learned from the portal (WAF bundle, flaky endpoints, generic placeholder filenames, sentinel handling, retry policy). Read this before writing any new portal code.

### Notes
- The Saudi Open Data portal has started publishing many MOJ datasets with **generic placeholder filenames** — every POA sub-category uses `Doc Attorney CSV.csv`, every deed aggregate uses `Total number of deeds transactions CSV.csv`, every annulment file uses `Total number of annulments CSV.csv`. These names are reused across dozens of unrelated datasets, so **uniqueness lives in the UUID path segment**, not the filename. The `moj/opportunistic/` directory uses Arabic-title slugs with a UUID prefix for disambiguation.
- The recovery sweep probed 86 datasets and found 73 live on the first pass. A slower retry pass recovered 8 more from the flaky `/data/api/datasets/resources` endpoint. 4 files remain hard-404 (POA Aug/Sep 2023 × CSV + XLSX) — portal returns a `downloadUrl` that returns 404 at the odp-public blob path, a portal-side inconsistency we can't fix client-side.
- The 10 datasets the Apr 9 note flagged as "missing from portal" (Doc Attorney 2023 monthly, Property Identity Q2 2025) are in fact live — the downloader was blocked by its own URL reconstruction bug, not a missing-file problem. These are now captured under `moj/opportunistic/` with the recovered data.
- `moj/opportunistic/` is a staging directory. Files will be reclassified and merged into `moj/real-estate/`, `moj/monthly/`, or a new `moj/poa-other/` taxonomy in a future release once the non-RE POA categories have been enumerated and mapped.

---

## 2026-04-09 — Data Corrections + Update Checker

### Data Corrections
- **MOJ-Transfers-2025-Q2.csv:** 93 KB → 23.5 MB — was a stub file, now contains full quarterly transfer (إفراغ) data
- **MOJ-Transfers-2025-Q3.csv:** 96 KB → 27.8 MB — same issue, now complete
- **MOJ-Release-Seizure-2025-Q2.csv:** 15.1 MB → 25.0 MB — expanded with additional records *(this was wrong: see 2026-12-30)*
- **MOJ-Sales-2025-Q2.csv:** 5.6 MB → 6.2 MB — minor correction (+586 KB) *(this was wrong: see 2026-12-30)*
- **Total:** 303 CSVs, ~7.48M rows

### Tools
- `download_new_data.py --check-updates` — detects when the portal silently replaces files with corrected versions (compares local vs remote file size via Range GET)
- `download_new_data.py --redownload-changed` — re-downloads files flagged as changed
- `update_pipeline.sh` — fixed macOS compatibility (`grep -P` → `sed`)

### Notes
- The Saudi Open Data portal occasionally publishes metadata for files before uploading the actual data. 10 datasets (Doc Attorney 2023 monthly, Property Identity Q2 2025) have catalog entries but return 404 on the CDN. These will be downloaded automatically once uploaded.
- The Transfer files were originally uploaded as ~95 KB stubs (containing only headers + a few rows) and were silently replaced with full data (~25 MB each) sometime between Apr 7–9.

---

## 2026-04-07 — Major Data Update

### Data
- **129 new CSV files** added (72 in first batch + 57 in follow-up)
- **MOJ Monthly Operations:** 26 new monthly aggregate files (Feb 2024–Feb 2026), 8-column schema with operation type breakdowns by region/city
- **MOJ POA Issued:** 30 monthly files (Apr 2023–Feb 2026), power-of-attorney issuance by region
- **MOJ Q4 2025 backfills:** 13 files across existing categories (enforcement, mortgage, transfer, seizure, etc.)
- **18 new MOJ categories:** compensation, compensation ruins, enforcement auction sale, enforcement award buyer, enforcement sell property, grants, grant alternative, monthly operations, POA Ejar, POA issued, POA white land fee, transfer ownership, transfer will (no ownership), ownership rate (men), ownership rate (women), register old deed, register no deed
- **Total:** 288 CSVs, ~7.44M rows, 853 MB (was 159 CSVs, ~5.10M rows, 565 MB)

### Tools
- `scripts/download_new_data.py` — automated downloader using `odp-public` URL pattern (bypasses WAF)
- Registry builder updated with 42 classification rules (was 26), all new categories properly classified

### Notes
- Monthly files use a different schema (8 cols, aggregated counts) vs quarterly files (6 cols, individual records)
- Enforcement schema break: Q1 has 6 cols, Q2+ has 5 cols (Hijri date column dropped)
- Leading spaces in region names present in some new files (portal data quality issue)
- 67 files still missing from portal (mostly POA monthly — low priority)

---

## 2026-03-24 — Initial Public Release

### Data
- **Ministry of Justice (MOJ; وزارة العدل) Sales:** 24 quarterly files (2020-Q1 through 2025-Q4), 1.41M transaction rows
- **MOJ Real Estate Operations:** 86 files across 18 categories (2024-2025), 3.62M rows
- **MOJ Historical Index:** 3 files (2018-2021 market indices by region/city/district)
- **Real Estate General Authority (REGA; الهيئة العامة للعقار) Sales Indicators:** 31 quarterly files for 6 regions (2024-2025), 22K rows
- **REGA Rental Indicators:** 13 files covering all regions, 20K rows
- **REGA Gender Registration:** 1 file (2024)
- **REGA Consolidated Report:** 1 file (quarter-report-SI.csv), 32.7K rows
- **REGA Charts:** 8 infographic visualizations
- **Total:** 159 CSV files, ~5.10M rows, 565 MB

### Documentation
- Full repository documentation: README, glossary, data primer, legal status
- Data quality audits: survey report, asset type audit, reference number audit, property identity audit
- Research files: 44 analysis ideas, API research (13 sources), White Land Tax research
- MOJ data documentation with schemas, region breakdowns, yearly trends
- REGA Ejar API documentation

### Tools
- `scripts/build_registry.py` — self-describing metadata catalog builder
- `monitor/re_data_monitor.py` — automated portal monitoring for new datasets

---

## Update Cadence

New data is published by the source agencies on the following schedule:
- **MOJ Sales & Operations:** Quarterly (~2-4 weeks after quarter end)
- **REGA Sales Indicators:** Quarterly, per region
- **REGA Rental Indicators:** Irregular (typically annual)

This repository is updated when new data is detected by the monitoring system. Updates are tagged by date (e.g., `2026-06-15`).
