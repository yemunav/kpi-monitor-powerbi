# KPI Monitor: Data Quality and Business Performance Dashboard

**Independent client-style case study on public, anonymised data.** This is a portfolio project. It is not work done for an employer.

**Tools:** Excel, Power Query, Power BI (DAX)
**Data:** Brazilian E-Commerce Public Dataset by Olist (Kaggle). Licence: [add the licence name from the Kaggle dataset page]

## Client brief (fictional)

An online marketplace wants a monthly report it can trust. The team needs to know how the business is performing, whether deliveries are hurting customer satisfaction, and whether the data behind the numbers is reliable. Anything unusual should be flagged for investigation.

## What I built

- **Executive Summary page:** six KPI cards, monthly revenue trend, top 10 product categories, revenue by state, year and state slicers, and a KPI watch table that compares the latest month with the average of the three months before it.
- **Data Health page:** five data quality rules, each showing the number of failing rows and a Pass or Check status.
- **Excel control workbook (`KPI_Controls.xlsx`):** KPI definitions, alert thresholds, data quality rules, a validation sheet, a data quality log, assumptions, a version log and a refresh checklist.

## KPIs (January 2017 to August 2018, delivered orders)

| KPI | Value |
|---|---|
| Revenue (BRL, item price, excluding freight) | 13.18M |
| Delivered orders | 96,211 |
| Average order value | 137.00 |
| Late delivery % | 8.13% |
| Average delivery days | 12.54 |
| Average review score | 4.09 |

## Key findings

1. **Revenue grew strongly.** Monthly revenue rose from about BRL 112K in January 2017 to about BRL 839K in August 2018, with a peak of about BRL 988K in November 2017.
2. **Sales are concentrated by region.** São Paulo (SP) generates 38.4% of revenue. SP, Rio de Janeiro (RJ) and Minas Gerais (MG) together generate 63.4%.
3. **A few categories lead.** The top 5 product categories bring in 39.9% of revenue and the top 10 bring in 62.5%. The largest is health_beauty at about BRL 1.23M.
4. **Late deliveries go with much lower ratings.** Reviews for late orders average 2.57 stars, against 4.29 for on-time orders. This shows an association. It does not prove that lateness is the only cause.
5. **Delivery performance varies by month.** The share of late deliveries peaked at 21.4% in March 2018 and 16.0% in February 2018, and was 14.3% in November 2017.
6. **The latest month needs a look.** In August 2018, 10.4% of deliveries were late, against 4.8% over the previous three months (a rise of 115.8%). The prior months were unusually good, so the rise comes from a low starting point, and it is still below the early-2018 peaks. Revenue was 6.9% below the prior three-month average. Average delivery time was 22.1% shorter.

## Recommendations

- Add delivery capacity and monitoring before known busy periods (November and February to March), because those months had the most late deliveries.
- Investigate the cause of the August 2018 rise in late deliveries, by state and by seller, before it becomes a trend.
- Reduce dependence on three states by testing marketing in other regions.
- Review the top categories for stock and delivery readiness, since they carry most of the revenue.

## Data quality

| Rule | Result |
|---|---|
| DQ01 Order IDs are unique | Pass |
| DQ03 Delivered orders have a delivery date | Check: 8 orders |
| DQ04 Delivery date is not before purchase date | Pass |
| DQ06 Delivered orders have at least one item | Pass |
| DQ08 Review scores are between 1 and 5 | Pass |

Other issues found and recorded in the data quality log (`DQ_Log` sheet):
- 345 reviews belong to orders outside the reporting window and were removed.
- 244 orders in the window have payments that differ from item price plus freight by more than 1.00. Revenue uses item price, so it is not affected.
- 789 review IDs appear more than once (814 extra rows). Average review score is calculated per review row.

## Validation

Revenue, order count, average order value, late delivery %, average delivery days and average review score were checked against totals calculated from the raw CSV files. Raw-file and Power BI totals for items, payments, reviews and customers are recorded on the `Validation` sheet.

## Key assumptions

- Reporting window: 1 January 2017 to 31 August 2018. The earliest and latest months of the dataset are sparse or incomplete.
- Revenue and order counts use delivered orders only. Freight is excluded.
- Delivery KPIs use delivered orders that have a delivery date.
- The KPI watch table compares the latest month with the average of the previous three months. A flag means "look closer", not "something is wrong".

The full list is on the `Assumptions` sheet.

## How to refresh

1. Save the new CSV files in `raw_data` and click Refresh in Power BI.
2. Check the Data Health page.
3. Fill in the `Validation` sheet and confirm every row passes.
4. Read the KPI watch table and write a note on each flag.
5. Record new issues in `DQ_Log` and update `Version_Log`.

## Limitations

- The data is a historical public sample, so the KPI watch table is demonstrated on past data.
- Thresholds in the watch table are fixed values written into the DAX measure.
- The dataset ends in 2018, so findings describe that period.

## Files

-  Power BI report: [download KPI_Monitor.pbix]([paste your link here](https://drive.google.com/file/d/1_VM1gppacyyE0Mpmyd8JkcTglTfTMKi3/view?usp=sharing))
- `KPI_Controls.xlsx`: the control workbook
- `raw_data/`: the original CSV files from Kaggle (follow the dataset licence when sharing)
- Screenshots: [add screenshots of both report pages]
