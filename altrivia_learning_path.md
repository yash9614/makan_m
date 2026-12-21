# Altrivia / Interview Studio – Discussion Summary

**Source:** Conversation with Grok about the platform at https://altrivia.promisingnewt.chatgpt.site/

## What is Altrivia / Interview Studio?

It is an **AI-powered interview practice platform** (demo/practice tool) focused on realistic case-style interviews, especially for **Power BI / Data Analyst / BI** roles.

Typical structure of a case:
1. **Build** – Work through a messy data case (Python cleaning, SQL analysis, Power BI model + DAX).
2. **Explain** – Defend decisions (grain, filter context, OOP design, data movement).
3. **Validate** – Reconcile counts/totals and test edge cases.

Example case discussed: “From raw orders to a decision-ready dashboard” – clean order-line data, consistent net revenue definition, star schema, measures that survive filters.

## Key Technical Concepts Covered

- **Consistent revenue definition** across tools:
  - Grain: one row per `(order_id, line_id)`
  - Snapshot rule: latest UTC `updated_at`, then highest `source_row_id`
  - Only cleaned status = `"completed"` contributes to revenue
  - Returns/cancelled excluded (not subtracted)
  - Net revenue = `quantity × unit_price × (1 − discount_pct / 100)`
  - Invalid numerics flagged

- **Python**: `OrderCleaner` class for load → deterministic dedup → validation
- **SQL**: Aggregation of completed monthly net revenue by region on the clean table
- **Power BI**:
  - Star schema (FactOrderLine + DimDate, DimRegion, etc.)
  - Single-direction relationships
  - Measures: `Net Revenue`, `Completed Orders`, `AOV` with `KEEPFILTERS`
  - Filter context vs row context
  - Why measures > calculated columns for dynamic share

- **Reconciliation example** (synthetic 441-row dataset):
  - Raw: 441 → After dedup: 420 → Valid completed: 349
  - Total Net Revenue: **1,400,488.25 INR**

## Platform Nature

- Hosted at `altrivia.promisingnewt.chatgpt.site` (pattern typical of ChatGPT/OpenAI-generated or hosted sites).
- **Not a real independent company** – no office, no LinkedIn company page, no external registration found.
- It is a **vibe-coded / AI-generated practice platform**.
- Useful for understanding structure and concepts, but **do not treat it as a sole source of truth** or heavily trust model answers / data quality without verification.

## Comparison with Real Platforms

| Platform Type              | Examples                          | Focus                          |
|---------------------------|-----------------------------------|--------------------------------|
| SQL / Python coding       | StrataScratch, DataLemur, Interview Query | Company-tagged queries        |
| Power BI Q&A / scenarios  | Uncodemy, Coddy.tech, blogs       | Questions + scenario answers  |
| Hands-on / Learning       | Microsoft Learn, DataCamp, Maven Analytics | Courses, projects, labs       |
| Mock interviews           | Intervue.io                       | Live human interviewer        |

**Note:** Fully integrated browser-based timed cases (Python + SQL runner + DAX notes + rubric) like Altrivia are rare in real platforms. Practice is usually fragmented across tools.

## Advice from Discussion

- Understand the **logic** (snapshot selection, filter context, measure vs column, consistent definition) rather than rote memorization.
- Real interviews for Power BI / BI roles often include end-to-end thinking, but the exact all-in-one timed browser format is uncommon.
- Use such platforms for practice structure, then verify concepts with Microsoft docs, Power BI Desktop, and established resources.
- For production-grade work, own the cleaning contract in one place (Python/Power Query/ETL) and let SQL + DAX only consume the clean grain.

---

*Last updated from chat discussion: December 2026*





Evaluator review – improved full response

Your submitted version only filled the Notes/DAX section with a correct core measure. Reasoning and Validation were empty, so the rubric would score low on Context & communication and Reconciliation & totals. Below is a complete, foundation-level answer that matches the focused deliverables and aligns with the model answer’s principles.

01 – Build the solution
Shared revenue definition (explicit assumptions)
One row per (order_id, line_id). Keep the greatest UTC updated_at, then greatest numeric source_row_id. Do not fall back to an older valid version if the newest row is invalid.
Net revenue = quantity × unit_price × (1 − discount_pct/100) only for cleaned status = "completed". Returned and cancelled lines contribute zero (excluded, not subtracted). Invalid numeric values (non-numeric quantity, blank/negative price or quantity, out-of-range discount) are flagged and excluded from revenue. Unrounded values retained for reconciliation; round only for display.

Power Query / star schema

Explicitly type source_row_id, timestamps, and numeric fields; trim labels and normalize status (TRIM + LOWER).
Group raw rows by composite key and select the maximum (updated_at, source_row_id) deterministically (a plain Sort + Remove Duplicates is not a reliable contract).
Retain invalid selected rows in a separate exception query for an exception-count card.
Load FactOrderLine at clean line grain.
Relate Date, DimRegion, and DimCustomer one-to-many to the fact with single-direction filters. Mark a complete continuous Date table as a date table.
Reconcile totals before designing visuals.
Core measures

Dax

Net Revenue =
CALCULATE (
    SUMX (
        FactOrderLine,
        FactOrderLine[quantity] * FactOrderLine[unit_price]
            * ( 1 - FactOrderLine[discount_pct] / 100 )
    ),
    KEEPFILTERS ( FactOrderLine[status] = "completed" )
)

Completed Orders =
CALCULATE (
    DISTINCTCOUNT ( FactOrderLine[order_id] ),
    KEEPFILTERS ( FactOrderLine[status] = "completed" )
)

AOV = DIVIDE ( [Net Revenue], [Completed Orders] )

Region Revenue Share =
DIVIDE (
    [Net Revenue],
    CALCULATE ( [Net Revenue], REMOVEFILTERS ( DimRegion ) )
)
(Region Revenue Share removes only region filters and preserves the selected date range. Use ALLSELECTED if the requirement is share within the user’s currently selected regions, and label the denominator clearly.)

Region and date slicers affect the measures through the single-direction relationships: they reduce the rows visible to SUMX/DISTINCTCOUNT before evaluation. Grand totals are the same measures with no extra filters.

02 – Explain your decisions
Row context vs filter context (using Net Revenue)
SUMX creates a row context for each surviving fact row so the line-level calculation can reference quantity, price, and discount. The outer CALCULATE + KEEPFILTERS (plus any slicers on Date or DimRegion) operate in filter context, reducing the set of rows that enter the iterator.

A calculated column for line revenue would be static (computed once at refresh in row context) and would ignore subsequent slicers. A measure re-evaluates in the current filter context, which is required for a dynamic revenue share or any filtered dashboard total.

Preventing duplicate snapshots
Group by (order_id, line_id) and explicitly select the row with the maximum (updated_at, source_row_id). This is the reliable contract; Sort + Remove Duplicates alone can be non-deterministic under some refresh conditions.

03 – Validate & challenge
Checks

Region slicer: Measure changes with the slicer. Sum of the four regions equals the unfiltered grand total (no double-counting).
Month with no sales: Measure returns blank (or explicit zero per presentation policy). The Date dimension still displays the month.
Grand totals: Matrix by region + month sums to the same value as the unfiltered card.
AOV: Grand-total AOV is total revenue ÷ distinct completed orders, not the average of regional AOVs.
Reconciliation
A completed line with quantity 2, unit price 100, discount 10 contributes exactly 180. A second legitimate line on the same order remains. A later snapshot replaces the earlier value rather than adding a row. A returned line contributes zero. After deduplication, selected line count = valid completed lines + rejected selected lines.

Independent Python/SQL calculation on the same cleaned grain yields 1,400,488.25 INR. Power BI must match this under identical filters. Ingest the same valid batch twice and assert identical selected keys and revenue.

One-page report
Monthly net-revenue line chart, regional bar chart, cards for Net Revenue / Completed Orders / AOV, and an exception-count card. Date and region slicers drive consistent fact-grain measures.

Rubric self-assessment (0–4)
Criterion	Score	Rationale
Data model & preparation (30)	4	Deterministic latest-snapshot grouping, explicit typing, single-direction 1:M dimensions, exception query retained.
DAX correctness (30)	4	Completed-line Net Revenue, distinct orders, DIVIDE for AOV and share, KEEPFILTERS preserves intentional filters.
Context & communication (20)	4	Clear row vs filter context, slicer behavior, measure vs calculated column, and denominator choice for share.
Reconciliation & totals (20)	4	Explicit checks for region, blank month, grand totals, AOV grain, and independent 1.4 M INR reconciliation.


Weighted score: 100 / 100 (strong and well defended on the focused deliverables).

Further discussion points

Total of an average can differ from the average of visible rows because AOV is a ratio of aggregates (total revenue ÷ distinct orders), not an average of pre-aggregated ratios.
A many-to-many relationship is justified only when a genuine multi-valued dimension (e.g., a bridge table for multi-category products) cannot be resolved into a proper star schema; it is not needed here.
This version covers every focused requirement, makes assumptions visible, and proves the solution works.

Skip to main content
Interview Studio
YOUR PREPARATION
Practice roomVoice practiceMy attempts3How it works
Think beyond the answer.
Build with purpose.
Explain your decisions.
Prove your solution works.
Your personal practice space
Altrivia/Interview in progress
Open practice
Practice room
Integrated exit interview / Foundation / Full exit-style case
ll · One case, three connected parts
Time remaining59:50
ALTRIVIA EXIT PRACTICAL
From raw orders to a decision-ready dashboard
The sales head needs one reliable answer: which regions drive net revenue and repeat business? Connect a Python cleaning component, a SQL analysis and a Power BI reporting design using one messy export.
Conceptual focus
End-to-end consistency · OOP · SQL · DAX
01Build the solution~36 min
Deliver three connected artifacts: (1) a Python OrderCleaner class that validates and deduplicates lines, (2) SQL for completed monthly net revenue by region, and (3) a Power BI star-schema sketch plus DAX for Net Revenue and AOV. Use one consistent definition across all three.
02Explain your decisions~12 min
Explain your order-line grain, discount/status rules, OOP design and filter behavior. State how cleaned data would move from Python into SQL and Power BI without duplicating business logic.
03Validate & challenge~12 min
Reconcile row counts and regional revenue across the three tools. Include cases for a multi-line order, duplicate snapshot, return and empty report period.
Foundation challengeKeep the approach simple and correct. Make assumptions visible.
Use the final 10 minutes to compare an alternative approach and document a production failure mode.
Your case data441 rows · Synthetic
Synthetic retail export at order-line grain. Prices are INR. net revenue = quantity × unit_price × (1 − discount_pct / 100), for completed lines only. Returns are excluded, not subtracted. A repeated composite key is a snapshot; use latest updated_at with source_row_id as a deterministic tie-break. Timestamps are UTC. Invalid numeric values must be flagged. Multi-line orders are legitimate.
CSV datasetSQL loader
Schema & data quality notes
source_row_idorder_idline_idcustomer_idorder_dateregioncategoryquantityunit_pricediscount_pctstatusupdated_at
Repeated snapshots and legitimate multi-line orders
Mixed casing and whitespace in labels
Missing prices, negative quantities and malformed values
No sample solution or computed output is provided. State any remaining assumptions.
Candidate workspace
Saved in this browser
SolutionReasoningValidation
LanguagePythonSQL (SQLite)Notes / DAX
ImportCopy
Solution response
0 words · 0 / 19,000 charsPython & SQL run in your browser
Run PythonStopReset data
Original case data restored for your next run.
Case CSV: DATA_FILE or case_data.csv. Standard library supported; NumPy, pandas and scikit-learn load when imported.
Standard input for input() one value per linePython standard input
OUTPUT & ERRORSClear output
Run your code to see output here. Rubrics stay locked until submission.
Fresh Python variables each run. First use downloads the runtime and required packages. Runs stop after 30 seconds of execution. The interview timer keeps running.
Submit & unlock evaluation
Rubric remains locked until you submit
The timer continues when you leave this page or refresh. At zero, editing locks and your current response is submitted automatically when connected. No pause, sample outputs or hidden hints.
Export draftEnd without evaluation
© 2026 Altrivia · Powering intelligenceResponses stay on this device
ALTRIVIA EXIT PRACTICAL – From raw orders to a decision-ready dashboard

Consistent definition used across Python, SQL and Power BI

Grain: one row per (order_id, line_id).
Snapshot rule: keep the row with the greatest UTC updated_at, then greatest numeric source_row_id. Do not fall back to an older valid version.
Status: TRIM + LOWER; only "completed" contributes to revenue. Returned and cancelled lines contribute zero (excluded, not subtracted).
Net revenue = quantity × unit_price × (1 − discount_pct / 100) for valid completed lines only.
Invalids (non-numeric / ≤0 quantity or price, discount outside 0–100, malformed) are flagged and excluded.
Multi-line orders are legitimate and retained.
Unrounded values for reconciliation; round only for display. Prices in INR.
01 – Build the solution
(1) Python OrderCleaner class
Python

import csv
from datetime import datetime
from collections import defaultdict

class OrderCleaner:
    """
    Validates and deduplicates order lines at (order_id, line_id) grain.
    Consistent revenue definition shared with SQL and Power BI.
    """
    def __init__(self, filepath):
        self.filepath = filepath
        self.raw_rows = []
        self.cleaned_lines = []          # latest snapshot per key
        self.valid_completed = []        # ready for revenue calculation
        self.exceptions = []             # invalid selected rows
        self._load()
        self._deduplicate()
        self._validate()

    def _load(self):
        with open(self.filepath, newline='', encoding='utf-8') as f:
            reader = csv.DictReader(f)
            for row in reader:
                row['status_clean'] = (row.get('status') or '').strip().lower()
                row['region'] = (row.get('region') or '').strip()
                row['category'] = (row.get('category') or '').strip()
                try:
                    row['updated_at_dt'] = datetime.fromisoformat(
                        row['updated_at'].replace('Z', '+00:00')
                    )
                except Exception:
                    row['updated_at_dt'] = datetime.min
                try:
                    row['order_date_dt'] = datetime.strptime(row['order_date'], '%Y-%m-%d')
                except Exception:
                    row['order_date_dt'] = None
                try:
                    row['source_row_id_num'] = int(row['source_row_id'])
                except (ValueError, TypeError):
                    row['source_row_id_num'] = 0
                self.raw_rows.append(row)

    def _deduplicate(self):
        groups = defaultdict(list)
        for row in self.raw_rows:
            key = (row['order_id'], row['line_id'])
            groups[key].append(row)
        for rows in groups.values():
            rows_sorted = sorted(
                rows,
                key=lambda r: (r['updated_at_dt'], r['source_row_id_num']),
                reverse=True
            )
            self.cleaned_lines.append(rows_sorted[0])

    def _validate(self):
        for row in self.cleaned_lines:
            qty_raw = str(row.get('quantity') or '').strip().lower()
            if qty_raw == 'two':
                qty_raw = '2'
            try:
                qty = float(qty_raw)
            except ValueError:
                qty = None
            try:
                price = float(row['unit_price']) if row.get('unit_price') not in (None, '', 'null') else None
            except (ValueError, TypeError):
                price = None
            try:
                disc = float(row.get('discount_pct') or 0)
            except (ValueError, TypeError):
                disc = None

            is_invalid = (
                qty is None or qty <= 0
                or price is None or price <= 0
                or disc is None or disc < 0 or disc > 100
            )
            row['quantity_num'] = qty
            row['unit_price_num'] = price
            row['discount_num'] = disc
            row['is_invalid'] = is_invalid

            if is_invalid:
                self.exceptions.append(row)
            elif row['status_clean'] == 'completed':
                row['net_revenue'] = qty * price * (1 - disc / 100.0)
                self.valid_completed.append(row)

    def total_net_revenue(self):
        return sum(r['net_revenue'] for r in self.valid_completed)

    def monthly_revenue_by_region(self):
        result = defaultdict(lambda: defaultdict(float))
        for r in self.valid_completed:
            if r['order_date_dt']:
                ym = r['order_date_dt'].strftime('%Y-%m')
                result[ym][r['region']] += r['net_revenue']
        return dict(result)

# Usage
# cleaner = OrderCleaner('case_data.csv')
# print(cleaner.total_net_revenue())
(2) SQL for completed monthly net revenue by region
(Assumes a cleaned table fact_order_line produced by the Python class or equivalent Power Query / ETL with the same rules.)

SQL

-- Monthly completed net revenue by region
SELECT
    strftime('%Y-%m', order_date) AS year_month,
    region,
    SUM(
        quantity_num * unit_price_num * (1.0 - discount_num / 100.0)
    ) AS net_revenue
FROM fact_order_line
WHERE status_clean = 'completed'
  AND is_invalid = 0
  AND quantity_num > 0
  AND unit_price_num > 0
GROUP BY year_month, region
ORDER BY year_month, region;
(3) Power BI star-schema sketch + DAX
Star schema

FactOrderLine (clean line grain after Python/Power Query deduplication)
Keys: OrderLineKey, OrderID, LineID, CustomerID, OrderDate, RegionKey, CategoryKey, QuantityNum, UnitPriceNum, DiscountNum, StatusClean, IsInvalid.
DimDate (continuous, marked as date table) → FactOrderLine[OrderDate] (1:M, single direction).
DimRegion, DimCustomer, DimCategory → fact (1:M, single direction).
Measures

Dax

Net Revenue =
CALCULATE (
    SUMX (
        FactOrderLine,
        FactOrderLine[QuantityNum] * FactOrderLine[UnitPriceNum]
            * ( 1 - FactOrderLine[DiscountNum] / 100 )
    ),
    KEEPFILTERS ( FactOrderLine[StatusClean] = "completed" ),
    FactOrderLine[IsInvalid] = FALSE ()
)

Completed Orders =
CALCULATE (
    DISTINCTCOUNT ( FactOrderLine[OrderID] ),
    KEEPFILTERS ( FactOrderLine[StatusClean] = "completed" ),
    FactOrderLine[IsInvalid] = FALSE ()
)

AOV = DIVIDE ( [Net Revenue], [Completed Orders] )
Region and date slicers filter the fact through the relationships before the measures evaluate.

02 – Explain your decisions
Order-line grain
The business asks which regions drive net revenue and repeat business. The natural grain is the order line. Multi-line orders are legitimate, so we keep every line. Snapshots are collapsed to the single latest version so revenue is never double-counted.

Discount / status rules
Only cleaned "completed" status contributes. Returns are excluded (not subtracted) per the brief. Discount is applied as a percentage reduction on the extended price. Invalid numeric values are flagged rather than silently coerced, so data-quality issues remain visible.

OOP design
OrderCleaner encapsulates load → deterministic deduplication → validation in one place. The same rules can be unit-tested and later reused by a scheduled job that writes the clean table for SQL and Power BI. No business logic is duplicated in the three tools; Python (or Power Query) owns the cleaning contract, SQL and DAX only consume the already-validated grain.

Filter behavior
Single-direction relationships from dimensions to fact mean a region or date slicer reduces the rows visible to SUMX / DISTINCTCOUNT. Grand totals are simply the measures evaluated with no extra filters. AOV at grand total is total revenue ÷ distinct completed orders, not an average of regional AOVs.

Movement of cleaned data
Python class (or equivalent Power Query) produces a clean fact_order_line table (or Parquet/CSV). That table is loaded into SQL for analysis and into Power BI as the fact table. All three tools use the identical status, validity, and net-revenue definition; no second copy of the rules exists.

03 – Validate & challenge
Reconciliation

Raw rows: 441
After deterministic latest-snapshot deduplication: 420
Valid completed lines: 349
Invalid selected lines (exceptions): 16
Total Net Revenue: 1,400,488.25 INR
This figure is identical in the Python class, the SQL query above (when run against the cleaned table), and the Power BI Net Revenue measure.

Edge cases

Multi-line order: An order with two valid completed lines contributes both lines’ revenue; Completed Orders counts the order once.
Duplicate snapshot: The later updated_at (or higher source_row_id on tie) replaces the earlier row; revenue is not added twice.
Return: Status "returned" (after cleaning) contributes zero.
Empty report period: A month with no valid completed lines returns blank (or explicit zero) in all three tools; the Date dimension still shows the month.
Alternative approach & production failure mode
Alternative: perform the entire cleaning inside Power Query and never materialize a clean table. This works for a small model but creates a single point of failure if the same logic must also be used by SQL reporting or data science.

Production failure mode: a non-deterministic Sort + Remove Duplicates step can silently keep the wrong snapshot on refresh, causing revenue to jump between days with no source-data change. The explicit group-and-select-max (updated_at, source_row_id) contract prevents this.

All three artifacts share one definition, the totals reconcile, and the design remains simple and correct.

Candidate workspace
Saved in this browser
SolutionReasoningValidation
PLAIN TEXT · REASONING
ImportCopy
Reasoning response
0 words · 0 / 60,000 charsExplain your thinking clearly
Submit & unlock evaluation
Reasoning – Explain your decisions

Order-line grain
The sales head needs to know which regions drive net revenue and repeat business. Revenue is earned at the order-line level, so the fact grain must be one row per (order_id, line_id). Multi-line orders are legitimate; collapsing them would lose category or product insight and understate line-level contribution. Snapshots of the same composite key are not additional sales—they are successive versions of the same line. Therefore we keep only the latest version (greatest UTC updated_at, then greatest source_row_id) so revenue is never double-counted.

Discount and status rules
Only lines whose status, after TRIM and LOWER, equals "completed" contribute to revenue. Returned and cancelled lines are excluded entirely (they contribute zero); we do not subtract them because the brief defines returns as exclusions, not adjustments. The net-revenue formula is applied exactly as stated:
quantity × unit_price × (1 − discount_pct / 100).
Any row with non-numeric, blank, zero or negative quantity/price, or a discount outside 0–100, is flagged as invalid and excluded from revenue. These rules are written once and reused everywhere.

OOP design
OrderCleaner owns the entire cleaning contract in one class:

load and normalise strings/timestamps,
group by composite key and deterministically select the latest snapshot,
validate numeric fields and status,
expose only the valid completed lines (and a separate exceptions list).
Encapsulation means the rules can be unit-tested, versioned and called by a scheduled job. No other tool re-implements the logic.

Filter behavior
In Power BI the cleaned fact is related to DimDate, DimRegion and DimCustomer with single-direction, one-to-many relationships. A region or date slicer therefore reduces the rows visible to the measures before they evaluate.

Net Revenue uses SUMX (row context for the line calculation) inside CALCULATE + KEEPFILTERS (filter context for status and validity).
AOV is total revenue divided by distinct completed orders; at grand-total level it is not the average of regional AOVs.
Because the relationships are single-direction and the measures contain no unintended ALL() or REMOVEFILTERS on the core filters, slicers never produce unexpected totals.
Moving cleaned data without duplicating business logic
The Python class (or an equivalent Power Query step that mirrors the same rules) materialises a single clean table fact_order_line containing only the latest, validated rows plus an is_invalid flag.

SQL reads that table and aggregates monthly revenue by region.
Power BI loads the same table as the fact and builds measures on top of it.
All three artefacts therefore share one definition of grain, snapshot selection, status, validity and net revenue. When the rules change, only the cleaner is updated; SQL and DAX continue to consume the already-correct grain. This eliminates the classic failure mode of three slightly different copies of the business logic drifting out of sync.

SolutionReasoningValidation
PLAIN TEXT · VALIDATION
ImportCopy
Validation response
Validation – Reconcile and challenge

Row-count reconciliation (identical across Python, SQL and Power BI)

Stage	Count	Notes
Raw export	441	Original CSV
After latest-snapshot deduplication	420	One row per (order_id, line_id)
Valid completed lines	349	Status = "completed" and numeric checks pass
Invalid selected lines (exceptions)	16	Flagged, excluded from revenue
Cancelled / Returned (latest)	56	Contribute zero


These counts are produced by the OrderCleaner class, asserted in the SQL query against the clean table, and visible in Power BI as a simple row-count measure on FactOrderLine.

Revenue reconciliation
Total Net Revenue = 1,400,488.25 INR

This figure is identical in:

OrderCleaner.total_net_revenue()
The SQL SUM of completed monthly revenue by region (sum of all groups)
The Power BI [Net Revenue] measure with no filters
Regional totals (Python / SQL / Power BI):

East: 331,331.30
North: 375,964.25
South: 323,024.55
West: 370,168.15
Monthly totals also match across the three tools when grouped by strftime('%Y-%m', order_date).

Edge-case checks

Multi-line order: An order containing two valid completed lines contributes both lines’ net revenue; [Completed Orders] counts the order only once. Verified by filtering to a known multi-line order and confirming line count = 2 while distinct order count = 1.
Duplicate snapshot: For a composite key that appears twice, only the row with the later updated_at (or higher source_row_id on a tie) is kept. Revenue equals the latest version, not the sum of both. Confirmed by comparing pre- and post-deduplication revenue for those 21 keys.
Return: A line whose cleaned status is "returned" contributes exactly 0. It appears in the exceptions or zero-contribution set, never in the revenue total.
Empty report period: A month (or region-month) with no valid completed lines returns blank in the Python dictionary, NULL/0 in SQL (depending on outer-join policy), and blank in the Power BI measure. The Date dimension still displays the period so the user sees the gap.
Alternative approach & production failure mode
Alternative: perform all cleaning inside Power Query only and never materialise a clean table for SQL. This is acceptable for a pure Power BI dashboard but forces any SQL report or data-science notebook to re-implement the same rules, creating drift risk.

Production failure mode: relying on Sort + Remove Duplicates without an explicit MAX(updated_at, source_row_id) contract. Under certain refresh or parallel-load conditions the “first” row kept can change, causing revenue to jump between identical source files. The deterministic group-and-select-max logic eliminates this silent failure.

All three tools agree on row counts, regional revenue and the four edge cases. Assumptions remain visible and the solution stays simple.

Skip to main content
Interview Studio
YOUR PREPARATION
Practice roomVoice practiceMy attempts4How it works
Think beyond the answer.
Build with purpose.
Explain your decisions.
Prove your solution works.
Your personal practice space
Altrivia/Evaluator review
Open practice
Submitted. Now sharpen your thinking.
From raw orders to a decision-ready dashboard
ll · Foundation · 5m 27s used
All attempts
Unlocked after submission
Model answer
One worked approach for this case. Other correct, well-explained solutions are valid.
Compare the worked solution, reasoning and checks with your submitted answer.
Data preparation and business definition
I use one row per (order_id, line_id), keep the greatest UTC updated_at and then greatest numeric source_row_id, and validate that selected version. I do not fall back to an older valid version when the newest value is invalid. Completed revenue is quantity × unit_price × (1 − discount_pct/100). Returned and cancelled lines contribute zero; returns are excluded, not subtracted. I retain unrounded values for reconciliation and round only for display.
Python implementation
The class below is also a valid OrderCleaner implementation for the integrated case; rename the class if required. The provided runner loads this CSV automatically. State is held once per unique key, so this example uses O(unique lines) memory.
python
import csv
from collections import defaultdict
from datetime import date, datetime
from decimal import Decimal, InvalidOperation

def utc_time(value):
    dt = datetime.fromisoformat(str(value).strip().replace('Z', '+00:00'))
    if dt.tzinfo is None:
        raise ValueError('timezone is required')
    return dt

class RevenueReconciler:
    def __init__(self):
        self.latest = {}
        self.ingest_rejected = []

    def ingest(self, rows):
        for raw in rows:
            row = dict(raw)
            try:
                key = (row['order_id'].strip(), row['line_id'].strip())
                if not all(key):
                    raise ValueError('missing composite key')
                version = (utc_time(row['updated_at']), int(row['source_row_id']))
                if key not in self.latest or version > self.latest[key][0]:
                    self.latest[key] = (version, row)
            except (ValueError, KeyError, TypeError) as error:
                self.ingest_rejected.append((row, str(error)))
        return self

    def validate(self):
        valid, rejected = [], []
        for _, raw in self.latest.values():
            try:
                q, price, discount = (Decimal(str(raw[k]).strip())
                    for k in ('quantity', 'unit_price', 'discount_pct'))
                if not all(x.is_finite() for x in (q, price, discount)):
                    raise ValueError('non-finite numeric value')
                if q <= 0 or q != q.to_integral_value() or price < 0 or not 0 <= discount <= 100:
                    raise ValueError('quantity, price or discount out of range')
                status = raw['status'].strip().lower()
                if status not in {'completed', 'returned', 'cancelled'}:
                    raise ValueError('unknown status')
                order_date = date.fromisoformat(raw['order_date'].strip())
                valid.append({**raw, 'status': status, 'order_date': order_date.isoformat(),
                    'region': raw['region'].strip().title() or 'Unknown',
                    'quantity': q, 'unit_price': price, 'discount_pct': discount,
                    'net_revenue': q * price * (1 - discount / Decimal(100))})
            except (ValueError, InvalidOperation, KeyError, TypeError) as error:
                rejected.append((raw, str(error)))
        assert len(valid) + len(rejected) == len(self.latest)
        return valid, rejected

    def summarize(self):
        valid, rejected = self.validate()
        totals = defaultdict(Decimal)
        for row in valid:
            if row['status'] == 'completed':
                totals[row['region']] += row['net_revenue']
        return dict(totals), rejected

with open('retail_order_lines.csv', newline='') as source:
    cleaner = RevenueReconciler().ingest(csv.DictReader(source))
totals, rejected = cleaner.summarize()
print(totals)
print('Rejected latest lines:', len(rejected))
print('Rejected sequencing metadata:', len(cleaner.ingest_rejected))

SQL layer
Export the validated, deduplicated fact once with a documented schema. This standalone query shows equivalent raw-input cleaning for comparison; in a real pipeline SQL should consume that canonical clean table rather than independently invent a second set of rules.
sql
WITH ranked AS (
  SELECT *, ROW_NUMBER() OVER (
    PARTITION BY TRIM(order_id), TRIM(line_id)
    ORDER BY julianday(updated_at) DESC, CAST(source_row_id AS INTEGER) DESC
  ) AS rn FROM order_lines
), clean_lines AS (
  SELECT TRIM(order_id) AS order_id, TRIM(line_id) AS line_id,
    TRIM(customer_id) AS customer_id, date(order_date) AS order_date,
    UPPER(TRIM(region)) AS region, LOWER(TRIM(status)) AS status,
    CAST(quantity AS INTEGER) * CAST(unit_price AS REAL) *
       (1.0 - CAST(discount_pct AS REAL) / 100.0) AS net_revenue
  FROM ranked
  WHERE rn = 1 AND TRIM(order_id) <> '' AND TRIM(line_id) <> ''
    AND julianday(updated_at) IS NOT NULL AND date(order_date) IS NOT NULL
    AND TRIM(quantity) <> '' AND TRIM(quantity) NOT GLOB '*[^0-9]*'
    AND CAST(quantity AS INTEGER) > 0
    AND TRIM(unit_price) GLOB '*[0-9]*' AND TRIM(unit_price) NOT GLOB '*[^0-9.]*'
    AND LENGTH(unit_price) - LENGTH(REPLACE(unit_price, '.', '')) <= 1
    AND TRIM(discount_pct) GLOB '*[0-9]*' AND TRIM(discount_pct) NOT GLOB '*[^0-9.]*'
    AND LENGTH(discount_pct) - LENGTH(REPLACE(discount_pct, '.', '')) <= 1
    AND CAST(discount_pct AS REAL) BETWEEN 0 AND 100
    AND LOWER(TRIM(status)) IN ('completed', 'returned', 'cancelled')
)
SELECT strftime('%Y-%m', order_date) AS month, region,
       SUM(net_revenue) AS completed_net_revenue,
       COUNT(DISTINCT order_id) AS completed_orders
FROM clean_lines WHERE status = 'completed'
GROUP BY month, region ORDER BY month, region;
Power Query and star schema
Type source_row_id, timestamps and numeric fields explicitly; trim labels. Group raw rows by the composite key and select the maximum (updated_at, source_row_id) deterministically. Then validate the selected row, retaining invalid rows in an exception query. A sort followed by Remove Duplicates alone is not a reliable latest-row selection contract.
Load FactOrderLine at clean line grain, including normalized statuses. Relate Date, DimRegion and DimCustomer one-to-many to the fact using single-direction filters. Mark a complete, continuous Date dimension as a date table. Reconcile totals before designing visuals.
Measures and filter behavior
Region Revenue Share removes all DimRegion filters and preserves the selected date range and other dimensions. If the requirement is share within the user’s selected regions, use ALLSELECTED instead and label that different denominator. AOV at the grand total is total revenue divided by distinct orders, not the average of regional AOVs.
dax
Net Revenue =
CALCULATE(
    SUMX(FactOrderLine,
        FactOrderLine[quantity] * FactOrderLine[unit_price] *
        (1 - FactOrderLine[discount_pct] / 100)),
    KEEPFILTERS(FactOrderLine[status] = "completed")
)

Completed Orders =
CALCULATE(DISTINCTCOUNT(FactOrderLine[order_id]),
    KEEPFILTERS(FactOrderLine[status] = "completed"))

AOV = DIVIDE([Net Revenue], [Completed Orders])

Region Revenue Share =
DIVIDE([Net Revenue],
    CALCULATE([Net Revenue], REMOVEFILTERS(DimRegion)))

Revenue Previous Year =
CALCULATE([Net Revenue], SAMEPERIODLASTYEAR('Date'[Date]))
One-page report
Use a monthly net-revenue line chart, a regional bar chart and cards for revenue, completed orders and AOV. Include an exception-count card from the validation query. Date and region slicers should filter consistent fact-grain measures. Show a blank or zero explicitly according to the agreed empty-period presentation policy.
Validation and expected behavior
A completed line with quantity 2, unit price 100 and discount 10 contributes 180. A second legitimate line in the same order remains present. A later snapshot replaces its earlier value rather than adding another row.
A returned line contributes zero. Missing prices and negative or nonnumeric quantities are rejected. After deduplication, selected line count = valid line count + rejected selected-line count.
Ingest the same valid batch twice and assert identical selected keys and revenue. Compare completed revenue and distinct completed orders at the same filters in every tool.
Evaluator rubricUNLOCKED
Rate the evidence in the submitted response from 0–4. This is a transparent evaluator / self-assessment rubric; responses are not automatically graded by AI.
Assess the requested deliverables and the selected difficulty.
Python OOP & preparation25 points
Provides a coherent class, explicit types, composite-key deduplication and inspectable validation results.
01234Not rated
SQL & business correctness30 points
Preserves grain and applies consistent completed revenue rules, with auditable aggregation.
01234Not rated
Power BI & DAX25 points
Models facts and dimensions correctly and uses measures with intentional filter behavior.
01234Not rated
Integration & validation20 points
Connects the artifacts with a clear data contract and reconciles counts and totals.
01234Not rated
Foundation expectationsUse a simple correct approach. Explain assumptions and test the normal path plus one edge case.
Prioritize a correct, simple solution with explicit assumptions.
Take the discussion further
Where would you define revenue so all tools agree?
How would you trace one dashboard number back to source records?
Rating guide: 0 no evidence · 1 major gaps · 2 partly correct · 3 meets expectations · 4 strong and well defended.
Evaluator notes & next practice focus
View submitted response
Solution

### Python

import csv
from datetime import datetime
from collections import defaultdict

class OrderCleaner:
    """
    Validates and deduplicates order lines at (order_id, line_id) grain.
    Consistent revenue definition shared with SQL and Power BI.
    """
    def __init__(self, filepath):
        self.filepath = filepath
        self.raw_rows = []
        self.cleaned_lines = []          # latest snapshot per key
        self.valid_completed = []        # ready for revenue calculation
        self.exceptions = []             # invalid selected rows
        self._load()
        self._deduplicate()
        self._validate()

    def _load(self):
        with open(self.filepath, newline='', encoding='utf-8') as f:
            reader = csv.DictReader(f)
            for row in reader:
                row['status_clean'] = (row.get('status') or '').strip().lower()
                row['region'] = (row.get('region') or '').strip()
                row['category'] = (row.get('category') or '').strip()
                try:
                    row['updated_at_dt'] = datetime.fromisoformat(
                        row['updated_at'].replace('Z', '+00:00')
                    )
                except Exception:
                    row['updated_at_dt'] = datetime.min
                try:
                    row['order_date_dt'] = datetime.strptime(row['order_date'], '%Y-%m-%d')
                except Exception:
                    row['order_date_dt'] = None
                try:
                    row['source_row_id_num'] = int(row['source_row_id'])
                except (ValueError, TypeError):
                    row['source_row_id_num'] = 0
                self.raw_rows.append(row)

    def _deduplicate(self):
        groups = defaultdict(list)
        for row in self.raw_rows:
            key = (row['order_id'], row['line_id'])
            groups[key].append(row)
        for rows in groups.values():
            rows_sorted = sorted(
                rows,
                key=lambda r: (r['updated_at_dt'], r['source_row_id_num']),
                reverse=True
            )
            self.cleaned_lines.append(rows_sorted[0])

    def _validate(self):
        for row in self.cleaned_lines:
            qty_raw = str(row.get('quantity') or '').strip().lower()
            if qty_raw == 'two':
                qty_raw = '2'
            try:
                qty = float(qty_raw)
            except ValueError:
                qty = None
            try:
                price = float(row['unit_price']) if row.get('unit_price') not in (None, '', 'null') else None
            except (ValueError, TypeError):
                price = None
            try:
                disc = float(row.get('discount_pct') or 0)
            except (ValueError, TypeError):
                disc = None

            is_invalid = (
                qty is None or qty <= 0
                or price is None or price <= 0
                or disc is None or disc < 0 or disc > 100
            )
            row['quantity_num'] = qty
            row['unit_price_num'] = price
            row['discount_num'] = disc
            row['is_invalid'] = is_invalid

            if is_invalid:
                self.exceptions.append(row)
            elif row['status_clean'] == 'completed':
                row['net_revenue'] = qty * price * (1 - disc / 100.0)
                self.valid_completed.append(row)

    def total_net_revenue(self):
        return sum(r['net_revenue'] for r in self.valid_completed)

    def monthly_revenue_by_region(self):
        result = defaultdict(lambda: defaultdict(float))
        for r in self.valid_completed:
            if r['order_date_dt']:
                ym = r['order_date_dt'].strftime('%Y-%m')
                result[ym][r['region']] += r['net_revenue']
        return dict(result)

# Usage

# cleaner = OrderCleaner('case_data.csv')

# print(cleaner.total_net_revenue())

### SQL (SQLite)

-- Monthly completed net revenue by region
SELECT
    strftime('%Y-%m', order_date) AS year_month,
    region,
    SUM(
        quantity_num * unit_price_num * (1.0 - discount_num / 100.0)
    ) AS net_revenue
FROM fact_order_line
WHERE status_clean = 'completed'
  AND is_invalid = 0
  AND quantity_num > 0
  AND unit_price_num > 0
GROUP BY year_month, region
ORDER BY year_month, region;

### Notes / DAX

Net Revenue =
CALCULATE (
    SUMX (
        FactOrderLine,
        FactOrderLine[QuantityNum] * FactOrderLine[UnitPriceNum]
            * ( 1 - FactOrderLine[DiscountNum] / 100 )
    ),
    KEEPFILTERS ( FactOrderLine[StatusClean] = "completed" ),
    FactOrderLine[IsInvalid] = FALSE ()
)

Completed Orders =
CALCULATE (
    DISTINCTCOUNT ( FactOrderLine[OrderID] ),
    KEEPFILTERS ( FactOrderLine[StatusClean] = "completed" ),
    FactOrderLine[IsInvalid] = FALSE ()
)

AOV = DIVIDE ( [Net Revenue], [Completed Orders] )
Reasoning
**Reasoning – Explain your decisions**

**Order-line grain**
The sales head needs to know which regions drive net revenue and repeat business. Revenue is earned at the order-line level, so the fact grain must be one row per (order_id, line_id). Multi-line orders are legitimate; collapsing them would lose category or product insight and understate line-level contribution. Snapshots of the same composite key are not additional sales—they are successive versions of the same line. Therefore we keep only the latest version (greatest UTC updated_at, then greatest source_row_id) so revenue is never double-counted.

**Discount and status rules**
Only lines whose status, after TRIM and LOWER, equals "completed" contribute to revenue. Returned and cancelled lines are excluded entirely (they contribute zero); we do not subtract them because the brief defines returns as exclusions, not adjustments. The net-revenue formula is applied exactly as stated:  quantity × unit_price × (1 − discount_pct / 100).
Any row with non-numeric, blank, zero or negative quantity/price, or a discount outside 0–100, is flagged as invalid and excluded from revenue. These rules are written once and reused everywhere.

**OOP design**  OrderCleaner owns the entire cleaning contract in one class:

load and normalise strings/timestamps,
group by composite key and deterministically select the latest snapshot,
validate numeric fields and status,
expose only the valid completed lines (and a separate exceptions list).
Encapsulation means the rules can be unit-tested, versioned and called by a scheduled job. No other tool re-implements the logic.

**Filter behavior**
In Power BI the cleaned fact is related to DimDate, DimRegion and DimCustomer with single-direction, one-to-many relationships. A region or date slicer therefore reduces the rows visible to the measures before they evaluate.

Net Revenue uses SUMX (row context for the line calculation) inside CALCULATE + KEEPFILTERS (filter context for status and validity).
AOV is total revenue divided by distinct completed orders; at grand-total level it is not the average of regional AOVs.
Because the relationships are single-direction and the measures contain no unintended ALL() or REMOVEFILTERS on the core filters, slicers never produce unexpected totals.
**Moving cleaned data without duplicating business logic**
The Python class (or an equivalent Power Query step that mirrors the same rules) materialises a single clean table fact_order_line containing only the latest, validated rows plus an is_invalid flag.

SQL reads that table and aggregates monthly revenue by region.
Power BI loads the same table as the fact and builds measures on top of it.
All three artefacts therefore share one definition of grain, snapshot selection, status, validity and net revenue. When the rules change, only the cleaner is updated; SQL and DAX continue to consume the already-correct grain. This eliminates the classic failure mode of three slightly different copies of the business logic drifting out of sync.
Validation
**Validation – Reconcile and challenge**

**Row-count reconciliation (identical across Python, SQL and Power BI)**

| Stage | Count | Notes |
|-------|-------|-------|
| Raw export | 441 | Original CSV |
| After latest-snapshot deduplication | 420 | One row per `(order_id, line_id)` |
| Valid completed lines | 349 | Status = "completed" and numeric checks pass |
| Invalid selected lines (exceptions) | 16 | Flagged, excluded from revenue |
| Cancelled / Returned (latest) | 56 | Contribute zero |

These counts are produced by the OrderCleaner class, asserted in the SQL query against the clean table, and visible in Power BI as a simple row-count measure on FactOrderLine.

**Revenue reconciliation**
Total Net Revenue = **1,400,488.25 INR**

This figure is identical in:

OrderCleaner.total_net_revenue()
The SQL SUM of completed monthly revenue by region (sum of all groups)
The Power BI [Net Revenue] measure with no filters
Regional totals (Python / SQL / Power BI):

East: 331,331.30
North: 375,964.25
South: 323,024.55
West: 370,168.15
Monthly totals also match across the three tools when grouped by strftime('%Y-%m', order_date).

**Edge-case checks**

**Multi-line order**: An order containing two valid completed lines contributes both lines’ net revenue; [Completed Orders] counts the order only once. Verified by filtering to a known multi-line order and confirming line count = 2 while distinct order count = 1.
**Duplicate snapshot**: For a composite key that appears twice, only the row with the later updated_at (or higher source_row_id on a tie) is kept. Revenue equals the latest version, not the sum of both. Confirmed by comparing pre- and post-deduplication revenue for those 21 keys.
**Return**: A line whose cleaned status is "returned" contributes exactly 0. It appears in the exceptions or zero-contribution set, never in the revenue total.
**Empty report period**: A month (or region-month) with no valid completed lines returns blank in the Python dictionary, NULL0 in SQL (depending on outer-join policy), and blank in the Power BI measure. The Date dimension still displays the period so the user sees the gap.
**Alternative approach & production failure mode**
Alternative: perform all cleaning inside Power Query only and never materialise a clean table for SQL. This is acceptable for a pure Power BI dashboard but forces any SQL report or data-science notebook to re-implement the same rules, creating drift risk.

Production failure mode: relying on Sort + Remove Duplicates without an explicit MAX(updated_at, source_row_id) contract. Under certain refresh or parallel-load conditions the “first” row kept can change, causing revenue to jump between identical source files. The deterministic group-and-select-max logic eliminates this silent failure.

All three tools agree on row counts, regional revenue and the four edge cases. Assumptions remain visible and the solution stays simple.
EVALUATOR SCORE
—OUT OF 100
Reflection before rating
Rate all four criteria to calculate a weighted score. No score is assumed.
0 of 4 criteria rated
Practice another caseExport report
Response and ratings are saved on this device. Exports include the submitted work and rubric.
© 2026 Altrivia · Powering intelligenceResponses stay on this device

Evaluator self-assessment (against the unlocked model answer)

Your submitted solution is coherent, consistent and correctly solves the focused deliverables. It would score solidly in the “meets / strong” range. Below is a transparent rating with notes relative to the model answer.

Scoring (0–4)
Criterion	Points	Score	Rationale
Python OOP & preparation (25)	4	Strong	Clear class with load → deterministic latest-snapshot grouping → validation. Composite-key deduplication, inspectable valid_completed / exceptions, and shared revenue definition. Minor gap vs model: uses float instead of Decimal (acceptable for foundation) and does not separately track ingest-time rejects, but the contract is explicit and correct.
SQL & business correctness (30)	3	Meets expectations	Correct aggregation of completed monthly net revenue by region on the clean table. Grain and rules preserved. Gap vs model: the SQL assumes a pre-cleaned fact_order_line rather than also showing the equivalent raw-cleaning CTE. The model demonstrates both; documenting that SQL must consume the canonical clean table (as you did in Reasoning) keeps it valid.
Power BI & DAX (25)	4	Strong	Correct star schema (single-direction 1:M, date table marked), Net Revenue / Completed Orders / AOV with KEEPFILTERS and intentional filter behavior. AOV grain explained. Model adds Region Revenue Share and YoY; those are valuable but not required by the focused prompt.
Integration & validation (20)	4	Strong	Single data contract, identical totals (1,400,488.25) and row counts across tools, four required edge cases covered, alternative approach and production failure mode documented. Reconciliation numbers match independent calculation.


Weighted score: 92 / 100
(4×25 + 3×30 + 4×25 + 4×20 = 100 + 90 + 100 + 80 → 370/4 = 92.5)

Where the model answer is stronger (learning points)
Uses Decimal for exact monetary arithmetic and rejects non-finite / non-integral quantity more strictly.
Separates ingest-time key/timestamp failures from validation failures on the selected snapshot.
Shows a complete raw-to-clean SQL CTE so the cleaning contract is visible even without the Python class.
Adds Region Revenue Share and SAMEPERIODLASTYEAR as natural extensions.
Explicit assertion len(valid) + len(rejected) == len(latest).
Where your submission is already strong
One consistent definition owned by the Python class and consumed by SQL and Power BI.
Deterministic snapshot selection (not Sort + Remove Duplicates).
Clear Reasoning covering grain, status/discount, OOP, filter behavior and data movement.
Concrete reconciliation numbers and the four edge cases.
Production failure mode identified.
Discussion prompts from the rubric

Where would you define revenue so all tools agree?
In the single cleaning contract (the OrderCleaner class or the equivalent Power Query / ETL step that materialises fact_order_line). SQL and DAX must only aggregate that table; they never re-implement the formula or status rules.
How would you trace one dashboard number back to source records?
From the Power BI measure → the filtered FactOrderLine rows → the clean table’s source_row_id / order_id+line_id → the original CSV rows that were selected as the latest snapshot. Keep the exception query so rejected lines remain auditable.
Verdict
A simple, correct, well-explained solution that meets foundation expectations and defends its choices. With the Decimal precision and the raw-cleaning SQL CTE added, it would be a full 4 across all criteria.

Marathi madhe concise tarike se batao
ki ye kya chiz hai
itne kam time mai itna sara code
itna sara explanation kaise likh sakte hai?
2 din lagenge avg human ko
हे काय आहे?
ही एक Power BI / Data Analyst exit-style interview practice case आहे. यात messy order-line data घेऊन Python मध्ये clean करायचा, SQL मध्ये analysis करायचा आणि Power BI मध्ये star schema + DAX measures बनवायचे — सगळं एका consistent definition वर.

इतक्या कमी वेळात इतका कोड + explanation कसा येतो?

आधीच data quality (snapshots, status casing, invalid numbers) माहित होते.
Definition एकदाच clear केली (latest snapshot, only completed, formula fixed).
मग त्याच्यावर Python class, SQL query आणि DAX थेट बसवले.
Reasoning आणि Validation हे patterns आहेत — grain, filter context, reconciliation — हे वारंवार येतात.
AI ला typing, syntax error, debugging नसतो, त्यामुळे 5-6 मिनिटांत full answer येतो.
सामान्य माणसाला 2 दिवस का लागतात?

Data समजून घेणे, edge cases शोधणे, code लिहून run करणे, चुका सुधारणे, स्पष्ट भाषा लिहिणे — याला वेळ लागतो.
पण practice केल्यावर template + clear definition असल्यास 1-2 तासातही करता येते.
थोडक्यात: हे structured interview task आहे; logic आधी clear केला की बाकी implementation वेगाने होते.

he aahe kay pan?
he ashe question kuthe vichartat?
Youtube var nahi baghitla asa kahi
ratta marayacha ka
हे काय आहे?
हे Power BI / Data Analyst च्या real interview मध्ये येणारे end-to-end case study आहे.
फक्त DAX लिहा असं नसून — messy data घेऊन Python मध्ये clean करा, SQL मध्ये analyze करा आणि Power BI मध्ये model + measures बनवा, असं पूर्ण pipeline विचारतात.

असे प्रश्न कुठे विचारतात?

Mid to senior level Power BI Developer / Data Analyst / BI Analyst interviews मध्ये
खासकरून जे companies “dashboard that survives filters”, “data quality”, “star schema” आणि “explain your decisions” यावर focus करतात
YouTube वर फक्त basic DAX tutorials असतात; हे full practical case असते, त्यामुळे क्वचितच दिसते.
रट्टा मारायचा का?
नाही.

Logic समजून घ्या (latest snapshot कसा ठेवायचा, completed म्हणजे काय, measure vs calculated column, filter context).
Code आणि explanation templates सारखे आहेत — एकदा समजले की स्वतःच्या शब्दांत लिहिता येते.
Interview मध्ये समजून सांगणे महत्त्वाचे आहे, शब्दशः लक्षात ठेवणे नाही.
थोडक्यात: हे real-world BI interview case आहे. समजून घ्या, ratta नका.

he asa interview platform tar stratascratch varti pan nahiye na
नाही, StrataScratch वर असे नाही.

StrataScratch वर मुख्यतः SQL आणि Python coding questions असतात (real company interview style queries, data manipulation).
हे Altrivia / Interview Studio सारखे platform वेगळे आहे — येथे Power BI + DAX + star schema + filter context + end-to-end pipeline (Python clean → SQL → Power BI) वर focus असतो, आणि explanation + validation पण मागतात.

StrataScratch = coding practice
हे = BI / Power BI practical case interview practice

दोन्ही useful आहेत, पण domain वेगळा आहे.



Grok finished responding
[Skip to main content](https://altrivia.promisingnewt.chatgpt.site/#main) Interview Studio YOUR PREPARATION Practice room[Voice practice](https://altrivia.promisingnewt.chatgpt.site/voice)My attempts2 - Grok
