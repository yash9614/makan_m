# SQL Question Tracker: StrataScratch and LeetCode

This file combines the two StrataScratch SQL practice trackers, **Employee & Department** and **Customer, Orders & Product**, and adds a separate **LeetCode** section of interview-style SQL problems. Each question links to its page on StrataScratch or LeetCode.

**How to use:** open a question from its link, solve it on StrataScratch or LeetCode, then tick its box by changing `- [ ]` to `- [x]`. Each line shows the question ID, the linked title, the difficulty, the skill it practises, and the company that asked it (where the tracker recorded one). Questions are grouped by difficulty. The "Added practice questions" subsections hold extra questions that weren't on the original trackers. LeetCode problems marked **(Premium)** need a LeetCode Premium subscription.

Lines ending in *(from practice board)* are questions from the daily Kanban practice board: either newly added, or already in this file and tagged. Section 4 holds the board's StrataScratch questions that don't fit the two table groups above. Only Easy and simple Medium questions from the board were added.

## Progress summary

| Section | From original tracker | Added | Total | Easy | Medium | Hard | Unconfirmed | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| StrataScratch: Employee & Department | 36 | 8 | 44 | 8 | 13 | 18 | 5 | 0 / 44 |
| StrataScratch: Customer, Orders & Product | 31 | 8 | 39 | 7 | 18 | 14 | 0 | 0 / 39 |
| **StrataScratch subtotal** | 67 | 18 | 85 | 16 | 32 | 32 | 5 | 0 / 85 |
| StrataScratch: Other questions from the practice board | — | 2 | 2 | 1 | 1 | 0 | 0 | 0 / 2 |
| LeetCode | — | — | 35 | 8 | 21 | 6 | 0 | 0 / 35 |
| **Grand total** | 67 | 18 | 120 | 24 | 53 | 38 | 5 | 0 / 120 |

Difficulty labels are the ones from the original trackers. The five Employee & Department questions marked *Unconfirmed* were left unlabelled there because StrataScratch's label couldn't be verified at the time. Difficulties for the added questions are the labels shown on their StrataScratch pages (checked 24 Dec 2026).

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
