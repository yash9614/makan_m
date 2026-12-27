# SQL Question Tracker: StrataScratch and LeetCode

This file combines the two StrataScratch SQL practice trackers, **Employee & Department** and **Customer, Orders & Product**, and adds a separate **LeetCode** section of interview-style SQL problems. Each question links to its page on StrataScratch or LeetCode. [Section 5](#5-level-up-sql-questions-industry--interview-step-up) adds **level-up** Medium questions from StrataScratch and DataLemur, and [Section 6](#6-sql--excel-xlr__-bridge-how-both-work-together-in-industry) and [Section 7](#7-core-interlinked-industrial-concepts-sql--excel--analytics-delivery) link this tracker to the Excel module in [yash9614/xlr__](https://github.com/yash9614/xlr__) and cover the industrial concepts that connect SQL, Excel and analytics delivery.

**How to use:** open a question from its link, solve it on StrataScratch or LeetCode, then tick its box by changing `- [ ]` to `- [x]`. Level-up questions in Section 5 work the same way on StrataScratch or DataLemur. Each line shows the question ID, the linked title, the difficulty, the skill it practises, and the company that asked it (where the tracker recorded one). Questions are grouped by difficulty. The "Added practice questions" subsections hold extra questions that weren't on the original trackers. LeetCode problems marked **(Premium)** need a LeetCode Premium subscription.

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
| **Grand total** | 67 | 18 | 150 | 24 | 83 | 38 | 5 | 0 / 150 |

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
