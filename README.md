# Logistics Operations (Trucking Operations) Analysis
**Author:** Sohely Das | The Manhattan Project

## Problem statement
Analyze a 14-table simulated trucking database, focusing on cost, route contribution, fuel, maintenance, driver experience, service and seasonal operations.

## Workflow
Validate keys, aggregate transactions at correct grains, construct trip-level proxies, analyze univariate, bivariate, multivariate and temporal relationships, test aggregate associations and propose operational improvements.

## Actual findings
- 14 tables, 549,706 total rows; 85,410 completed trips, 120 trucks, 150 drivers, 58 routes, 200 customers.
- Reported load revenue USD 262,525,800.29; median USD 2,827.98.
- Estimated consumed fuel cost USD 73,888,556.97; recorded maintenance USD 5,730,573.28.
- Partial contribution on 83,738 cost-covered trips USD 180,592,818.82; revenue-weighted partial margin 70.18% (not net profit or complete TCO).
- On-time final delivery flag rate 44.61%; fleet distance/consumed fuel MPG 6.45.
- Highest observed partial-margin lane: Philadelphia, PA → New York, NY (76.36%); highest on-time lane: Houston, TX → Portland, OR.
- Highest revenue per load customer ID: CUST00070; busiest dispatch month: 2022-08.
- 170 recorded safety incidents; 168 assignment-consistent incidents included in driver exposure summaries.
- 7,774 fuel records have inconsistent truck or driver attribution; 11,492 trips lack consistent linked purchases.
- 151 nonpositive preventive odometer increments prevent reliable distance-based interval interpretation.

## Hypothesis tests
- Tenure vs MPG: rho = 0.117, Holm p = 1; not significant at 5%.
- Customer detention vs contribution margin: rho = 0.068, Holm p = 1; not significant at 5%.
- Credit terms vs revenue/load: rho = 0.059, Holm p = 1; not significant at 5%.
- Truck age vs downtime: rho = 0.030, Holm p = 1; not significant at 5%.
- Truck age vs maintenance cost/mile: rho = -0.003, Holm p = 1; not significant at 5%.
- Tenure vs on-time delivery: rho = -0.002, Holm p = 1; not significant at 5%.

## Recommendations
1. Audit lane cost and service trade-offs starting with high-volume lanes; supplement the partial margin with wages, depreciation, tolls, overheads and reconciled fuel charges before actual pricing decisions.
2. Pilot maintenance scheduling using preventive intervals, usage and measured breakdown outcomes; repair odometer histories and include asset downtime and full ownership costs.
3. Review high-detention facilities and contract terms with matched distance and freight profiles. Measure payment outcomes separately from contractual credit terms.
4. Use exposure-adjusted safety trends to guide fleet-wide training and equipment review, not punitive individual employment decisions; reconcile inconsistent assignments.
5. Use monthly demand, utilization and fuel trends in capacity planning; collect weather, shipment risk, and full calendar coverage to evaluate seasonal mechanisms.
6. Audit privacy and publishing permissions for source driver, vehicle and fuel card identifiers before sharing the database publicly.

## Limitations
The provided database is a simulation; reported comparisons are not real carrier performance. Wages, depreciation, acquisition price, route risk severity, weather, payment history and voluntary turnover reasons are not supplied. Exact net margins, complete TCO, optimal preventive intervals, and turnover predictions cannot be established. Purchase gallons do not equal trip consumption. Some assignment keys are missing or disagree and some trips lack linked purchases; unknown-truck rows are omitted from contribution calculations; estimated consumption cost uses fleet month pricing. Source revenue inclusions are undocumented. Reported utilization monthly summaries may have different coverage than trip facts; they are not added to trip totals. Statistical conclusions are observational, not causal.

## Reproduce
Open Trucking_Operations_EDA.ipynb in Google Colab, upload all 14 source CSVs, and choose Runtime > Run all. Database schema is included. Outputs regenerate automatically. Dependencies: pandas, numpy, scipy, matplotlib, seaborn.
