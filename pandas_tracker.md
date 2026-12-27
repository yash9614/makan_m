# Pandas Question Tracker

A practice tracker for **pandas** problem-solving, built from StrataScratch and LeetCode questions. Unlike the SQL tracker, it is organised by the pandas skill or logic pattern each question exercises, the patterns that come up in day-to-day industry data work: group comparisons, latest-record logic, merges, reshaping, time series, string wrangling, ranking and missing data. Basic select, filter and sort questions are left out, so even the Easy questions need a real step such as a group comparison, an anti-join or a conditional aggregate.

**How to use:** open a question from its link and solve it with pandas (on StrataScratch, switch the editor to Python; on LeetCode, pick the Pandas language). When it's solved, tick its box by changing `- [ ]` to `- [x]`. Each line shows the source and question ID, the linked title, the difficulty, the logic pattern, and the key pandas functions. Work through **Part 1 (Easy–Medium)** pattern by pattern, then move on to **Part 2 (Hard)**. Questions marked *(also in SQL tracker)* already appear in [question_tracker.md](question_tracker.md); solving them again in pandas practises a different skill.

Lines ending in *(from practice board)* come from the daily Kanban practice board: either newly added, or already in this file and tagged. Only Easy and simple Medium questions from the board were added.

**Production path:** if you are new to pandas, or want the industry framing, start with the [Staged Path Overview](#staged-path-overview) and the [Level 0–1 foundation exercises](#level-01-production-pandas-foundations) below, then do the [15 High-ROI Must-Do Questions](#high-roi-must-do-questions) before working through Part 1 and Part 2. The [Pattern-by-Pattern Industry Playbook](#pattern-by-pattern-industry-playbook) maps each pattern to its Excel equivalent, the [statistics section](#high-yield-statistics-concepts-for-pandas) links the stats that change analysis decisions, and the tracker ends with the [Excel ↔ pandas guide](#when-to-stay-in-excel-vs-move-to-pandas-and-how-to-combine-both) and a [pandas 2.x production checklist](#modern-pandas-2x-production-checklist).

## Contents

- [Staged Path Overview](#staged-path-overview)
- [High-ROI Must-Do Questions](#high-roi-must-do-questions)
- [Progress summary](#progress-summary)
- [Level 0–1: Production Pandas Foundations](#level-01-production-pandas-foundations)
- [Pattern-by-Pattern Industry Playbook](#pattern-by-pattern-industry-playbook)
- [Part 1: Easy–Medium](#part-1-easymedium)
- [Part 2: Hard](#part-2-hard)
- [High-Yield Statistics Concepts for Pandas](#high-yield-statistics-concepts-for-pandas)
- [Excel ↔ Pandas Overlaps](#excel--pandas-overlaps)
- [When to Stay in Excel vs Move to Pandas, and How to Combine Both](#when-to-stay-in-excel-vs-move-to-pandas-and-how-to-combine-both)
- [Modern Pandas 2.x Production Checklist](#modern-pandas-2x-production-checklist)

## Staged Path Overview

The existing 58 questions are strong on intermediate and advanced patterns, but they assume you can already load, inspect, filter and aggregate a table. This path adds that missing foundation layer (Level 0–1) and then routes you through the tracked questions by industry pattern.

| Stage | Goal | What you practise | Material |
| --- | --- | --- | --- |
| **Level 0: Load and look** | Get real files into pandas correctly and know what is in them | `pd.read_csv`, `pd.read_excel`, `pd.read_excel(sheet_name=None)`, tab-separated text, explicit `dtype`, `parse_dates`; `.shape`, `.info()`, `.head()`, `.describe()`, `.isna().mean()`, `.nunique()`, `.value_counts(dropna=False)` | Foundation exercises F1–F5 on [`xlr__`](https://github.com/yash9614/xlr__) files |
| **Level 1: Clean, filter, summarise** | Produce a trustworthy table and a first summary | Boolean masks, `.loc` / `.query()`, `.assign()` and method chaining, `.str` and `.dt` cleaning, `pd.concat`, `drop_duplicates()`, `groupby().agg()` with named aggregations, modern pandas 2.x rules | Foundation exercises F6–F14 |
| **Intermediate: industry patterns** | Solve the recurring analyst problems reliably | Groupby + `transform()`, joins and anti-joins, latest record and deduplication, ranking and Top-N, conditional aggregation | [15 High-ROI must-dos](#high-roi-must-do-questions), then Part 1 pattern sections |
| **Advanced: time, quality and multi-step logic** | Chain patterns the way real reports do | Period-over-period change, rolling windows, retention, reshaping for reports, gaps and islands, hierarchies | Part 1 time series and reshaping, then Part 2 (Hard) |

**Suggested order:** Level 0–1 exercises → the 15 High-ROI must-dos → the rest of Part 1, pattern by pattern, using the [playbook](#pattern-by-pattern-industry-playbook) → Part 2, leaving the gaps-and-islands questions until last. Keep a short notebook per stage, and re-run it top to bottom before ticking a box.

**Optional refreshers for Level 0–1** (video or interactive, if you prefer to see the basics first): [Kaggle Learn: Pandas](https://www.kaggle.com/learn/pandas) and [Kaggle Learn: Data Cleaning](https://www.kaggle.com/learn/data-cleaning). Codebasics also publishes free pandas tutorials on its site and YouTube channel. The foundation exercises below use your own course files, so they double as practice.

## High-ROI Must-Do Questions

Do these 15 straight after the Level 0–1 exercises. They cover the patterns that come up most in analyst work and interviews, and each one is already tracked in Part 1 or Part 2 below (tick it there).

| # | Pattern | Must-do question | Difficulty | Why it pays off |
| ---: | --- | --- | --- | --- |
| 1 | Groupby + transform | **StrataScratch 9917** · [Average Salaries](https://platform.stratascratch.com/coding/9917-average-salaries) | Easy | Core pattern for "compare each row to its group" |
| 2 | Anti-joins | **LeetCode #183** · [Customers Who Never Order](https://leetcode.com/problems/customers-who-never-order/) | Easy | "Who is missing from the other table" is extremely common in real work |
| 3 | Anti-joins | **LeetCode #607** · [Sales Person](https://leetcode.com/problems/sales-person/) | Easy | Anti-join through a chain of lookup tables |
| 4 | Latest record | **StrataScratch 10299** · [Finding Updated Records](https://platform.stratascratch.com/coding/10299-finding-updated-records) | Easy | Deduplication and SCD-style snapshot logic |
| 5 | Latest record | **LeetCode #1890** · [The Latest Login in 2020](https://leetcode.com/problems/the-latest-login-in-2020/) | Easy | Latest event per key inside a date window |
| 6 | Ranking / Top-N | **StrataScratch 2019** · [Top 2 Users With Most Calls](https://platform.stratascratch.com/coding/2019-top-2-users-with-most-calls) | Medium | Top-N per group appears in almost every analytics interview |
| 7 | Ranking / Top-N | **StrataScratch 10555** · [Top 2 Highest-Selling Items](https://platform.stratascratch.com/coding/10555-top-2-highest-selling-items) | Medium | Top-N on an aggregate, with a tie-break |
| 8 | Ranking / Top-N | **LeetCode #185** · [Department Top Three Salaries](https://leetcode.com/problems/department-top-three-salaries/) | Hard | Top-N *distinct* values per group (`rank(method="dense")`) |
| 9 | Time series | **StrataScratch 2024** · [Unique Users Per Client Per Month](https://platform.stratascratch.com/coding/2024-unique-users-per-client-per-month) | Easy | Monthly buckets and distinct counts |
| 10 | Time series | **StrataScratch 2052** · [User Growth Rate](https://platform.stratascratch.com/coding/2052-user-growth-rate) | Easy | Period-over-period growth is daily work |
| 11 | Time series | **StrataScratch 10319** · [Monthly Percentage Difference](https://platform.stratascratch.com/coding/10319-monthly-percentage-difference) | Hard | Month-over-month percentage change with `pct_change()` |
| 12 | Missing data | **StrataScratch 2169** · [Contact Information Completeness](https://platform.stratascratch.com/coding/2169-contact-information-completeness) | Easy | Missing-value rates (`isna().mean()`) are constant data-quality work |
| 13 | Missing data | **LeetCode #1965** · [Employees With Missing Information](https://leetcode.com/problems/employees-with-missing-information/) | Easy | Records missing across tables (outer merge + `isna()`) |
| 14 | Reshaping | **LeetCode #1795** · [Rearrange Products Table](https://leetcode.com/problems/rearrange-products-table/) | Easy | Wide → long with `melt()` |
| 15 | Reshaping | **StrataScratch 9881** · [Titanic Survivors and Non-Survivors](https://platform.stratascratch.com/coding/9881-make-a-report-showing-the-number-of-survivors-and-non-survivors-by-passenger-class) | Medium | Cross-tab report with `crosstab()` / `pivot_table()` |

All 15 were checked against this tracker: every ID is already listed in Part 1 or Part 2 with the title and URL shown here, and every URL was re-checked live (27 Dec 2026).

### Avoid or deprioritize

- **Extremely obscure gaps-and-islands edge cases** until the fundamentals are solid. In this tracker that means the three Hard streak questions in [Gaps and islands, streaks](#gaps-and-islands-streaks-3) (2054, 2059, 2131): keep them, but do them last.
- **Outdated or deprecated pandas methods:** `DataFrame.append()` and `.iteritems()` (removed in pandas 2.0), `inplace=True`, `groupby().apply()` where `transform()` or `agg()` works, and chained indexing such as `df[cond]["col"] = ...`. The tracked questions are mostly clean of these.
- **Pure interview tricks with no industry counterpart.** If a question needs a clever one-off trick rather than a reusable pattern, solve it once for practice but don't build habits on it.

## Progress summary

| Part | Questions | StrataScratch | LeetCode | Easy | Medium | Hard | Also in SQL tracker | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Part 1: Easy–Medium | 42 | 27 | 15 | 15 | 27 | 0 | 11 | 0 / 42 |
| Part 2: Hard | 16 | 14 | 2 | 0 | 0 | 16 | 5 | 0 / 16 |
| **Total** | **58** | **41** | **17** | **15** | **27** | **16** | **16** | **0 / 58** |
| Level 0–1 foundation exercises | 14 | – | – | – | – | – | – | 0 / 14 |
| **All checkboxes** | **72** | **41** | **17** | **15** | **27** | **16** | **16** | **0 / 72** |

Difficulty labels are the ones shown on each question's StrataScratch or LeetCode page (checked 24 Dec 2026).

The Level 0–1 row counts the new foundation exercises ([F1–F14](#level-01-production-pandas-foundations)). The 58 tracked questions are unchanged.

## Level 0–1: Production Pandas Foundations

Hands-on exercises on real files from your Excel repo, [`yash9614/xlr__`](https://github.com/yash9614/xlr__). Work on copies and keep the originals untouched, the same habit the Excel tracker asks for. Each exercise names the file, the task and a check that tells you it worked. The quirks are real: they were found by inspecting the files, so treat them as the kind of mess production data arrives with.

**Files used**

| File | What it is | Known quirks |
| --- | --- | --- |
| [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv), [Orders_2025-11.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-11.csv), [Orders_2025-12.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-12.csv) | Monthly order extracts, 20 columns, 69 + 66 + 61 = 196 rows | `CustomerName` has leading/trailing and doubled spaces; `Region` mixes `Central`/`C`, `East`/`E`, `West`/`W` and blanks; `ShippedDate` is blank for Approved, New and Cancelled orders. Ignore the duplicate-download copies named `... (1).csv`. |
| [SalesData-TEXT-IMPORT.txt](https://github.com/yash9614/xlr__/blob/main/SalesData-TEXT-IMPORT.txt) | Tab-separated sales export, 444 rows | `Sales` is text like `"$2,395.50 "` (dollar sign, thousands comma, trailing space); `Order #` has leading zeros (`001`) |
| [Customers-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Customers-01.xlsx) | Northwind customer list, sheet `Customer Info`, 91 rows | `Region` is blank for 60 customers; `Postal Code` mixes digits and letters, so it must stay text |
| [CleaningUpData.xlsx](https://github.com/yash9614/xlr__/blob/main/CleaningUpData.xlsx) | Regional expense records on sheets `EAST RECORDS`, `WEST RECORDS`, `NORTH RECORDS`, `SOUTH RECORDS` (plus `RECORDING`) | No header row; repeated rows pasted in again on the East, North and South sheets |

### Level 0: Load and look

```python
import pandas as pd

orders = pd.read_csv(
    "Orders_2025-10.csv",
    dtype={"OrderID": "string", "CustomerID": "string", "SKU": "string"},
    parse_dates=["OrderDate", "SLADueDate", "ShippedDate"],
)
orders.info()
orders.isna().mean().sort_values(ascending=False)
orders["Region"].value_counts(dropna=False)
```

- [ ] **F1 · Read a CSV with explicit types.** Load [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv) with `pd.read_csv`. Keep `OrderID`, `CustomerID` and `SKU` as strings and parse `OrderDate`, `SLADueDate` and `ShippedDate` with `parse_dates`. *Check:* `(69, 20)`, the three date columns are datetime, and blank ship dates became `NaT`.
- [ ] **F2 · Read Excel and tab-separated text.** Load [Customers-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Customers-01.xlsx) with `pd.read_excel(..., sheet_name="Customer Info", dtype={"Postal Code": "string"})`, and [SalesData-TEXT-IMPORT.txt](https://github.com/yash9614/xlr__/blob/main/SalesData-TEXT-IMPORT.txt) with `pd.read_csv(..., sep="\t", dtype={"Order #": "string"})`. *Check:* customers `(91, 8)`; sales `(444, 8)`; `Order #` still shows `001`, not `1`; postal codes such as `WA1 1DP` and `S-958 22` are unchanged.
- [ ] **F3 · Read a workbook with no headers and several sheets.** Load [CleaningUpData.xlsx](https://github.com/yash9614/xlr__/blob/main/CleaningUpData.xlsx) with `pd.read_excel(..., sheet_name=None, header=None)`, then give the columns names such as `Region`, `Category`, `M1`, `M2`, `M3`, `Total`. *Check:* five sheets; `EAST RECORDS` has 22 rows, `NORTH RECORDS` 41, `SOUTH RECORDS` 30, `WEST RECORDS` 15.
- [ ] **F4 · Profile a table before touching it.** On the October orders, run `.info()`, `.describe()`, `.isna().mean()`, `.nunique()` and `.value_counts(dropna=False)` on `Region` and `Status`. *Check:* you can state the share of missing `ShippedDate`, and `value_counts(dropna=False)` on `Region` shows a blank group that the default `dropna=True` hides.
- [ ] **F5 · Filter with boolean masks, `.loc` and `.query()`.** Select High-priority orders in the East (`Region` is `East` or `E` in the raw file) that are not Cancelled, once with masks and `.loc`, once with `.query()`. Combine conditions with `&`, `|`, `~` and parentheses; use `.isin([...])` and `.between(...)` where they read better. *Check:* both versions return the same rows and the same `OrderID`s.

### Level 1: Clean, filter, summarise

```python
clean = (
    orders
    .assign(
        CustomerName=lambda d: d["CustomerName"].str.strip().str.replace(r"\s+", " ", regex=True),
        Region=lambda d: d["Region"].replace({"C": "Central", "E": "East", "W": "West"}),  # blank Region is already NaN
    )
)
summary = clean.groupby("Region", dropna=False).agg(
    orders=("OrderID", "nunique"),
    revenue=("OrderTotal", "sum"),
    median_order=("OrderTotal", "median"),
)
```

- [ ] **F6 · Stack the monthly files.** Read all three Orders CSVs the same way as F1, add a `SourceFile` column to each, and stack them with `pd.concat([...], ignore_index=True)`. *Check:* 196 rows, 196 unique `OrderID`s, and `SourceFile` counts of 69, 66 and 61.
- [ ] **F7 · Clean text with `.str`.** On the stacked orders, trim and collapse spaces in `CustomerName`, and standardise `Region` (`C`→`Central`, `E`→`East`, `W`→`West`, blank → missing). *Check:* `Region` has only `Central`, `East`, `West` and missing; no name has leading, trailing or doubled spaces. Count how many rows each fix changed and write the counts down.
- [ ] **F8 · Turn formatted text into numbers.** In the sales text file, convert `Sales` to a float by removing `$ `, commas and spaces (`.str.replace(r"[$, ]", "", regex=True)` then `pd.to_numeric(..., errors="coerce")`). *Check:* `.isna().sum()` on the converted column is 0, and its dtype is numeric.
- [ ] **F9 · Create columns with `.assign()` and method chaining.** Add `GrossMargin = OrderTotal - Units * UnitCost`, `OrderMonth = OrderDate.dt.to_period("M")`, and `ShipDays = (ShippedDate - OrderDate).dt.days` in one chain. *Check:* `ShipDays` is missing exactly where `ShippedDate` is missing; nothing was assigned with `inplace=True` or chained indexing.
- [ ] **F10 · Summarise with named aggregations.** Using the cleaned stacked orders, build orders, revenue, average and median `OrderTotal` per `Region` with `groupby(..., dropna=False).agg(orders=("OrderID", "nunique"), ...)`. *Check:* the `orders` column sums to 196, including the missing-region group.
- [ ] **F11 · Date logic with `.dt`.** Flag shipped orders where `ShippedDate > SLADueDate`, and count late shipments by `ShipMethod`. Treat unshipped orders as "not yet shipped", not as late. *Check:* blank ship dates are excluded from the late count rather than silently counted as on time.
- [ ] **F12 · Find and remove duplicates deliberately.** On each regional sheet of [CleaningUpData.xlsx](https://github.com/yash9614/xlr__/blob/main/CleaningUpData.xlsx), count `duplicated().sum()`, inspect the repeated rows, then `drop_duplicates()`. *Check:* East 8, North 27 and South 15 repeated rows; West 0. Compare the `Total` sum before and after, and explain why removing them matters.
- [ ] **F13 · Missing values with intent.** On [Customers-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Customers-01.xlsx), compute the missing rate per column, then decide for `Region`: keep as "Unknown", or leave missing. Do **not** fill `Region` with its mode. *Check:* `Region` is about two-thirds missing (60 of 91), and you can say why filling it would invent data (see [missing-data mechanisms](#high-yield-statistics-concepts-for-pandas)).
- [ ] **F14 · Modern pandas 2.x rules.** Take one solution above and confirm it follows these rules: select and assign with `.loc[rows, "col"]`, never `df[rows]["col"] = ...`; no `inplace=True`; `pd.concat` instead of the removed `DataFrame.append()`; `.items()` instead of the removed `.iteritems()`; `groupby().agg()` / `.transform()` instead of `groupby().apply()` where they do the job. In pandas 2.x you can opt into Copy-on-Write with `pd.options.mode.copy_on_write = True` (it is the default from pandas 3.0), which makes chained assignment fail loudly instead of silently doing nothing.

**Level 0–1 done when:** you can load any of these files with correct types, list its data-quality issues before cleaning, and produce a grouped summary whose counts reconcile to the source rows.

## Pattern-by-Pattern Industry Playbook

Eight patterns cover most day-to-day pandas work. For each one: the modern idiom, the Excel equivalent in [`xlr__`](https://github.com/yash9614/xlr__), two or three practice questions from this tracker, and the pitfalls that cause wrong numbers in production. Question IDs link to the same pages as the tracked lines below.

### 1. Groupby + `transform()` ("compare row to group")

`transform()` returns a result the same length as the input, so each row keeps its group statistic beside it. Use it to compare a row with its group average, or to compute a share of the group total, without a second merge.

```python
df = df.assign(
    dept_avg=lambda d: d.groupby("department")["salary"].transform("mean"),
    share_of_dept=lambda d: d["salary"] / d.groupby("department")["salary"].transform("sum"),
)
above_avg = df.loc[df["salary"] > df["dept_avg"]]
```

- **Excel equivalent:** a PivotTable average by department looked up back onto each row, or `AVERAGEIF` per row ([Day 7: conditional aggregation](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-7-conditional-aggregation-countifs-sumifs-averageifs-database-functions-and-3d-references), [Day 11: PivotTables](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-11-pivottables-building-summarizing-and-grouping)).
- **Practice:** [StrataScratch 9917 Average Salaries](https://platform.stratascratch.com/coding/9917-average-salaries) · [StrataScratch 2001 Share of Loan Balance](https://platform.stratascratch.com/coding/2001-share-of-loan-balance) · [StrataScratch 10315 Cities With The Most Expensive Homes](https://platform.stratascratch.com/coding/10315-cities-with-the-most-expensive-homes)
- **Why it matters & pitfalls:** group comparisons drive "above average", "share of total" and normalisation checks. `groupby().apply()` can do the same thing but is slower and harder to read, so prefer `transform()`. `transform("mean")` skips `NaN`, so a group average is over non-missing rows only. By default `groupby` drops rows whose group key is missing (`dropna=True`); pass `dropna=False` when missing keys are meaningful.

### 2. Joins & Anti-joins

`merge()` is the pandas lookup and join. An anti-join keeps the rows on one side that have no match on the other. Always state the expected relationship with `validate=`, and check row counts before and after.

```python
enriched = orders.merge(customers, on="CustomerID", how="left", validate="many_to_one", indicator=True)
unmatched = enriched.loc[enriched["_merge"] == "left_only"].drop(columns="_merge")

never_ordered = customers.merge(orders[["CustomerID"]].drop_duplicates(), on="CustomerID",
                                how="left", indicator=True)
never_ordered = never_ordered.loc[never_ordered["_merge"] == "left_only"]
```

- **Excel equivalent:** `XLOOKUP` / `VLOOKUP` for lookups, and Power Query Merge with a Left Anti join kind ([Day 9: lookups](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-9-lookups-vlookup-hlookup-indexmatch-and-xlookup), [Day 18: Power Query append, merge, folder imports and refresh](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-18-power-query-append-merge-folder-imports-and-refresh)).
- **Practice:** [LeetCode #183 Customers Who Never Order](https://leetcode.com/problems/customers-who-never-order/) · [LeetCode #607 Sales Person](https://leetcode.com/problems/sales-person/) · [LeetCode #175 Combine Two Tables](https://leetcode.com/problems/combine-two-tables/)
- **Why it matters & pitfalls:** lookups and "missing from the other list" checks are everyday reconciliation work. If the right table has duplicate keys, a left merge silently multiplies rows (join fan-out) and inflates sums; `validate="many_to_one"` turns that into an error. Key columns with different dtypes (text `"001"` vs number `1`) or hidden spaces fail to match without an error. `indicator=True` shows exactly which rows matched.

### 3. Latest record & Deduplication

Keep one row per business key: sort by the key and the timestamp, then drop duplicates. This is the pandas form of a "current snapshot" from slowly changing data.

```python
latest = (
    df.sort_values(["CustomerID", "UpdatedAt", "RecordID"])
      .drop_duplicates(subset="CustomerID", keep="last")
)
df.duplicated(subset="OrderID").sum()   # audit before dropping anything
```

- **Excel equivalent:** Remove Duplicates, or sort by date and keep the last row per key; Power Query can group by key and take the latest row ([Day 5: sorting, filtering, duplicates](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-5-sorting-filtering-duplicates-subtotals-and-data-validation)).
- **Practice:** [StrataScratch 10299 Finding Updated Records](https://platform.stratascratch.com/coding/10299-finding-updated-records) · [LeetCode #1890 The Latest Login in 2020](https://leetcode.com/problems/the-latest-login-in-2020/) · [StrataScratch 2003 Recent Refinance Submissions](https://platform.stratascratch.com/coding/2003-recent-refinance-submissions)
- **Why it matters & pitfalls:** duplicate rows double-count revenue, and stale rows report old attributes. `drop_duplicates()` keeps the first row in the *current* order, so sort first and add a tie-breaker column so reruns are deterministic. `keep="last"` means last in the sorted order, not latest in time, unless you sorted ascending by time. Count duplicates before removing them, and record how many rows were dropped.

### 4. Ranking & Top-N per group

Rank within each group, then keep the top N. Decide how ties are handled before you write the code, because the rank method changes who is included.

```python
ranked = df.assign(
    rnk=lambda d: d.groupby("department")["salary"].rank(method="dense", ascending=False)
)
top3 = ranked.loc[ranked["rnk"] <= 3].sort_values(["department", "rnk"])

top3_rows = df.sort_values("salary", ascending=False).groupby("department").head(3)
best_per_region = df.groupby("Region", dropna=False)["OrderTotal"].nlargest(3)
```

- **Excel equivalent:** `RANK` / `RANK.EQ`, `LARGE`, and sorting plus Top 10 filters in a PivotTable ([Day 5: sorting, filtering](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-5-sorting-filtering-duplicates-subtotals-and-data-validation), [Day 11: PivotTables](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-11-pivottables-building-summarizing-and-grouping)).
- **Practice:** [StrataScratch 2019 Top 2 Users With Most Calls](https://platform.stratascratch.com/coding/2019-top-2-users-with-most-calls) · [StrataScratch 10555 Top 2 Highest-Selling Items](https://platform.stratascratch.com/coding/10555-top-2-highest-selling-items) · [LeetCode #185 Department Top Three Salaries](https://leetcode.com/problems/department-top-three-salaries/)
- **Why it matters & pitfalls:** leaderboards, top products and top customers are standard requests. Tie methods differ: pandas `rank(method="min")` matches SQL `RANK()` (ties share a rank, then a gap), `"dense"` matches `DENSE_RANK()` (no gap), `"first"` matches `ROW_NUMBER()` by order of appearance, and the default `"average"` matches neither. `groupby().head(n)` returns exactly N rows per group and breaks ties by row order, while `rank() <= n` keeps ties. `nlargest()` keeps ties by order too (`keep="first"`).

### 5. Time series, Period-over-Period & Rolling Stats

Bucket events into periods, then compare each period with the one before, or smooth it with a rolling window. Make sure every period exists, including periods with no activity.

```python
monthly = (
    df.set_index("OrderDate")["OrderTotal"].resample("MS").sum()
)
report = monthly.to_frame("revenue").assign(
    prev_month=lambda d: d["revenue"].shift(1),
    mom_change=lambda d: d["revenue"].pct_change(fill_method=None),
    rolling_3m=lambda d: d["revenue"].rolling(3, min_periods=1).mean(),
)
```

- **Excel equivalent:** PivotTable date grouping, a "previous month" column, and moving-average trendlines or formulas ([Day 10: date and time functions](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-10-date-and-time-functions), [Day 11: PivotTables](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-11-pivottables-building-summarizing-and-grouping)).
- **Practice:** [StrataScratch 2024 Unique Users Per Client Per Month](https://platform.stratascratch.com/coding/2024-unique-users-per-client-per-month) · [StrataScratch 2052 User Growth Rate](https://platform.stratascratch.com/coding/2052-user-growth-rate) · [StrataScratch 10319 Monthly Percentage Difference](https://platform.stratascratch.com/coding/10319-monthly-percentage-difference)
- **Why it matters & pitfalls:** month-over-month and week-over-week change is daily reporting work. `shift(1)` means "previous *row*", which is the previous period only if the data is sorted and has no missing periods; build a complete date spine (`resample()` or `reindex()` on a full period range) first. Dates read as strings sort wrongly and break `.dt`. Pass `fill_method=None` to `pct_change()` so gaps are not silently forward-filled. Partial current periods make the latest change look like a drop.

### 6. Missing Data & Data Quality

Measure missingness first, then decide what it means. Drop or fill only with a documented rule, and keep a flag when missingness itself carries information.

```python
missing_rate = df.isna().mean().sort_values(ascending=False)
missing_by_status = df["ShippedDate"].isna().groupby(df["Status"]).mean()

df = df.assign(ship_date_missing=lambda d: d["ShippedDate"].isna())
shipped = df.dropna(subset=["ShippedDate"])
```

- **Excel equivalent:** filtering for blanks, `COUNTBLANK`, and Power Query column-quality checks ([Day 17: Power Query cleaning and transforming](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-17-power-query-cleaning-and-transforming), [Day 19: production Power Query and data quality checks](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-19-production-power-query-parameters-staging-queries-data-quality-checks-and-m-basics)).
- **Practice:** [StrataScratch 2169 Contact Information Completeness](https://platform.stratascratch.com/coding/2169-contact-information-completeness) · [LeetCode #1965 Employees With Missing Information](https://leetcode.com/problems/employees-with-missing-information/) · [LeetCode #577 Employee Bonus](https://leetcode.com/problems/employee-bonus/)
- **Why it matters & pitfalls:** data quality problems flow straight into reported metrics. `fillna(0)` turns "unknown" into "zero" and drags averages down. `dropna()` without `subset=` drops a row if *any* column is missing. Comparisons with missing values are never true (`NaN != NaN`), so use `.isna()` / `.notna()`. Missingness can be structural (an unshipped order has no ship date) rather than an error; see [MCAR, MAR and MNAR](#a-descriptive--eda-use-daily).

### 7. Reshaping: Pivot & Melt

`pivot_table()` turns long data into a report layout; `melt()` turns wide spreadsheet layouts back into tidy long data for grouping and plotting.

```python
report = df.pivot_table(index="Region", columns="Status", values="OrderID",
                        aggfunc="nunique", fill_value=0, margins=True, dropna=False)

long = wide.melt(id_vars="product_id", var_name="store", value_name="price").dropna(subset=["price"])

counts = df.groupby(["Region", "Status"], dropna=False).size().unstack(fill_value=0)
```

- **Excel equivalent:** PivotTables for wide reports, and Power Query Unpivot for wide → long ([Day 11: PivotTables](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-11-pivottables-building-summarizing-and-grouping), [Day 17: Power Query cleaning and transforming](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-17-power-query-cleaning-and-transforming)).
- **Practice:** [LeetCode #1795 Rearrange Products Table](https://leetcode.com/problems/rearrange-products-table/) · [StrataScratch 9881 Titanic Survivors and Non-Survivors](https://platform.stratascratch.com/coding/9881-make-a-report-showing-the-number-of-survivors-and-non-survivors-by-passenger-class) · [StrataScratch 10130 inspections by risk category and type](https://platform.stratascratch.com/coding/10130-find-the-number-of-inspections-for-each-risk-category-by-inspection-type)
- **Why it matters & pitfalls:** stakeholders read wide tables, while pipelines and charts usually need long ones. `pivot_table()` defaults to `aggfunc="mean"`, which is wrong when you meant a sum or a count. `pivot()` fails on duplicate index/column pairs; use `pivot_table()` with an explicit aggregation. Rows with a missing index or column key are dropped unless `dropna=False`. After `melt()`, drop the placeholder missing values that wide layouts often contain.

### 8. Conditional Aggregation & Feature Flags

Turn business rules into boolean columns, then sum or average them. A boolean mean is a rate, which makes conditional KPIs short and auditable.

```python
import numpy as np

df = df.assign(
    is_late=lambda d: d["ShippedDate"] > d["SLADueDate"],
    priority_band=lambda d: np.select(
        [d["Priority"].eq("High"), d["Priority"].eq("Medium")],
        ["P1", "P2"],
        default="P3",
    ),
    size_flag=lambda d: np.where(d["OrderTotal"] >= 500, "large", "standard"),
)
late_rate = df.groupby("ShipMethod")["is_late"].mean()
```

- **Excel equivalent:** `COUNTIFS` / `SUMIFS` / `AVERAGEIFS`, nested `IF` / `IFS`, and conditional formatting rules ([Day 6: logical functions](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-6-logical-functions-if-nested-if-ifs-and-or-switch-and-iferror), [Day 7: conditional aggregation](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-7-conditional-aggregation-countifs-sumifs-averageifs-database-functions-and-3d-references), [Day 3: conditional formatting](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-3-templates-conditional-formatting-and-first-charts)).
- **Practice:** [StrataScratch 2005 Share of Active Users](https://platform.stratascratch.com/coding/2005-share-of-active-users) · [StrataScratch 9781 Processed Ticket Rate By Type](https://platform.stratascratch.com/coding/9781-find-the-rate-of-processed-tickets-for-each-type) · [LeetCode #1907 Count Salary Categories](https://leetcode.com/problems/count-salary-categories/)
- **Why it matters & pitfalls:** SLA, conversion and eligibility rates are built this way. A comparison involving a missing value is `False`, so `ShippedDate > SLADueDate` marks unshipped orders as "not late"; decide whether they belong in the denominator. `.mean()` on a boolean skips missing values, and `.sum()` counts `True` values. Keep flags as real booleans rather than 1/0 text so aggregations behave predictably.

### Lower-priority items in this tracker

Nothing below is removed. These are simply better done after the patterns above:

- **Deprioritize until fundamentals are solid:** [StrataScratch 2054 Consecutive Days](https://platform.stratascratch.com/coding/2054-consecutive-days), [StrataScratch 2059 Player with Longest Streak](https://platform.stratascratch.com/coding/2059-player-with-longest-streak) and [StrataScratch 2131 User Streaks](https://platform.stratascratch.com/coding/2131-user-streaks) (gaps and islands). Streak logic does appear in engagement reporting, but it chains several patterns and is easy to get subtly wrong.
- **Do after the core ranking and time-series patterns:** [StrataScratch 2007 Rank Variance Per Country](https://platform.stratascratch.com/coding/2007-rank-variance-per-country), [StrataScratch 10564 Product Engagement Momentum Shifts](https://platform.stratascratch.com/coding/10564-product-engagement-momentum-shifts) and [LeetCode #3482 Analyze Organization Hierarchy](https://leetcode.com/problems/analyze-organization-hierarchy/). They are good multi-step practice, but less frequent in day-to-day work.
- **Watch for outdated idioms in any solution you copy:** `DataFrame.append()`, `.iteritems()`, `inplace=True`, chained assignment, and `groupby().apply()` where `agg()` or `transform()` is enough.

## Part 1: Easy–Medium

42 questions (15 Easy, 27 Medium), grouped by pattern.

### Group comparisons with groupby + transform (4)

- [ ] **StrataScratch 9917** · [Average Salaries](https://platform.stratascratch.com/coding/9917-average-salaries) · Easy · Group-relative comparison · `groupby().transform('mean')`, compare each row with its group · (also in SQL tracker) · (from practice board)
- [ ] **StrataScratch 10315** · [Cities With The Most Expensive Homes](https://platform.stratascratch.com/coding/10315-cities-with-the-most-expensive-homes) · Medium · Group vs overall average · `groupby().mean()` per city, compare with the overall mean
- [ ] **StrataScratch 2005** · [Share of Active Users](https://platform.stratascratch.com/coding/2005-share-of-active-users) · Medium · Conditional share · combine boolean masks, then take their `.mean()`
- [ ] **StrataScratch 9781** · [Processed Ticket Rate By Type](https://platform.stratascratch.com/coding/9781-find-the-rate-of-processed-tickets-for-each-type) · Medium · Conditional rate per group · `groupby('type')` with a processed flag, divide counts

### Latest record and deduplication (3)

- [ ] **StrataScratch 10299** · [Finding Updated Records](https://platform.stratascratch.com/coding/10299-finding-updated-records) · Easy · Latest record per key · `sort_values` + `drop_duplicates(keep='last')` · (also in SQL tracker)
- [ ] **LeetCode #1890** · [The Latest Login in 2020](https://leetcode.com/problems/the-latest-login-in-2020/) · Easy · Latest event per key within a period · filter with `.dt.year`, then `groupby().max()`
- [ ] **StrataScratch 2003** · [Recent Refinance Submissions](https://platform.stratascratch.com/coding/2003-recent-refinance-submissions) · Medium · Latest record per key, then aggregate · `groupby()['date'].transform('max')` or `sort_values` + `drop_duplicates`

### Merges: anti-joins, self-merges and concat (8)

- [ ] **LeetCode #183** · [Customers Who Never Order](https://leetcode.com/problems/customers-who-never-order/) · Easy · Anti-join · `merge(..., how='left', indicator=True)`, keep `left_only` · (from practice board)
- [ ] **LeetCode #175** · [Combine Two Tables](https://leetcode.com/problems/combine-two-tables/) · Easy · Left merge, keep unmatched rows · `merge(..., how='left')` · (from practice board)
- [ ] **LeetCode #607** · [Sales Person](https://leetcode.com/problems/sales-person/) · Easy · Anti-join through a chain of tables · merge the lookup tables, then exclude matching ids with `isin`
- [ ] **LeetCode #181** · [Employees Earning More Than Their Managers](https://leetcode.com/problems/employees-earning-more-than-their-managers/) · Easy · Self-merge (employee to manager) · `merge(df, df, left_on='managerId', right_on='id')` · (from practice board)
- [ ] **StrataScratch 9891** · [Customer Details](https://platform.stratascratch.com/coding/9891-customer-details) · Easy · Left merge of customers to orders · `merge(..., how='left')`, select columns · (also in SQL tracker) · (from practice board)
- [ ] **StrataScratch 9894** · [Employee and Manager Salaries](https://platform.stratascratch.com/coding/9894-employee-and-manager-salaries) · Medium · Self-merge (employee to manager) · `merge(df, df, ...)`, compare salaries · (also in SQL tracker) · (from practice board)
- [ ] **StrataScratch 10085** · [Meta/Facebook Matching Users Pairs](https://platform.stratascratch.com/coding/10085-facebook-matching-users-pairs) · Medium · Self-merge for pairs · self `merge` on shared attributes, keep `id_x < id_y`
- [ ] **StrataScratch 9813** · [Make the friends network symmetric](https://platform.stratascratch.com/coding/9813-make-the-friends-network-symmetric) · Medium · Stack a table with its reverse · `concat` the frame with its swapped columns, `drop_duplicates`

### Reshaping: pivot, melt, crosstab (3)

- [ ] **LeetCode #1795** · [Rearrange Products Table](https://leetcode.com/problems/rearrange-products-table/) · Easy · Unpivot wide to long · `melt`, drop missing prices
- [ ] **StrataScratch 9881** · [Titanic Survivors and Non-Survivors](https://platform.stratascratch.com/coding/9881-make-a-report-showing-the-number-of-survivors-and-non-survivors-by-passenger-class) · Medium · Cross-tab of counts · `crosstab` or `pivot_table(aggfunc='size')`
- [ ] **StrataScratch 10130** · [Find the number of inspections for each risk category by inspection type](https://platform.stratascratch.com/coding/10130-find-the-number-of-inspections-for-each-risk-category-by-inspection-type) · Medium · Highest category per key, then cross-tab · rank risk categories, keep the highest per inspection, then `pivot_table`

### Time series: bucketing, period change, sessions (7)

- [ ] **StrataScratch 2024** · [Unique Users Per Client Per Month](https://platform.stratascratch.com/coding/2024-unique-users-per-client-per-month) · Easy · Monthly buckets, distinct counts · `.dt.month`, `groupby().nunique()`
- [ ] **StrataScratch 2052** · [User Growth Rate](https://platform.stratascratch.com/coding/2052-user-growth-rate) · Easy · Period-over-period growth by group · count active users per account and month, compare the two months
- [ ] **LeetCode #3220** · [Odd and Even Transactions](https://leetcode.com/problems/odd-and-even-transactions/) · Medium · Daily buckets, conditional sums · `pivot_table` by date and odd/even flag, `fillna(0)`
- [ ] **StrataScratch 2020** · [Call Declines](https://platform.stratascratch.com/coding/2020-call-declines) · Medium · Month-over-month change by group · monthly counts per company, `diff` or self-merge on month
- [ ] **StrataScratch 10352** · [Users By Average Session Time](https://platform.stratascratch.com/coding/10352-users-by-avg-session-time) · Medium · Pair events, then average durations · split load/exit events, align per user and day, subtract timestamps · (from practice board)
- [ ] **LeetCode #3586** · [Find COVID Recovery Patients](https://leetcode.com/problems/find-covid-recovery-patients/) · Medium · Event order over time · compare each patient's first positive test with later negative tests
- [ ] **LeetCode #1204** · [Last Person to Fit in the Bus](https://leetcode.com/problems/last-person-to-fit-in-the-bus/) · Medium · Running total · `sort_values`, `cumsum()`, filter by the limit, take the last row · (also in SQL tracker) · (from practice board)

### Strings, regex and explode (3)

- [ ] **StrataScratch 9817** · [Count Occurrences Of Words In Drafts](https://platform.stratascratch.com/coding/9817-find-the-number-of-times-each-word-appears-in-drafts) · Medium · Word counts across text · `.str.lower().str.split()`, `explode()`, `value_counts()`
- [ ] **StrataScratch 10049** · [Reviews of Categories](https://platform.stratascratch.com/coding/10049-reviews-of-categories) · Medium · Split a multi-value field, then aggregate · `.str.split(';')`, `explode()`, `groupby().sum()`
- [ ] **LeetCode #3475** · [DNA Pattern Recognition](https://leetcode.com/problems/dna-pattern-recognition/) · Medium · Regex flags · `.str.contains()` with `^` and `$` anchors

### Ranking, top-N per group and shares (10)

- [ ] **StrataScratch 10353** · [Workers With The Highest Salaries](https://platform.stratascratch.com/coding/10353-workers-with-the-highest-salaries) · Easy · Overall maximum, then merge · `.max()` on salary, filter, `merge` to get department · (also in SQL tracker) · (from practice board)
- [ ] **StrataScratch 10354** · [Most Profitable Companies](https://platform.stratascratch.com/coding/10354-most-profitable-companies) · Medium · Top 3 with ties · `rank(method='dense', ascending=False)`, keep rank <= 3, sort · (also in SQL tracker) · (from practice board)
- [ ] **StrataScratch 10159** · [Ranking Most Active Guests](https://platform.stratascratch.com/coding/10159-ranking-most-active-guests) · Medium · Ranking with ties · aggregate per guest, then `rank()`
- [ ] **StrataScratch 10351** · [Activity Rank](https://platform.stratascratch.com/coding/10351-activity-rank) · Medium · Ranking after aggregation · `groupby().sum()`, then `rank(ascending=False)`
- [ ] **StrataScratch 2019** · [Top 2 Users With Most Calls](https://platform.stratascratch.com/coding/2019-top-2-users-with-most-calls) · Medium · Top-N per group · `groupby().rank(...)`, keep rank <= N
- [ ] **StrataScratch 9897** · [Highest Salary In Department](https://platform.stratascratch.com/coding/9897-highest-salary-in-department) · Medium · Top per group · `groupby('department')['salary'].transform('max')`, keep matching rows · (also in SQL tracker) · (from practice board)
- [ ] **LeetCode #570** · [Managers with at Least 5 Direct Reports](https://leetcode.com/problems/managers-with-at-least-5-direct-reports/) · Medium · Count per group, then merge back · `groupby('managerId').size()`, filter `>= 5`, `merge` for names · (from practice board)
- [ ] **StrataScratch 10555** · [Top 2 Highest-Selling Items](https://platform.stratascratch.com/coding/10555-top-2-highest-selling-items) · Medium · Top-N per group on an aggregate · `groupby` totals, rank within category, tie-break by name
- [ ] **StrataScratch 2001** · [Share of Loan Balance](https://platform.stratascratch.com/coding/2001-share-of-loan-balance) · Medium · Percent of group total · `groupby().transform('sum')`, divide
- [ ] **LeetCode #3421** · [Find Students Who Improved](https://leetcode.com/problems/find-students-who-improved/) · Medium · First vs latest value per group · `sort_values` by date, `groupby().agg(['first','last'])` · (also in SQL tracker)

### Missing data and conditional logic (4)

- [ ] **StrataScratch 2169** · [Contact Information Completeness](https://platform.stratascratch.com/coding/2169-contact-information-completeness) · Easy · Missing-value rate · `isna().mean()`
- [ ] **LeetCode #1965** · [Employees With Missing Information](https://leetcode.com/problems/employees-with-missing-information/) · Easy · Missing info across tables · `merge(how='outer')`, then `isna().any(axis=1)`
- [ ] **LeetCode #577** · [Employee Bonus](https://leetcode.com/problems/employee-bonus/) · Easy · Left merge, NULL handling · `merge(..., how='left')`, filter with `.isna()` or a comparison · (also in SQL tracker) · (from practice board)
- [ ] **LeetCode #1907** · [Count Salary Categories](https://leetcode.com/problems/count-salary-categories/) · Medium · Bucketing that keeps empty buckets · `pd.cut` or masks, then reindex to all categories · (also in SQL tracker)

## Part 2: Hard

16 questions that chain several patterns, such as group comparisons with top-N, period-over-period change, retention, gaps and islands, rolling windows and hierarchy traversal.

### Group comparisons and top-N per group (4)

- [ ] **StrataScratch 9985** · [Above Average But Not At The Top](https://platform.stratascratch.com/coding/9985-above-average-but-not-at-the-top) · Hard · Group comparison + top-N per group · `transform('mean')` plus `groupby().rank()`
- [ ] **LeetCode #185** · [Department Top Three Salaries](https://leetcode.com/problems/department-top-three-salaries/) · Hard · Top-N distinct per group · `groupby().rank(method='dense')`
- [ ] **StrataScratch 2147** · [Most Expensive And Cheapest Wine With Ties](https://platform.stratascratch.com/coding/2147-most-expensive-and-cheapest-wine-with-ties) · Hard · Top and bottom per group with ties · reshape the two region columns, `rank` in both directions
- [ ] **StrataScratch 10042** · [Top 3 Wineries In The World](https://platform.stratascratch.com/coding/10042-top-3-wineries-in-the-world) · Hard · Top-N per group on an aggregate · `groupby().mean()`, then `groupby().rank()`

### Period-over-period change and retention (4)

- [ ] **StrataScratch 10319** · [Monthly Percentage Difference](https://platform.stratascratch.com/coding/10319-monthly-percentage-difference) · Hard · Month-over-month change · monthly `groupby`, then `pct_change()` · (also in SQL tracker)
- [ ] **StrataScratch 9957** · [Find how the average male height changed between each Olympics from 1896 to 2016](https://platform.stratascratch.com/coding/9957-find-how-the-average-male-height-changed-between-each-olympics-from-1896-to-2016) · Hard · Change vs previous period · `groupby().mean()`, `shift(1)`
- [ ] **StrataScratch 9637** · [Growth of Airbnb](https://platform.stratascratch.com/coding/9637-growth-of-airbnb) · Hard · Year-over-year growth · yearly counts, `pct_change()`
- [ ] **StrataScratch 2053** · [Retention Rate](https://platform.stratascratch.com/coding/2053-retention-rate) · Hard · Monthly retention · active users per month, match each month to the next · (also in SQL tracker)

### Gaps and islands, streaks (3)

*Deprioritize until fundamentals are solid:* do these three after the [High-ROI must-dos](#high-roi-must-do-questions) and the core patterns (see [Lower-priority items](#lower-priority-items-in-this-tracker)).

- [ ] **StrataScratch 2054** · [Consecutive Days](https://platform.stratascratch.com/coding/2054-consecutive-days) · Hard · Gaps and islands: consecutive days · dedupe days, `diff()`, cumulative island id · (also in SQL tracker)
- [ ] **StrataScratch 2059** · [Player with Longest Streak](https://platform.stratascratch.com/coding/2059-player-with-longest-streak) · Hard · Gaps and islands: win streaks · flag streak breaks with `shift`, then group the runs
- [ ] **StrataScratch 2131** · [User Streaks](https://platform.stratascratch.com/coding/2131-user-streaks) · Hard · Gaps and islands: longest streaks · dedupe days, build island ids, longest streak per user

### Rolling windows, rank changes and trend shifts (3)

- [ ] **StrataScratch 10314** · [Revenue Over Time](https://platform.stratascratch.com/coding/10314-revenue-over-time) · Hard · Rolling window over months · monthly totals, `rolling(3).mean()` · (also in SQL tracker)
- [ ] **StrataScratch 2007** · [Rank Variance Per Country](https://platform.stratascratch.com/coding/2007-rank-variance-per-country) · Hard · Rank change between periods · rank within each month, merge the months, compare ranks
- [ ] **StrataScratch 10564** · [Product Engagement Momentum Shifts](https://platform.stratascratch.com/coding/10564-product-engagement-momentum-shifts) · Hard · Trend reversals · monthly active users, signs of `diff()`, count consecutive runs

### Text patterns and hierarchies (2)

- [ ] **StrataScratch 9814** · [Counting Instances in Text](https://platform.stratascratch.com/coding/9814-counting-instances-in-text) · Hard · Regex counts across rows · `.str.count()` with word boundaries, case-insensitive
- [ ] **LeetCode #3482** · [Analyze Organization Hierarchy](https://leetcode.com/problems/analyze-organization-hierarchy/) · Hard · Hierarchy traversal · repeated self-merges to walk manager chains · (also in SQL tracker)

## High-Yield Statistics Concepts for Pandas

Statistics belongs in a pandas workflow wherever it changes a decision: which average to report, whether an outlier is an error, whether a difference is real, and whether a comparison is fair. The concepts below come from [`MUST_KNOW_CONCEPTS.md`](https://github.com/yash9614/st_aats1/blob/main/MUST_KNOW_CONCEPTS.md) in [`yash9614/st_aats1`](https://github.com/yash9614/st_aats1), with links to the deeper notes. Use them on the cleaned Orders data from the Level 0–1 exercises.

### A. Descriptive & EDA (use daily)

| Concept | Pandas idiom | Decision it affects | Notes |
| --- | --- | --- | --- |
| Mean, median, mode | `df["OrderTotal"].mean()`, `.median()`, `.mode()`; `groupby(...)["OrderTotal"].agg(["mean", "median"])` | Which "typical" value to report | [Choosing a measure of central tendency](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md#choosing-a-measure-of-central-tendency) |
| Variance and SD | `.var()`, `.std()` (sample, $n-1$ by default); `ddof=0` for the population version | Spread, and inputs to standard errors | [Measures of dispersion](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md#measures-of-dispersion) |
| IQR and five-number summary | `df["OrderTotal"].describe()` gives count, mean, std, min, 25%, 50%, 75%, max; `q1, q3 = s.quantile([0.25, 0.75])` | Robust spread for skewed money data | [Percentiles, quartiles and the five-number summary](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md#percentiles-quartiles-and-the-five-number-summary) |
| Skewness | `s.skew()`; compare `s.mean()` with `s.median()` | Mean > median suggests right skew, so report the median too | [Histograms, KDE and skewness](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md#histograms-kde-and-skewness) |
| Pearson vs Spearman correlation | `df[["Units", "OrderTotal"]].corr()` vs `.corr(method="spearman")` | Linear vs monotonic association; Spearman is less sensitive to outliers | [Covariance and correlation](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md#covariance-and-correlation) |
| Outliers: IQR fences before z-scores | `iqr = q3 - q1`; `s.between(q1 - 1.5*iqr, q3 + 1.5*iqr)` to flag values outside the fences | Outliers inflate the SD, which can hide them from $\lvert z \rvert > 3$ | [IQR method](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_outliers.md#iqr-method), [outlier masking](https://github.com/yash9614/st_aats1/blob/main/MUST_KNOW_CONCEPTS.md#data-design-and-robustness-round-3) |
| Missing-data mechanisms (MCAR / MAR / MNAR) | `df.isna().mean()`; `df["ShippedDate"].isna().groupby(df["Status"]).mean()` to see where missingness concentrates | Whether dropping or filling rows is safe | [5. Missing data](https://github.com/yash9614/st_aats1/blob/main/data_types_sampling_missing_data.md#5-missing-data) |

```python
s = orders["OrderTotal"]
q1, q3 = s.quantile([0.25, 0.75])
iqr = q3 - q1
orders = orders.assign(outlier_iqr=~s.between(q1 - 1.5 * iqr, q3 + 1.5 * iqr))
orders["outlier_iqr"].sum()
```

In the Orders files, a blank `ShippedDate` is structural: it belongs to Approved, New and Cancelled orders. Dropping those rows would bias any "orders by status" view, so flag them instead of deleting them.

### B. Inference & Experiments

| Concept | Pandas idiom | Decision it affects | Notes |
| --- | --- | --- | --- |
| CLT | Means of repeated samples (`df.sample(n, replace=True)` in a loop) become approximately normal | Why averages are comparable across large groups | [Sampling distribution and the CLT](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#sampling-distribution-and-the-clt) |
| Standard error | `s.std() / np.sqrt(s.count())` | How precise a group mean is; small groups have large SEs | [Sampling and inference in MUST_KNOW](https://github.com/yash9614/st_aats1/blob/main/MUST_KNOW_CONCEPTS.md#sampling-and-inference) |
| Confidence intervals | `m = s.mean(); se = s.std() / np.sqrt(s.count()); (m - 1.96*se, m + 1.96*se)` for large $n$ | Report a range, not just a point | [Confidence intervals](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#confidence-intervals) |
| p-values (and what they are not) | `scipy.stats.ttest_ind(a, b)` on two groups built with boolean masks | A p-value is $P(\text{data this extreme} \mid H_0)$, **not** the probability that $H_0$ is true | [p-Value](https://github.com/yash9614/st_aats1/blob/main/inferential_statistics.md#p-value), [talking about p-values](https://github.com/yash9614/st_aats1/blob/main/communicating_uncertainty.md#better-ways-to-talk-about-p-values) |
| Type I / II errors and power | Compare group sizes with `groupby().size()` before testing | Small samples miss real effects; many tests create false ones | [Type I and Type II errors](https://github.com/yash9614/st_aats1/blob/main/inferential_statistics.md#type-i-and-type-ii-errors), [power](https://github.com/yash9614/st_aats1/blob/main/inferential_statistics.md#statistical-power--effect-size) |
| A/B testing basics | `df.groupby("variant")["converted"].agg(["count", "mean"])`, plus a check that the split is as designed | Randomization, one primary metric, planned sample size, no peeking | [A/B Testing](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md), [designing a trustworthy experiment](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md#designing-a-trustworthy-experiment) |
| Multiple testing awareness | Count how many segments or metrics you compared | Testing many slices guarantees some "significant" results by chance | [Hypothesis testing and experiments in MUST_KNOW](https://github.com/yash9614/st_aats1/blob/main/MUST_KNOW_CONCEPTS.md#hypothesis-testing-and-experiments) |

### C. Regression & Modeling Foundations

| Concept | Pandas idiom | Decision it affects | Notes |
| --- | --- | --- | --- |
| OLS intuition | Build the modelling table with `X = df[["Units", "DiscountRate"]]`, `y = df["OrderTotal"]`; fit with statsmodels or scikit-learn | A line that minimizes squared residuals | [Simple and multiple linear regression](https://github.com/yash9614/st_aats1/blob/main/regression_correlation.md#simple-and-multiple-linear-regression) |
| $R^2$ | `model.score(X, y)` in scikit-learn, or `resid` calculations from predictions | Share of variance explained, not proof of a good model | [Regression and models in MUST_KNOW](https://github.com/yash9614/st_aats1/blob/main/MUST_KNOW_CONCEPTS.md#regression-and-models) |
| Residual diagnostics | `resid = y - y_pred`; `resid.describe()`; plot residuals vs fitted values | Check linearity, constant variance and outliers | [Assumptions (LINE) and how to check them](https://github.com/yash9614/st_aats1/blob/main/regression_correlation.md#assumptions-line-and-how-to-check-them) |
| Bias-variance | Compare train and test scores from a split | Underfitting vs overfitting | [Bias-variance](https://github.com/yash9614/st_aats1/blob/main/model_evaluation_metrics.md#bias-variance-underfitting-vs-overfitting) |
| Precision, recall, F1 | `pd.crosstab(y_true, y_pred)` as a confusion matrix, then compute the metrics | Which error is more costly | [Classification metrics](https://github.com/yash9614/st_aats1/blob/main/model_evaluation_metrics.md#classification-metrics) |
| Cross-validation | Keep time order with a time-based split; never let future rows train a model for the past | Honest estimate of performance on new data | [Cross-validation types](https://github.com/yash9614/st_aats1/blob/main/model_evaluation_metrics.md#cross-validation-types) |

### D. Practical Data Issues

| Concept | Pandas idiom | Decision it affects | Notes |
| --- | --- | --- | --- |
| Simpson's paradox | Compare `df.groupby("Segment")[metric].mean()` with the overall mean | A pooled trend can reverse inside every subgroup | [Simpson's paradox casebook](https://github.com/yash9614/st_aats1/blob/main/stats_casebook_worked_problems.md#simpsons-paradox) |
| Sampling bias | Check `df["Region"].value_counts(normalize=True)` against the known population mix | Who is missing from the data matters more than how many rows there are | [Sampling and bias](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#sampling-and-bias) |
| Regression to the mean | Track extreme groups over the next period with `shift()` / `pct_change()` | Extreme results partly bounce back, so use a control group | [Regression to the mean](https://github.com/yash9614/st_aats1/blob/main/docs/pdf_notes/practical_statistics_for_data_scientists/book_deep_dives.md#2-regression-to-the-mean) |
| When to use robust statistics | Prefer `.median()`, IQR fences and `.corr(method="spearman")` for skewed data or outliers | Means and SDs mislead when a few values dominate | [Estimates of location](https://github.com/yash9614/st_aats1/blob/main/docs/pdf_notes/practical_statistics_for_data_scientists/ch01_exploratory_data_analysis.md#2-estimates-of-location-the-typical-value) |

## Excel ↔ Pandas Overlaps

You already know these operations from Excel. The pandas column is the repeatable version of the same idea. Links go to the matching day in the [`xlr__` Excel tracker](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md).

| Excel | Pandas equivalent | When to prefer pandas | Excel tracker |
| --- | --- | --- | --- |
| `SUMIF` / `AVERAGEIF` / `COUNTIF` | `groupby().agg()` or boolean masks + `.mean()` | Large data or repeated logic | [Day 7: conditional aggregation](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-7-conditional-aggregation-countifs-sumifs-averageifs-database-functions-and-3d-references) |
| `VLOOKUP` / `XLOOKUP` | `merge()` (left join) | Multiple keys or complex joins | [Day 9: lookups](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-9-lookups-vlookup-hlookup-indexmatch-and-xlookup) |
| PivotTable | `pivot_table()` or `groupby()` + `unstack()` | Automation or large data | [Day 11: PivotTables](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-11-pivottables-building-summarizing-and-grouping) |
| Remove Duplicates | `drop_duplicates()` | Programmatic cleaning | [Day 5: sorting, filtering, duplicates](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-5-sorting-filtering-duplicates-subtotals-and-data-validation) |
| Filter / AutoFilter | Boolean indexing (`.loc[mask]`, `.query()`) | Complex or reusable filters | [Day 5: sorting, filtering, duplicates](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-5-sorting-filtering-duplicates-subtotals-and-data-validation) |
| Text to Columns / Flash Fill | `.str.split()`, `.str.extract()` | Messy text at scale | [Day 8: text functions and cleaning text](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-8-text-functions-and-cleaning-text) |
| Power Query append | `pd.concat()` | Repeated ETL | [Day 18: Power Query append, merge, folder imports and refresh](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-18-power-query-append-merge-folder-imports-and-refresh) |
| Conditional formatting rules | Boolean columns + later visualization | When you need the logic itself | [Day 3: conditional formatting](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-3-templates-conditional-formatting-and-first-charts) |
| `RANK` / `LARGE` | `rank()`, `nlargest()` | Ranking within groups | [Day 5: sorting, filtering, duplicates](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-5-sorting-filtering-duplicates-subtotals-and-data-validation) |

Excel remains excellent for ad-hoc exploration and stakeholder handoff. Pandas wins when the logic must be repeatable, version-controlled, or run on larger data.

## When to Stay in Excel vs Move to Pandas, and How to Combine Both

**Stay in Excel when:**
- The question is a one-off and a stakeholder wants to click through the numbers, filter and pivot themselves.
- The deliverable is a formatted workbook, a PivotTable dashboard or a small model with what-if inputs.
- The data fits comfortably in a sheet and the logic is unlikely to be rerun.

**Move to pandas when:**
- The same cleaning or report runs every week or month, or on several files (for example the three monthly Orders CSVs).
- The logic must be reviewed, version-controlled and rerun exactly, including joins with `validate=`, deduplication rules and data-quality checks.
- The data is too large or too messy for comfortable manual work, or the output feeds a model, a database or an automated pipeline.

**Combine both:**
1. Land raw files unchanged, and do repeatable cleaning, joins and aggregations in a pandas notebook or script.
2. Add checks in pandas: row counts before and after each step, duplicate counts, missing rates, and totals that reconcile to the source.
3. Export the final tables with `DataFrame.to_excel()` (or CSV) for stakeholders who work in Excel, and let them build PivotTables and charts on top.
4. When Excel and pandas results disagree, compare at the same grain (same filters, same grouping) before changing either one. The [SQL ↔ Excel bridge](question_tracker.md#6-sql--excel-xlr__-bridge-how-both-work-together-in-industry) in the SQL tracker applies the same handoff rule to SQL.

## Modern Pandas 2.x Production Checklist

- Read with explicit `dtype` for IDs and codes, and `parse_dates` for dates; confirm dtypes with `.dtypes` straight after loading.
- Profile before cleaning: `.shape`, `.info()`, `.isna().mean()`, `.nunique()`, `.value_counts(dropna=False)`.
- Keep raw data unchanged; build cleaned tables with `.assign()` and method chaining.
- Select and assign with `.loc[rows, "col"]`; never use chained indexing like `df[rows]["col"] = ...`.
- Avoid `inplace=True`; assign the result back instead.
- Use `pd.concat()` instead of the removed `DataFrame.append()`, and `.items()` instead of the removed `.iteritems()`.
- Check every merge with `validate=` and compare row counts before and after; use `indicator=True` for anti-joins and match audits.
- Sort with a tie-breaker before `drop_duplicates()`, and log how many rows were removed.
- Pass `dropna=False` to `groupby()` when missing group keys matter, and state the tie method of `rank()` explicitly.
- Record missing-value decisions, and reconcile final totals and row counts to the source before sharing results.
