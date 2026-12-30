# GASTAT monthly CPI, base 2023=100

`cpi_tables.csv.gz`: 190,566 rows, 2013 to November 2026.

| `TABLE` | Covers | From |
|---|---|---|
| `national` | whole Kingdom, main items | 2013 |
| `national_detail` | whole Kingdom, detailed items | August 2024 |
| `region_all_items` | 13 regions, general index | 2013 |
| `region_category` | 13 regions, by category, including actual rentals | August 2025 |

**Source:** the General Authority for Statistics (GASTAT; الهيئة العامة للإحصاء) publishes one Excel workbook per month. We merged the 16 editions from August 2025 to November 2026 into one table. Values are not changed.

| Column | Meaning |
|---|---|
| `TABLE` | See above |
| `SERIES` | `index`, `mom` (monthly change), `yoy` (yearly change), `weight` |
| `CODE` | Item code. `00` is the general index, `04.1` is actual rentals for housing |
| `GEO` | `0` is the whole Kingdom, other codes are regions |
| `PERIOD` | `YYYY-MM`, or `YYYY` for yearly rows |
| `OBS_VALUE` | The value |
| `LABEL_EN`, `LABEL_AR` | Item name |
| `BASE` | `2023=100` |

Do not join this table with older CPI files in `gastat/` that use another base year.
