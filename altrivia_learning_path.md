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
