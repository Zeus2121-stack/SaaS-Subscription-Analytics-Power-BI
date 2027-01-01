# Lumora SaaS Subscription Report

**Mission:** To help the leadership team of a subscription software company decide whether its revenue growth is healthy and what could put it at risk, by using Power BI to track revenue, retention, and the cost of winning new customers.

*Self-directed portfolio project. Lumora is a fictional company and all figures are fictional.*

**View it without Power BI:** [Report as a PDF](Lumora_Subscription_Report%20-%20PDF.pdf) | [Dataset preview PDF](Lumora_SaaS_Data_Preview.pdf)

## The question

Lumora's monthly recurring revenue (MRR) has grown every month. Is that growth healthy, and what could put it at risk?

The report is designed for a leadership team that needs revenue, retention, and acquisition cost in one place.

## The data

Six tables covering January 2024 to June 2025, in `Lumora_SaaS_Data.xlsx`:

| Table | What it holds |
|---|---|
| customers | 1,000 customers with plan, region, industry, company size, acquisition channel, and churn details |
| subscriptions | One subscription per customer |
| revenue | Monthly MRR ledger, with New, Expansion, Contraction, and Churn movements |
| usage | Monthly seats, active users, logins, features used, and support tickets |
| marketing_spend | Monthly spend, leads, and new customers by channel |
| plan_targets | Illustrative MRR, churn, and LTV:CAC targets by plan |

The workbook also includes a README sheet with a data dictionary and the DAX measure definitions.

**Source:** adapted from "SaaS Business Metrics: Customers, Plans & Revenue" by Hala Alotaibi (Kaggle, CC0), with fictional data added.

## What I built

An interactive Power BI report (`Lumora_Subscription_Report.pbix`) with seven pages:

- **Exec Dashboard:** ARR, 12-month net revenue retention, LTV:CAC, churn, an MRR movement waterfall, MRR by industry, and the highest and lowest cost acquisition channels
- **Product Detail:** gauges against plan targets, monthly active users, anomaly detection, and revenue after marketing spend
- **Customer Detail:** MRR by plan and acquisition channel, ARPA, and a customer table
- **Map:** current MRR by country
- **Decomposition Trees:** explore churn by channel, plan, company size, and churn reason
- **Key Influencers:** which customer traits most influence churn
- **About This Report:** the question, findings, recommendations, and metric definitions

The data model uses a date table, inactive relationships with `USERELATIONSHIP` for signups and churn, and DAX measures for MRR, net revenue retention, churn, CAC, LTV, and LTV:CAC.

## Key findings

1. **Growth is strong.** MRR rose from $73.1K in June 2024 to $207.6K in June 2025, which is 83% of the illustrative $250K target.
2. **New customers drive the growth.** They added $237.3K of MRR. Upgrades added $22.2K, while churn and downgrades removed $52.0K.
3. **Churn jumped.** Monthly churn rose from 0.9% in February 2025 to 4.1% in June 2025.
4. **Customer value is slipping.** Three-month LTV:CAC was 3.9x in June 2025, still above the 3x target but well below the 8.8x lifetime figure.
5. **New customers leave fastest.** Since March 2025, customers in their first three months churned at 6.3% a month, against 2.6% for longer-standing ones.
6. **Acquisition cost varies widely by channel.** Outbound Sales customers pay about twice as much as Organic Search customers, but cost six times as much to win ($4,003 vs $669).

## Recommendations

- **Improve the first 90 days.** Focus onboarding on the period when churn is highest.
- **Act on low seat use.** Low usage is the most common churn reason (41 of 168 churned customers). Contact accounts when seat use starts to drop.
- **Grow existing accounts.** Upgrades replaced only 43% of the MRR lost to churn and downgrades.
- **Review Outbound Sales spend.** It is the most expensive channel to win customers from.

## Limitations

- **Illustrative targets.** MRR, churn, and LTV:CAC targets were set for this project.
- **Marketing is the only cost.** There is no gross margin in the data, so LTV and revenue after marketing spend are overstated.
- **June 2025 timing.** Seven customers joined and cancelled in June. They were billed that month, so they still count as active.
- **Usage and churn.** The sample data was built so that usage falls before customers leave. It shows the method, not a proven cause.

## Files

| File | Description |
|---|---|
| `Lumora_Subscription_Report.pbix` | The Power BI report. Open it with the free Power BI Desktop. |
| [`Lumora_Subscription_Report - PDF.pdf`](Lumora_Subscription_Report%20-%20PDF.pdf) | The report exported to PDF. The map page does not render in the export, so open the `.pbix` to see it. |
| `Lumora_SaaS_Data.xlsx` | The dataset, with a README sheet and DAX measure reference. |
| [`Lumora_SaaS_Data_Preview.pdf`](Lumora_SaaS_Data_Preview.pdf) | A preview of the dataset: table overview, data dictionary, and sample rows. |
| [Certificate PDF](Martinez%20%2C%20Jesus%20-%20Power%20BI%20for%20Business%20Intelligence.pdf) | Microsoft Power BI Desktop for Business Intelligence (Udemy, Maven Analytics), completed May 21, 2024. |

## Screenshots

**Exec Dashboard**

![Exec Dashboard](screenshots/exec-dashboard.png)

**Product Detail**

![Product Detail](screenshots/product-detail.png)

**Customer Detail**

![Customer Detail](screenshots/customer-detail.png)

**Decomposition Tree: why customers churn**

![Decomposition Tree](screenshots/decomposition-tree.png)
