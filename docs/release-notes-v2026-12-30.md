# Release Notes — v2026-12-30

**Type:** Corrections + data refresh
**Please read first:** [Corrections](#corrections) and [Riyadh city](#riyadh-city-has-left-the-moj-sales-files). Five MOJ files held the wrong data and are replaced, and the 2026 MOJ sales files hold almost no Riyadh city deals.
**Adds:** 43 MOJ files, 3 SAMA monthly bulletins (306 sheets), GASTAT monthly CPI
**Replaces:** 5 MOJ files, the REGA bulletin series · **Removes:** 2 duplicate MOJ files

## Corrections

### Files that held the wrong data

| File | What was wrong | Rows before | Rows now |
|---|---|---:|---:|
| `moj/sales/MOJ-Sales-2025-Q2.csv` | Held 2024 Q2 deals. Our April 2026 update replaced the right file with this one | 47,518 | 42,518 |
| `moj/real-estate/MOJ-Release-Seizure-2025-Q2.csv.gz` | Held the seizure records of the same quarter, not the releases | 240,655 | 145,647 |
| `moj/real-estate/MOJ-Enforcement-Auction-Sale-2026-Q1.csv` | Held 2025 Q4. MOJ published a corrected file at a new address | 1,533 | 1,086 |
| `moj/real-estate/MOJ-Enforcement-Award-Buyer-2026-Q1.csv` | Same | 1,775 | 1,566 |
| `moj/real-estate/MOJ-Enforcement-Sell-Property-2026-Q1.csv` | Same | 2,184 | 1,853 |

**If you used these files,** download them again and run your numbers again:

- **Sales 2025 Q2** was wrong from 9 April to 30 December 2026. To check your copy: the wrong file has 47,518 rows dated April to June **2024**, the right one has 42,518 rows dated April to June **2025**. For all of 2025 this changes the count from 206,556 to 201,556 deals and the value from SAR 231.1 to 219.0 billion.
- **Release-Seizure 2025 Q2** was wrong from the same date. Any figure from it was the seizure figure.
- **Enforcement 2026 Q1** repeated 2025 Q4, so that quarter was counted twice.
- **Seizure 2025 Q3:** if you added the plain file to Part1 and Part2, you counted Part1 twice.

### Files removed

| File | Reason |
|---|---|
| `moj/real-estate/MOJ-Seizure-2025-Q3.csv.gz` | Same content as `MOJ-Seizure-2025-Q3-Part1.csv.gz`. The quarter is Part1 + Part2 |
| `moj/real-estate/MOJ-RE-Operations-2025-Q2.csv.gz` | Same content as `MOJ-Transfers-2025-Q2.csv.gz` |

### Numbers in the README

- **2023 has 183,788 sale deals, not 139,697.** The 2023 Q1 file names its columns differently and earlier totals left it out (44,091 deals, SAR 42.7 billion).
- **Total value for 2020–2025 is SAR 1,469.6 billion**, before SAR 1,426.8 billion, for the same reason.
- The Python example in the README skipped the compressed sales files (2020 Q4, 2021 Q1) and lost the date, price and area of 2023 Q1. It now reads all 27 files.
- The charts in `notebooks/` were not regenerated and do not include these corrections.

### Titles that do not match the content, not changed in this release

`MOJ-Ownership-Men-2025-Q1` to `Q3` hold the women's figures. `MOJ-RE-Operations-2025-Q1.csv` is the Grant-Alternative file, and `MOJ-RE-Operations-2025-Q3.csv` is the Compensation file. Two series are stored under two names: Enforcement-Sale and Enforcement-Sell-Property for 2025, and RE-Operations by month and Monthly-Operations. Count each once.

## Riyadh city has left the MOJ sales files

REGA and MOJ announced on 19 May 2026 that property transactions in Riyadh city run only through the Real Estate Registry (السجل العقاري). Other cities are to follow. The number of Riyadh city deals in the MOJ files was already falling before that:

| Quarter | Riyadh city deals | All deals |
|---|---:|---:|
| 2024 Q4 | 19,642 | 72,939 |
| 2025 Q1 | 15,626 | 65,729 |
| 2025 Q2 | 6,371 | 42,518 |
| 2025 Q3 | 7,235 | 48,820 |
| 2025 Q4 | 4,828 | 44,490 |
| 2026 Q1 | 2,889 | 32,587 |
| 2026 Q2 | 1,676 | 34,664 |
| 2026 Q3 | 1 | 30,348 |

Do not read a national or Riyadh trend from these files without this. We have no deal-level source for the Registry.

## What we changed in how we follow the sources

Most of these errors came from changes at the source that we did not see, or accepted without a check. This is now in place:

1. **Corrected files at a new address.** The MOJ portal puts a corrected file at `/v2/` and leaves the old one at `/v1/`. We asked for `/v1/` only. We now take the address from the portal's listing. One limit stays: a correction that keeps the same file ID and the same size is not seen.
2. **No automatic overwrite.** A file that replaces one we have is held for review. In April we accepted a replacement because its size had changed. That is how the 2025 Q2 sales file went wrong.
3. **The dates must match the name.** Every MOJ file with a period in its name is checked against the dates inside it. In this release all new and replaced MOJ files with a date column have 100% of their dated rows inside that period.
4. **The same content under two names is caught**, also when one copy is compressed.
5. **Part numbers in words are read.** "الجزء الثاني" was not recognized as part 2, so half of the 2026 Q3 seizure records was missing in our collection until December. `MOJ-Seizure-2026-Q3.csv.gz` is part 1 and `MOJ-Seizure-2026-Q3-Part2.csv.gz` is part 2.
6. **SAMA corrections under the same title are caught.** SAMA uploaded its October 2026 bulletin again on 1 December with a correction in sheet 30d. This release has the corrected version.
7. **REGA revisions are followed.** Each bulletin can revise the month before. The series keeps the newest value, with two new columns (`prev_month_value`, `year_ago_value`) at the end.

**2026 Q2 sales come from a file under another title.** We know of no MOJ dataset titled as sales for 2026 Q2. The dataset titled "endowment transfers without transfer of ownership, 2026 Q2" has a file in the sales layout: 34,664 deals, all dated April to June 2026, with no rows in common with our 2026 Q1 and Q3 files. We publish it as `MOJ-Sales-2026-Q2.csv`.

**Not adopted:** the "will transfers 2026 Q2" dataset holds canceled POAs. We did not take it.

## What's new

| Directory | Files | Rows | Period | Notes |
|---|---:|---:|---|---|
| `moj/real-estate/` | 31 | 1,522,666 | 2026 Q3 | 30 of the 31 file types of 2026 Q2 (seizure in 2 parts) |
| `moj/sales/` | 2 | 65,012 | 2026 Q2 and Q3 | 34,664 + 30,348 deals |
| `moj/monthly/` | 3 | 5,746 | 2026-08 to 2026-10 | operation counts |
| `moj/monthly/` | 3 | 21,601 | 2026-08 to 2026-10 | POAs issued |
| `moj/monthly/` | 4 | 1,734,393 | 2023-01, 02, 03, 05 | POAs issued, missing until now |
| `sama/SAMA-Monthly-Bulletin-*/` | 306 | 83,268 | Aug, Sep, Oct 2026 | 102 sheets per edition |
| `gastat/GASTAT-CPI-Monthly-2023base/` | 1 | 190,566 | 2013 to Nov 2026 | CPI 2023=100. Regional all-items from 2013, regional by category from August 2025 |
| `rega/bulletins/` | 1 (replaced) | 877 | Jan to Nov 2026 | was 113 rows, Jan to Mar |

MOJ files above 10 MB are compressed (`.csv.gz`).

## Known gaps

- REGA has not published regional quarterly files after 2026 Q1 on the portal (checked 30 December 2026). The monthly bulletin series is not a replacement for them.
- `rega_bulletin_timeseries.csv`: for April to October 2026 the `publication_date` is the day we collected the bulletin (26 November 2026), not the day REGA published it. Where REGA revised a value later, `mom_pct` and `yoy_pct` can still be the figures from the first bulletin. Use `value` and `prev_month_value` to calculate changes.
- MOJ POAs issued, June to September 2023, and Property Identity 2025 Q2: listed on the portal, but the files are no longer served.
- `MOJ-Transfer-Will-No-Ownership` has no usable file for 2026 Q2 and is not published for Q3.
- Two seizure files end with empty rows (174,047 in 2025 Q3 Part1, 158,283 in 2026 Q1 Part1). They are kept as published.

## Validation

`scripts/validate_release.py` passes and the registry files match a fresh rebuild. Every new or replaced data file was compared with our collected copy by SHA-256.
