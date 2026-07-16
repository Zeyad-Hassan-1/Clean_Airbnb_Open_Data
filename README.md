# Airbnb Open Data — Data Cleaning

A full data cleaning pipeline for a ~102,000-row Airbnb NYC listings dataset, built with an emphasis on **defensible, evidence-based decisions** rather than blanket rules. Every fix in this project — every fill, drop, or inference — is backed by a check run against the actual data, not an assumption.

## The problem

The raw dataset had five categories of issues:

- **Duplicates** — exact duplicate rows, plus thousands of near-duplicates with different IDs
- **Wrong data types** — price/fee columns stored as text with `$` symbols
- **Missing values** — across almost every column, ranging from a handful of rows to over 50% of one column
- **Invalid/corrupted values** — impossible entries like negative booking minimums and availability over 3,000 days
- **Inconsistent categories** — typos in location names (`manhatan`, `brookln`) and inconsistent column naming conventions

## Approach

The guiding rule throughout: **only fill or infer a value if there's a provable relationship in the data. Otherwise, leave it missing.**

Before touching any missing or invalid value, three questions were asked:
1. Is there another column that actually determines this one? *(tested, not assumed)*
2. If yes — build the inference properly (lookup table, ratio, nearest-match).
3. If no — leave it as `NaN`, or drop the column/rows if the missingness is too extensive to be useful.

This meant some columns got genuine, provable fixes (e.g. `neighbourhood_group` was 100% recoverable from `neighbourhood`), while others were deliberately left incomplete because no honest way to fill them existed (e.g. a listing's `name` can't be inferred from anything else in the row).

## What was done

### 1. Duplicates
- Removed exact duplicate rows
- Removed near-duplicates (identical across all columns except `id`/`host_id`) — these were almost certainly the same listing re-scraped with a new ID

### 2. Data types
- Converted `price` / `service_fee` from `"$193"`-style strings to numeric
- Converted `construction_year` to a proper year/date format

### 3. Missing values (column-by-column reasoning)

| Method | Applied to |
|---|---|
| **Deterministic lookup** | `neighbourhood_group` (from `neighbourhood`) |
| **Nearest-match inference** | `neighbourhood` and `lat`/`long` (filled using the closest matching listings within the same borough) |
| **Fixed-ratio derivation** | `price` ↔ `service_fee` (a consistent ~20% relationship) |
| **Logical default (0)** | `review_rate_number` / `reviews_per_month` when a listing has zero reviews |
| **Median fill** | `minimum_nights` (right-skewed distribution — median is more representative than mean) |
| **Left as NaN** (no reliable relationship found, verified rather than assumed) | `name`, `host_name`, `host_identity_verified`, `cancellation_policy`, `instant_bookable`, `construction_year`, `number_of_reviews`, `last_review`, `availability_365`, `calculated_host_listings_count`, `house_rules` |
| **Column dropped** | `license` — 99.99% missing with near-zero variance in what remained |

### 4. Outliers & invalid values
- `minimum_nights`: bounded to Airbnb's actual platform limit (1–365 nights); corrupted entries (negative values, values in the thousands) dropped
- `availability_365`: negative values dropped; a large near-miss cluster (366–426, clearly a systematic quirk) clipped to 365; one extreme, disconnected outlier (3,677) dropped
- `price` / `service_fee` ratio re-validated across the full dataset — zero anomalies found

### 5. Consistency
- Fixed typos in categorical location data (`manhatan` → `manhattan`, `brookln` → `brooklyn`)
- Verified every closed-categorical column (`room_type`, `cancellation_policy`, `host_identity_verified`, etc.) for hidden inconsistencies
- Standardized all column names to `snake_case`

## Result

| | Before | After |
|---|---|---|
| Rows | ~102,000 | 98,273 |
| Duplicate rows | 3,405 | 0 |
| Columns with typos | 1 (with 2 distinct typos) | 0 |
| Invalid `minimum_nights` values | 48 | 0 |
| Invalid `availability_365` values | 3,147 | 0 |

Every column's missing-value decision is documented inline in the notebook, including the reasoning and the checks run to justify it — not just the final code.

## Tools

`pandas`, `numpy` — no external cleaning libraries; every inference method (lookup tables, nearest-match by Euclidean distance, ratio derivation) was built from first principles to keep the logic transparent and auditable.

## Notes

This project prioritizes **defensibility over completeness** — a fully filled dataset isn't the goal if the fills aren't honest. Several columns remain partially missing by design, because no reliable way to infer them existed. That's treated as a correct outcome, not an unfinished one.
