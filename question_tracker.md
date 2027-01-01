# SQL Question Tracker: StrataScratch and LeetCode

This file combines the two StrataScratch SQL practice trackers, **Employee & Department** and **Customer, Orders & Product**, and adds a separate **LeetCode** section of interview-style SQL problems. Each question links to its page on StrataScratch or LeetCode. [Section 5](#5-level-up-sql-questions-industry--interview-step-up) adds **level-up** Medium questions from StrataScratch and DataLemur, and [Section 6](#6-sql--excel-xlr__-bridge-how-both-work-together-in-industry) and [Section 7](#7-core-interlinked-industrial-concepts-sql--excel--analytics-delivery) link this tracker to the Excel module in [yash9614/xlr__](https://github.com/yash9614/xlr__) and cover the industrial concepts that connect SQL, Excel and analytics delivery. [Section 9](#9-case-studies-danny-mas-8-week-sql-challenge) adds Danny Ma's eight 8 Week SQL Challenge case studies as multi-question practice.

**How to use:** open a question from its link, solve it on StrataScratch or LeetCode, then tick its box by changing `- [ ]` to `- [x]`. Level-up questions in Section 5 work the same way on StrataScratch or DataLemur. Each line shows the question ID, the linked title, the difficulty, the skill it practises, and the company that asked it (where the tracker recorded one). Questions are grouped by difficulty. The "Added practice questions" subsections hold extra questions that weren't on the original trackers. LeetCode problems marked **(Premium)** need a LeetCode Premium subscription.

[Section 8](#8-solved-industry-sql-patterns) adds 22 solved industry SQL patterns with sample data, solutions and explanations. [Section 10](#10-business-case-sql-and-query-performance) adds 18 solved business-case and query-performance questions. [Section 11](#11-interview-sql-patterns-from-practice-platforms) adds 12 solved interview-pattern questions. [Section 12](#12-sql-project-practice-from-sql-portfolio-and-advanced-sql-puzzles) adds two SQL project briefs and seven Advanced SQL Puzzles.

Lines ending in *(from practice board)* are questions from the daily Kanban practice board: either newly added, or already in this file and tagged. Section 4 holds the board's StrataScratch questions that don't fit the two table groups above. Only Easy and simple Medium questions from the board were added.

## Progress summary

| Section | From original tracker | Added | Total | Easy | Medium | Hard | Unconfirmed | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| StrataScratch: Employee & Department | 36 | 8 | 44 | 8 | 13 | 18 | 5 | 0 / 44 |
| StrataScratch: Customer, Orders & Product | 31 | 8 | 39 | 7 | 18 | 14 | 0 | 0 / 39 |
| **StrataScratch subtotal** | 67 | 18 | 85 | 16 | 32 | 32 | 5 | 0 / 85 |
| StrataScratch: Other questions from the practice board | — | 2 | 2 | 1 | 1 | 0 | 0 | 0 / 2 |
| LeetCode | — | — | 35 | 8 | 21 | 6 | 0 | 0 / 35 |
| StrataScratch: Level-Up (Section 5) | — | 15 | 15 | 0 | 15 | 0 | 0 | 0 / 15 |
| DataLemur: Level-Up (Section 5) | — | 15 | 15 | 0 | 15 | 0 | 0 | 0 / 15 |
| Solved industry patterns (Section 8) | — | 22 | 22 | 0 | 12 | 10 | 0 | 0 / 22 |
| 8 Week SQL Challenge case studies (Section 9) | — | 8 | 8 | – | – | – | – | 0 / 8 |
| Business case SQL and query performance (Section 10) | — | 18 | 18 | 0 | 8 | 10 | 0 | 0 / 18 |
| Interview SQL patterns (Section 11) | — | 12 | 12 | 3 | 6 | 3 | 0 | 0 / 12 |
| SQL project practice and SQL puzzles (Section 12) | — | 9 | 9 | 2 | 7 | 0 | – | 0 / 9 |
| **Grand total** | 67 | 18 | 219 | 29 | 116 | 61 | 5 | 0 / 219 |

Difficulty labels are the ones from the original trackers. The five Employee & Department questions marked *Unconfirmed* were left unlabelled there because StrataScratch's label couldn't be verified at the time. Difficulties for the added questions are the labels shown on their StrataScratch pages (checked 24 Dec 2026). The level-up questions are all labelled Medium on their StrataScratch or DataLemur pages (checked 27 Dec 2026).

## 1. Employee & Department

36 problems on employee, salary, department and manager tables, transferred from the *StrataScratch Employee & Department SQL Tracker*. Progress on that tracker was recorded as of 30 Nov 2026.

Original tracker: 36 questions · Easy 5 · Medium 10 · Hard 16 · Unconfirmed 5 · Done 0 of 36

### Questions by difficulty

#### Easy (5)

- [ ] **9917** · [Average Salaries](https://platform.stratascratch.com/coding/9917-average-salaries) · Easy · Group average vs each row · (from practice board)
- [ ] **10308** · [Salaries Differences](https://platform.stratascratch.com/coding/10308-salaries-differences) · Easy · Join, conditional max
- [ ] **10299** · [Finding Updated Records](https://platform.stratascratch.com/coding/10299-finding-updated-records) · Easy · Latest record per id
- [ ] **9972** · [Base Pay for Police Captains](https://platform.stratascratch.com/coding/9972-find-the-base-pay-for-police-captains) · Easy · LIKE filtering
- [ ] **10003** · [Lyft Driver Wages](https://platform.stratascratch.com/coding/10003-lyft-driver-wages) · Easy · Filtering

#### Medium (10)

- [ ] **9892** · [Second Highest Salary](https://platform.stratascratch.com/coding/9892-second-highest-salary) · Medium · Ranking
- [ ] **9897** · [Highest Salary In Department](https://platform.stratascratch.com/coding/9897-highest-salary-in-department) · Medium · Top per group · (from practice board)
- [ ] **9894** · [Employee and Manager Salaries](https://platform.stratascratch.com/coding/9894-employee-and-manager-salaries) · Medium · Self-join · (from practice board)
- [ ] **9901** · [Super Managers](https://platform.stratascratch.com/coding/9901-super-managers) · Medium · Self-join, HAVING
- [ ] **9905** · [Highest Target Under Manager](https://platform.stratascratch.com/coding/9905-highest-target-under-manager) · Medium · Ranking with filter
- [ ] **9921** · [Department Salaries](https://platform.stratascratch.com/coding/9921-department-salaries) · Medium · Aggregation
- [ ] **10353** · [Workers With The Highest Salaries](https://platform.stratascratch.com/coding/10353-workers-with-the-highest-salaries) · Medium · Join, max with ties · (from practice board)
- [ ] **10077** · [Income By Title and Gender](https://platform.stratascratch.com/coding/10077-income-by-title-and-gender) · Medium · Join, pre-aggregate bonus
- [ ] **2060** · [Manager of the Largest Department](https://platform.stratascratch.com/coding/2060-manager-of-the-largest-department) · Medium · Count, top group
- [ ] **2110** · [Salary Less Than Twice The Average](https://platform.stratascratch.com/coding/2110-salary-less-than-twice-the-average) · Medium · Subquery comparison

#### Hard (16)

- [ ] **9857** · [Second highest salary without ORDER BY](https://platform.stratascratch.com/coding/9857-find-the-second-highest-salary-without-using-order-by) · Hard · Subqueries
- [ ] **9855** · [5th highest salary without TOP or LIMIT](https://platform.stratascratch.com/coding/9855-find-the-5th-highest-salary-without-using-top-or-limit) · Hard · Ranking
- [ ] **9865** · [Highest Salaried Employees](https://platform.stratascratch.com/coding/9865-highest-salaried-employees) · Hard · Top per group
- [ ] **9898** · [Distinct Salaries](https://platform.stratascratch.com/coding/9898-unique-salaries) · Hard · DENSE_RANK per group
- [ ] **9900** · [Median Salary](https://platform.stratascratch.com/coding/9900-median-salary) · Hard · Median per group
- [ ] **9919** · [Unique Highest Salary](https://platform.stratascratch.com/coding/9919-unique-highest-salary) · Hard · Ties, NULL handling
- [ ] **2146** · [Department Manager and Employee Salary Comparison](https://platform.stratascratch.com/coding/2146-department-manager-and-employee-salary-comparison) · Hard · Self-join, comparison
- [ ] **2044** · [Most Senior & Junior Employee](https://platform.stratascratch.com/coding/2044-most-senior-junior-employee) · Hard · Dates, conditional aggregation
- [ ] **2046** · [Maximum Number of Employees Reached](https://platform.stratascratch.com/coding/2046-maximum-number-of-employees-reached) · Hard · Headcount over time
- [ ] **9979** · [Top 5 highest and least paid employees in 2012](https://platform.stratascratch.com/coding/9979-find-the-top-5-highest-paid-and-top-5-least-paid-employees-in-2012) · Hard · Ranking both ends
- [ ] **9981** · [Employees Without Benefits](https://platform.stratascratch.com/coding/9981-employees-without-benefits) · Hard · Anti-join
- [ ] **9983** · [Median Job Salaries](https://platform.stratascratch.com/coding/9983-median-job-salaries) · Hard · Median per title
- [ ] **9986** · [Top 5 least paid employees per job title](https://platform.stratascratch.com/coding/9986-find-the-top-5-least-paid-employees-for-each-job-title) · Hard · ROW_NUMBER top-N
- [ ] **9989** · [Highest Paid City Employees](https://platform.stratascratch.com/coding/9989-highest-paid-city-employees) · Hard · Ranking
- [ ] **10018** · [Lyft Driver Salary And Service Tenure](https://platform.stratascratch.com/coding/10018-lyft-driver-salary-and-service-tenure) · Hard · Correlation, dates
- [ ] **10081** · [Employees with and without a bonus](https://platform.stratascratch.com/coding/10081-find-the-number-of-employees-who-received-the-bonus-and-who-didnt) · Hard · LEFT JOIN, CASE

#### Unconfirmed (5)

- [ ] **9839** · [Admin Department Workers](https://platform.stratascratch.com/coding/9839-find-all-workers-that-work-in-the-admin-department) · Unconfirmed · Filtering
- [ ] **9844** · [Employees Who Joined in February 2014](https://platform.stratascratch.com/coding/9844-find-all-workers-who-joined-on-february-2014) · Unconfirmed · Date filtering
- [ ] **9845** · [April Admin Employees](https://platform.stratascratch.com/coding/9845-find-the-number-of-employees-working-in-the-admin-department) · Unconfirmed · Date filter, count
- [ ] **9861** · [Total Employees in Each Department](https://platform.stratascratch.com/coding/9861-find-the-number-of-employees-in-each-department) · Unconfirmed · GROUP BY count
- [ ] **9903** · [Employees With Bonuses](https://platform.stratascratch.com/coding/9903-employees-with-bonuses) · Unconfirmed · Filter, count

> **Note on Unconfirmed:** Difficulty marked Unconfirmed means it couldn't be verified against StrataScratch's label. These are basic worker-table filters and counts that are usually rated Easy.

### Added practice questions (8)

Extra employee and department questions that fill gaps in the original list: self-joins between employees and managers, tenure and date arithmetic, pivoting, and anti-joins.

#### Easy (3)

- [ ] **2043** · [Employees' Without Annual Review](https://platform.stratascratch.com/coding/2043-employees-without-annual-review) · Easy · Anti-join: employees never reviewed
- [ ] **10816** · [Employees Earning More Than Their Manager](https://platform.stratascratch.com/coding/10816-employees-earning-more-than-their-manager) · Easy · Self-join: employee vs manager salary
- [ ] **2141** · [Most Recent Employee Login Details](https://platform.stratascratch.com/coding/2141-most-recent-employee-login-details) · Easy · Latest row per employee (rank)

#### Medium (3)

- [ ] **9856** · [Employees With the Same Salary](https://platform.stratascratch.com/coding/9856-find-employees-with-the-same-salary) · Medium · Self-join: duplicate salaries
- [ ] **2042** · [Employees' Years In Service](https://platform.stratascratch.com/coding/2042-employees-years-in-service) · Medium · Date arithmetic, tenure, NULL handling
- [ ] **2170** · [Department Workforce Analysis](https://platform.stratascratch.com/coding/2170-department-workforce-analysis) · Medium · GROUP BY with HAVING

#### Hard (2)

- [ ] **10145** · [Highest Payment](https://platform.stratascratch.com/coding/10145-make-a-pivot-table-to-find-the-highest-payment-in-each-year-for-each-employee) · Hard · Pivot with conditional aggregation
- [ ] **10355** · [Employees With Same Birth Month](https://platform.stratascratch.com/coding/10355-employees-with-same-birth-month) · Hard · Date extraction, grouping by month

## 2. Customer, Orders & Product

31 must-do problems on customers, orders, products, revenue and retention, transferred from the *StrataScratch Customer, Orders & Product SQL Tracker*. Progress on that tracker was recorded as of 30 Nov 2026. This set leaves out the employee and salary problems in the other tracker.

Original tracker: 31 questions · Easy 5 · Medium 13 · Hard 13 · Done 0 of 31

### Suggested order

Work through these 10 first. They cover the core interview patterns: joins, revenue per customer, anti-joins, repeat purchases, month-over-month growth, and running totals.

1. **9891** [Customer Details](https://platform.stratascratch.com/coding/9891-customer-details) — start with a LEFT JOIN of customers to orders
2. **9913** [Order Details](https://platform.stratascratch.com/coding/9913-order-details) — JOIN and filter to specific customers
3. **10183** [Total Cost Of Orders](https://platform.stratascratch.com/coding/10183-total-cost-of-orders) — revenue per customer
4. **9896** [Customers Without Orders](https://platform.stratascratch.com/coding/9896-customers-without-orders) — anti-join for customers with no orders
5. **9782** [Customer Revenue In March](https://platform.stratascratch.com/coding/9782-customer-revenue-in-march) — date filter and totals
6. **9915** [Highest Cost Orders](https://platform.stratascratch.com/coding/9915-highest-cost-orders) — daily totals and a top customer
7. **10322** [Finding User Purchases](https://platform.stratascratch.com/coding/10322-finding-user-purchases) — repeat purchases within 7 days
8. **9899** [Percentage Of Total Spend](https://platform.stratascratch.com/coding/9899-percentage-of-total-spend) — each order as a share of the customer's total
9. **10319** [Monthly Percentage Difference](https://platform.stratascratch.com/coding/10319-monthly-percentage-difference) — month-over-month growth with LAG
10. **10314** [Revenue Over Time](https://platform.stratascratch.com/coding/10314-revenue-over-time) — a rolling 3-month revenue total

### Questions by difficulty

#### Easy (5)

- [ ] **9891** · [Customer Details](https://platform.stratascratch.com/coding/9891-customer-details) · Easy · LEFT JOIN customers to orders · Amazon · (from practice board)
- [ ] **9913** · [Order Details](https://platform.stratascratch.com/coding/9913-order-details) · Easy · JOIN, filter by name · Amazon
- [ ] **10183** · [Total Cost Of Orders](https://platform.stratascratch.com/coding/10183-total-cost-of-orders) · Easy · JOIN, SUM per customer · (from practice board)
- [ ] **2056** · [Number of Shipments Per Month](https://platform.stratascratch.com/coding/2056-number-of-shipments-per-month) · Easy · Monthly counts, composite key · Amazon
- [ ] **10363** · [Weekly Orders Report](https://platform.stratascratch.com/coding/10363-weekly-orders-report) · Easy · Weekly order aggregation

#### Medium (13)

- [ ] **9782** · [Customer Revenue In March](https://platform.stratascratch.com/coding/9782-customer-revenue-in-march) · Medium · Date filter, SUM per customer · Meta/Facebook
- [ ] **9896** · [Customers Without Orders](https://platform.stratascratch.com/coding/9896-customers-without-orders) · Medium · Anti-join · Apple
- [ ] **9893** · [Frequent Customers](https://platform.stratascratch.com/coding/9893-duplicate-orders) · Medium · Customers with multiple orders · Apple
- [ ] **9908** · [Customer Orders and Details](https://platform.stratascratch.com/coding/9908-customer-orders-and-details) · Medium · JOIN, city-level aggregates
- [ ] **9910** · [Favorite Customer](https://platform.stratascratch.com/coding/9910-favorite-customer) · Medium · HAVING on spend and order count
- [ ] **9912** · [Lowest Priced Orders](https://platform.stratascratch.com/coding/9912-lowest-priced-orders) · Medium · Lowest price per group · Amazon
- [ ] **9915** · [Highest Cost Orders](https://platform.stratascratch.com/coding/9915-highest-cost-orders) · Medium · Daily totals, top customer · Amazon
- [ ] **9899** · [Percentage Of Total Spend](https://platform.stratascratch.com/coding/9899-percentage-of-total-spend) · Medium · Share of total spend · Amazon
- [ ] **10322** · [Finding User Purchases](https://platform.stratascratch.com/coding/10322-finding-user-purchases) · Medium · Repeat purchase within 7 days · Amazon
- [ ] **10318** · [New Products](https://platform.stratascratch.com/coding/10318-new-products) · Medium · Year-over-year product counts
- [ ] **2095** · [Three Purchases](https://platform.stratascratch.com/coding/2095-three-purchases) · Medium · Repeat purchases across years · Amazon
- [ ] **2128** · [Book Sales](https://platform.stratascratch.com/coding/2128-book-sales) · Medium · Product sales, LEFT JOIN · Amazon
- [ ] **2140** · [Third Highest Total Transaction](https://platform.stratascratch.com/coding/2140-third-highest-total-transaction) · Medium · DENSE_RANK, third-highest total

#### Hard (13)

- [ ] **10319** · [Monthly Percentage Difference](https://platform.stratascratch.com/coding/10319-monthly-percentage-difference) · Hard · Month-over-month growth, LAG · Amazon
- [ ] **10314** · [Revenue Over Time](https://platform.stratascratch.com/coding/10314-revenue-over-time) · Hard · Rolling 3-month revenue · Amazon
- [ ] **10300** · [Premium vs Freemium](https://platform.stratascratch.com/coding/10300-premium-vs-freemium) · Hard · Conditional sums, join · Microsoft
- [ ] **514** · [Marketing Campaign Success [Advanced]](https://platform.stratascratch.com/coding/514-marketing-campaign-success-advanced) · Hard · First purchase vs campaign · Amazon
- [ ] **10172** · [Best Selling Item](https://platform.stratascratch.com/coding/10172-best-selling-item) · Hard · Top item per month · Amazon
- [ ] **2112** · [Product Market Share](https://platform.stratascratch.com/coding/2112-product-market-share) · Hard · Market share by brand
- [ ] **2111** · [Sales Growth per Territory](https://platform.stratascratch.com/coding/2111-sales-growth-per-territory) · Hard · Territory sales growth
- [ ] **2094** · [Highest Earning Merchants](https://platform.stratascratch.com/coding/2094-highest-earning-merchants) · Hard · Top merchant per day · DoorDash
- [ ] **2123** · [Product Families](https://platform.stratascratch.com/coding/2123-product-families) · Hard · Product family, promo share · Meta/Facebook
- [ ] **9608** · [Exclusive Amazon Products](https://platform.stratascratch.com/coding/9608-exclusive-amazon-products) · Hard · Set difference of products · Amazon
- [ ] **2053** · [Retention Rate](https://platform.stratascratch.com/coding/2053-retention-rate) · Hard · Monthly user retention
- [ ] **2090** · [First Day Retention Rate](https://platform.stratascratch.com/coding/2090-first-day-retention-rate) · Hard · First-day retention
- [ ] **2028** · [New And Existing Users](https://platform.stratascratch.com/coding/2028-new-and-existing-users) · Hard · New vs existing users · Microsoft

### Added practice questions (8)

Extra customer, order and product questions that fill gaps in the original list: running averages, LEAD/LAG month-over-month comparisons, returning users, signup cohorts, gaps and islands, and ranking with ties.

#### Easy (2)

- [ ] **2109** · [Products with No Sales](https://platform.stratascratch.com/coding/2109-products-with-no-sales) · Easy · Anti-join: products with no sales
- [ ] **10549** · [Top Customers With Dense Ranking](https://platform.stratascratch.com/coding/10549-top-customers-with-dense-ranking) · Easy · DENSE_RANK with ties

#### Medium (5)

- [ ] **2148** · [Monthly Sales Rolling Average](https://platform.stratascratch.com/coding/2148-monthly-sales-rolling-average) · Medium · Running/cumulative average
- [ ] **2157** · [10% Monthly Sales Increase](https://platform.stratascratch.com/coding/2157-10-monthly-sales-increase) · Medium · Month-over-month comparison with LEAD
- [ ] **10827** · [Monthly Active Users and Month-over-Month Change](https://platform.stratascratch.com/coding/10827-monthly-active-users-and-month-over-month-change) · Medium · Month-over-month change with LAG
- [ ] **10828** · [Monthly Returning Users](https://platform.stratascratch.com/coding/10828-monthly-returning-users) · Medium · Month-to-month retention, self-join
- [ ] **10575** · [Daily Active Users by Signup Cohort](https://platform.stratascratch.com/coding/10575-daily-active-users-by-signup-cohort) · Medium · Signup cohorts, daily activity

#### Hard (1)

- [ ] **2054** · [Consecutive Days](https://platform.stratascratch.com/coding/2054-consecutive-days) · Hard · Gaps and islands: consecutive-day streaks

## 3. LeetCode

35 LeetCode SQL (Database) problems that come up often in interviews, grouped by difficulty. They cover joins, aggregation, ranking and window functions, running totals, date handling, self-joins, recursive CTEs, pivoting, percentages, and gaps and islands.

LeetCode problems that are the same problem as a StrataScratch question already in this file were left out, so each problem here adds something new. Problems marked **(Premium)** need a LeetCode Premium subscription. Difficulties and Premium status are as shown by LeetCode (checked 24 Dec 2026).

LeetCode: 35 problems · Easy 8 · Medium 21 · Hard 6 · Premium 5 · Done 0 of 35

### Easy (8)

- [ ] **#175** · [Combine Two Tables](https://leetcode.com/problems/combine-two-tables/) · Easy · LEFT JOIN, keep unmatched rows · (from practice board)
- [ ] **#182** · [Duplicate Emails](https://leetcode.com/problems/duplicate-emails/) · Easy · GROUP BY with HAVING
- [ ] **#197** · [Rising Temperature](https://leetcode.com/problems/rising-temperature/) · Easy · Self-join on consecutive dates
- [ ] **#577** · [Employee Bonus](https://leetcode.com/problems/employee-bonus/) · Easy · LEFT JOIN, NULL handling · (from practice board)
- [ ] **#1251** · [Average Selling Price](https://leetcode.com/problems/average-selling-price/) · Easy · Join on date ranges, weighted average
- [ ] **#1179** · [Reformat Department Table](https://leetcode.com/problems/reformat-department-table/) · Easy · Pivot rows into columns
- [ ] **#1581** · [Customer Who Visited but Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/) · Easy · Anti-join, count per user
- [ ] **#1978** · [Employees Whose Manager Left the Company](https://leetcode.com/problems/employees-whose-manager-left-the-company/) · Easy · Anti-join on manager id

### Medium (21)

- [ ] **#177** · [Nth Highest Salary](https://leetcode.com/problems/nth-highest-salary/) · Medium · Nth highest with a function
- [ ] **#178** · [Rank Scores](https://leetcode.com/problems/rank-scores/) · Medium · DENSE_RANK
- [ ] **#180** · [Consecutive Numbers](https://leetcode.com/problems/consecutive-numbers/) · Medium · Consecutive rows, self-join or LAG/LEAD · (from practice board)
- [ ] **#550** · [Game Play Analysis IV](https://leetcode.com/problems/game-play-analysis-iv/) · Medium · Next-day retention after first login
- [ ] **#585** · [Investments in 2016](https://leetcode.com/problems/investments-in-2016/) · Medium · Subqueries for duplicates and uniqueness
- [ ] **#1045** · [Customers Who Bought All Products](https://leetcode.com/problems/customers-who-bought-all-products/) · Medium · Relational division
- [ ] **#1070** · [Product Sales Analysis III](https://leetcode.com/problems/product-sales-analysis-iii/) · Medium · First year per product
- [ ] **#1158** · [Market Analysis I](https://leetcode.com/problems/market-analysis-i/) · Medium · LEFT JOIN with conditional count
- [ ] **#1164** · [Product Price at a Given Date](https://leetcode.com/problems/product-price-at-a-given-date/) · Medium · Latest change before a date
- [ ] **#1174** · [Immediate Food Delivery II](https://leetcode.com/problems/immediate-food-delivery-ii/) · Medium · First order per customer, percentage
- [ ] **#1193** · [Monthly Transactions I](https://leetcode.com/problems/monthly-transactions-i/) · Medium · Conditional aggregation by month
- [ ] **#1204** · [Last Person to Fit in the Bus](https://leetcode.com/problems/last-person-to-fit-in-the-bus/) · Medium · Running total · (from practice board)
- [ ] **#1321** · [Restaurant Growth](https://leetcode.com/problems/restaurant-growth/) · Medium · 7-day moving average
- [ ] **#1341** · [Movie Rating](https://leetcode.com/problems/movie-rating/) · Medium · Top per group, UNION of two results
- [ ] **#1393** · [Capital Gain/Loss](https://leetcode.com/problems/capital-gainloss/) · Medium · Conditional SUM
- [ ] **#1907** · [Count Salary Categories](https://leetcode.com/problems/count-salary-categories/) · Medium · CASE buckets, include empty categories
- [ ] **#1934** · [Confirmation Rate](https://leetcode.com/problems/confirmation-rate/) · Medium · LEFT JOIN, ratio per user
- [ ] **#1308** · [Running Total for Different Genders](https://leetcode.com/problems/running-total-for-different-genders/) · Medium (Premium) · Running total per group
- [ ] **#1709** · [Biggest Window Between Visits](https://leetcode.com/problems/biggest-window-between-visits/) · Medium (Premium) · LEAD for gaps between visits
- [ ] **#3421** · [Find Students Who Improved](https://leetcode.com/problems/find-students-who-improved/) · Medium · First vs latest score
- [ ] **#3580** · [Find Consistently Improving Employees](https://leetcode.com/problems/find-consistently-improving-employees/) · Medium · LAG over last 3 reviews

### Hard (6)

- [ ] **#262** · [Trips and Users](https://leetcode.com/problems/trips-and-users/) · Hard · Daily cancellation rate
- [ ] **#601** · [Human Traffic of Stadium](https://leetcode.com/problems/human-traffic-of-stadium/) · Hard · Gaps and islands: consecutive ids
- [ ] **#579** · [Find Cumulative Salary of an Employee](https://leetcode.com/problems/find-cumulative-salary-of-an-employee/) · Hard (Premium) · Rolling 3-month sum
- [ ] **#1225** · [Report Contiguous Dates](https://leetcode.com/problems/report-contiguous-dates/) · Hard (Premium) · Gaps and islands: contiguous date ranges
- [ ] **#3214** · [Year on Year Growth Rate](https://leetcode.com/problems/year-on-year-growth-rate/) · Hard (Premium) · Year-over-year growth per product
- [ ] **#3482** · [Analyze Organization Hierarchy](https://leetcode.com/problems/analyze-organization-hierarchy/) · Hard · Recursive CTE over hierarchy

> **Left out as duplicates of StrataScratch questions:** 176 Second Highest Salary (= 9892); 181 Employees Earning More Than Their Managers (= 9894 and 10816); 183 Customers Who Never Order (= 9896; from practice board); 184 Department Highest Salary (= 9897 and 9865); 185 Department Top Three Salaries (= 9898); 569 Median Employee Salary (= 9900); 570 Managers with at Least 5 Direct Reports (= 9901); 1454 Active Users (= 2054); 2228 Users With Two Purchases Within Seven Days and 2688 Find Active Users (= 10322); 2668 Find Latest Salaries (= 10299); 2853 Highest Salaries Difference (= 10308); 2988 Manager of the Largest Department (= 2060).

## 4. Other StrataScratch questions from the practice board

2 StrataScratch SQL questions from the daily Kanban practice board that don't belong to the Employee & Department or Customer, Orders & Product tables. Both are Easy or simple Medium.

- [ ] **9924** · [Email Preference Missing](https://platform.stratascratch.com/coding/9924-find-libraries-who-havent-provided-the-email-address-in-2016-but-their-notice-preference-definition-is-set-to-email) · Easy · Filtering on NULL and a category · Audible · (from practice board)
- [ ] **10354** · [Most Profitable Companies](https://platform.stratascratch.com/coding/10354-most-profitable-companies) · Medium · Top 3 by profit with ties · (from practice board)

---

## 5. Level-Up SQL Questions (Industry & Interview Step-Up)

30 Medium questions that step up from the Easy and simple Medium practice above into the analytical SQL that industry analyst, analytics engineer and data roles actually test: window functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, rolling windows), period-over-period change, retention and signup cohorts, funnels and conversion, conditional aggregation, latest/first-record snapshots, multi-table joins, and percentage-of-total analysis. They are split into **StrataScratch Level-Up** (15) and **DataLemur Level-Up** (15). None of them repeats a question already in Sections 1–4.

**How to use:** same as above. Solve each question on its platform, then tick its box by changing `- [ ]` to `- [x]`. Each line shows the question ID, the linked title, the difficulty, the industry pattern it practises, and the company that asked it. All 30 are labelled **Medium** on their StrataScratch or DataLemur pages (checked 27 Dec 2026). After solving one, try the matching Excel route in [Section 6](#6-sql--excel-xlr__-bridge-how-both-work-together-in-industry) (for example, rebuild a rolling total or a top-N-per-group result with a PivotTable or Power Query) to see how the same logic is delivered to stakeholders.

### StrataScratch Level-Up (Medium / Upper-Medium Analytical SQL)

15 Medium StrataScratch questions, grouped by the industry pattern they practise.

#### Window functions: ranking, rolling windows and period-over-period change (5)

- [ ] **10159** · [Ranking Most Active Guests](https://platform.stratascratch.com/coding/10159-ranking-most-active-guests) · Medium · `DENSE_RANK` with ties, no skipped ranks · Airbnb
- [ ] **10538** · [Top Posts Per Channel](https://platform.stratascratch.com/coding/10538-top-posts-per-channel) · Medium · `RANK` top 3 per group, gaps after ties, exclude zeros · Meta
- [ ] **10770** · [Rolling 7-Day Message Volume](https://platform.stratascratch.com/coding/10770-rolling-7-day-message-volume) · Medium · Rolling 7-calendar-day total when days with no activity are missing · OpenAI
- [ ] **9740** · [Daily Violation Counts](https://platform.stratascratch.com/coding/9740-daily-violation-counts) · Medium · Day-over-day change with `LAG` · Yelp
- [ ] **10570** · [Car Part Price](https://platform.stratascratch.com/coding/10570-car-part-price) · Medium · Year-to-year price change per part · Tesla

#### Deduplication and latest / first-record snapshots (2)

- [ ] **2003** · [Recent Refinance Submissions](https://platform.stratascratch.com/coding/2003-recent-refinance-submissions) · Medium · Latest record per user, then aggregate · MetLife
- [ ] **2114** · [First Ever Ratings](https://platform.stratascratch.com/coding/2114-first-ever-ratings) · Medium · First record per driver (`ROW_NUMBER` or `MIN` date) · DoorDash

#### Retention, cohorts, funnels and conversion (4)

- [ ] **10577** · [7-Day Retention After First Use](https://platform.stratascratch.com/coding/10577-7-day-retention-after-first-use) · Medium · Retention within 7 days of first use · OpenAI
- [ ] **10769** · [Week-2 Retention of New API Developers](https://platform.stratascratch.com/coding/10769-week-2-retention-of-new-api-developers) · Medium · Signup-week cohorts, retained in days 7–13 · OpenAI
- [ ] **10583** · [AI Feature Adoption Funnel](https://platform.stratascratch.com/coding/10583-ai-feature-adoption-funnel) · Medium · Funnel stages, unique users, missing earlier step · Cohere
- [ ] **10773** · [Free-to-Paid Conversion Within 14 Days](https://platform.stratascratch.com/coding/10773-free-to-paid-conversion-within-14-days) · Medium · Conversion window after signup, repeat upgrades · OpenAI

#### Percentage of total, conditional aggregation and churn (4)

- [ ] **2001** · [Share of Loan Balance](https://platform.stratascratch.com/coding/2001-share-of-loan-balance) · Medium · Percentage of total within a group (`SUM() OVER (PARTITION BY ...)`) · Credit Karma
- [ ] **10805** · [Minutes Watched by Content Type](https://platform.stratascratch.com/coding/10805-minutes-watched-by-content-type) · Medium · Share of each country's total, ignore missing values · Netflix
- [ ] **2048** · [Percentage Of Revenue Loss](https://platform.stratascratch.com/coding/2048-percentage-of-revenue-loss) · Medium · Conditional aggregation, percentage of incomplete orders and lost revenue · Uber
- [ ] **2074** · [Monthly Churn Rate](https://platform.stratascratch.com/coding/2074-monthly-churn-rate) · Medium · Monthly churn rate as a percentage · Natera

### DataLemur Level-Up (Medium / Practical Industry SQL)

15 Medium DataLemur questions based on product, marketplace and finance analytics scenarios from companies such as Uber, Spotify, Amazon, TikTok, Twitter, Snapchat, Walmart, Microsoft and Google.

#### Window functions: rolling averages, nth row, ranking and streaks (5)

- [ ] **DL 20** · [Tweets' Rolling Averages](https://datalemur.com/questions/rolling-average-tweets) · Medium · 3-day rolling average per user · Twitter
- [ ] **DL 25** · [User's Third Transaction](https://datalemur.com/questions/sql-third-transaction) · Medium · `ROW_NUMBER` per user, pick the 3rd transaction · Uber
- [ ] **DL 40** · [Top 5 Artists](https://datalemur.com/questions/top-fans-rank) · Medium · `DENSE_RANK` top 5 with ties, multi-table join · Spotify
- [ ] **DL 7** · [Odd and Even Measurements](https://datalemur.com/questions/odd-even-measurements) · Medium · `ROW_NUMBER` per day, split odd/even rows, conditional sums · Google
- [ ] **DL 58** · [User Shopping Sprees](https://datalemur.com/questions/amazon-shopping-spree) · Medium · Gaps and islands: purchases on 3+ consecutive days · Amazon

#### Top-N per group, latest record and cumulative totals (4)

- [ ] **DL 19** · [Highest-Grossing Items](https://datalemur.com/questions/sql-highest-grossing) · Medium · Top 2 products per category in a year · Amazon
- [ ] **DL 45** · [Best-Selling Product](https://datalemur.com/questions/best-selling-products) · Medium · Top product per category with a tie-breaker · Amazon
- [ ] **DL 29** · [Histogram of Users and Purchases](https://datalemur.com/questions/histogram-users-purchases) · Medium · Latest transaction per user, then count products · Walmart
- [ ] **DL 57** · [Spotify Streaming History](https://datalemur.com/questions/spotify-streaming-history) · Medium · `UNION ALL` of history and current week, cumulative plays · Spotify

#### Activation, percentages, division and joins (6)

- [ ] **DL 52** · [Signup Activation Rate](https://datalemur.com/questions/signup-confirmation-rate) · Medium · Activation rate with duplicate confirmation texts · TikTok
- [ ] **DL 201** · [Supercloud Customer](https://datalemur.com/questions/supercloud-customer) · Medium · Relational division: customers buying from every category · Microsoft
- [ ] **DL 4** · [Sending vs. Opening Snaps](https://datalemur.com/questions/time-spent-snaps) · Medium · Percentage breakdown by age group, joins and aggregation · Snapchat
- [ ] **DL 174** · [Card Launch Success](https://datalemur.com/questions/card-launch-success) · Medium · Cards issued in each card's launch (first) month · JPMorgan
- [ ] **DL 189** · [International Call Percentage](https://datalemur.com/questions/international-call-percentage) · Medium · Self-join callers and receivers to countries, percentage · Verizon
- [ ] **DL 272** · [FAANG Stock Min-Max (Part 1)](https://datalemur.com/questions/sql-bloomberg-stock-min-max-1) · Medium · Monthly highest/lowest open with the dates they occurred · Bloomberg

> **Note on Y-on-Y Growth Rate:** DataLemur's [Y-on-Y Growth Rate](https://datalemur.com/questions/yoy-growth-rate) (Wayfair) is labelled **Hard** there, so it isn't counted in this Medium level-up set. For year-over-year practice at Hard level, use LeetCode [#3214 Year on Year Growth Rate](https://leetcode.com/problems/year-on-year-growth-rate/) in Section 3.

---

## 6. SQL ↔ Excel (`xlr__`) Bridge: How Both Work Together in Industry

In most companies the data lives in databases and warehouses (queried with SQL), while the last-mile analysis, financial models and stakeholder reports are often built in Excel. The same logic shows up in both tools under different names. This section maps each core SQL pattern to its Excel / Power Query / PivotTable / DAX equivalent in your Excel repo, [yash9614/xlr__](https://github.com/yash9614/xlr__), and says when to use which. The Excel side follows the [25-day Excel tracker](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md) and its [pathway to industrial Excel](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#pathway-to-master-industrial--production-level-excel).

### SQL pattern ↔ Excel equivalent

| SQL pattern | Excel / Power Query / PivotTable / DAX equivalent | `xlr__` module and files | When to use SQL vs Excel |
| --- | --- | --- | --- |
| **Filtering & cleaning:** `WHERE`, `TRIM`, `COALESCE`, `CAST` | Power Query Transform steps (Trim, Clean, Replace Values, Change Type with locale, Fill Down); worksheet `TRIM`, `CLEAN`, `IFERROR`, `IFNA` | [Day 8: Text functions and cleaning text](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-8-text-functions-and-cleaning-text), [Day 17: Power Query cleaning and transforming](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-17-power-query-cleaning-and-transforming); [CleaningUpData.xlsx](https://github.com/yash9614/xlr__/blob/main/CleaningUpData.xlsx), [SalesData-TEXT-IMPORT.txt](https://github.com/yash9614/xlr__/blob/main/SalesData-TEXT-IMPORT.txt), [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv) | **SQL** when the data is large or lives in a database: filter and cast at the source so less data moves. **Excel / Power Query** for file-based sources, one-off fixes, and cleaning steps a business user must be able to see and refresh. |
| **Joins:** `INNER JOIN`, `LEFT JOIN`, anti-join (`NOT EXISTS`, `LEFT JOIN ... IS NULL`) | `XLOOKUP` / `INDEX`+`MATCH`; Power Query Merge (Left Outer, Inner, Left Anti, Right Anti) and Expand; Power Pivot relationships in a star schema | [Day 9: Lookups](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-9-lookups-vlookup-hlookup-indexmatch-and-xlookup), [Day 18: Power Query append, merge, folder imports and refresh](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-18-power-query-append-merge-folder-imports-and-refresh), [Day 21: Power Pivot, the Data Model and basic DAX](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-21-power-pivot-the-data-model-and-basic-dax-plus-vba-and-python-awareness); [Customers-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Customers-01.xlsx), [Excel102Exercises.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102Exercises.xlsx) | **SQL** for multi-table joins on large tables and for enforcing keys. **XLOOKUP** for small lookups inside a report. **Power Query Merge** for refreshable joins between files. **Power Pivot** when several related tables feed one PivotTable. |
| **Grouping & conditional aggregation:** `GROUP BY`, `HAVING`, `SUM(CASE WHEN ...)`, `COUNT(DISTINCT ...)` | PivotTables (Rows, Values, Filters; Value Filters for `HAVING`); `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`; `GROUPBY` / `PIVOTBY` dynamic arrays (Microsoft 365); DAX measures with `CALCULATE` | [Day 7: Conditional aggregation](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-7-conditional-aggregation-countifs-sumifs-averageifs-database-functions-and-3d-references), [Day 11: PivotTables](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-11-pivottables-building-summarizing-and-grouping), [Day 12: PivotTable dashboards](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-12-pivottable-dashboards-slicers-timelines-calculated-fields-and-pivotcharts), [Day 15: Dynamic arrays](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-15-dynamic-arrays-filter-unique-sort-sortby-sequence-and-spill-ranges); [Excel102ExtraPractice-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel102ExtraPractice-01.xlsx), [Excel365Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel365Functions-01.xlsx) | **SQL** to aggregate millions of rows down to a summary grain before export. **PivotTables** when stakeholders need to slice, filter and regroup the summary themselves. **SUMIFS** for fixed report layouts and KPI cells. |
| **Window functions:** `ROW_NUMBER`, `DENSE_RANK`, `SUM() OVER (...)`, `LAG` / `LEAD` | PivotTable "Show Values As" (Running Total In, % of Column Total, Rank, % Difference From previous); dynamic arrays `SORT`, `SORTBY`, `SEQUENCE`; DAX ranking (`RANKX`) and time intelligence (`TOTALYTD`, `SAMEPERIODLASTYEAR`, `DATESYTD`) with a Date table | [Day 10: Date and time functions](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-10-date-and-time-functions), [Day 12: PivotTable dashboards](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-12-pivottable-dashboards-slicers-timelines-calculated-fields-and-pivotcharts), [Day 15: Dynamic arrays](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-15-dynamic-arrays-filter-unique-sort-sortby-sequence-and-spill-ranges), [Day 21: Power Pivot and basic DAX](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-21-power-pivot-the-data-model-and-basic-dax-plus-vba-and-python-awareness); [Excel365Functions-01.xlsx](https://github.com/yash9614/xlr__/blob/main/Excel365Functions-01.xlsx) | **SQL** to compute ranks, running totals, rolling windows and period-over-period deltas at row level on large data. **Excel** to present those results, or to add running totals and YoY comparisons to a PivotTable or DAX model that users refresh. Practise the SQL side with 10159, 10538, 10770, 9740 and the DataLemur rolling-average and ranking questions in Section 5. |
| **Multi-step logic:** CTEs (`WITH ...`), staging views, temp tables | Power Query Applied Steps (each step builds on the previous one); layered workbook architecture: Raw → Staging → Calc → Output, plus Checks | [Day 19: Production Power Query](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-19-production-power-query-parameters-staging-queries-data-quality-checks-and-m-basics), [Day 22: Production workbook architecture](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-22-production-workbook-architecture-and-advanced-formulas-let-lambda), [Day 23: Capstone orders report](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-23-capstone-end-to-end-production-orders-report) | **SQL CTEs / views** to break complex logic into named, testable steps close to the data. **Power Query steps** and **layered sheets** to keep the same staged logic visible, refreshable and auditable in the workbook. |
| **Multi-file & relational imports:** `UNION ALL`, relational tables and foreign keys | Power Query Append and From Folder combine (`Table.Combine`); importing relational databases (Access) into the Data Model | [Day 18: Power Query append, merge, folder imports and refresh](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-18-power-query-append-merge-folder-imports-and-refresh), [Day 21: Power Pivot and the Data Model](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-21-power-pivot-the-data-model-and-basic-dax-plus-vba-and-python-awareness); [Orders_2025-10.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-10.csv), [Orders_2025-11.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-11.csv), [Orders_2025-12.csv](https://github.com/yash9614/xlr__/blob/main/Orders_2025-12.csv), [NorthwindDB-IMPORT.zip](https://github.com/yash9614/xlr__/blob/main/NorthwindDB-IMPORT.zip), [CustomersOrders-01.accdb](https://github.com/yash9614/xlr__/blob/main/CustomersOrders-01.accdb) | **SQL `UNION ALL`** to stack partitions or monthly tables already in the database. **From Folder / Append** to stack monthly files such as the three Orders CSVs (196 orders) on refresh. **Data Model** to relate the 8 Northwind tables without flattening them into one sheet. |

### SQL-to-Excel handoff rule

> **Let SQL do the heavy lifting; let Excel do the last mile.**
>
> - **SQL handles:** heavy filtering, joins across large tables, deduplication and latest-record logic, and **grain enforcement** (one row per order, customer or day), so the extract that reaches Excel is already clean and at the right grain.
> - **Excel / Power Query / Power Pivot handle:** last-mile financial and operations modelling, scenario toggles and what-if analysis ([Day 20](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-20-what-if-analysis-goal-seek-solver-data-tables-and-scenario-manager)), formatting, and stakeholder dashboards with slicers and PivotCharts ([Day 12](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-12-pivottable-dashboards-slicers-timelines-calculated-fields-and-pivotcharts), [Day 23 capstone](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-23-capstone-end-to-end-production-orders-report)).
> - **Both share:** documented KPI definitions and reconciliation checks, so the SQL totals and the Excel summary tabs tie out (see [Section 7](#7-core-interlinked-industrial-concepts-sql--excel--analytics-delivery)).

**Try it:** take one level-up question from Section 5 (for example 2001 Share of Loan Balance or DL 19 Highest-Grossing Items), write the SQL, then export a small result and rebuild the same summary in Excel with a PivotTable or `SUMIFS`. Compare the totals.

---

## 7. Core Interlinked Industrial Concepts (SQL + Excel + Analytics Delivery)

These are the concepts that separate toy queries from production-grade business deliverables. Each one shows up in SQL and again in Excel / Power Query / Power Pivot, so learning it once pays off in both tools.

### 1. Data Grain & Join Fan-Out

- **The trap:** a 1:N join silently multiplies rows. Joining orders to order lines, or customers to orders, and then summing an order-level amount counts that amount once per matching row, which inflates revenue. The same thing happens in Power Pivot when a relationship or a flattened merge repeats a value.
- **Fix:** know the grain of every table (what one row represents) before joining. **Pre-aggregate** the many-side to the grain you need, then join. In Power Pivot, keep a star schema with unique keys on the one side.
- **Check:** compare `COUNT(*)` with `COUNT(DISTINCT key)` before and after every join. If `COUNT(*)` grows but the number of distinct keys doesn't, the join fanned out.
- **Excel link:** [Day 21 star schema and relationships](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-21-power-pivot-the-data-model-and-basic-dax-plus-vba-and-python-awareness), [Day 18 merges](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-18-power-query-append-merge-folder-imports-and-refresh).

### 2. NULLs, Three-Valued Logic & Divide-by-Zero

- **`NOT IN` trap:** if the subquery of `NOT IN` returns even one `NULL`, the whole condition becomes unknown and the query returns **no rows**. Use `NOT EXISTS` or an anti-join instead.
- **Counts:** `COUNT(*)` counts rows, `COUNT(col)` skips `NULL`s in that column, and `COUNT(DISTINCT col)` skips `NULL`s too. Pick deliberately when computing rates.
- **Defaults and division:** use `COALESCE(col, 0)` (or another documented default) for missing values, and `x / NULLIF(denom, 0)` to avoid divide-by-zero errors.
- **Excel equivalents:** blank cells, `#DIV/0!`, `IFERROR` / `IFNA`, and Power Query `null`. Don't hide errors with `IFERROR(..., 0)` before understanding them.
- **Excel link:** [Day 6 logical functions and IFERROR](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-6-logical-functions-if-nested-if-ifs-and-or-switch-and-iferror), [Day 17 Power Query cleaning](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-17-power-query-cleaning-and-transforming).

### 3. Window Functions vs `GROUP BY`

- **`GROUP BY`** collapses rows into one row per group. **Window functions** (`SUM() OVER (...)`, `ROW_NUMBER`, `RANK`, `LAG`) keep every row and add a calculation beside it, which is what you need for rankings, running totals, rolling windows, shares of total, and period-over-period comparisons.
- **Frame matters:** `ROWS BETWEEN` counts physical rows, while `RANGE BETWEEN` works on values. With missing dates or ties they give different rolling results.
- **Excel / DAX parallel:** a PivotTable summarises like `GROUP BY`, while "Show Values As" adds running totals or % of total. In DAX, **row context** (per-row calculated columns) and **filter context** (measures evaluated over the filtered rows) play a similar role to row-level windows vs group aggregates.
- **Excel link:** [Day 11 PivotTables](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-11-pivottables-building-summarizing-and-grouping), [Day 21 measures and CALCULATE](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-21-power-pivot-the-data-model-and-basic-dax-plus-vba-and-python-awareness).

### 4. Deduplication, Latest-Record Snapshots & Slowly Changing Data

- **Pattern:** keep one row per entity, usually the latest version:

```sql
SELECT *
FROM (
  SELECT t.*,
         ROW_NUMBER() OVER (PARTITION BY entity_id ORDER BY updated_at DESC) AS rn
  FROM entity_history AS t
) AS ranked
WHERE rn = 1;
```

- Add a tie-breaker (for example a unique id) to the `ORDER BY` so the "latest" row is deterministic when timestamps are equal.
- **Slowly changing data:** history tables keep several versions per entity. Decide whether the report needs the current snapshot or the version valid at a point in time, and document it.
- **Excel / Power Query equivalent:** sort by entity and date descending, **Buffer** the table (so the sort order is kept), then **Remove Duplicates** on the entity key. Practise with 2003 Recent Refinance Submissions, 2114 First Ever Ratings and DL 29 Histogram of Users and Purchases.
- **Excel link:** [Day 5 sorting, filtering and duplicates](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-5-sorting-filtering-duplicates-subtotals-and-data-validation), [Day 17 Power Query cleaning](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-17-power-query-cleaning-and-transforming).

### 5. Date Spines, Cohorts, Retention & Funnels

- **Missing dates break trends:** if days with no activity have no row, `LAG` compares against the previous *row* instead of the previous *day*, and a "7-row" rolling window can span more than 7 days. 10770 Rolling 7-Day Message Volume is built around exactly this gap.
- **Fix:** build a **date spine** (calendar table) and `LEFT JOIN` the facts to it, filling missing days with 0. Then rolling windows and MoM/YoY deltas line up by calendar period.
- **Cohorts, retention and funnels** depend on consistent date definitions: signup date, first-use date, cohort week start, and the retention or conversion window. See 10769, 10577, 10583 and 10773 in Section 5.
- **Excel / Power Pivot equivalent:** a Date table marked as a date table enables time intelligence such as `TOTALYTD` and `SAMEPERIODLASTYEAR`.
- **Excel link:** [Day 10 date and time functions](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-10-date-and-time-functions), [Day 21 Date table](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-21-power-pivot-the-data-model-and-basic-dax-plus-vba-and-python-awareness).

### 6. Logical Execution Order, Performance & Query Folding

- **Logical execution order:** `FROM` → `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → window functions → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`. This is why a window result or a `SELECT` alias can't be filtered in `WHERE`: wrap it in a CTE or subquery and filter outside.
- **Sargable date filters:** filter on the raw column, for example `order_date >= DATE '2025-10-01' AND order_date < DATE '2025-11-01'`, instead of wrapping it in a function such as `MONTH(order_date) = 10`, so the database can use an index.
- **Query folding:** when Power Query connects to a database, it pushes steps such as filters and grouping back to the source as SQL. Steps that don't fold pull all the rows into Excel first, so keep foldable steps early. For file sources folding doesn't apply, so filter early anyway.
- **Excel link:** [Day 19 query folding and staging](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-19-production-power-query-parameters-staging-queries-data-quality-checks-and-m-basics), [Day 24 performance tuning](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-24-auditing-performance-tuning-governance-and-version-hygiene).

### 7. Metric Definitions, Reconciliation & Layered Architecture

- **Single source of truth:** write down each KPI's definition (what counts as an order, whether cancelled orders or refunds are included, which date is used, the time zone). SQL queries and Excel reports must use the same definition.
- **Reconciliation:** tie SQL totals out to the Excel summary tabs: row counts, distinct keys, and sums of key measures. Add reconciliation/audit check rows or a Checks sheet with pass/fail flags.
- **Layered architecture:** keep **Raw → Staging → Calc → Output** separate in both pipelines (staging views or CTEs in SQL; Raw, Staging, Calc, Output and Checks sheets in Excel), plus documentation of sources and definitions.
- **Excel link:** [Day 22 production workbook architecture](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-22-production-workbook-architecture-and-advanced-formulas-let-lambda), [Day 23 capstone reconciliation](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-23-capstone-end-to-end-production-orders-report), [Day 24 auditing](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#day-24-auditing-performance-tuning-governance-and-version-hygiene), [Production Excel Standards & Must-Do Checklist](https://github.com/yash9614/xlr__/blob/main/excel_tracker.md#production-excel-standards--must-do-checklist).

### Pre-Delivery Industry Checklist

Run these checks before handing a SQL query, or an Excel report fed by SQL, to a stakeholder. These boxes are not counted in the progress table.

- [ ] **Grain:** state what one row of the output represents, and confirm `COUNT(*)` = `COUNT(DISTINCT key)` at that grain.
- [ ] **Join fan-out:** compare row counts and distinct keys before and after each join; pre-aggregate the many-side where needed.
- [ ] **NULLs:** check key columns and filters for `NULL`s; replace `NOT IN` subqueries that can contain `NULL`s with `NOT EXISTS`; protect divisions with `NULLIF(denom, 0)`.
- [ ] **Duplicates and latest records:** confirm deduplication keeps the intended row (latest or first) with a deterministic tie-breaker.
- [ ] **Dates:** confirm the date range, inclusive/exclusive boundaries, time zone, and that missing dates are handled with a date spine where trends need them.
- [ ] **Filters:** confirm status filters (cancelled, refunded, test accounts) match the agreed KPI definition.
- [ ] **Reconciliation:** tie out row counts and totals against the source system and against the Excel summary tabs; investigate any difference.
- [ ] **Documentation:** record sources, refresh time, KPI definitions and assumptions next to the query or in the workbook's Documentation sheet.

---

## 8. Solved Industry SQL Patterns

22 additional practice questions covering patterns that the earlier sections only touch on or do not cover. Each question includes its own sample data. Try to solve it first, then compare with the solution and explanation directly underneath. Difficulties are estimates for this section.

**Core path and stretch:** the 12 Medium questions come first. The 10 Hard questions are grouped at the end of this section under [Stretch (optional, hard)](#stretch-optional-hard).

**Testing:** every solution below was run in DuckDB and PostgreSQL 17 against the sample data shown, and returned the expected result shown. Copy the sample data into a fresh database before running its solution. Dialect notes describe changes for PostgreSQL and MySQL 8.

Related: [industry upskilling roadmap](https://github.com/yash9614/xlr__/blob/main/INDUSTRY-UPSKILLING-ROADMAP.md) · [Excel and Power BI case studies](https://github.com/yash9614/xlr__/blob/main/BUSINESS-ANALYTICS-CASE-STUDIES.md)

| Pattern | Questions |
| --- | --- |
| Sessionization | [S1](#sql-s1), [S2](#sql-s2) |
| Gaps and islands | [S3](#sql-s3) |
| Window functions | [S4](#sql-s4), [S22](#sql-s22) |
| Running totals | [S5](#sql-s5), [S6](#sql-s6) |
| Top-N per group | [S7](#sql-s7) |
| Retention and cohorts | [S8](#sql-s8), [S9](#sql-s9) |
| Funnels | [S10](#sql-s10), [S11](#sql-s11) |
| Self-joins | [S12](#sql-s12) |
| Date handling | [S13](#sql-s13), [S14](#sql-s14) |
| Pivoting | [S15](#sql-s15), [S16](#sql-s16) |
| Deduplication | [S17](#sql-s17), [S18](#sql-s18) |
| Median and percentiles | [S19](#sql-s19) |
| YoY and MoM growth | [S20](#sql-s20), [S21](#sql-s21) |

### Sessionization

<a id="sql-s1"></a>

- [ ] **S1** · [Split app activity into sessions](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/77-seekho-user-session-activity.md) · Medium · Sessionization, LAG

  **Question:** Given `app_events(event_id, user_id, event_ts)`, group each user's events into visits. A visit starts with the first event, or whenever more than 30 minutes have passed since that user's previous event. Return each visit's start, end, number of events and elapsed minutes.

  **Sample data**

  ```sql
  CREATE TABLE app_events(event_id INT, user_id INT, event_ts TIMESTAMP);
  INSERT INTO app_events VALUES
  (1,1,'2026-01-05 09:00'),(2,1,'2026-01-05 09:30'),(3,1,'2026-01-05 10:01'),
  (4,2,'2026-01-05 09:10'),(5,2,'2026-01-05 09:10'),(6,1,'2026-01-05 10:15');
  ```

  **Solution**

  ```sql
  WITH flagged AS (
    SELECT *,
           CASE
             WHEN LAG(event_ts) OVER w IS NULL THEN 1
             WHEN event_ts > LAG(event_ts) OVER w + INTERVAL '30 minutes' THEN 1
             ELSE 0
           END AS starts_session
    FROM app_events
    WINDOW w AS (PARTITION BY user_id ORDER BY event_ts, event_id)
  ),
  numbered AS (
    SELECT *,
           SUM(starts_session) OVER (
             PARTITION BY user_id ORDER BY event_ts, event_id
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS session_no
    FROM flagged
  )
  SELECT user_id, session_no,
         MIN(event_ts) AS started_at,
         MAX(event_ts) AS ended_at,
         COUNT(*) AS events,
         CAST(EXTRACT(EPOCH FROM (MAX(event_ts) - MIN(event_ts))) / 60 AS INTEGER) AS elapsed_minutes
  FROM numbered
  GROUP BY user_id, session_no
  ORDER BY user_id, session_no;
  ```

  **Expected result**

  | user_id | session_no | started_at | ended_at | events | elapsed_minutes |
  | --- | --- | --- | --- | --- | --- |
  | 1 | 1 | 2026-01-05 09:00:00 | 2026-01-05 09:30:00 | 2 | 30 |
  | 1 | 2 | 2026-01-05 10:01:00 | 2026-01-05 10:15:00 | 2 | 14 |
  | 2 | 1 | 2026-01-05 09:10:00 | 2026-01-05 09:10:00 | 2 | 0 |

  **Explanation:** Each boundary flag becomes a session number through a cumulative sum. Exactly 30 minutes stays in the same session, and `event_id` gives tied timestamps a stable order. A single-event session has zero elapsed minutes; record a final page-exit event if the product team needs time after the last click. This query works in DuckDB and PostgreSQL. In MySQL 8, named windows are also supported; replace the flag condition with `TIMESTAMPDIFF(SECOND, LAG(event_ts) OVER w, event_ts) > 1800` and the duration with `TIMESTAMPDIFF(MINUTE, ...)`, because MySQL adds intervals with `INTERVAL 30 MINUTE`.

### Window functions

<a id="sql-s4"></a>

- [ ] **S4** · [Carry forward the last known category](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/38-deloitte-last-not-null-value.md) · Medium · Forward fill, window frames

  **Question:** A spreadsheet-style export, `ledger(store_id, line_no, category, amount)`, lists a category only on the first line of each group. Fill each missing category from the latest earlier non-null category of the same store. Leave leading gaps null.

  **Sample data**

  ```sql
  CREATE TABLE ledger(store_id INT, line_no INT, category VARCHAR, amount INT);
  INSERT INTO ledger VALUES
  (1,1,NULL,5),(1,2,'Food',10),(1,3,NULL,20),(1,4,'Toys',30),(1,5,NULL,40),
  (2,1,NULL,7),(2,2,'Food',9);
  ```

  **Solution**

  ```sql
  WITH grouped AS (
    SELECT *,
           COUNT(category) OVER (
             PARTITION BY store_id ORDER BY line_no
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS fill_group
    FROM ledger
  )
  SELECT store_id, line_no,
         MAX(category) OVER (PARTITION BY store_id, fill_group) AS filled_category,
         amount
  FROM grouped
  ORDER BY store_id, line_no;
  ```

  **Expected result**

  | store_id | line_no | filled_category | amount |
  | --- | --- | --- | --- |
  | 1 | 1 | NULL | 5 |
  | 1 | 2 | Food | 10 |
  | 1 | 3 | Food | 20 |
  | 1 | 4 | Toys | 30 |
  | 1 | 5 | Toys | 40 |
  | 2 | 1 | NULL | 7 |
  | 2 | 2 | Food | 9 |

  **Explanation:** `COUNT(category)` ignores nulls and increases only when a new category appears, so every filled value and the rows after it share one group. Group 0 contains only leading nulls. Partitioning by store stops one store's category leaking into another. This works in PostgreSQL and MySQL 8; DuckDB and BigQuery also offer `IGNORE NULLS` on functions such as `last_value`; the grouping method above is more portable.

### Running totals

<a id="sql-s5"></a>

- [ ] **S5** · [Compute month-to-date totals that reset](https://github.com/faizanxmulla/sql-portfolio/blob/main/interview-query-solutions/Hard/25-cumulative-reset.sql) · Medium · Running totals, periodic reset

  **Question:** `signups(user_id, signup_date)` may contain several users on the same day. Return one row per day that has signups, with that day's count and the month-to-date count, which restarts at the beginning of every calendar month.

  **Sample data**

  ```sql
  CREATE TABLE signups(user_id INT, signup_date DATE);
  INSERT INTO signups VALUES
  (1,'2026-01-30'),(2,'2026-01-30'),(3,'2026-01-31'),
  (4,'2026-02-01'),(5,'2026-02-03'),(6,'2026-02-03'),(7,'2026-02-03');
  ```

  **Solution**

  ```sql
  WITH daily AS (
    SELECT signup_date, COUNT(*) AS new_users
    FROM signups
    GROUP BY signup_date
  )
  SELECT signup_date, new_users,
         SUM(new_users) OVER (
           PARTITION BY EXTRACT(YEAR FROM signup_date), EXTRACT(MONTH FROM signup_date)
           ORDER BY signup_date
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
         ) AS month_to_date
  FROM daily
  ORDER BY signup_date;
  ```

  **Expected result**

  | signup_date | new_users | month_to_date |
  | --- | --- | --- |
  | 2026-01-30 | 2 | 2 |
  | 2026-01-31 | 1 | 3 |
  | 2026-02-01 | 1 | 1 |
  | 2026-02-03 | 3 | 4 |

  **Explanation:** Aggregate to one row per day before accumulating, otherwise a report across users would show several partial totals for the same day. Partitioning by both year and month keeps January 2026 separate from January 2027. Works in PostgreSQL and MySQL 8.

<a id="sql-s6"></a>

- [ ] **S6** · [Find the smallest set of products making 80% of revenue](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/05-pareto-principle-implementation.md) · Medium · Pareto analysis, cumulative share

  **Question:** Given `product_revenue(product_id, revenue)` with non-negative revenue, order products from highest to lowest revenue (break ties by `product_id`). Return the shortest prefix whose cumulative revenue reaches at least 80% of the total, including the product that crosses the threshold.

  **Sample data**

  ```sql
  CREATE TABLE product_revenue(product_id INT, revenue DECIMAL(10,2));
  INSERT INTO product_revenue VALUES
  (1,500),(2,200),(3,150),(4,100),(5,50);
  ```

  **Solution**

  ```sql
  WITH ranked AS (
    SELECT product_id, revenue,
           SUM(revenue) OVER (
             ORDER BY revenue DESC, product_id
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS cumulative_revenue,
           SUM(revenue) OVER () AS total_revenue
    FROM product_revenue
  )
  SELECT product_id, revenue,
         ROUND(100.0 * cumulative_revenue / NULLIF(total_revenue, 0), 1) AS cumulative_pct
  FROM ranked
  WHERE cumulative_revenue - revenue < 0.8 * total_revenue
  ORDER BY revenue DESC, product_id;
  ```

  **Expected result**

  | product_id | revenue | cumulative_pct |
  | --- | --- | --- |
  | 1 | 500.0 | 50.0 |
  | 2 | 200.0 | 70.0 |
  | 3 | 150.0 | 85.0 |

  **Explanation:** Testing the cumulative revenue *before* adding the current product keeps the item that first crosses 80%. Here the first two products reach 70%, so the third is also needed. Filtering on `cumulative <= 80%` would leave the set short of the target. Works in PostgreSQL and MySQL 8.

### Retention and cohorts

<a id="sql-s9"></a>

- [ ] **S9** · [Measure immediate churn after a free trial](https://github.com/faizanxmulla/sql-portfolio/blob/main/case-studies%20-%208%20week%20SQL%20challenge/%233%20-%20Foodie%20Fi/2.%20Data-Analysis.md) · Medium · Subscription transitions, LEAD

  **Question:** `plan_changes(change_id, customer_id, changed_on, plan_name)` logs each subscription change. Among customers whose first plan was `trial`, classify the next change as `paid` (any plan other than `trial` or `cancelled`), `cancelled`, or `still_pending` if there is no later change. Return the count and percentage for each outcome.

  **Sample data**

  ```sql
  CREATE TABLE plan_changes(change_id INT, customer_id INT, changed_on DATE, plan_name VARCHAR);
  INSERT INTO plan_changes VALUES
  (1,1,'2026-01-01','trial'),(2,1,'2026-01-08','basic'),(3,1,'2026-02-01','cancelled'),
  (4,2,'2026-01-02','trial'),(5,2,'2026-01-09','cancelled'),
  (6,3,'2026-01-03','trial'),
  (7,4,'2026-01-04','trial'),(8,4,'2026-01-11','pro'),
  (9,5,'2026-01-05','basic');
  ```

  **Solution**

  ```sql
  WITH ordered AS (
    SELECT customer_id, plan_name,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY changed_on, change_id) AS rn,
           LEAD(plan_name) OVER (PARTITION BY customer_id ORDER BY changed_on, change_id) AS next_plan
    FROM plan_changes
  ),
  outcomes AS (
    SELECT customer_id,
           CASE
             WHEN next_plan IS NULL THEN 'still_pending'
             WHEN next_plan = 'cancelled' THEN 'cancelled'
             ELSE 'paid'
           END AS outcome
    FROM ordered
    WHERE rn = 1 AND plan_name = 'trial'
  )
  SELECT outcome, COUNT(*) AS customers,
         ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS pct
  FROM outcomes
  GROUP BY outcome
  ORDER BY outcome;
  ```

  **Expected result**

  | outcome | customers | pct |
  | --- | --- | --- |
  | cancelled | 1 | 25.0 |
  | paid | 2 | 50.0 |
  | still_pending | 1 | 25.0 |

  **Explanation:** Only the first transition after the trial matters: customer 1 paid and cancelled later, so they count as `paid`. Pending trials remain a separate group; for a mature conversion rate, restrict the input to customers whose trial period has fully ended. `SUM(COUNT(*)) OVER ()` totals the grouped counts. Works in PostgreSQL and MySQL 8.

### Self-joins

<a id="sql-s12"></a>

- [ ] **S12** · [Find products frequently bought together](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/13-recommendation-system.md) · Medium · Self-join, market basket

  **Question:** `order_lines(order_id, product_id)` can contain the same product more than once in an order. Return each unordered pair of different products that appeared together, the number of distinct orders containing both, and that count as a percentage of orders containing the first product. Sort by pair frequency descending.

  **Sample data**

  ```sql
  CREATE TABLE order_lines(order_id INT, product_id INT);
  INSERT INTO order_lines VALUES
  (1,10),(1,20),(1,20),(1,30),
  (2,10),(2,20),
  (3,10),
  (4,20),(4,30);
  ```

  **Solution**

  ```sql
  WITH items AS (
    SELECT DISTINCT order_id, product_id
    FROM order_lines
  ),
  product_orders AS (
    SELECT product_id, COUNT(*) AS orders
    FROM items
    GROUP BY product_id
  ),
  pairs AS (
    SELECT a.product_id AS product_a, b.product_id AS product_b,
           COUNT(*) AS orders_together
    FROM items a
    JOIN items b
      ON a.order_id = b.order_id
     AND a.product_id < b.product_id
    GROUP BY a.product_id, b.product_id
  )
  SELECT p.product_a, p.product_b, p.orders_together,
         ROUND(100.0 * p.orders_together / po.orders, 1) AS pct_of_a_orders
  FROM pairs p
  JOIN product_orders po ON po.product_id = p.product_a
  ORDER BY p.orders_together DESC, p.product_a, p.product_b;
  ```

  **Expected result**

  | product_a | product_b | orders_together | pct_of_a_orders |
  | --- | --- | --- | --- |
  | 10 | 20 | 2 | 66.7 |
  | 20 | 30 | 2 | 66.7 |
  | 10 | 30 | 1 | 33.3 |

  **Explanation:** Deduplicating first makes each pair count once per order. The `<` condition removes self-pairs and mirrored duplicates such as (20, 10). The percentage is the directional confidence of the association; swap the join to measure confidence from the second product's side. Works in PostgreSQL and MySQL 8.

### Date handling

<a id="sql-s14"></a>

- [ ] **S14** · [Fill missing quarters for every store](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/21-find-missing-quarter.md) · Medium · Date spine, cross join, missing periods

  **Question:** `store_sales(store_id, sale_quarter, amount)` records zero or more sales per store and quarter. The `quarters` table lists every quarter in the reporting year. Return every store–quarter combination for the stores in `stores`, including stores with no sales at all, with total amount set to 0 and a flag showing whether any sales record exists.

  **Sample data**

  ```sql
  CREATE TABLE stores(store_id VARCHAR);
  CREATE TABLE quarters(sale_quarter VARCHAR);
  CREATE TABLE store_sales(store_id VARCHAR, sale_quarter VARCHAR, amount INT);
  INSERT INTO stores VALUES ('S1'),('S2'),('S3');
  INSERT INTO quarters VALUES ('Q1'),('Q2'),('Q3');
  INSERT INTO store_sales VALUES
  ('S1','Q1',100),('S1','Q1',50),('S1','Q3',0),
  ('S2','Q2',200);
  ```

  **Solution**

  ```sql
  WITH sales AS (
    SELECT store_id, sale_quarter, SUM(amount) AS amount, COUNT(*) AS records
    FROM store_sales
    GROUP BY store_id, sale_quarter
  )
  SELECT st.store_id, q.sale_quarter,
         COALESCE(s.amount, 0) AS amount,
         CASE WHEN s.records IS NULL THEN 'missing' ELSE 'reported' END AS status
  FROM stores st
  CROSS JOIN quarters q
  LEFT JOIN sales s
    ON s.store_id = st.store_id
   AND s.sale_quarter = q.sale_quarter
  ORDER BY st.store_id, q.sale_quarter;
  ```

  **Expected result**

  | store_id | sale_quarter | amount | status |
  | --- | --- | --- | --- |
  | S1 | Q1 | 150 | reported |
  | S1 | Q2 | 0 | missing |
  | S1 | Q3 | 0 | reported |
  | S2 | Q1 | 0 | missing |
  | S2 | Q2 | 200 | reported |
  | S2 | Q3 | 0 | missing |
  | S3 | Q1 | 0 | missing |
  | S3 | Q2 | 0 | missing |
  | S3 | Q3 | 0 | missing |

  **Explanation:** Taking stores and quarters from reference tables also includes S3, which has no sales. Pre-aggregating keeps one row per combination. The status flag separates S1's reported zero in Q3 from a quarter that never reported. Works in PostgreSQL and MySQL 8.

### Pivoting

<a id="sql-s15"></a>

- [ ] **S15** · [Unpivot quarterly targets and compare with actuals](https://github.com/faizanxmulla/sql-portfolio/blob/main/interview-query-solutions/Medium/21-departmental-spend-by-quarter.sql) · Medium · Unpivot with UNION ALL, conditional aggregation

  **Question:** Finance sends targets in wide format: `targets(team, q1, q2, q3)`. Actual results are in long format: `actuals(team, quarter_no, revenue)`. Convert the targets to long format and, for teams with targets, show each quarter's target, actual revenue (0 if none) and variance.Include only teams present in `targets`.

  **Sample data**

  ```sql
  CREATE TABLE targets(team VARCHAR, q1 INT, q2 INT, q3 INT);
  CREATE TABLE actuals(team VARCHAR, quarter_no INT, revenue INT);
  INSERT INTO targets VALUES ('A',100,120,150),('B',80,90,100);
  INSERT INTO actuals VALUES
  ('A',1,60),('A',1,50),('A',2,100),
  ('B',1,80),('B',3,130),('C',1,500);
  ```

  **Solution**

  ```sql
  WITH target_long AS (
    SELECT team, 1 AS quarter_no, q1 AS target FROM targets
    UNION ALL
    SELECT team, 2, q2 FROM targets
    UNION ALL
    SELECT team, 3, q3 FROM targets
  ),
  actual_totals AS (
    SELECT team, quarter_no, SUM(revenue) AS revenue
    FROM actuals
    GROUP BY team, quarter_no
  )
  SELECT t.team, t.quarter_no, t.target,
         COALESCE(a.revenue, 0) AS actual,
         COALESCE(a.revenue, 0) - t.target AS variance
  FROM target_long t
  LEFT JOIN actual_totals a
    ON a.team = t.team AND a.quarter_no = t.quarter_no
  ORDER BY t.team, t.quarter_no;
  ```

  **Expected result**

  | team | quarter_no | target | actual | variance |
  | --- | --- | --- | --- | --- |
  | A | 1 | 100 | 110 | 10 |
  | A | 2 | 120 | 100 | -20 |
  | A | 3 | 150 | 0 | -150 |
  | B | 1 | 80 | 80 | 0 |
  | B | 2 | 90 | 0 | -90 |
  | B | 3 | 100 | 130 | 30 |

  **Explanation:** `UNION ALL` turns each wide column into rows without dropping equal values, which `UNION` could do. Actuals are aggregated before joining so team A's two Q1 rows don't duplicate the target. DuckDB also has `UNPIVOT`; this version works in PostgreSQL and MySQL 8. To pivot a metric back into columns, use `SUM(CASE WHEN quarter_no = 1 THEN ... END)`.

<a id="sql-s16"></a>

- [ ] **S16** · [Report subscriber counts by plan at month end](https://github.com/faizanxmulla/sql-portfolio/blob/main/case-studies%20-%208%20week%20SQL%20challenge/%233%20-%20Foodie%20Fi/2.%20Data-Analysis.md) · Medium · Point-in-time snapshot, pivoting

  **Question:** Using `subscription_log(log_id, customer_id, effective_on, plan_name)`, find each customer's plan at the end of every month listed in `month_ends`. Pivot the result so each month has one row with counts for `basic`, `pro` and `cancelled`. Customers with no subscription yet are not counted. If two changes share a date, the higher `log_id` wins.

  **Sample data**

  ```sql
  CREATE TABLE subscription_log(log_id INT, customer_id INT, effective_on DATE, plan_name VARCHAR);
  CREATE TABLE month_ends(month_end DATE);
  INSERT INTO month_ends VALUES ('2026-01-31'),('2026-02-28'),('2026-03-31');
  INSERT INTO subscription_log VALUES
  (1,1,'2026-01-10','basic'),
  (2,1,'2026-02-28','pro'),
  (3,1,'2026-02-28','cancelled'),
  (4,2,'2026-02-01','pro'),
  (5,2,'2026-03-05','basic');
  ```

  **Solution**

  ```sql
  WITH ranked AS (
    SELECT m.month_end, s.customer_id, s.plan_name,
           ROW_NUMBER() OVER (
             PARTITION BY m.month_end, s.customer_id
             ORDER BY s.effective_on DESC, s.log_id DESC
           ) AS rn
    FROM month_ends m
    JOIN subscription_log s ON s.effective_on <= m.month_end
  ),
  snapshot AS (
    SELECT month_end, customer_id, plan_name
    FROM ranked
    WHERE rn = 1
  )
  SELECT m.month_end,
         COALESCE(SUM(CASE WHEN s.plan_name = 'basic' THEN 1 ELSE 0 END), 0) AS basic,
         COALESCE(SUM(CASE WHEN s.plan_name = 'pro' THEN 1 ELSE 0 END), 0) AS pro,
         COALESCE(SUM(CASE WHEN s.plan_name = 'cancelled' THEN 1 ELSE 0 END), 0) AS cancelled
  FROM month_ends m
  LEFT JOIN snapshot s ON s.month_end = m.month_end
  GROUP BY m.month_end
  ORDER BY m.month_end;
  ```

  **Expected result**

  | month_end | basic | pro | cancelled |
  | --- | --- | --- | --- |
  | 2026-01-31 | 1 | 0 | 0 |
  | 2026-02-28 | 0 | 1 | 1 |
  | 2026-03-31 | 1 | 0 | 1 |

  **Explanation:** This builds an as-of snapshot: the ranking partition includes the reporting month, so the same customer's history is evaluated separately for each month end. Filtering future changes happens before ranking. Works in PostgreSQL and MySQL 8; PostgreSQL also allows `COUNT(*) FILTER (WHERE ...)`.

### Deduplication

<a id="sql-s17"></a>

- [ ] **S17** · [Merge duplicate customer profiles by normalized email](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/65-itc-infotech-remove-duplicates.md) · Medium · Deduplication, entity resolution, COALESCE

  **Question:** `customer_profiles(profile_id, email, phone, city, updated_at)` contains repeated profiles. Treat emails that match after trimming spaces and lowercasing as the same customer. Return one profile per normalized email: keep the most recently updated `profile_id` (higher ID breaks ties), but for phone and city use the most recent **non-null** value available across that customer's profiles.

  **Sample data**

  ```sql
  CREATE TABLE customer_profiles(profile_id INT, email VARCHAR, phone VARCHAR, city VARCHAR, updated_at TIMESTAMP);
  INSERT INTO customer_profiles VALUES
  (1,'Asha@Example.com','111','Pune','2026-01-01'),
  (2,' asha@example.com ',NULL,'Mumbai','2026-02-01'),
  (3,'ASHA@example.com','222',NULL,'2026-01-15'),
  (4,'ravi@example.com',NULL,NULL,'2026-01-10'),
  (5,'ravi@example.com ',NULL,'Delhi','2025-12-01');
  ```

  **Solution**

  ```sql
  WITH normalized AS (
    SELECT *, LOWER(TRIM(email)) AS email_key
    FROM customer_profiles
  ),
  ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (
             PARTITION BY email_key ORDER BY updated_at DESC, profile_id DESC
           ) AS profile_rn,
           ROW_NUMBER() OVER (
             PARTITION BY email_key
             ORDER BY CASE WHEN phone IS NULL THEN 1 ELSE 0 END, updated_at DESC, profile_id DESC
           ) AS phone_rn,
           ROW_NUMBER() OVER (
             PARTITION BY email_key
             ORDER BY CASE WHEN city IS NULL THEN 1 ELSE 0 END, updated_at DESC, profile_id DESC
           ) AS city_rn
    FROM normalized
  )
  SELECT email_key,
         MAX(CASE WHEN profile_rn = 1 THEN profile_id END) AS surviving_profile_id,
         MAX(CASE WHEN phone_rn = 1 THEN phone END) AS phone,
         MAX(CASE WHEN city_rn = 1 THEN city END) AS city,
         COUNT(*) AS merged_profiles
  FROM ranked
  GROUP BY email_key
  ORDER BY email_key;
  ```

  **Expected result**

  | email_key | surviving_profile_id | phone | city | merged_profiles |
  | --- | --- | --- | --- | --- |
  | asha@example.com | 2 | 222 | Mumbai | 3 |
  | ravi@example.com | 4 | NULL | Delhi | 2 |

  **Explanation:** Each field gets its own ranking, with nulls pushed to the end, so a newer incomplete profile doesn't erase older contact details. This is a survivorship rule; agree on it with the data owner before applying it, because combining fields from different rows can mix inconsistent information. Works in PostgreSQL and MySQL 8.

<a id="sql-s18"></a>

- [ ] **S18** · [Detect changes between two daily snapshots](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/medium-complex-sql-questions-playlist/20-pwc-source-target-comparision.md) · Medium · Reconciliation, CDC, null-safe comparison

  **Question:** `yesterday` and `today` are snapshots with the same columns `(order_id, status, amount)`, and `order_id` is unique in each. Classify every order as `inserted`, `deleted`, `updated` or leave it out if unchanged. A change from null to a value, or from a value to null, counts as an update.

  **Sample data**

  ```sql
  CREATE TABLE yesterday(order_id INT PRIMARY KEY, status VARCHAR, amount INT);
  CREATE TABLE today(order_id INT PRIMARY KEY, status VARCHAR, amount INT);
  INSERT INTO yesterday VALUES
  (1,'new',100),(2,'new',200),(3,NULL,300),(4,'paid',400),(5,'paid',500);
  INSERT INTO today VALUES
  (1,'new',100),(2,'paid',200),(3,'new',300),(5,'paid',500),(6,'new',600);
  ```

  **Solution**

  ```sql
  SELECT COALESCE(t.order_id, y.order_id) AS order_id,
         CASE
           WHEN y.order_id IS NULL THEN 'inserted'
           WHEN t.order_id IS NULL THEN 'deleted'
           ELSE 'updated'
         END AS change_type
  FROM today t
  FULL OUTER JOIN yesterday y ON y.order_id = t.order_id
  WHERE y.order_id IS NULL
     OR t.order_id IS NULL
     OR EXISTS (
          SELECT t.status, t.amount
          EXCEPT
          SELECT y.status, y.amount
        )
     OR EXISTS (
          SELECT y.status, y.amount
          EXCEPT
          SELECT t.status, t.amount
        )
  ORDER BY order_id;
  ```

  **Expected result**

  | order_id | change_type |
  | --- | --- |
  | 2 | updated |
  | 3 | updated |
  | 4 | deleted |
  | 6 | inserted |

  **Explanation:** A plain `t.status <> y.status` would miss order 3 because comparing with null yields unknown. `EXCEPT` treats two nulls as equal, and checking both directions detects any difference. PostgreSQL supports this and also offers the shorter `(t.status, t.amount) IS DISTINCT FROM (y.status, y.amount)`. MySQL 8.0 has no full outer join; combine a left join and a right anti-join with `UNION ALL`, and compare columns with the null-safe `<=>` operator.

### YoY and MoM growth

<a id="sql-s20"></a>

- [ ] **S20** · [Compare performance before and after a product launch](https://github.com/faizanxmulla/sql-portfolio/blob/main/case-studies%20-%208%20week%20SQL%20challenge/%235%20-%20Data%20Mart/3.%20Before-%26-After-Analysis.md) · Medium · Before/after comparison, weighted averages

  **Question:** `weekly_sales(channel, week_start, sales, transactions)` contains weekly totals. A launch happened on 2026-06-15. For each channel, compare the four weeks before launch (2026-05-18 to 2026-06-14) with the four weeks from launch (2026-06-15 to 2026-07-12). Return sales in both periods, percentage growth, and average sales per transaction after launch. Leave growth null when the earlier sales are zero or missing.

  **Sample data**

  ```sql
  CREATE TABLE weekly_sales(channel VARCHAR, week_start DATE, sales INT, transactions INT);
  INSERT INTO weekly_sales VALUES
  ('web','2026-05-11',999,9),
  ('web','2026-05-18',100,10),('web','2026-06-08',300,10),
  ('web','2026-06-15',200,5),('web','2026-07-06',400,15),
  ('web','2026-07-13',999,9),
  ('app','2026-06-15',150,3);
  ```

  **Solution**

  ```sql
  WITH periods AS (
    SELECT channel,
           SUM(CASE WHEN week_start >= DATE '2026-05-18' AND week_start < DATE '2026-06-15'
                    THEN sales END) AS sales_before,
           SUM(CASE WHEN week_start >= DATE '2026-06-15' AND week_start < DATE '2026-07-13'
                    THEN sales ELSE 0 END) AS sales_after,
           SUM(CASE WHEN week_start >= DATE '2026-06-15' AND week_start < DATE '2026-07-13'
                    THEN transactions ELSE 0 END) AS transactions_after
    FROM weekly_sales
    WHERE week_start >= DATE '2026-05-18'
      AND week_start < DATE '2026-07-13'
    GROUP BY channel
  )
  SELECT channel, sales_before, sales_after,
         ROUND(100.0 * (sales_after - sales_before) / NULLIF(sales_before, 0), 1) AS growth_pct,
         ROUND(1.0 * sales_after / NULLIF(transactions_after, 0), 2) AS avg_after
  FROM periods
  ORDER BY channel;
  ```

  **Expected result**

  | channel | sales_before | sales_after | growth_pct | avg_after |
  | --- | --- | --- | --- | --- |
  | app | NULL | 150 | NULL | 50.0 |
  | web | 400 | 600 | 50.0 | 30.0 |

  **Explanation:** Equal-length, half-open date ranges keep the two periods comparable and exclude the weeks just outside the window. Average transaction value must be total sales divided by total transactions, not an average of weekly averages; this source case study raises that same issue. A before/after change alone doesn't prove the launch caused it. In MySQL 8, use plain date strings such as `'2026-06-15'` if preferred; PostgreSQL accepts this query as written.

### Stretch (optional, hard)

These questions are labelled Hard. They stay available for later practice and are not part of the Easy/Medium core path. Each keeps its sample data, solution and explanation.

<a id="sql-s2"></a>

- [ ] **S2** · [Find peak concurrent support sessions](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/3%20-%20Hard/13-concurrent-user-sessions.sql) · Hard · Self-join on time intervals, peak concurrency

  **Question:** `chat_sessions(session_id, start_ts, end_ts)` stores support chats. Treat each chat as active from its start up to, but not including, its end. For every start time, count how many chats are active at that moment, and return the earliest time when the maximum was reached along with that maximum.

  **Sample data**

  ```sql
  CREATE TABLE chat_sessions(session_id INT, start_ts TIMESTAMP, end_ts TIMESTAMP);
  INSERT INTO chat_sessions VALUES
  (1,'2026-02-01 10:00','2026-02-01 10:30'),
  (2,'2026-02-01 10:10','2026-02-01 10:20'),
  (3,'2026-02-01 10:10','2026-02-01 10:40'),
  (4,'2026-02-01 10:40','2026-02-01 11:00');
  ```

  **Solution**

  ```sql
  WITH starts AS (
    SELECT DISTINCT start_ts AS ts
    FROM chat_sessions
  ),
  active AS (
    SELECT s.ts, COUNT(*) AS active_chats
    FROM starts s
    JOIN chat_sessions c
      ON c.start_ts <= s.ts
     AND c.end_ts > s.ts
    GROUP BY s.ts
  )
  SELECT ts AS peak_time, active_chats AS peak_concurrency
  FROM active
  ORDER BY active_chats DESC, ts
  LIMIT 1;
  ```

  **Expected result**

  | peak_time | peak_concurrency |
  | --- | --- |
  | 2026-02-01 10:10:00 | 3 |

  **Explanation:** Concurrency only increases when a chat starts, so checking start times is enough. Half-open intervals prevent a chat that ends at 10:40 and one that starts at 10:40 from being counted together. This self-join can be expensive on large logs; a sweep-line approach that adds +1 at starts and −1 at ends scales better. Portable across PostgreSQL and MySQL 8.

<a id="sql-s3"></a>

- [ ] **S3** · [Merge overlapping bookings per room](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/52-merge-overlapping-events-in-the-same-hall.md) · Hard · Gaps and islands, overlapping intervals

  **Question:** `bookings(booking_id, room_id, start_day, end_day)` contains room reservations, possibly nested inside one another. Combine overlapping or touching reservations in the same room into continuous occupied periods. Both start and end days are inclusive, so a booking ending on the 4th and another starting on the 5th touch.

  **Sample data**

  ```sql
  CREATE TABLE bookings(booking_id INT, room_id INT, start_day DATE, end_day DATE);
  INSERT INTO bookings VALUES
  (1,10,'2026-03-01','2026-03-10'),
  (2,10,'2026-03-02','2026-03-03'),
  (3,10,'2026-03-09','2026-03-12'),
  (4,10,'2026-03-13','2026-03-14'),
  (5,10,'2026-03-16','2026-03-17'),
  (6,20,'2026-03-01','2026-03-02');
  ```

  **Solution**

  ```sql
  WITH previous AS (
    SELECT b.*,
           MAX(end_day) OVER (
             PARTITION BY room_id
             ORDER BY start_day, booking_id
             ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING
           ) AS max_previous_end
    FROM bookings b
  ),
  flagged AS (
    SELECT *,
           CASE
             WHEN max_previous_end IS NULL THEN 1
             WHEN CAST(start_day AS DATE) > CAST(max_previous_end AS DATE) + 1 THEN 1
             ELSE 0
           END AS starts_island
    FROM previous
  ),
  islands AS (
    SELECT *,
           SUM(starts_island) OVER (
             PARTITION BY room_id ORDER BY start_day, booking_id
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS island_no
    FROM flagged
  )
  SELECT room_id, MIN(start_day) AS occupied_from, MAX(end_day) AS occupied_to,
         COUNT(*) AS bookings_merged
  FROM islands
  GROUP BY room_id, island_no
  ORDER BY room_id, occupied_from;
  ```

  **Expected result**

  | room_id | occupied_from | occupied_to | bookings_merged |
  | --- | --- | --- | --- |
  | 10 | 2026-03-01 | 2026-03-14 | 4 |
  | 10 | 2026-03-16 | 2026-03-17 | 1 |
  | 20 | 2026-03-01 | 2026-03-02 | 1 |

  **Explanation:** Comparing with the **maximum** earlier end, rather than just the previous row's end, handles the short booking nested inside 1–10 March. The following booking on 9–12 March therefore joins the same period, as does the touching one on 13–14 March. Adding 1 to a date works in DuckDB and PostgreSQL; in MySQL 8 use `DATE_ADD(max_previous_end, INTERVAL 1 DAY)` and cast the MAX back to DATE if needed.

<a id="sql-s22"></a>

- [ ] **S22** · [Build a customer history dimension](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics/blob/main/SQL%20scripts/2-data-cleaning.sql) · Hard · SCD Type 2, LEAD, validity intervals

  **Question:** `customer_updates(update_id, customer_id, updated_on, segment)` records customer segments over time. Some updates repeat the segment that was already in effect. Produce a Type 2 history containing only true changes: each version is valid from its update date until the next change (exclusive). Mark the latest version with a null end date and `is_current = 1`. Assume one update per customer per day.

  **Sample data**

  ```sql
  CREATE TABLE customer_updates(update_id INT, customer_id INT, updated_on DATE, segment VARCHAR);
  INSERT INTO customer_updates VALUES
  (1,1,'2026-01-01','new'),
  (2,1,'2026-01-10','new'),
  (3,1,'2026-02-01','active'),
  (4,1,'2026-03-01','new'),
  (5,2,'2026-01-05','active');
  ```

  **Solution**

  ```sql
  WITH compared AS (
    SELECT *,
           LAG(segment) OVER (PARTITION BY customer_id ORDER BY updated_on, update_id) AS previous_segment,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY updated_on, update_id) AS rn
    FROM customer_updates
  ),
  changes AS (
    SELECT *
    FROM compared
    WHERE rn = 1 OR segment <> previous_segment
  ),
  versions AS (
    SELECT customer_id, segment,
           updated_on AS valid_from,
           LEAD(updated_on) OVER (PARTITION BY customer_id ORDER BY updated_on, update_id) AS valid_to
    FROM changes
  )
  SELECT customer_id, segment, valid_from, valid_to,
         CASE WHEN valid_to IS NULL THEN 1 ELSE 0 END AS is_current
  FROM versions
  ORDER BY customer_id, valid_from;
  ```

  **Expected result**

  | customer_id | segment | valid_from | valid_to | is_current |
  | --- | --- | --- | --- | --- |
  | 1 | new | 2026-01-01 | 2026-02-01 | 0 |
  | 1 | active | 2026-02-01 | 2026-03-01 | 0 |
  | 1 | new | 2026-03-01 | NULL | 1 |
  | 2 | active | 2026-01-05 | NULL | 1 |

  **Explanation:** Remove repeated values **before** computing the end dates; otherwise 10 January would split customer 1's first version. Returning to an earlier segment (here, `new` again in March) creates a new version. Join facts with `fact_date >= valid_from AND (fact_date < valid_to OR valid_to IS NULL)`. If segments themselves can be null, use a null-safe comparison. This exercise extends the loyalty-membership ambiguity noted in the linked retail analysis; the SCD pattern itself is standard analytics engineering. Works in PostgreSQL and MySQL 8.

<a id="sql-s7"></a>

- [ ] **S7** · [Report the top two regions by revenue and group the rest](https://github.com/faizanxmulla/sql-portfolio/blob/main/case-studies%20-%208%20week%20SQL%20challenge/%238%20-%20Fresh%20Segments/3.%20Segment-Analysis.md) · Hard · Top-N per group with an "Other" bucket

  **Question:** A dashboard chart needs at most three series per month. From `regional_sales(month_start, region, revenue)`, keep the two highest-revenue regions in each month (break ties alphabetically by region) and combine all remaining regions into one row named `Other`. Return revenue and percentage of that month's total. Assume no real region is named `Other`.

  **Sample data**

  ```sql
  CREATE TABLE regional_sales(month_start DATE, region VARCHAR, revenue INT);
  INSERT INTO regional_sales VALUES
  ('2026-01-01','North',100),('2026-01-01','North',100),
  ('2026-01-01','South',150),('2026-01-01','East',150),
  ('2026-01-01','West',100),
  ('2026-02-01','North',80),('2026-02-01','South',20);
  ```

  **Solution**

  ```sql
  WITH totals AS (
    SELECT month_start, region, SUM(revenue) AS revenue
    FROM regional_sales
    GROUP BY month_start, region
  ),
  ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (
             PARTITION BY month_start ORDER BY revenue DESC, region
           ) AS rn
    FROM totals
  ),
  bucketed AS (
    SELECT month_start,
           CASE WHEN rn <= 2 THEN region ELSE 'Other' END AS series,
           MIN(CASE WHEN rn <= 2 THEN rn ELSE 3 END) AS sort_order,
           SUM(revenue) AS revenue
    FROM ranked
    GROUP BY month_start, CASE WHEN rn <= 2 THEN region ELSE 'Other' END
  )
  SELECT month_start, series, revenue,
         ROUND(100.0 * revenue / NULLIF(SUM(revenue) OVER (PARTITION BY month_start), 0), 1) AS pct
  FROM bucketed
  ORDER BY month_start, sort_order;
  ```

  **Expected result**

  | month_start | series | revenue | pct |
  | --- | --- | --- | --- |
  | 2026-01-01 | North | 200 | 33.3 |
  | 2026-01-01 | East | 150 | 25.0 |
  | 2026-01-01 | Other | 250 | 41.7 |
  | 2026-02-01 | North | 80 | 80.0 |
  | 2026-02-01 | South | 20 | 20.0 |

  **Explanation:** `ROW_NUMBER` caps the chart at two named regions even when South and East tie; use `DENSE_RANK` instead if every tie must be shown. Keeping an `Other` bucket preserves the monthly total. February has only two regions, so it produces no empty `Other` row. Works in PostgreSQL and MySQL 8.

<a id="sql-s8"></a>

- [ ] **S8** · [Build a monthly cohort retention matrix](https://github.com/faizanxmulla/sql-portfolio/blob/main/interview-query-solutions/Hard/19-annual-retention.sql) · Hard · Cohorts, retention matrix, incomplete periods

  **Question:** Using `purchases(customer_id, purchase_date)`, define each customer's cohort as the month of their first purchase. For every cohort and for ages 0, 1 and 2 months, return the cohort size and the number and percentage of customers who purchased in that exact month. Data is complete through 2026-03-31; omit ages that would fall after March 2026, but show zero for observable months with no returning customers. Each row of `ages` lists the ages to report.

  **Sample data**

  ```sql
  CREATE TABLE purchases(customer_id INT, purchase_date DATE);
  CREATE TABLE ages(age INT);
  INSERT INTO ages VALUES (0),(1),(2);
  INSERT INTO purchases VALUES
  (1,'2026-01-03'),(1,'2026-01-20'),(1,'2026-02-02'),(1,'2026-03-04'),
  (2,'2026-01-15'),(2,'2026-03-10'),
  (3,'2026-02-01'),(3,'2026-02-05'),
  (4,'2026-03-07');
  ```

  **Solution**

  ```sql
  WITH activity AS (
    SELECT DISTINCT customer_id,
           CAST(EXTRACT(YEAR FROM purchase_date) * 12 + EXTRACT(MONTH FROM purchase_date) AS INT) AS month_no
    FROM purchases
    WHERE purchase_date < DATE '2026-04-01'
  ),
  cohorts AS (
    SELECT customer_id, MIN(month_no) AS cohort_no
    FROM activity
    GROUP BY customer_id
  ),
  grid AS (
    SELECT c.cohort_no, a.age, COUNT(*) AS cohort_size
    FROM cohorts c
    CROSS JOIN ages a
    WHERE c.cohort_no + a.age <= 2026 * 12 + 3
    GROUP BY c.cohort_no, a.age
  ),
  retained AS (
    SELECT c.cohort_no, a.month_no - c.cohort_no AS age,
           COUNT(DISTINCT c.customer_id) AS customers
    FROM cohorts c
    JOIN activity a ON a.customer_id = c.customer_id
    GROUP BY c.cohort_no, a.month_no - c.cohort_no
  )
  SELECT CAST(FLOOR((g.cohort_no - 1) / 12.0) AS INT) AS cohort_year,
         CAST(g.cohort_no - 12 * FLOOR((g.cohort_no - 1) / 12.0) AS INT) AS cohort_month,
         g.age, g.cohort_size,
         COALESCE(r.customers, 0) AS retained,
         ROUND(100.0 * COALESCE(r.customers, 0) / g.cohort_size, 1) AS retained_pct
  FROM grid g
  LEFT JOIN retained r
    ON r.cohort_no = g.cohort_no AND r.age = g.age
  ORDER BY g.cohort_no, g.age;
  ```

  **Expected result**

  | cohort_year | cohort_month | age | cohort_size | retained | retained_pct |
  | --- | --- | --- | --- | --- | --- |
  | 2026 | 1 | 0 | 2 | 2 | 100.0 |
  | 2026 | 1 | 1 | 2 | 1 | 50.0 |
  | 2026 | 1 | 2 | 2 | 2 | 100.0 |
  | 2026 | 2 | 0 | 1 | 1 | 100.0 |
  | 2026 | 2 | 1 | 1 | 0 | 0.0 |
  | 2026 | 3 | 0 | 1 | 1 | 100.0 |

  **Explanation:** The month number `year * 12 + month` makes age easy to compute across December–January boundaries. The cross join creates every observable cohort–age pair, which distinguishes a true 0% (February cohort in March) from a future period that has not happened yet. A customer can return in month 2 without buying in month 1; this is classic retention, not consecutive retention. Works in PostgreSQL and MySQL 8.

<a id="sql-s10"></a>

- [ ] **S10** · [Measure an ordered checkout funnel within seven days](https://github.com/faizanxmulla/sql-portfolio/blob/main/case-studies%20-%208%20week%20SQL%20challenge/%236%20-%20Clique%20Bait/3.%20Product-Funnel-Analysis.md) · Hard · Ordered funnel, conversion window

  **Question:** `user_events(event_id, user_id, event_name, event_ts)` records `view`, `cart` and `purchase` events. Count users who viewed, then users who added to cart after their first view, then users who purchased after such a cart event. Both later steps must occur strictly after the preceding step and within seven days of the first view. Report each stage's users, the percentage of viewers, and the step-to-step conversion.

  **Sample data**

  ```sql
  CREATE TABLE user_events(event_id INT, user_id INT, event_name VARCHAR, event_ts TIMESTAMP);
  INSERT INTO user_events VALUES
  (1,1,'view','2026-04-01 09:00'),(2,1,'cart','2026-04-01 09:05'),(3,1,'purchase','2026-04-01 09:10'),
  (4,2,'view','2026-04-01 10:00'),(5,2,'cart','2026-04-02 10:00'),
  (6,3,'purchase','2026-04-01 08:00'),(7,3,'view','2026-04-01 11:00'),
  (8,4,'view','2026-04-01 12:00'),(9,4,'cart','2026-04-03 12:00'),(10,4,'purchase','2026-04-09 12:00'),
  (11,5,'cart','2026-04-01 12:00');
  ```

  **Solution**

  ```sql
  WITH views AS (
    SELECT user_id, MIN(event_ts) AS view_ts
    FROM user_events
    WHERE event_name = 'view'
    GROUP BY user_id
  ),
  carts AS (
    SELECT v.user_id, v.view_ts, MIN(e.event_ts) AS cart_ts
    FROM views v
    JOIN user_events e
      ON e.user_id = v.user_id
     AND e.event_name = 'cart'
     AND e.event_ts > v.view_ts
     AND e.event_ts <= v.view_ts + INTERVAL '7 days'
    GROUP BY v.user_id, v.view_ts
  ),
  bought AS (
    SELECT DISTINCT c.user_id
    FROM carts c
    JOIN user_events e
      ON e.user_id = c.user_id
     AND e.event_name = 'purchase'
     AND e.event_ts > c.cart_ts
     AND e.event_ts <= c.view_ts + INTERVAL '7 days'
  ),
  stages AS (
    SELECT 1 AS stage_no, 'view' AS stage, COUNT(*) AS users FROM views
    UNION ALL
    SELECT 2, 'cart', COUNT(*) FROM carts
    UNION ALL
    SELECT 3, 'purchase', COUNT(*) FROM bought
  )
  SELECT stage, users,
         ROUND(100.0 * users / NULLIF(FIRST_VALUE(users) OVER (ORDER BY stage_no), 0), 1) AS pct_of_viewers,
         ROUND(100.0 * users / NULLIF(LAG(users) OVER (ORDER BY stage_no), 0), 1) AS pct_of_previous
  FROM stages
  ORDER BY stage_no;
  ```

  **Expected result**

  | stage | users | pct_of_viewers | pct_of_previous |
  | --- | --- | --- | --- |
  | view | 4 | 100.0 | NULL |
  | cart | 3 | 75.0 | 75.0 |
  | purchase | 1 | 25.0 | 33.3 |

  **Explanation:** Each step is anchored to the preceding one, so user 3's purchase before viewing and user 4's late purchase do not count. Taking the earliest valid time at each step leaves the most room for later steps; it is sufficient when any later completion counts. PostgreSQL uses the same syntax. In MySQL 8, write `DATE_ADD(v.view_ts, INTERVAL 7 DAY)`.

<a id="sql-s11"></a>

- [ ] **S11** · [Compare first-touch and last-touch attribution](https://github.com/faizanxmulla/sql-portfolio/blob/main/interview-query-solutions/Medium/39-attribution-rules.sql) · Hard · Marketing attribution, conditional ranking

  **Question:** `touches(touch_id, user_id, channel, touched_at)` records marketing contacts, and `conversions(user_id, converted_at)` has at most one conversion per user. For each channel, count how many conversions it receives under first-touch and last-touch attribution. Consider only touches before the conversion and no more than 30 days earlier. Report conversions with no eligible touch as `unattributed`.

  **Sample data**

  ```sql
  CREATE TABLE touches(touch_id INT, user_id INT, channel VARCHAR, touched_at TIMESTAMP);
  CREATE TABLE conversions(user_id INT, converted_at TIMESTAMP);
  INSERT INTO touches VALUES
  (1,1,'search','2026-05-01 10:00'),(2,1,'email','2026-05-03 10:00'),(3,1,'social','2026-05-05 10:00'),
  (4,2,'search','2026-05-02 09:00'),
  (5,3,'social','2026-03-01 09:00');
  INSERT INTO conversions VALUES
  (1,'2026-05-04 10:00'),(2,'2026-05-04 11:00'),(3,'2026-05-04 12:00');
  ```

  **Solution**

  ```sql
  WITH eligible AS (
    SELECT c.user_id, t.channel,
           ROW_NUMBER() OVER (
             PARTITION BY c.user_id
             ORDER BY CASE WHEN t.touch_id IS NULL THEN 1 ELSE 0 END, t.touched_at, t.touch_id
           ) AS first_rn,
           ROW_NUMBER() OVER (
             PARTITION BY c.user_id
             ORDER BY CASE WHEN t.touch_id IS NULL THEN 1 ELSE 0 END, t.touched_at DESC, t.touch_id DESC
           ) AS last_rn
    FROM conversions c
    LEFT JOIN touches t
      ON t.user_id = c.user_id
     AND t.touched_at < c.converted_at
     AND t.touched_at >= c.converted_at - INTERVAL '30 days'
  ),
  credited AS (
    SELECT COALESCE(channel, 'unattributed') AS channel,
           CASE WHEN first_rn = 1 THEN 1 ELSE 0 END AS first_credit,
           CASE WHEN last_rn = 1 THEN 1 ELSE 0 END AS last_credit
    FROM eligible
  )
  SELECT channel,
         SUM(first_credit) AS first_touch_conversions,
         SUM(last_credit) AS last_touch_conversions
  FROM credited
  GROUP BY channel
  HAVING SUM(first_credit) > 0 OR SUM(last_credit) > 0
  ORDER BY channel;
  ```

  **Expected result**

  | channel | first_touch_conversions | last_touch_conversions |
  | --- | --- | --- |
  | email | 0 | 1 |
  | search | 2 | 1 |
  | unattributed | 1 | 1 |

  **Explanation:** The time limits sit in the `ON` clause so conversions without eligible touches survive the left join. The social touch after user 1 converted is ignored. Both columns must sum to the total number of conversions, a useful reconciliation check. In MySQL 8, use `DATE_SUB(c.converted_at, INTERVAL 30 DAY)`.

<a id="sql-s13"></a>

- [ ] **S13** · [Calculate ticket resolution time in business days](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/medium-complex-sql-questions-playlist/02-find-business-days.md) · Hard · Recursive CTE, business days, holidays

  **Question:** `tickets(ticket_id, created_on, resolved_on)` and `holidays(holiday_date)` are given. For each resolved ticket, count the business days **after** the creation date up to and including the resolution date, excluding Saturdays, Sundays and holidays. Return null for unresolved tickets and zero if the ticket was resolved on the day it was created.

  **Sample data**

  ```sql
  CREATE TABLE tickets(ticket_id INT, created_on DATE, resolved_on DATE);
  CREATE TABLE holidays(holiday_date DATE PRIMARY KEY);
  INSERT INTO tickets VALUES
  (1,'2026-01-02','2026-01-06'),
  (2,'2026-01-06','2026-01-06'),
  (3,'2026-01-07',NULL),
  (4,'2026-01-09','2026-01-11');
  INSERT INTO holidays VALUES ('2026-01-05');
  ```

  **Solution**

  ```sql
  WITH RECURSIVE days AS (
    SELECT ticket_id,
           CAST(created_on + 1 AS DATE) AS day,
           resolved_on
    FROM tickets
    WHERE resolved_on > created_on
    UNION ALL
    SELECT ticket_id, CAST(day + 1 AS DATE), resolved_on
    FROM days
    WHERE day < resolved_on
  ),
  business AS (
    SELECT d.ticket_id, COUNT(*) AS business_days
    FROM days d
    WHERE EXTRACT(ISODOW FROM d.day) BETWEEN 1 AND 5
      AND NOT EXISTS (
        SELECT 1 FROM holidays h WHERE h.holiday_date = d.day
      )
    GROUP BY d.ticket_id
  )
  SELECT t.ticket_id,
         CASE WHEN t.resolved_on IS NULL THEN NULL
              ELSE COALESCE(b.business_days, 0)
         END AS business_days
  FROM tickets t
  LEFT JOIN business b ON b.ticket_id = t.ticket_id
  ORDER BY t.ticket_id;
  ```

  **Expected result**

  | ticket_id | business_days |
  | --- | --- |
  | 1 | 1 |
  | 2 | 0 |
  | 3 | NULL |
  | 4 | 0 |

  **Explanation:** Ticket 1 was opened on Friday 2 January 2026; Monday the 5th is a holiday, so only Tuesday counts. A shared calendar dimension is usually faster than generating days per ticket in a recurring report. DuckDB and PostgreSQL support `ISODOW` (PostgreSQL: `EXTRACT(ISODOW FROM day)`). MySQL 8 needs `DATE_ADD(day, INTERVAL 1 DAY)` and can use `WEEKDAY(day) < 5`, where Monday is 0.

<a id="sql-s19"></a>

- [ ] **S19** · [Calculate interpolated delivery-time percentiles](https://github.com/faizanxmulla/sql-portfolio/blob/main/case-studies%20-%208%20week%20SQL%20challenge/%237%20-%20Balanced%20Tree%20Clothing%20Co/2.%20Transaction-Analysis.md) · Hard · Percentiles, percentile_cont

  **Question:** `deliveries(delivery_id, carrier, minutes)` holds delivery times; some times are missing. For each carrier, calculate the median and the 90th percentile using linear interpolation, ignoring missing times. Use a method that also works in databases without a dedicated percentile function.

  **Sample data**

  ```sql
  CREATE TABLE deliveries(delivery_id INT, carrier VARCHAR, minutes INT);
  INSERT INTO deliveries VALUES
  (1,'A',10),(2,'A',20),(3,'A',30),(4,'A',40),(5,'A',NULL),
  (6,'B',15),
  (7,'C',NULL);
  ```

  **Solution**

  ```sql
  WITH params AS (
    SELECT 'median' AS metric, 0.5 AS p
    UNION ALL
    SELECT 'p90', 0.9
  ),
  ordered AS (
    SELECT carrier, minutes,
           ROW_NUMBER() OVER (PARTITION BY carrier ORDER BY minutes, delivery_id) - 1 AS idx,
           COUNT(*) OVER (PARTITION BY carrier) AS n
    FROM deliveries
    WHERE minutes IS NOT NULL
  ),
  positions AS (
    SELECT o.carrier, p.metric, o.minutes, o.idx,
           p.p * (o.n - 1) AS pos
    FROM ordered o
    CROSS JOIN params p
  ),
  bounds AS (
    SELECT carrier, metric, pos,
           MAX(CASE WHEN idx = FLOOR(pos) THEN minutes END) AS lower_value,
           MAX(CASE WHEN idx = CEIL(pos) THEN minutes END) AS upper_value
    FROM positions
    GROUP BY carrier, metric, pos
  ),
  result AS (
    SELECT carrier, metric,
           ROUND(CAST(lower_value + (upper_value - lower_value) * (pos - FLOOR(pos)) AS DECIMAL(10,4)), 2) AS value
    FROM bounds
  )
  SELECT carrier,
         MAX(CASE WHEN metric = 'median' THEN value END) AS median_minutes,
         MAX(CASE WHEN metric = 'p90' THEN value END) AS p90_minutes
  FROM result
  GROUP BY carrier
  ORDER BY carrier;
  ```

  **Expected result**

  | carrier | median_minutes | p90_minutes |
  | --- | --- | --- |
  | A | 25.0 | 37.0 |
  | B | 15.0 | 15.0 |

  **Explanation:** With zero-based positions, continuous interpolation uses `p * (n - 1)`. For carrier A, the median lies halfway between 20 and 30, and p90 is at position 2.7, giving 37. Carrier C disappears because it has no recorded times. DuckDB and PostgreSQL provide `PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY minutes)`; MySQL 8 has no built-in equivalent, so the window-based version is useful there. Nearest-rank percentiles (`PERCENTILE_DISC`) can return different values.

<a id="sql-s21"></a>

- [ ] **S21** · [Measure revenue mix shift year over year](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics/blob/main/SQL%20scripts/3-business-questions.sql) · Hard · YoY, revenue mix, bridge analysis

  **Question:** Using `sales_2025_2026(sale_date, category, revenue)`, compare 2025 with 2026 by category. Return both years' revenue, the absolute change, each year's share of total revenue, and the change in share measured in **percentage points**. Include categories that sold in only one of the two years.

  **Sample data**

  ```sql
  CREATE TABLE sales_2025_2026(sale_date DATE, category VARCHAR, revenue INT);
  INSERT INTO sales_2025_2026 VALUES
  ('2025-02-01','Phones',600),('2025-03-01','Accessories',200),('2025-04-01','Cameras',200),
  ('2026-02-01','Phones',300),('2026-03-01','Accessories',300),('2026-05-01','Laptops',200),
  ('2024-12-31','Phones',9999);
  ```

  **Solution**

  ```sql
  WITH yearly AS (
    SELECT category,
           SUM(CASE WHEN sale_date >= DATE '2025-01-01' AND sale_date < DATE '2026-01-01'
                    THEN revenue ELSE 0 END) AS rev_2025,
           SUM(CASE WHEN sale_date >= DATE '2026-01-01' AND sale_date < DATE '2027-01-01'
                    THEN revenue ELSE 0 END) AS rev_2026
    FROM sales_2025_2026
    WHERE sale_date >= DATE '2025-01-01' AND sale_date < DATE '2027-01-01'
    GROUP BY category
  ),
  shares AS (
    SELECT *,
           100.0 * rev_2025 / NULLIF(SUM(rev_2025) OVER (), 0) AS share_2025,
           100.0 * rev_2026 / NULLIF(SUM(rev_2026) OVER (), 0) AS share_2026
    FROM yearly
  )
  SELECT category, rev_2025, rev_2026,
         rev_2026 - rev_2025 AS change_amount,
         ROUND(share_2025, 1) AS share_2025,
         ROUND(share_2026, 1) AS share_2026,
         ROUND(share_2026 - share_2025, 1) AS share_change_pp
  FROM shares
  ORDER BY change_amount, category;
  ```

  **Expected result**

  | category | rev_2025 | rev_2026 | change_amount | share_2025 | share_2026 | share_change_pp |
  | --- | --- | --- | --- | --- | --- | --- |
  | Phones | 600 | 300 | -300 | 60.0 | 37.5 | -22.5 |
  | Cameras | 200 | 0 | -200 | 20.0 | 0.0 | -20.0 |
  | Accessories | 200 | 300 | 100 | 20.0 | 37.5 | 17.5 |
  | Laptops | 0 | 200 | 200 | 0.0 | 25.0 | 25.0 |

  **Explanation:** Grouping by category first keeps discontinued and newly launched categories in the comparison. The absolute changes add up to the total change in revenue (−200 here), which makes this a revenue bridge. A move from 20% to 37.5% is +17.5 percentage points, not +17.5 percent. In MySQL, replace date literals such as `DATE '2025-01-01'` with plain strings such as `'2025-01-01'` if your version does not accept typed date literals.

### Credits

- [faizanxmulla/sql-portfolio](https://github.com/faizanxmulla/sql-portfolio): MIT.
- [faizanxmulla/Fischer-Morrow-Market-Analytics](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics): GPL-3.0.

The questions, sample data, solutions and explanations in this section were written independently for practice. Each question links to the material that inspired it.


---

## 9. Case Studies: Danny Ma's 8 Week SQL Challenge

Sections 1–8 are single questions. A **case study** is closer to a take-home or case-study interview round: several tables, a business story, and a sequence of questions that build on each other, often starting with cleaning. Danny Ma's [8 Week SQL Challenge](https://8weeksqlchallenge.com/) is a free set of eight such case studies. [faizanxmulla/sql-portfolio](https://github.com/faizanxmulla/sql-portfolio) (MIT) has PostgreSQL solutions for all eight, which you can compare with your own after you try.

**How to use:** open the case study page, load its schema into PostgreSQL (or use the DB Fiddle linked there), and work through the questions in order. Tick the box when you have answered the core sections and checked your results. Then compare with the linked solutions. Each line shows the case study, the linked official page, a rough level, what it practises, and the link to faizanxmulla's solutions folder.

**Levels** are my own estimates, because the challenge does not label difficulty. The core sections of each case study are Easy to Medium. Bonus, payment-schedule, reporting and "outside the box" sections, and the later parts of Fresh Segments, are harder; skip them on a first pass.

**Solution quality:** I ran the 166 SQL blocks in those solution files on PostgreSQL 17. 142 ran without error and 24 failed, for example a `prodcut_id` typo in Danny's Diner question 1, MySQL syntax such as `DATE_ADD` and `GROUP_CONCAT`, and references to tables or CTEs under a different name. Treat them as a reference to check, not as an answer key. Several solution blocks are also close to other public solution repos that the folder README credits.

| # | Case study | Level | What it practises | Main skills |
| --- | --- | --- | --- | --- |
| C1 | [Danny's Diner](https://8weeksqlchallenge.com/case-study-1/) | Beginner | Joins, `COUNT(DISTINCT ...)`, `DENSE_RANK` for first/most popular item, membership date logic, conditional points | Joins, ranking windows, date comparisons |
| C2 | [Pizza Runner](https://8weeksqlchallenge.com/case-study-2/) | Beginner–Medium | Cleaning `'null'` strings and units from text columns into temp tables, hourly and weekday volumes, delivery success rate, splitting comma-separated extras and exclusions | Data cleaning, date parts, string splitting |
| C3 | [Foodie-Fi](https://8weeksqlchallenge.com/case-study-3/) | Medium | Subscription plans over time, churn straight after trial, plan at a point in time with `LEAD`, upgrades and downgrades | Churn, cohorts, `LEAD`/`LAG` |
| C4 | [Data Bank](https://8weeksqlchallenge.com/case-study-4/) | Medium | Running customer balance, month-end closing balance, percentiles of days between node reallocations | Running totals, month-end snapshots, percentiles |
| C5 | [Data Mart](https://8weeksqlchallenge.com/case-study-5/) | Medium | Cleaning week dates and coded segments, missing week numbers, before/after comparison of a supply change against earlier years | Data cleaning, date spines, period comparison |
| C6 | [Clique Bait](https://8weeksqlchallenge.com/case-study-6/) | Medium | Clickstream events, visit-level purchase flags, product view → cart → purchase funnel, campaign windows | Funnels, event data, date-range joins |
| C7 | [Balanced Tree Clothing Co.](https://8weeksqlchallenge.com/case-study-7/) | Medium | Revenue before and after discounts, member vs non-member transactions, revenue percentiles, product penetration | Retail KPIs, conditional aggregation, percentiles |
| C8 | [Fresh Segments](https://8weeksqlchallenge.com/case-study-8/) | Medium, later parts harder | Cleaning month text into dates, join checks, interest composition and index analysis, rolling averages | Data-quality checks, joins, rolling windows |

### Checklist

- [ ] **C1** · [Case Study #1 – Danny's Diner](https://8weeksqlchallenge.com/case-study-1/) · Beginner · Joins, ranking windows, date comparisons · [solutions](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%231%20-%20Danny's%20Diner)
- [ ] **C2** · [Case Study #2 – Pizza Runner](https://8weeksqlchallenge.com/case-study-2/) · Beginner–Medium · Data cleaning, date parts, string splitting · [solutions](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%232%20-%20Pizza%20Runner)
- [ ] **C3** · [Case Study #3 – Foodie-Fi](https://8weeksqlchallenge.com/case-study-3/) · Medium · Churn, cohorts, `LEAD`/`LAG` · [solutions](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%233%20-%20Foodie%20Fi)
- [ ] **C4** · [Case Study #4 – Data Bank](https://8weeksqlchallenge.com/case-study-4/) · Medium · Running totals, month-end snapshots, percentiles · [solutions](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%234%20-%20Data%20Bank)
- [ ] **C5** · [Case Study #5 – Data Mart](https://8weeksqlchallenge.com/case-study-5/) · Medium · Data cleaning, date spines, period comparison · [solutions](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%235%20-%20Data%20Mart)
- [ ] **C6** · [Case Study #6 – Clique Bait](https://8weeksqlchallenge.com/case-study-6/) · Medium · Funnels, event data, date-range joins · [solutions](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%236%20-%20Clique%20Bait)
- [ ] **C7** · [Case Study #7 – Balanced Tree Clothing Co.](https://8weeksqlchallenge.com/case-study-7/) · Medium · Retail KPIs, conditional aggregation, percentiles · [solutions](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%237%20-%20Balanced%20Tree%20Clothing%20Co)
- [ ] **C8** · [Case Study #8 – Fresh Segments](https://8weeksqlchallenge.com/case-study-8/) · Medium, later parts harder · Data-quality checks, joins, rolling windows · [solutions](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%238%20-%20Fresh%20Segments)

**Suggested order:** C1 → C2 → C5 → C3 → C6 → C7 → C4 → C8. Start with joins and cleaning, then subscriptions and funnels, and leave running balances and segment analysis until last.

**Industry priorities:** see the [industry upskilling roadmap](https://github.com/yash9614/xlr__/blob/main/INDUSTRY-UPSKILLING-ROADMAP.md) for where case studies fit among SQL, pandas, Excel/Power BI and portfolio work.

---

## 10. Business Case SQL and Query Performance

18 additional solved questions on business cases and query performance that Sections 1–9 cover only briefly or not at all: marketing attribution beyond first and last touch, subscription MRR and churn, inventory, A/B test readouts, product analytics, revenue bridges, point-in-time joins to Type 2 history, anomaly flags and query performance. Each question includes its own sample data, and the solution and explanation are directly underneath. Difficulties are estimates for this section.

**Core path and stretch:** the 8 Medium questions come first. The 10 Hard questions are grouped at the end of this section under [Stretch (optional, hard)](#stretch-optional-hard-1).

**Testing:** every solution below was run in DuckDB and PostgreSQL 17 against the sample data shown, and returned the expected result shown. Copy the sample data into a fresh database before running its solution. Dialect notes describe changes for MySQL 8, which was not used for testing.

Related: [industry upskilling roadmap](https://github.com/yash9614/xlr__/blob/main/INDUSTRY-UPSKILLING-ROADMAP.md) · [Section 8 solved patterns](#8-solved-industry-sql-patterns) · [Section 9 case studies](#9-case-studies-danny-mas-8-week-sql-challenge)

| Topic | Questions |
| --- | --- |
| Marketing attribution | [S23](#sql-s23), [S24](#sql-s24) |
| Subscriptions | [S25](#sql-s25), [S26](#sql-s26), [S27](#sql-s27), [S39](#sql-s39) |
| Inventory | [S28](#sql-s28), [S29](#sql-s29) |
| A/B testing | [S30](#sql-s30), [S40](#sql-s40) |
| Product analytics | [S31](#sql-s31), [S38](#sql-s38) |
| Revenue bridges | [S32](#sql-s32) |
| Slowly changing dimensions | [S33](#sql-s33) |
| Anomaly detection | [S34](#sql-s34) |
| Query performance | [S35](#sql-s35), [S36](#sql-s36), [S37](#sql-s37) |

### Subscriptions

<a id="sql-s27"></a>

- [ ] **S27** · [Measure logo churn and revenue churn](https://github.com/faizanxmulla/sql-portfolio/blob/main/stratascratch-solutions/Medium/2074-monthly-churn-rate.sql) · Medium · Churn rates, beginning-of-period base

  **Question:** Using `customer_mrr`, a customer is active in a month when MRR is greater than zero. For February 2026, logo churn is the share of customers active in January who are not active in February. Revenue churn is the January MRR of those churned customers divided by total January MRR. Return both rates as percentages rounded to 1 decimal, plus the counts used.

  **Sample data**

  ```sql
  CREATE TABLE customer_mrr(customer_id INT, month_start DATE, mrr DECIMAL(10,2));
  INSERT INTO customer_mrr VALUES
  (1,'2026-01-01',20),(1,'2026-02-01',20),
  (2,'2026-01-01',30),(2,'2026-02-01',0),
  (3,'2026-01-01',10),(3,'2026-02-01',15),
  (4,'2026-01-01',40),(4,'2026-02-01',0),
  (5,'2026-01-01',0),(5,'2026-02-01',25);
  ```

  **Solution**

  ```sql
  WITH paired AS (
    SELECT customer_id,
           SUM(CASE WHEN month_start = DATE '2026-01-01' THEN mrr ELSE 0 END) AS jan_mrr,
           SUM(CASE WHEN month_start = DATE '2026-02-01' THEN mrr ELSE 0 END) AS feb_mrr
    FROM customer_mrr
    GROUP BY customer_id
  )
  SELECT COUNT(*) FILTER (WHERE jan_mrr > 0) AS active_in_january,
         COUNT(*) FILTER (WHERE jan_mrr > 0 AND feb_mrr = 0) AS churned_customers,
         ROUND(100.0 * COUNT(*) FILTER (WHERE jan_mrr > 0 AND feb_mrr = 0)
               / NULLIF(COUNT(*) FILTER (WHERE jan_mrr > 0), 0), 1) AS logo_churn_pct,
         ROUND(100.0 * SUM(CASE WHEN jan_mrr > 0 AND feb_mrr = 0 THEN jan_mrr ELSE 0 END)
               / NULLIF(SUM(CASE WHEN jan_mrr > 0 THEN jan_mrr ELSE 0 END), 0), 1) AS revenue_churn_pct
  FROM paired;
  ```

  **Expected result**

  | active_in_january | churned_customers | logo_churn_pct | revenue_churn_pct |
  | --- | --- | --- | --- |
  | 4 | 2 | 50.0 | 70.0 |

  **Explanation:** The denominator is customers who were active at the start of the period, not everyone who appears in February. Customer 5 starts in February and is not part of January's base. Two of the four January customers churn, so logo churn is 50%. Their January MRR is 70 out of 100, so revenue churn is 70%. PostgreSQL and DuckDB support `FILTER`. In MySQL, use `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` instead.

### Inventory

<a id="sql-s28"></a>

- [ ] **S28** · [Calculate stock on hand and flag reorder needs](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/64-swiggy-consecutive-days-stock-quantity.md) · Medium · Inventory movements, running balance

  **Question:** `stock_moves(move_id, sku, move_date, qty_change)` records receipts as positive quantities and sales or write-offs as negative quantities. `reorder_levels(sku, reorder_point)` gives the level at which a SKU should be reordered. Return each SKU's current stock, its reorder point, and `reorder` or `ok`. Current stock is the sum of all movements.

  **Sample data**

  ```sql
  CREATE TABLE stock_moves(move_id INT, sku VARCHAR, move_date DATE, qty_change INT);
  CREATE TABLE reorder_levels(sku VARCHAR, reorder_point INT);
  INSERT INTO reorder_levels VALUES ('A',20),('B',5),('C',10);
  INSERT INTO stock_moves VALUES
  (1,'A','2026-01-01',50),(2,'A','2026-01-05',-20),(3,'A','2026-01-09',-15),
  (4,'B','2026-01-02',10),(5,'B','2026-01-08',-2),
  (6,'C','2026-01-03',10),(7,'C','2026-01-04',-10);
  ```

  **Solution**

  ```sql
  WITH stock AS (
    SELECT sku, SUM(qty_change) AS on_hand
    FROM stock_moves
    GROUP BY sku
  )
  SELECT r.sku,
         COALESCE(s.on_hand, 0) AS on_hand,
         r.reorder_point,
         CASE WHEN COALESCE(s.on_hand, 0) <= r.reorder_point THEN 'reorder' ELSE 'ok' END AS status
  FROM reorder_levels r
  LEFT JOIN stock s ON s.sku = r.sku
  ORDER BY r.sku;
  ```

  **Expected result**

  | sku | on_hand | reorder_point | status |
  | --- | --- | --- | --- |
  | A | 15 | 20 | reorder |
  | B | 8 | 5 | ok |
  | C | 0 | 10 | reorder |

  **Explanation:** Starting from the reorder table keeps SKUs that have a reorder policy even if they have no movements. A equals 15, which is below 20, so it needs reordering. C ends at zero and is also at or below its reorder point. If movements can be duplicated, deduplicate them before summing. Works in PostgreSQL and MySQL 8.

### A/B testing

<a id="sql-s30"></a>

- [ ] **S30** · [Produce an A/B test readout in SQL](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/README.md) · Medium · Experiment readout, conversion lift, sample balance

  **Question:** `experiment(user_id, variant, converted)` has one row per assigned user. `converted` is 1 or 0. Return each variant's users, conversions, conversion rate, and the percentage-point difference from the control rate. Also return each variant's share of all users so you can check the intended 50/50 split.

  **Sample data**

  ```sql
  CREATE TABLE experiment(user_id INT, variant VARCHAR, converted INT);
  INSERT INTO experiment VALUES
  (1,'control',0),(2,'control',1),(3,'control',0),(4,'control',0),(5,'control',1),
  (6,'treatment',1),(7,'treatment',1),(8,'treatment',0),(9,'treatment',1),
  (10,'treatment',0),(11,'control',0);
  ```

  **Solution**

  ```sql
  WITH stats AS (
    SELECT variant,
           COUNT(*) AS users,
           SUM(converted) AS conversions,
           AVG(converted * 1.0) AS conversion_rate
    FROM experiment
    GROUP BY variant
  )
  SELECT variant, users, conversions,
         ROUND(100.0 * conversion_rate, 1) AS conversion_pct,
         ROUND(100.0 * (conversion_rate - MAX(CASE WHEN variant = 'control' THEN conversion_rate END) OVER ()), 1) AS lift_pp,
         ROUND(100.0 * users / SUM(users) OVER (), 1) AS user_share_pct
  FROM stats
  ORDER BY variant;
  ```

  **Expected result**

  | variant | users | conversions | conversion_pct | lift_pp | user_share_pct |
  | --- | --- | --- | --- | --- | --- |
  | control | 6 | 2 | 33.3 | 0.0 | 54.5 |
  | treatment | 5 | 3 | 60.0 | 26.7 | 45.5 |

  **Explanation:** The control rate is broadcast with a window so every row can show its difference from control. Here control converts 2 of 6 users (33.3%) and treatment converts 3 of 5 (60.0%), a lift of 26.7 percentage points. The user shares are 54.5% and 45.5%, which is worth checking before trusting the result, although this sample is tiny. SQL gives the descriptive readout; a significance test needs the sample sizes and a statistical test, which the pandas tracker covers. Works in PostgreSQL and MySQL 8.

<a id="sql-s40"></a>

- [ ] **S40** · [Check experiment assignment balance by device](https://github.com/faizanxmulla/data-science-portfolio/blob/main/AB%20-%20Testing/AB%20-%20test.ipynb) · Medium · Sample ratio mismatch, segment balance

  **Question:** `experiment(user_id, variant, device)` assigns users to `control` or `treatment`. For each device, return the number of users in each variant and the treatment share. A large imbalance can indicate a sample ratio mismatch or a broken assignment rule, even before looking at conversions.

  **Sample data**

  ```sql
  CREATE TABLE experiment(user_id INT, variant VARCHAR, device VARCHAR);
  INSERT INTO experiment VALUES
  (1,'control','mobile'),(2,'treatment','mobile'),(3,'control','mobile'),
  (4,'treatment','mobile'),(5,'treatment','mobile'),
  (6,'control','desktop'),(7,'control','desktop'),(8,'treatment','desktop'),
  (9,'control','desktop');
  ```

  **Solution**

  ```sql
  SELECT device,
         SUM(CASE WHEN variant = 'control' THEN 1 ELSE 0 END) AS control_users,
         SUM(CASE WHEN variant = 'treatment' THEN 1 ELSE 0 END) AS treatment_users,
         ROUND(
           100.0 * SUM(CASE WHEN variant = 'treatment' THEN 1 ELSE 0 END) / COUNT(*),
           1
         ) AS treatment_share_pct
  FROM experiment
  GROUP BY device
  ORDER BY device;
  ```

  **Expected result**

  | device | control_users | treatment_users | treatment_share_pct |
  | --- | --- | --- | --- |
  | desktop | 3 | 1 | 25.0 |
  | mobile | 2 | 3 | 60.0 |

  **Explanation:** Mobile has 2 control and 3 treatment users, so the treatment share is 60%. Desktop has 3 control and 1 treatment user, so the treatment share is 25%. The overall split can look acceptable while one device is imbalanced, which is why the check is done by segment. This is a diagnostic, not a significance test. Works in PostgreSQL and MySQL 8.

### Product analytics

<a id="sql-s38"></a>

- [ ] **S38** · [Calculate repeat purchase rate within 30 days](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/47-amazon-repeat-purchases.md) · Medium · Product analytics, repeat purchase window

  **Question:** `orders(order_id, customer_id, order_date)` has one row per order. For customers whose first order is on or before 2026-05-31, so that a 30-day follow-up is possible before the data ends on 2026-06-30, calculate the share who placed another order within 30 days after their first order. The second order must be strictly after the first order date and on or before first order date plus 30 days. Return eligible customers, repeat customers and the repeat rate.

  **Sample data**

  ```sql
  CREATE TABLE orders(order_id INT, customer_id INT, order_date DATE);
  INSERT INTO orders VALUES
  (1,1,'2026-04-01'),(2,1,'2026-04-20'),
  (3,2,'2026-04-05'),(4,2,'2026-05-20'),
  (5,3,'2026-05-01'),
  (6,4,'2026-06-10'),(7,4,'2026-06-12'),
  (8,5,'2026-05-31'),(9,5,'2026-06-30');
  ```

  **Solution**

  ```sql
  WITH first_orders AS (
    SELECT customer_id, MIN(order_date) AS first_date
    FROM orders
    GROUP BY customer_id
  ),
  eligible AS (
    SELECT *
    FROM first_orders
    WHERE first_date <= DATE '2026-05-31'
  ),
  repeats AS (
    SELECT DISTINCT e.customer_id
    FROM eligible e
    JOIN orders o
      ON o.customer_id = e.customer_id
     AND o.order_date > e.first_date
     AND o.order_date <= e.first_date + INTERVAL '30 days'
  )
  SELECT COUNT(*) AS eligible_customers,
         COUNT(r.customer_id) AS repeat_customers,
         ROUND(100.0 * COUNT(r.customer_id) / NULLIF(COUNT(*), 0), 1) AS repeat_rate_pct
  FROM eligible e
  LEFT JOIN repeats r ON r.customer_id = e.customer_id;
  ```

  **Expected result**

  | eligible_customers | repeat_customers | repeat_rate_pct |
  | --- | --- | --- |
  | 4 | 2 | 50.0 |

  **Explanation:** Customer 2's next order is more than 30 days later, so it does not count. Customer 4 is excluded because the first order is in June and the follow-up window is incomplete. Customer 5 repeats exactly 30 days later and counts. Eligible customers are 1, 2, 3 and 5, and two of them repeat, so the rate is 50%. MySQL uses `DATE_ADD(e.first_date, INTERVAL 30 DAY)`.

### Query performance

<a id="sql-s35"></a>

- [ ] **S35** · [Compare a correlated subquery with a pre-aggregated join](https://github.com/faizanxmulla/sql-portfolio/blob/main/resources.md) · Medium · Query performance, correlated subquery, aggregation

  **Question:** `orders(order_id, customer_id, revenue)` and `customers(customer_id, customer_name)` are given. Return each customer and their total revenue, including customers with no orders as zero. Write the version that aggregates orders once and joins the result, and explain why a correlated subquery can be slower. The expected result is the same for both.

  **Sample data**

  ```sql
  CREATE TABLE customers(customer_id INT PRIMARY KEY, customer_name VARCHAR);
  CREATE TABLE orders(order_id INT, customer_id INT, revenue INT);
  INSERT INTO customers VALUES (1,'Asha'),(2,'Ravi'),(3,'Meera');
  INSERT INTO orders VALUES (1,1,100),(2,1,50),(3,2,70);
  ```

  **Solution**

  ```sql
  WITH order_totals AS (
    SELECT customer_id, SUM(revenue) AS revenue
    FROM orders
    GROUP BY customer_id
  )
  SELECT c.customer_id, c.customer_name,
         COALESCE(o.revenue, 0) AS revenue
  FROM customers c
  LEFT JOIN order_totals o ON o.customer_id = c.customer_id
  ORDER BY c.customer_id;
  ```

  **Expected result**

  | customer_id | customer_name | revenue |
  | --- | --- | --- |
  | 1 | Asha | 150 |
  | 2 | Ravi | 70 |
  | 3 | Meera | 0 |

  **Explanation:** A correlated subquery such as `(SELECT SUM(revenue) FROM orders o WHERE o.customer_id = c.customer_id)` can be re-executed for each customer unless the optimizer rewrites it. Aggregating first produces one row per customer, and the join then matches those totals. Check the plan with `EXPLAIN` rather than assuming: some optimizers turn the subquery into a join. An index on `orders(customer_id)` helps both forms when the table is large. Works in PostgreSQL and MySQL 8.

<a id="sql-s36"></a>

- [ ] **S36** · [Read an index choice for a selective date filter](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics/blob/main/SQL%20scripts/1-initial-data-checks.sql) · Medium · Indexes, EXPLAIN, sargable predicates

  **Question:** A table `events(event_id, customer_id, event_date, amount)` is queried for one month. Compare `WHERE event_date >= DATE '2026-05-01' AND event_date < DATE '2026-06-01'` with `WHERE EXTRACT(MONTH FROM event_date) = 5 AND EXTRACT(YEAR FROM event_date) = 2026`. Return May revenue. Then explain which predicate can use an index on `event_date` and how to check with `EXPLAIN`.

  **Sample data**

  ```sql
  CREATE TABLE events(event_id INT, customer_id INT, event_date DATE, amount INT);
  CREATE INDEX events_event_date_idx ON events(event_date);
  INSERT INTO events VALUES
  (1,1,'2026-04-30',10),(2,1,'2026-05-01',20),(3,2,'2026-05-15',30),
  (4,2,'2026-05-31',40),(5,3,'2026-06-01',50);
  ```

  **Solution**

  ```sql
  SELECT SUM(amount) AS may_revenue
  FROM events
  WHERE event_date >= DATE '2026-05-01'
    AND event_date < DATE '2026-06-01';
  ```

  **Expected result**

  | may_revenue |
  | --- |
  | 90 |

  **Explanation:** Both predicates return 90, but wrapping `event_date` in `EXTRACT` usually prevents an ordinary B-tree index from being used, because the database must evaluate the function for each row. The half-open range can use the index. Run `EXPLAIN` or `EXPLAIN ANALYZE` on both queries and look for an index scan versus a sequential scan. On a tiny table the planner may still scan the table because that is cheaper. DuckDB does not use indexes in the same way as PostgreSQL, so use PostgreSQL to inspect the plan. MySQL uses `EXPLAIN` as well, and date literals can be plain strings.

<a id="sql-s37"></a>

- [ ] **S37** · [Use a CTE once and compare it with an inline subquery](https://github.com/faizanxmulla/sql-portfolio/blob/main/resources.md) · Medium · CTEs, subqueries, materialization

  **Question:** `sales(sale_id, region, amount)` is given. Return regions whose total sales are above the average of regional totals. Write it with CTEs. Explain when a CTE is only a readability tool and when materializing it can change performance.

  **Sample data**

  ```sql
  CREATE TABLE sales(sale_id INT, region VARCHAR, amount INT);
  INSERT INTO sales VALUES
  (1,'North',100),(2,'North',80),(3,'South',40),(4,'East',200),(5,'East',50),(6,'West',10);
  ```

  **Solution**

  ```sql
  WITH regional AS (
    SELECT region, SUM(amount) AS revenue
    FROM sales
    GROUP BY region
  ),
  benchmark AS (
    SELECT AVG(revenue) AS avg_revenue
    FROM regional
  )
  SELECT r.region, r.revenue
  FROM regional r
  CROSS JOIN benchmark b
  WHERE r.revenue > b.avg_revenue
  ORDER BY r.revenue DESC;
  ```

  **Expected result**

  | region | revenue |
  | --- | --- |
  | East | 250 |
  | North | 180 |

  **Explanation:** The regional totals are 180, 40, 250 and 10, and their average is 120, so North and East qualify. A CTE can be inlined by PostgreSQL 12 and later unless it is referenced more than once or marked `MATERIALIZED`. Materializing can help if the CTE is expensive and reused, but it can also prevent the optimizer from pushing filters into it. A subquery in `FROM` is often equivalent. Compare plans instead of treating CTEs as always faster. Works in PostgreSQL and MySQL 8.

### Stretch (optional, hard)

These questions are labelled Hard. They stay available for later practice and are not part of the Easy/Medium core path. Each keeps its sample data, solution and explanation.

<a id="sql-s23"></a>

- [ ] **S23** · [Credit conversions with linear attribution](https://github.com/faizanxmulla/sql-portfolio/blob/main/interview-query-solutions/Medium/39-attribution-rules.sql) · Hard · Multi-touch attribution, equal credit

  **Question:** `touches(touch_id, user_id, channel, touched_at)` records marketing contacts and `conversions(conversion_id, user_id, converted_at)` records purchases. For each conversion, consider touches for the same user that happened strictly before the conversion and no more than 7 days earlier. Split one credit equally across those eligible touches, then sum the credit by channel. Conversions with no eligible touch are not credited to any channel. Return the channel and its attributed conversions rounded to 2 decimals.

  **Sample data**

  ```sql
  CREATE TABLE touches(touch_id INT, user_id INT, channel VARCHAR, touched_at TIMESTAMP);
  CREATE TABLE conversions(conversion_id INT, user_id INT, converted_at TIMESTAMP);
  INSERT INTO touches VALUES
  (1,1,'search','2026-01-01 09:00'),(2,1,'email','2026-01-03 09:00'),
  (3,1,'social','2026-01-05 09:00'),(4,1,'social','2026-01-09 09:00'),
  (5,2,'email','2026-01-02 09:00'),(6,3,'search','2025-12-01 09:00');
  INSERT INTO conversions VALUES
  (101,1,'2026-01-06 10:00'),(102,2,'2026-01-04 10:00'),(103,3,'2026-01-10 10:00');
  ```

  **Solution**

  ```sql
  WITH eligible AS (
    SELECT c.conversion_id, t.channel,
           COUNT(*) OVER (PARTITION BY c.conversion_id) AS touch_count
    FROM conversions c
    JOIN touches t
      ON t.user_id = c.user_id
     AND t.touched_at < c.converted_at
     AND t.touched_at >= c.converted_at - INTERVAL '7 days'
  )
  SELECT channel,
         ROUND(SUM(1.0 / touch_count), 2) AS attributed_conversions
  FROM eligible
  GROUP BY channel
  ORDER BY attributed_conversions DESC, channel;
  ```

  **Expected result**

  | channel | attributed_conversions |
  | --- | --- |
  | email | 1.33 |
  | search | 0.33 |
  | social | 0.33 |

  **Explanation:** The window counts eligible touches separately for each conversion, so a user with two purchases can have different journeys. Conversion 101 has three eligible touches, and each receives one third. The later social touch is after the conversion and is excluded. Conversion 103 has no recent touch, so it contributes nothing. Check that channel credits sum to the number of conversions that had at least one eligible touch. In MySQL, replace the interval subtraction with `DATE_SUB(c.converted_at, INTERVAL 7 DAY)`.

<a id="sql-s24"></a>

- [ ] **S24** · [Apply position-based attribution](https://github.com/faizanxmulla/sql-portfolio/blob/main/interview-query-solutions/Hard/01-first-touch-attribution.sql) · Hard · Multi-touch attribution, 40/20/40 weighting

  **Question:** Using `touches(touch_id, user_id, channel, touched_at)` and `conversions(conversion_id, user_id, converted_at)`, credit each conversion with eligible touches as follows: if there is one touch, it gets 100%; if there are two, each gets 50%; otherwise the first touch gets 40%, the last gets 40%, and the middle touches share the remaining 20%. Eligible means the same user, strictly before conversion, and within 7 days. Return channel credits rounded to 2 decimals.

  **Sample data**

  ```sql
  CREATE TABLE touches(touch_id INT, user_id INT, channel VARCHAR, touched_at TIMESTAMP);
  CREATE TABLE conversions(conversion_id INT, user_id INT, converted_at TIMESTAMP);
  INSERT INTO touches VALUES
  (1,1,'search','2026-01-01 09:00'),(2,1,'email','2026-01-03 09:00'),
  (3,1,'social','2026-01-05 09:00'),(4,1,'social','2026-01-09 09:00'),
  (5,2,'email','2026-01-02 09:00'),(6,2,'search','2026-01-03 09:00'),
  (7,4,'social','2026-01-04 09:00');
  INSERT INTO conversions VALUES
  (101,1,'2026-01-06 10:00'),(102,2,'2026-01-04 10:00'),(103,4,'2026-01-05 10:00');
  ```

  **Solution**

  ```sql
  WITH eligible AS (
    SELECT c.conversion_id, t.channel,
           COUNT(*) OVER (PARTITION BY c.conversion_id) AS n,
           ROW_NUMBER() OVER (
             PARTITION BY c.conversion_id ORDER BY t.touched_at, t.touch_id
           ) AS pos
    FROM conversions c
    JOIN touches t
      ON t.user_id = c.user_id
     AND t.touched_at < c.converted_at
     AND t.touched_at >= c.converted_at - INTERVAL '7 days'
  ),
  weighted AS (
    SELECT channel,
           CASE
             WHEN n = 1 THEN 1.0
             WHEN n = 2 THEN 0.5
             WHEN pos = 1 OR pos = n THEN 0.4
             ELSE 0.2 / (n - 2)
           END AS credit
    FROM eligible
  )
  SELECT channel, ROUND(SUM(credit), 2) AS attributed_conversions
  FROM weighted
  GROUP BY channel
  ORDER BY attributed_conversions DESC, channel;
  ```

  **Expected result**

  | channel | attributed_conversions |
  | --- | --- |
  | social | 1.4 |
  | search | 0.9 |
  | email | 0.7 |

  **Explanation:** Position is counted within each conversion. For three touches, the middle touch receives 20%. If there were four touches, the two middle touches would share that 20%, which is why the middle weight is divided by `n - 2`. The two-touch journey splits evenly, and the single-touch journey gives all credit to social. Credits should sum to the number of attributed conversions. MySQL uses `DATE_SUB` for the lookback.

<a id="sql-s25"></a>

- [ ] **S25** · [Calculate monthly recurring revenue from subscription periods](https://github.com/faizanxmulla/sql-portfolio/blob/main/case-studies%20-%208%20week%20SQL%20challenge/%233%20-%20Foodie%20Fi/2.%20Data-Analysis.md) · Hard · MRR, month-end snapshots, annual plans

  **Question:** `subscriptions(subscription_id, customer_id, plan, monthly_price, start_date, end_date)` stores paid subscription periods. `end_date` is the first date the subscription is no longer active, and is null if it is still active. `monthly_price` is already the monthly equivalent, including for annual plans. For each month end in `month_ends(month_end)`, return MRR and the number of distinct paying customers. A subscription counts on a month end when `start_date <= month_end` and (`end_date` is null or `end_date > month_end`).

  **Sample data**

  ```sql
  CREATE TABLE subscriptions(
    subscription_id INT, customer_id INT, plan VARCHAR,
    monthly_price DECIMAL(10,2), start_date DATE, end_date DATE
  );
  CREATE TABLE month_ends(month_end DATE);
  INSERT INTO month_ends VALUES ('2026-01-31'),('2026-02-28'),('2026-03-31');
  INSERT INTO subscriptions VALUES
  (1,1,'basic',10,'2026-01-10',NULL),
  (2,2,'pro',30,'2026-01-15','2026-03-01'),
  (3,3,'annual',20,'2026-02-01',NULL),
  (4,1,'addon',5,'2026-02-10','2026-02-20');
  ```

  **Solution**

  ```sql
  SELECT m.month_end,
         COALESCE(SUM(s.monthly_price), 0) AS mrr,
         COUNT(DISTINCT s.customer_id) AS paying_customers
  FROM month_ends m
  LEFT JOIN subscriptions s
    ON s.start_date <= m.month_end
   AND (s.end_date IS NULL OR s.end_date > m.month_end)
  GROUP BY m.month_end
  ORDER BY m.month_end;
  ```

  **Expected result**

  | month_end | mrr | paying_customers |
  | --- | --- | --- |
  | 2026-01-31 | 40.0 | 2 |
  | 2026-02-28 | 60.0 | 3 |
  | 2026-03-31 | 30.0 | 2 |

  **Explanation:** The end date is exclusive, so a subscription ending on 1 March is not active at the end of March, but it is active at the end of February. The add-on starts and ends within February, so it never appears in a month-end snapshot. Customer 1 can have more than one subscription, which is why customers are counted distinctly while prices are summed. Annual revenue must be divided by 12 before it is stored as `monthly_price`; otherwise MRR is overstated. This query works in PostgreSQL and MySQL 8.

<a id="sql-s26"></a>

- [ ] **S26** · [Build an MRR movement bridge](https://github.com/faizanxmulla/sql-portfolio/blob/main/case-studies%20-%208%20week%20SQL%20challenge/%233%20-%20Foodie%20Fi/3.%20Challenge-Payment.md) · Hard · MRR bridge, new, expansion, contraction, churn, reactivation

  **Question:** `customer_mrr(customer_id, month_start, mrr)` has one row per customer and month, including months with zero MRR. Compare February 2026 with January 2026. Classify each customer as `new` (zero in January, positive in February, and never positive before January), `reactivation` (zero in January, positive in February, but positive in some earlier month), `expansion`, `contraction`, `churn`, or leave them out if unchanged. Return the customer count and the MRR change for each movement. The MRR changes should add up to February MRR minus January MRR.

  **Sample data**

  ```sql
  CREATE TABLE customer_mrr(customer_id INT, month_start DATE, mrr DECIMAL(10,2));
  INSERT INTO customer_mrr VALUES
  (1,'2025-12-01',0),(1,'2026-01-01',0),(1,'2026-02-01',20),
  (2,'2025-12-01',30),(2,'2026-01-01',0),(2,'2026-02-01',25),
  (3,'2025-12-01',10),(3,'2026-01-01',10),(3,'2026-02-01',15),
  (4,'2025-12-01',40),(4,'2026-01-01',40),(4,'2026-02-01',30),
  (5,'2025-12-01',50),(5,'2026-01-01',50),(5,'2026-02-01',0),
  (6,'2025-12-01',10),(6,'2026-01-01',10),(6,'2026-02-01',10),
  (7,'2025-12-01',0),(7,'2026-01-01',20),(7,'2026-02-01',20);
  ```

  **Solution**

  ```sql
  WITH paired AS (
    SELECT customer_id,
           SUM(CASE WHEN month_start = DATE '2026-01-01' THEN mrr ELSE 0 END) AS jan_mrr,
           SUM(CASE WHEN month_start = DATE '2026-02-01' THEN mrr ELSE 0 END) AS feb_mrr,
           MAX(CASE WHEN month_start < DATE '2026-01-01' AND mrr > 0 THEN 1 ELSE 0 END) AS paid_before
    FROM customer_mrr
    GROUP BY customer_id
  ),
  classified AS (
    SELECT *,
           CASE
             WHEN jan_mrr = 0 AND feb_mrr > 0 AND paid_before = 0 THEN 'new'
             WHEN jan_mrr = 0 AND feb_mrr > 0 AND paid_before = 1 THEN 'reactivation'
             WHEN jan_mrr > 0 AND feb_mrr > jan_mrr THEN 'expansion'
             WHEN jan_mrr > 0 AND feb_mrr > 0 AND feb_mrr < jan_mrr THEN 'contraction'
             WHEN jan_mrr > 0 AND feb_mrr = 0 THEN 'churn'
           END AS movement
    FROM paired
  )
  SELECT movement,
         COUNT(*) AS customers,
         SUM(feb_mrr - jan_mrr) AS mrr_change
  FROM classified
  WHERE movement IS NOT NULL
  GROUP BY movement
  ORDER BY movement;
  ```

  **Expected result**

  | movement | customers | mrr_change |
  | --- | --- | --- |
  | churn | 1 | -50.0 |
  | contraction | 1 | -10.0 |
  | expansion | 1 | 5.0 |
  | new | 1 | 20.0 |
  | reactivation | 1 | 25.0 |

  **Explanation:** A customer who paid before, stopped, and paid again is a reactivation, not a new customer. Expansion and contraction require a positive January MRR, so they are not confused with starting or stopping. Customer 6 is unchanged and customer 7 stays at 20, so neither is a movement. In this sample the changes are +20 new, +25 reactivation, +5 expansion, −10 contraction and −50 churn, which sum to −10. MySQL accepts the same conditional aggregation; use plain date strings if needed.

<a id="sql-s39"></a>

- [ ] **S39** · [Count active subscribers on each day of a week](https://github.com/faizanxmulla/sql-portfolio/blob/main/case-studies%20-%208%20week%20SQL%20challenge/%234%20-%20Data%20Bank/README.md) · Hard · Subscription intervals, date spine, active counts

  **Question:** `subscriptions(subscription_id, customer_id, start_date, end_date)` uses an exclusive `end_date`, null if still active. `days(day)` lists the reporting days. For each day, count subscriptions that are active on that day: started on or before the day, and not yet ended. Also count distinct customers.

  **Sample data**

  ```sql
  CREATE TABLE subscriptions(subscription_id INT, customer_id INT, start_date DATE, end_date DATE);
  CREATE TABLE days(day DATE);
  INSERT INTO days VALUES ('2026-07-01'),('2026-07-02'),('2026-07-03'),('2026-07-04');
  INSERT INTO subscriptions VALUES
  (1,1,'2026-06-28','2026-07-03'),
  (2,2,'2026-07-02',NULL),
  (3,1,'2026-07-03',NULL),
  (4,3,'2026-07-01','2026-07-02');
  ```

  **Solution**

  ```sql
  SELECT d.day,
         COUNT(s.subscription_id) AS active_subscriptions,
         COUNT(DISTINCT s.customer_id) AS active_customers
  FROM days d
  LEFT JOIN subscriptions s
    ON s.start_date <= d.day
   AND (s.end_date IS NULL OR s.end_date > d.day)
  GROUP BY d.day
  ORDER BY d.day;
  ```

  **Expected result**

  | day | active_subscriptions | active_customers |
  | --- | --- | --- |
  | 2026-07-01 | 2 | 2 |
  | 2026-07-02 | 2 | 2 |
  | 2026-07-03 | 2 | 2 |
  | 2026-07-04 | 2 | 2 |

  **Explanation:** On 3 July, subscription 1 has ended because its end date is exclusive, while customer 1's new subscription starts that day. Customer 1 therefore remains one active customer. Subscription 4 is active only on 1 July. A date spine keeps days with no active subscriptions if any exist. Works in PostgreSQL and MySQL 8.

<a id="sql-s29"></a>

- [ ] **S29** · [Find stockouts from the running inventory balance](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/64-swiggy-consecutive-days-stock-quantity.md) · Hard · Running balance, stockout days

  **Question:** Using `stock_moves`, compute the running balance for each SKU after every movement, in date and `move_id` order. Then return each SKU, the number of movement rows where the balance is zero or negative, and the lowest balance reached. A negative balance means recorded sales exceeded recorded receipts, which is a data or process problem worth flagging.

  **Sample data**

  ```sql
  CREATE TABLE stock_moves(move_id INT, sku VARCHAR, move_date DATE, qty_change INT);
  INSERT INTO stock_moves VALUES
  (1,'A','2026-01-01',10),(2,'A','2026-01-02',-4),(3,'A','2026-01-03',-6),
  (4,'A','2026-01-04',5),(5,'A','2026-01-05',-8),
  (6,'B','2026-01-01',3),(7,'B','2026-01-02',-5);
  ```

  **Solution**

  ```sql
  WITH running AS (
    SELECT sku, move_id, move_date,
           SUM(qty_change) OVER (
             PARTITION BY sku
             ORDER BY move_date, move_id
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS balance
    FROM stock_moves
  )
  SELECT sku,
         SUM(CASE WHEN balance <= 0 THEN 1 ELSE 0 END) AS stockout_events,
         MIN(balance) AS lowest_balance
  FROM running
  GROUP BY sku
  ORDER BY sku;
  ```

  **Expected result**

  | sku | stockout_events | lowest_balance |
  | --- | --- | --- |
  | A | 2 | -3 |
  | B | 1 | -2 |

  **Explanation:** The running sum is evaluated after each movement, so a receipt later the same day does not hide an earlier stockout if `move_id` orders the events correctly. SKU A reaches zero after movement 3 and goes negative after movement 5. SKU B goes negative because sales exceed receipts. This counts movement events, not calendar days; a daily stockout report would first build a date spine. Works in PostgreSQL and MySQL 8.

<a id="sql-s31"></a>

- [ ] **S31** · [Calculate DAU, WAU, MAU and stickiness](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/3%20-%20Hard/01-active-user-retention.sql) · Hard · DAU, rolling WAU and MAU, stickiness

  **Question:** `activity(user_id, activity_date)` records days on which a user was active, possibly more than once. For each date in `report_days(activity_date)`, return DAU as distinct users active that day, WAU as distinct users active in the 7 days ending that day, MAU as distinct users active in the 28 days ending that day, and stickiness as DAU divided by MAU. Count a user once per window even if they were active on several days.

  **Sample data**

  ```sql
  CREATE TABLE activity(user_id INT, activity_date DATE);
  CREATE TABLE report_days(activity_date DATE);
  INSERT INTO report_days VALUES ('2026-03-07'),('2026-03-08'),('2026-03-10');
  INSERT INTO activity VALUES
  (1,'2026-03-01'),(1,'2026-03-07'),(1,'2026-03-07'),
  (2,'2026-03-06'),(2,'2026-03-08'),
  (3,'2026-02-10'),(3,'2026-03-08'),
  (4,'2026-03-10'),(5,'2026-03-04');
  ```

  **Solution**

  ```sql
  SELECT d.activity_date,
         COUNT(DISTINCT CASE WHEN a.activity_date = d.activity_date THEN a.user_id END) AS dau,
         COUNT(DISTINCT CASE WHEN a.activity_date > d.activity_date - INTERVAL '7 days'
                              AND a.activity_date <= d.activity_date THEN a.user_id END) AS wau,
         COUNT(DISTINCT CASE WHEN a.activity_date > d.activity_date - INTERVAL '28 days'
                              AND a.activity_date <= d.activity_date THEN a.user_id END) AS mau,
         ROUND(
           100.0 * COUNT(DISTINCT CASE WHEN a.activity_date = d.activity_date THEN a.user_id END)
           / NULLIF(COUNT(DISTINCT CASE WHEN a.activity_date > d.activity_date - INTERVAL '28 days'
                                         AND a.activity_date <= d.activity_date THEN a.user_id END), 0)
         , 1) AS stickiness_pct
  FROM report_days d
  LEFT JOIN activity a
    ON a.activity_date > d.activity_date - INTERVAL '28 days'
   AND a.activity_date <= d.activity_date
  GROUP BY d.activity_date
  ORDER BY d.activity_date;
  ```

  **Expected result**

  | activity_date | dau | wau | mau | stickiness_pct |
  | --- | --- | --- | --- | --- |
  | 2026-03-07 | 1 | 3 | 4 | 25.0 |
  | 2026-03-08 | 2 | 4 | 4 | 50.0 |
  | 2026-03-10 | 1 | 5 | 5 | 20.0 |

  **Explanation:** The 7-day window includes the report date and the previous 6 days, which is why the lower bound is exclusive: `> date - 7 days`. Duplicate activity rows do not inflate distinct counts. On 7 March, only user 1 is active that day, so DAU is 1. WAU is 3 because users 1, 2 and 5 were active in the preceding week. User 3's February activity is inside the 28-day window on 7 March but the user is not active that day. Stickiness is often reported as DAU/MAU. In MySQL, use `DATE_SUB(d.activity_date, INTERVAL 7 DAY)`.

<a id="sql-s32"></a>

- [ ] **S32** · [Explain a revenue change with a customer bridge](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics/blob/main/SQL%20scripts/3-business-questions.sql) · Hard · Revenue bridge, new, retained, churned customers

  **Question:** `orders(order_id, customer_id, order_date, revenue)` contains orders in 2025 and 2026. Compare full-year revenue. Classify each customer as `new` if they bought in 2026 but not 2025, `churned` if they bought in 2025 but not 2026, and `retained` if they bought in both years. Return the customer count, revenue in each year and revenue change for each customer group. Include customers with zero revenue in a year as absent. The group changes must sum to the total revenue change.

  **Sample data**

  ```sql
  CREATE TABLE orders(order_id INT, customer_id INT, order_date DATE, revenue INT);
  INSERT INTO orders VALUES
  (1,1,'2025-02-01',100),(2,1,'2025-06-01',50),(3,1,'2026-03-01',200),
  (4,2,'2025-04-01',80),
  (5,3,'2026-05-01',70),
  (6,4,'2025-07-01',40),(7,4,'2026-07-01',40),
  (8,5,'2024-01-01',999);
  ```

  **Solution**

  ```sql
  WITH yearly AS (
    SELECT customer_id,
           SUM(CASE WHEN order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01' THEN revenue ELSE 0 END) AS rev_2025,
           SUM(CASE WHEN order_date >= DATE '2026-01-01' AND order_date < DATE '2027-01-01' THEN revenue ELSE 0 END) AS rev_2026,
           MAX(CASE WHEN order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01' THEN 1 ELSE 0 END) AS in_2025,
           MAX(CASE WHEN order_date >= DATE '2026-01-01' AND order_date < DATE '2027-01-01' THEN 1 ELSE 0 END) AS in_2026
    FROM orders
    WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2027-01-01'
    GROUP BY customer_id
  ),
  classified AS (
    SELECT *,
           CASE
             WHEN in_2025 = 0 AND in_2026 = 1 THEN 'new'
             WHEN in_2025 = 1 AND in_2026 = 0 THEN 'churned'
             ELSE 'retained'
           END AS customer_group
    FROM yearly
  )
  SELECT customer_group,
         COUNT(*) AS customers,
         SUM(rev_2025) AS revenue_2025,
         SUM(rev_2026) AS revenue_2026,
         SUM(rev_2026 - rev_2025) AS revenue_change
  FROM classified
  GROUP BY customer_group
  ORDER BY customer_group;
  ```

  **Expected result**

  | customer_group | customers | revenue_2025 | revenue_2026 | revenue_change |
  | --- | --- | --- | --- | --- |
  | churned | 1 | 80 | 0 | -80 |
  | new | 1 | 0 | 70 | 70 |
  | retained | 2 | 190 | 240 | 50 |

  **Explanation:** Presence is based on having an order in the year, not on revenue being positive, although this sample has no zero-revenue orders. Customer 5's 2024 order is outside the comparison and does not make them retained. The changes are retained +50, churned −80 and new +70, which sum to +40, matching 310 − 270. A category bridge answers which products changed; this bridge answers which customer groups changed. Works in PostgreSQL and MySQL 8.

<a id="sql-s33"></a>

- [ ] **S33** · [Join orders to the customer segment valid on the order date](https://github.com/faizanxmulla/sql-portfolio/blob/main/ankit-bansal-sql/complex-sql-questions-playlist/18-billing-charges.md) · Hard · SCD Type 2 point-in-time join

  **Question:** `customer_history(customer_id, segment, valid_from, valid_to)` stores Type 2 versions. `valid_to` is exclusive and null for the current version. `orders(order_id, customer_id, order_date, revenue)` contains orders. Attach the segment that was valid on each order date. If no version covers the order date, return `unknown`. Then summarise revenue by the segment at the time of the order.

  **Sample data**

  ```sql
  CREATE TABLE customer_history(customer_id INT, segment VARCHAR, valid_from DATE, valid_to DATE);
  CREATE TABLE orders(order_id INT, customer_id INT, order_date DATE, revenue INT);
  INSERT INTO customer_history VALUES
  (1,'new','2026-01-01','2026-02-01'),
  (1,'active','2026-02-01','2026-03-01'),
  (1,'vip','2026-03-01',NULL),
  (2,'new','2026-02-15',NULL);
  INSERT INTO orders VALUES
  (10,1,'2026-01-20',100),
  (11,1,'2026-02-01',80),
  (12,1,'2026-03-05',60),
  (13,2,'2026-02-01',40),
  (14,2,'2026-02-20',30);
  ```

  **Solution**

  ```sql
  WITH matched AS (
    SELECT o.order_id, o.customer_id, o.order_date, o.revenue,
           COALESCE(h.segment, 'unknown') AS segment_at_order
    FROM orders o
    LEFT JOIN customer_history h
      ON h.customer_id = o.customer_id
     AND o.order_date >= h.valid_from
     AND (o.order_date < h.valid_to OR h.valid_to IS NULL)
  )
  SELECT segment_at_order,
         COUNT(*) AS orders,
         SUM(revenue) AS revenue
  FROM matched
  GROUP BY segment_at_order
  ORDER BY segment_at_order;
  ```

  **Expected result**

  | segment_at_order | orders | revenue |
  | --- | --- | --- |
  | active | 1 | 80 |
  | new | 2 | 130 |
  | unknown | 1 | 40 |
  | vip | 1 | 60 |

  **Explanation:** Because `valid_to` is exclusive, the order on 1 February uses `active`, not `new`. Order 13 happened before customer 2's first version, so it is `unknown`. Joining only to the current version would label historical orders with today's segment and misstate segment performance. If history versions overlap, this join can duplicate orders, so check that each order matches at most one version. Works in PostgreSQL and MySQL 8.

<a id="sql-s34"></a>

- [ ] **S34** · [Flag daily revenue anomalies with a robust z-score](https://github.com/faizanxmulla/sql-portfolio/blob/main/projects/walmart-sales-analysis/README.md) · Hard · Anomaly flags, median, median absolute deviation

  **Question:** `daily_revenue(day, revenue)` has one row per day. For each day, compare revenue with the median of the previous 7 days, excluding the current day. Flag a day when the absolute difference from that median is more than 3 times the median absolute deviation of those previous 7 days, and the deviation is greater than zero. Do not flag days that have fewer than 7 previous days. Return the day, revenue, previous median, previous MAD, and a flag.

  **Sample data**

  ```sql
  CREATE TABLE daily_revenue(day DATE, revenue DECIMAL(10,2));
  INSERT INTO daily_revenue VALUES
  ('2026-04-01',100),('2026-04-02',102),('2026-04-03',98),('2026-04-04',101),
  ('2026-04-05',99),('2026-04-06',100),('2026-04-07',103),('2026-04-08',101),
  ('2026-04-09',160),('2026-04-10',100);
  ```

  **Solution**

  ```sql
  WITH history AS (
    SELECT d.day, d.revenue,
           PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY p.revenue) AS prev_median,
           COUNT(p.day) AS prev_days
    FROM daily_revenue d
    LEFT JOIN daily_revenue p
      ON p.day >= d.day - INTERVAL '7 days'
     AND p.day < d.day
    GROUP BY d.day, d.revenue
  ),
  deviations AS (
    SELECT h.day, h.revenue, h.prev_median, h.prev_days,
           PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY ABS(p.revenue - h.prev_median)) AS prev_mad
    FROM history h
    LEFT JOIN daily_revenue p
      ON p.day >= h.day - INTERVAL '7 days'
     AND p.day < h.day
    GROUP BY h.day, h.revenue, h.prev_median, h.prev_days
  )
  SELECT day, revenue,
         ROUND(CAST(prev_median AS DECIMAL(10,2)), 2) AS prev_median,
         ROUND(CAST(prev_mad AS DECIMAL(10,2)), 2) AS prev_mad,
         CASE
           WHEN prev_days < 7 OR prev_mad = 0 THEN 0
           WHEN ABS(revenue - prev_median) > 3 * prev_mad THEN 1
           ELSE 0
         END AS anomaly_flag
  FROM deviations
  ORDER BY day;
  ```

  **Expected result**

  | day | revenue | prev_median | prev_mad | anomaly_flag |
  | --- | --- | --- | --- | --- |
  | 2026-04-01 | 100.0 | NULL | NULL | 0 |
  | 2026-04-02 | 102.0 | 100.0 | 0.0 | 0 |
  | 2026-04-03 | 98.0 | 101.0 | 1.0 | 0 |
  | 2026-04-04 | 101.0 | 100.0 | 2.0 | 0 |
  | 2026-04-05 | 99.0 | 100.5 | 1.0 | 0 |
  | 2026-04-06 | 100.0 | 100.0 | 1.0 | 0 |
  | 2026-04-07 | 103.0 | 100.0 | 1.0 | 0 |
  | 2026-04-08 | 101.0 | 100.0 | 1.0 | 0 |
  | 2026-04-09 | 160.0 | 101.0 | 1.0 | 1 |
  | 2026-04-10 | 100.0 | 101.0 | 2.0 | 0 |

  **Explanation:** The median and MAD are less sensitive to one extreme day than the mean and standard deviation. The current day is excluded so a spike does not raise its own baseline. 9 April is far above the previous median and is flagged; 10 April returns to normal. Early days are not flagged because there is not enough history. DuckDB and PostgreSQL support ordered-set aggregates. MySQL 8 has no `PERCENTILE_CONT`, so compute the median with row numbers as in the percentile question in Section 8. A zero MAD means the previous week was constant, and the rule deliberately does not flag in that case.

### Credits for Section 10

- [faizanxmulla/sql-portfolio](https://github.com/faizanxmulla/sql-portfolio): MIT.
- [faizanxmulla/Fischer-Morrow-Market-Analytics](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics): GPL-3.0.
- [faizanxmulla/data-science-portfolio](https://github.com/faizanxmulla/data-science-portfolio): MIT.

The questions, sample data, solutions and explanations in this section were written independently for practice. Each question links to the material that inspired it.

---

## 11. Interview SQL Patterns from Practice Platforms

12 solved questions on interview patterns that Sections 1–10 do not already practise directly: conditional pivots, swapping values with CASE, percent rank and cumulative distribution, string aggregation, symmetric pairs, previous and next values, the NOT IN null trap, RANGE window frames, modes with ties, medians from frequencies, recursive hierarchies and full outer join reconciliation. The problems are paraphrased practice prompts inspired by sql-portfolio solutions for DataLemur, LeetCode, HackerRank and InterviewBit. Each solution and explanation is directly below its question. Difficulties are estimates for this section.

**Testing:** every solution below was run in DuckDB and PostgreSQL 17 against the sample data shown, and returned the expected result shown. Copy the sample data into a fresh database before running its solution. Dialect notes mention MySQL 8, which was not used for testing.

**Core path and stretch:** the 3 Easy and 6 Medium questions come first. The 3 Hard questions are grouped at the end of this section under [Stretch (optional, hard)](#stretch-optional-hard-2).

Related: [Section 10 business cases](#10-business-case-sql-and-query-performance) · [industry upskilling roadmap](https://github.com/yash9614/xlr__/blob/main/INDUSTRY-UPSKILLING-ROADMAP.md)

| Pattern | Questions |
| --- | --- |
| Conditional pivoting | [S41](#sql-s41) |
| Conditional updates | [S42](#sql-s42) |
| Window ranking | [S43](#sql-s43) |
| String aggregation | [S44](#sql-s44) |
| Self-joins | [S45](#sql-s45) |
| Window offsets | [S46](#sql-s46) |
| NULL handling | [S47](#sql-s47) |
| Window frames | [S48](#sql-s48) |
| Aggregation | [S49](#sql-s49) |
| Median | [S50](#sql-s50) |
| Recursive queries | [S51](#sql-s51) |
| Set comparison | [S52](#sql-s52) |

### Conditional pivoting

<a id="sql-s41"></a>

- [ ] **S41** · [Pivot occupation counts into columns](https://github.com/faizanxmulla/sql-portfolio/blob/main/hackerrank-solutions/02%20-%20Advanced%20Select/3-occupations.sql) · Medium · Conditional aggregation, pivot

  **Question:** staff(name, occupation) lists employees. Return one row per name position, with four columns: Doctor, Professor, Singer and Actor. Within each occupation, names are ordered alphabetically and placed from the first row downward. If an occupation has fewer names than another, fill the remaining cells with NULL.

  **Sample data**

  ```sql
  CREATE TABLE staff(name VARCHAR, occupation VARCHAR);
  INSERT INTO staff VALUES
  ('Asha','Doctor'),('Ben','Professor'),('Chen','Singer'),('Divya','Actor'),
  ('Esha','Doctor'),('Farah','Actor'),('Gita','Professor'),('Hari','Singer'),
  ('Ira','Doctor');
  ```

  **Solution**

  ```sql
  WITH numbered AS (
    SELECT name, occupation,
           ROW_NUMBER() OVER (PARTITION BY occupation ORDER BY name) AS rn
    FROM staff
  )
  SELECT
    MAX(name) FILTER (WHERE occupation = 'Doctor') AS doctor,
    MAX(name) FILTER (WHERE occupation = 'Professor') AS professor,
    MAX(name) FILTER (WHERE occupation = 'Singer') AS singer,
    MAX(name) FILTER (WHERE occupation = 'Actor') AS actor
  FROM numbered
  GROUP BY rn
  ORDER BY rn;
  ```

  **Expected result**

  | doctor | professor | singer | actor |
  | --- | --- | --- | --- |
  | Asha | Ben | Chen | Divya |
  | Esha | Gita | Hari | Farah |
  | Ira | NULL | NULL | NULL |

  **Explanation:** ROW_NUMBER gives each name a position within its occupation. Grouping by that position lines up the first names, then the second names, and so on. MAX ignores nulls, so each output column keeps the one name that belongs to that occupation and position. This is a paraphrase of a common pivot interview pattern, not a copy of the platform statement.

### Conditional updates

<a id="sql-s42"></a>

- [ ] **S42** · [Swap two status values without a temporary table](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/2%20-%20Medium/42-swapped-food-delivery.sql) · Easy · CASE update, value swap

  **Question:** employees(id, name, status) stores status as 'active' or 'inactive'. Write one UPDATE that changes every active row to inactive and every inactive row to active. Then return the table ordered by id.

  **Sample data**

  ```sql
  CREATE TABLE employees(id INT, name VARCHAR, status VARCHAR);
  INSERT INTO employees VALUES
  (1,'Asha','active'),(2,'Ben','inactive'),(3,'Chen','active'),(4,'Divya','inactive');
  ```

  **Solution**

  ```sql
  UPDATE employees
  SET status = CASE
    WHEN status = 'active' THEN 'inactive'
    WHEN status = 'inactive' THEN 'active'
    ELSE status
  END;

  SELECT id, name, status
  FROM employees
  ORDER BY id;
  ```

  **Expected result**

  | id | name | status |
  | --- | --- | --- |
  | 1 | Asha | inactive |
  | 2 | Ben | active |
  | 3 | Chen | inactive |
  | 4 | Divya | active |

  **Explanation:** A single CASE expression reads the old value and writes the opposite value, so no temporary column is needed. Rows with any other status are left unchanged by the ELSE branch. Run the UPDATE and the SELECT separately if your client shows only the last result.

### Window ranking

<a id="sql-s43"></a>

- [ ] **S43** · [Compare percent rank and cumulative distribution](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/2%20-%20Medium/40-top-three-salaries.sql) · Medium · PERCENT_RANK, CUME_DIST, ties

  **Question:** salaries(employee_id, department, salary) is given. For each employee, return the salary, PERCENT_RANK and CUME_DIST within the department, ordered by department and salary. Round both window results to 2 decimals. Explain how ties affect each function.

  **Sample data**

  ```sql
  CREATE TABLE salaries(employee_id INT, department VARCHAR, salary INT);
  INSERT INTO salaries VALUES
  (1,'Sales',100),(2,'Sales',200),(3,'Sales',200),(4,'Sales',400),
  (5,'Tech',150),(6,'Tech',150),(7,'Tech',300);
  ```

  **Solution**

  ```sql
  SELECT employee_id, department, salary,
         ROUND(CAST(PERCENT_RANK() OVER (PARTITION BY department ORDER BY salary) AS DECIMAL(10,4)), 2) AS percent_rank,
         ROUND(CAST(CUME_DIST() OVER (PARTITION BY department ORDER BY salary) AS DECIMAL(10,4)), 2) AS cume_dist
  FROM salaries
  ORDER BY department, salary, employee_id;
  ```

  **Expected result**

  | employee_id | department | salary | percent_rank | cume_dist |
  | --- | --- | --- | --- | --- |
  | 1 | Sales | 100 | 0.0 | 0.25 |
  | 2 | Sales | 200 | 0.33 | 0.75 |
  | 3 | Sales | 200 | 0.33 | 0.75 |
  | 4 | Sales | 400 | 1.0 | 1.0 |
  | 5 | Tech | 150 | 0.0 | 0.67 |
  | 6 | Tech | 150 | 0.0 | 0.67 |
  | 7 | Tech | 300 | 1.0 | 1.0 |

  **Explanation:** PERCENT_RANK is (rank - 1) / (rows - 1), so the lowest value is 0 and the highest is 1. CUME_DIST is the share of rows with a value less than or equal to the current value, so it ends at 1 but does not start at 0. Tied salaries share the same result. These functions are available in PostgreSQL and DuckDB. MySQL 8 supports both as well.

### String aggregation

<a id="sql-s44"></a>

- [ ] **S44** · [List products in each order as one string](https://github.com/faizanxmulla/sql-portfolio/blob/main/leetcode/easy/1625-group-sold-products-by-the-date/group-sold-products-by-the-date.sql) · Easy · STRING_AGG, ordered aggregation

  **Question:** order_items(order_id, product) has one row per product in an order. Return one row per order with the products joined alphabetically by a comma and space.

  **Sample data**

  ```sql
  CREATE TABLE order_items(order_id INT, product VARCHAR);
  INSERT INTO order_items VALUES
  (1,'Tea'),(1,'Cake'),(1,'Milk'),
  (2,'Bread'),
  (3,'Jam'),(3,'Butter');
  ```

  **Solution**

  ```sql
  SELECT order_id,
         STRING_AGG(product, ', ' ORDER BY product) AS products
  FROM order_items
  GROUP BY order_id
  ORDER BY order_id;
  ```

  **Expected result**

  | order_id | products |
  | --- | --- |
  | 1 | Cake, Milk, Tea |
  | 2 | Bread |
  | 3 | Butter, Jam |

  **Explanation:** STRING_AGG combines values within a group. The ORDER BY inside the aggregate makes the list stable. PostgreSQL and DuckDB support STRING_AGG. MySQL uses GROUP_CONCAT(product ORDER BY product SEPARATOR ', ').

### Self-joins

<a id="sql-s45"></a>

- [ ] **S45** · [Find symmetric pairs of coordinates](https://github.com/faizanxmulla/sql-portfolio/blob/main/hackerrank-solutions/05%20-%20Advanced%20Joins/3-symmetric-pairs.sql) · Medium · Self-join, symmetric pairs, duplicates

  **Question:** points(x, y) contains coordinate pairs, possibly repeated. A pair is symmetric when the reversed pair (y, x) also exists. Return each symmetric pair once, with the smaller coordinate first when the two values differ, ordered by the first value. Do not return both (a, b) and (b, a). Include a pair where x equals y only if it appears at least twice.

  **Sample data**

  ```sql
  CREATE TABLE points(x INT, y INT);
  INSERT INTO points VALUES
  (1,2),(2,1),(3,4),(4,3),(5,5),(5,5),(6,7),(8,8),(2,1);
  ```

  **Solution**

  ```sql
  WITH counted AS (
    SELECT x, y, COUNT(*) AS copies
    FROM points
    GROUP BY x, y
  )
  SELECT a.x, a.y
  FROM counted a
  JOIN counted b
    ON a.x = b.y
   AND a.y = b.x
  WHERE a.x < a.y
     OR (a.x = a.y AND a.copies >= 2)
  ORDER BY a.x, a.y;
  ```

  **Expected result**

  | x | y |
  | --- | --- |
  | 1 | 2 |
  | 3 | 4 |
  | 5 | 5 |

  **Explanation:** Joining the table to itself on swapped coordinates finds reversed pairs. Keeping only rows where x < y removes the mirrored duplicate. A pair such as (5, 5) is its own reverse, so it counts only when it appears at least twice. Grouping first also prevents repeated copies from multiplying the join.

### Window offsets

<a id="sql-s46"></a>

- [ ] **S46** · [Show the previous and next score for each student](https://github.com/faizanxmulla/sql-portfolio/blob/main/interviewbit-solutions/03%20-%20Aggregation/16-next-and-previous.sql) · Easy · LAG, LEAD, ordering

  **Question:** scores(student_id, student_name, score) is given. Order students by score and then student_id. Return each student with the previous score and the next score. Use NULL when there is no previous or next row.

  **Sample data**

  ```sql
  CREATE TABLE scores(student_id INT, student_name VARCHAR, score INT);
  INSERT INTO scores VALUES
  (1,'Asha',70),(2,'Ben',90),(3,'Chen',80),(4,'Divya',80),(5,'Esha',60);
  ```

  **Solution**

  ```sql
  SELECT student_id, student_name, score,
         LAG(score) OVER (ORDER BY score, student_id) AS previous_score,
         LEAD(score) OVER (ORDER BY score, student_id) AS next_score
  FROM scores
  ORDER BY score, student_id;
  ```

  **Expected result**

  | student_id | student_name | score | previous_score | next_score |
  | --- | --- | --- | --- | --- |
  | 5 | Esha | 60 | NULL | 70 |
  | 1 | Asha | 70 | 60 | 80 |
  | 3 | Chen | 80 | 70 | 80 |
  | 4 | Divya | 80 | 80 | 90 |
  | 2 | Ben | 90 | 80 | NULL |

  **Explanation:** LAG reads the previous row in the window order, and LEAD reads the next row. Adding student_id to the order makes ties deterministic. The first row has no previous score and the last row has no next score, so those results are NULL.

### NULL handling

<a id="sql-s47"></a>

- [ ] **S47** · [Find customers with no orders without falling into the NOT IN trap](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/1%20-%20Easy/03-page-with-no-likes.sql) · Medium · NOT EXISTS, NOT IN, NULL

  **Question:** customers(customer_id, name) and orders(order_id, customer_id) are given. One order has a NULL customer_id. Return customers who have no orders. Show that NOT IN returns no rows when the subquery contains NULL, while NOT EXISTS returns the correct customers.

  **Sample data**

  ```sql
  CREATE TABLE customers(customer_id INT, name VARCHAR);
  CREATE TABLE orders(order_id INT, customer_id INT);
  INSERT INTO customers VALUES (1,'Asha'),(2,'Ben'),(3,'Chen'),(4,'Divya');
  INSERT INTO orders VALUES (10,1),(11,2),(12,NULL);
  ```

  **Solution**

  ```sql
  SELECT c.customer_id, c.name
  FROM customers c
  WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
  )
  ORDER BY c.customer_id;
  ```

  **Expected result**

  | customer_id | name |
  | --- | --- |
  | 3 | Chen |
  | 4 | Divya |

  **Explanation:** NOT IN compares each customer with every value returned by the subquery. If any of those values is NULL, the comparison becomes unknown and the row is filtered out. In this sample, NOT IN returns no customers, even though Chen and Divya have no orders. NOT EXISTS only checks whether a matching order exists, so NULL order keys do not remove valid customers. The expected result is Chen and Divya.

### Aggregation

<a id="sql-s49"></a>

- [ ] **S49** · [Find the most frequent category and handle ties](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/2%20-%20Medium/13-alibaba-compressed-mode.sql) · Medium · Mode, ties, ranking

  **Question:** tickets(ticket_id, category) is given. Return every category whose count equals the highest category count. If two categories tie, return both, ordered by category.

  **Sample data**

  ```sql
  CREATE TABLE tickets(ticket_id INT, category VARCHAR);
  INSERT INTO tickets VALUES
  (1,'billing'),(2,'login'),(3,'billing'),(4,'login'),
  (5,'shipping'),(6,'billing'),(7,'login'),(8,'shipping');
  ```

  **Solution**

  ```sql
  WITH counts AS (
    SELECT category, COUNT(*) AS tickets
    FROM tickets
    GROUP BY category
  )
  SELECT category, tickets
  FROM counts
  WHERE tickets = (SELECT MAX(tickets) FROM counts)
  ORDER BY category;
  ```

  **Expected result**

  | category | tickets |
  | --- | --- |
  | billing | 3 |
  | login | 3 |

  **Explanation:** The mode is the most common value, but a dataset can have more than one mode. Filtering to the maximum count keeps every tied category. Returning only one row with LIMIT 1 would hide the tie. billing and login each appear 3 times.

### Set comparison

<a id="sql-s52"></a>

- [ ] **S52** · [Reconcile two extracts with a full outer join](https://github.com/faizanxmulla/sql-portfolio/blob/main/interviewbit-solutions/05%20-%20SQL%20Joins/5-neutral-reviewers.sql) · Medium · FULL OUTER JOIN, reconciliation, missing rows

  **Question:** source_orders(order_id, amount) and target_orders(order_id, amount) are two extracts. Return every order id, both amounts, and a status: matched, amount mismatch, missing in target, or missing in source.

  **Sample data**

  ```sql
  CREATE TABLE source_orders(order_id INT, amount INT);
  CREATE TABLE target_orders(order_id INT, amount INT);
  INSERT INTO source_orders VALUES (1,100),(2,80),(3,50),(4,40);
  INSERT INTO target_orders VALUES (1,100),(2,75),(4,40),(5,20);
  ```

  **Solution**

  ```sql
  SELECT COALESCE(s.order_id, t.order_id) AS order_id,
         s.amount AS source_amount,
         t.amount AS target_amount,
         CASE
           WHEN s.order_id IS NULL THEN 'missing in source'
           WHEN t.order_id IS NULL THEN 'missing in target'
           WHEN s.amount <> t.amount THEN 'amount mismatch'
           ELSE 'matched'
         END AS status
  FROM source_orders s
  FULL OUTER JOIN target_orders t ON t.order_id = s.order_id
  ORDER BY order_id;
  ```

  **Expected result**

  | order_id | source_amount | target_amount | status |
  | --- | --- | --- | --- |
  | 1 | 100 | 100 | matched |
  | 2 | 80 | 75 | amount mismatch |
  | 3 | 50 | NULL | missing in target |
  | 4 | 40 | 40 | matched |
  | 5 | NULL | 20 | missing in source |

  **Explanation:** A full outer join keeps rows that exist on only one side. COALESCE chooses the available order id. Order 2 has different amounts, order 3 is missing from the target, and order 5 is missing from the source. MySQL does not support FULL OUTER JOIN directly; use a left join unioned with a right join, or an equivalent anti-join pattern.

### Stretch (optional, hard)

These questions are labelled Hard. They stay available for later practice and are not part of the Easy/Medium core path. Each keeps its sample data, solution and explanation.

<a id="sql-s48"></a>

- [ ] **S48** · [Calculate a trailing three-day revenue total with RANGE](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/2%20-%20Medium/03-tweets-rolling-averages.sql) · Hard · RANGE BETWEEN, date window, missing days

  **Question:** daily_sales(sale_date, revenue) has one row per date that had sales. Some dates are missing. For each existing row, calculate revenue on that date plus revenue on the previous two calendar days, not the previous two rows. Return the date, revenue and trailing total.

  **Sample data**

  ```sql
  CREATE TABLE daily_sales(sale_date DATE, revenue INT);
  INSERT INTO daily_sales VALUES
  ('2026-01-01',10),
  ('2026-01-02',20),
  ('2026-01-04',40),
  ('2026-01-05',50),
  ('2026-01-07',70);
  ```

  **Solution**

  ```sql
  SELECT sale_date, revenue,
         SUM(revenue) OVER (
           ORDER BY sale_date
           RANGE BETWEEN INTERVAL '2 days' PRECEDING AND CURRENT ROW
         ) AS trailing_3_day_revenue
  FROM daily_sales
  ORDER BY sale_date;
  ```

  **Expected result**

  | sale_date | revenue | trailing_3_day_revenue |
  | --- | --- | --- |
  | 2026-01-01 | 10 | 10 |
  | 2026-01-02 | 20 | 30 |
  | 2026-01-04 | 40 | 60 |
  | 2026-01-05 | 50 | 90 |
  | 2026-01-07 | 70 | 120 |

  **Explanation:** ROWS BETWEEN 2 PRECEDING counts physical rows, so a missing date would pull in an older row. RANGE BETWEEN INTERVAL '2 days' PRECEDING uses the date value, so only rows within the previous two calendar days are included. On 4 January, the window includes 2 January and 4 January, but not 1 January. PostgreSQL supports interval RANGE frames. DuckDB also supports this form. MySQL 8 does not support RANGE frames with intervals in the same way.

<a id="sql-s50"></a>

- [ ] **S50** · [Calculate a median from value frequencies](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/3%20-%20Hard/04-median-search-freq.sql) · Hard · Weighted median, cumulative frequency

  **Question:** search_freq(searches, frequency) says how many users made a given number of searches. Calculate the median number of searches across users, counting each user once. If the total frequency is even, average the two middle values.

  **Sample data**

  ```sql
  CREATE TABLE search_freq(searches INT, frequency INT);
  INSERT INTO search_freq VALUES
  (1,2),(2,3),(3,1),(4,2);
  ```

  **Solution**

  ```sql
  WITH ordered AS (
    SELECT searches, frequency,
           SUM(frequency) OVER (ORDER BY searches) AS running_frequency,
           SUM(frequency) OVER () AS total_frequency
    FROM search_freq
  ),
  bounds AS (
    SELECT *,
           running_frequency - frequency + 1 AS start_pos
    FROM ordered
  )
  SELECT ROUND(AVG(searches), 2) AS median_searches
  FROM bounds
  WHERE start_pos <= CEIL(total_frequency / 2.0)
    AND running_frequency >= FLOOR(total_frequency / 2.0) + 1;
  ```

  **Expected result**

  | median_searches |
  | --- |
  | 2.0 |

  **Explanation:** The total frequency is 8, so the median is the average of the 4th and 5th ordered values. Expanding the frequencies with a running total identifies which search counts occupy those positions. The 4th value is 2 and the 5th value is 2, so the median is 2. The join back to search_freq recovers the frequency of each row. A simpler approach is to generate one row per user, but the cumulative method works without expanding large frequencies.

<a id="sql-s51"></a>

- [ ] **S51** · [List each employee with their management level](https://github.com/faizanxmulla/sql-portfolio/blob/main/datalemur-solutions/3%20-%20Hard/24-senior-managers-reportees.sql) · Hard · Recursive CTE, hierarchy levels

  **Question:** employees(employee_id, name, manager_id) is given. The top manager has a NULL manager_id. Return each employee, their manager and their level, where the top manager is level 1 and each reporting step adds 1.

  **Sample data**

  ```sql
  CREATE TABLE employees(employee_id INT, name VARCHAR, manager_id INT);
  INSERT INTO employees VALUES
  (1,'Asha',NULL),
  (2,'Ben',1),
  (3,'Chen',1),
  (4,'Divya',2),
  (5,'Esha',4);
  ```

  **Solution**

  ```sql
  WITH RECURSIVE chain AS (
    SELECT employee_id, name, manager_id, 1 AS level
    FROM employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.name, e.manager_id, c.level + 1
    FROM employees e
    JOIN chain c ON e.manager_id = c.employee_id
  )
  SELECT employee_id, name, manager_id, level
  FROM chain
  ORDER BY level, employee_id;
  ```

  **Expected result**

  | employee_id | name | manager_id | level |
  | --- | --- | --- | --- |
  | 1 | Asha | NULL | 1 |
  | 2 | Ben | 1 | 2 |
  | 3 | Chen | 1 | 2 |
  | 4 | Divya | 2 | 3 |
  | 5 | Esha | 4 | 4 |

  **Explanation:** The anchor selects the top manager. The recursive step joins employees to the managers already found and increases the level by one. The recursion stops when no more reports are found. This assumes there is one root and no cycles. PostgreSQL, DuckDB and MySQL 8 support recursive CTEs.

### Credits for Section 11

- [faizanxmulla/sql-portfolio](https://github.com/faizanxmulla/sql-portfolio): MIT.

The questions, sample data, solutions and explanations in this section were written independently for practice. Each question links to the solution file that inspired the pattern. Platform problem statements are not copied.



## 12. SQL Project Practice from sql-portfolio and Advanced SQL Puzzles

[faizanxmulla/sql-portfolio](https://github.com/faizanxmulla/sql-portfolio) (MIT) has five SQL projects. Three of them are already used elsewhere: the supermarket sales file and the restaurant ratings files are pandas dataset exercises in [Part 5 of the pandas tracker](pandas_tracker#part-5-dataset-practice-from-sql-portfolio-projects), the Spotify 2023 file is exercise D4 there, and the supermarket file is also a practice project in [xlr__](https://github.com/yash9614/xlr__/blob/main/practice_datasets.md). The two projects below were not covered yet. The briefs are written for this tracker; the project questions are linked, not copied. Data files are linked, not committed.

| # | Project | Data | Level | What it practises |
| --- | --- | --- | --- | --- |
| J1 | [Music store analysis](https://github.com/faizanxmulla/sql-portfolio/tree/main/projects/music-store-analysis) | [music store data.zip](https://github.com/faizanxmulla/sql-portfolio/blob/main/projects/music-store-analysis/dataset/music%20store%20data.zip): 11 CSV tables, including 614 invoices and 4,757 invoice lines, 2017–2020 | Easy–Medium | Multi-table joins, revenue reconciliation, top customers, genre popularity by country, employee hierarchy |
| J2 | [Vehicle accidents analysis](https://github.com/faizanxmulla/sql-portfolio/tree/main/projects/vehicle-accidents-analysis) | [accident.csv](https://github.com/faizanxmulla/sql-portfolio/blob/main/projects/vehicle-accidents-analysis/dataset/accident.csv) (80,532 accidents) and [vehicle.csv](https://github.com/faizanxmulla/sql-portfolio/blob/main/projects/vehicle-accidents-analysis/dataset/vehicle.csv) (257,845 vehicle rows) | Easy–Medium | Loading larger CSVs, one-to-many joins without double counting, rates rather than counts, missing values |

### Checklist

- [ ] **J1** · [Music store analysis](https://github.com/faizanxmulla/sql-portfolio/tree/main/projects/music-store-analysis) · Easy–Medium · Joins across invoices, customers, tracks, genres and employees · [questions](https://github.com/faizanxmulla/sql-portfolio/blob/main/projects/music-store-analysis/questions.md)
- [ ] **J2** · [Vehicle accidents analysis](https://github.com/faizanxmulla/sql-portfolio/tree/main/projects/vehicle-accidents-analysis) · Easy–Medium · Accident and vehicle tables, rates by condition · [questions](https://github.com/faizanxmulla/sql-portfolio/blob/main/projects/vehicle-accidents-analysis/questions.md)

### J1 brief: music store

1. Load the CSVs into PostgreSQL. The zip also contains album2.csv, a second copy of the album table with 347 rows; load only one album table.
2. Reconcile revenue: the sum of invoice line unit price × quantity and the sum of invoice totals are both 4,709.43. If your join changes either number, the join changed the grain.
3. Answer the project's easy and moderate questions: invoices by country, the city with the highest customer spend, and tracks longer than the average track.
4. For the advanced questions, find the most popular genre in each country and the top-spending customer in each country. Use a ranking window and decide how to handle ties.
5. Use the employee table's reports_to column to list each employee with their manager.

Done when the revenue reconciliation matches, every query states its grain, and ties in the ranking questions are handled explicitly.

### J2 brief: vehicle accidents

1. Load both CSVs. AccidentIndex is unique in accident.csv. Every vehicle row matches an accident, and every accident has at least one vehicle row.
2. Count accidents by urban and rural area: 58,533 urban and 21,999 rural. Then compute the share of serious or fatal accidents within each area, because raw counts mostly reflect exposure.
3. Join vehicles to accidents and count accidents, not vehicle rows, when reporting by vehicle type. Check the row count after the join: it should be 257,845, one row per vehicle.
4. AgeVehicle is missing on 81,770 of 257,845 vehicle rows, and the largest recorded age is 105. Report how you treat missing and implausible ages before averaging.
5. Compare severity by weather and light conditions as rates within each condition.

Done when accident counts are not inflated by the vehicle join, missing ages are reported, and each finding is a rate with its denominator.

### Advanced SQL Puzzles (fork, linked to the original)

By Scott Peters, [smpetersgithub/AdvancedSQLPuzzles](https://github.com/smpetersgithub/AdvancedSQLPuzzles) (no license declared, so only puzzle names are linked). The fork is [faizanxmulla/advanced-sql-puzzles](https://github.com/faizanxmulla/advanced-sql-puzzles). The collection does not label difficulty; the levels below are estimates, and harder puzzles such as permutations and recursion are left out.

- [ ] **Puzzle 13** · [Inventory Tracking](https://github.com/smpetersgithub/AdvancedSQLPuzzles/blob/master/Advanced%20SQL%20Puzzles/Advanced%20SQL%20Puzzles%20Markdown.md#puzzle-13---inventory-tracking) · Medium · Running balance · running sum of movements
- [ ] **Puzzle 26** · [Previous Year's Sales](https://github.com/smpetersgithub/AdvancedSQLPuzzles/blob/master/Advanced%20SQL%20Puzzles/Advanced%20SQL%20Puzzles%20Markdown.md#puzzle-26---previous-years-sales) · Medium · Year-over-year comparison · `LAG` or a self-join on year
- [ ] **Puzzle 27** · [Delete the Duplicates](https://github.com/smpetersgithub/AdvancedSQLPuzzles/blob/master/Advanced%20SQL%20Puzzles/Advanced%20SQL%20Puzzles%20Markdown.md#puzzle-27---delete-the-duplicates) · Easy · Deduplication · `ROW_NUMBER` per key, keep one row
- [ ] **Puzzle 28** · [Fill the Gaps](https://github.com/smpetersgithub/AdvancedSQLPuzzles/blob/master/Advanced%20SQL%20Puzzles/Advanced%20SQL%20Puzzles%20Markdown.md#puzzle-28---fill-the-gaps) · Medium · Forward fill missing values · last non-null value with a window
- [ ] **Puzzle 31** · [Second Highest](https://github.com/smpetersgithub/AdvancedSQLPuzzles/blob/master/Advanced%20SQL%20Puzzles/Advanced%20SQL%20Puzzles%20Markdown.md#puzzle-31---second-highest) · Easy · Nth distinct value · `DENSE_RANK`
- [ ] **Puzzle 43** · [Unbounded Preceding](https://github.com/smpetersgithub/AdvancedSQLPuzzles/blob/master/Advanced%20SQL%20Puzzles/Advanced%20SQL%20Puzzles%20Markdown.md#puzzle-43---unbounded-preceding) · Medium · Running totals · window frame
- [ ] **Puzzle 48** · [Consecutive Sales](https://github.com/smpetersgithub/AdvancedSQLPuzzles/blob/master/Advanced%20SQL%20Puzzles/Advanced%20SQL%20Puzzles%20Markdown.md#puzzle-48---consecutive-sales) · Medium · Consecutive periods · gaps and islands


**Industry priorities:** see the [industry upskilling roadmap](https://github.com/yash9614/xlr__/blob/main/INDUSTRY-UPSKILLING-ROADMAP.md).
