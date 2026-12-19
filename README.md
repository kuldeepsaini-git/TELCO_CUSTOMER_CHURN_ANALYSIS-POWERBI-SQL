# Telco Customer Churn Dashboard using Power BI

> An interactive 3-page Power BI dashboard that explores \*\*why 26.5% of telecom customers churn\*\*, which segments carry the most revenue risk, and where the business should act first.

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi\&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-0FA3B1)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-12355B)
![Dataset](https://img.shields.io/badge/Data-Kaggle-20BEFF?logo=kaggle\&logoColor=white)

\---

## Table of Contents

1. [Project Summary](#project-summary)
2. [Overview](#overview)
3. [Problem Statement](#problem-statement)
4. [Dataset](#dataset)
5. [Tools and Technologies](#tools-and-technologies)
6. [Data Preparation (Power Query)](#data-preparation-power-query)
7. [Data Model: Calculated Columns and DAX Measures](#data-model-calculated-columns-and-dax-measures)
8. [Dashboard Pages](#dashboard-pages)
9. [Key Insights and Trends](#key-insights-and-trends)
10. [Business Decisions and Recommendations](#business-decisions-and-recommendations)
11. [About the Presentation (PPT)](#about-the-presentation-ppt)
12. [Project Structure](#project-structure)
13. [How to Open and Use the Dashboard](#how-to-open-and-use-the-dashboard)
14. [Conclusion](#conclusion)
15. [Related Project](#related-project)
16. [Author and Contact](#author-and-contact)

\---

## Project Summary

A Power BI dashboard on 7,043 telecom customers that lets anyone filter by demographics and services to see where churn is concentrated, how much revenue it affects, and which customer groups to target for retention.

## Overview

Customer churn is one of the most expensive problems for subscription businesses. This project turns the Kaggle **Telco Customer Churn** dataset into an interactive dashboard with:

* 3 report pages: **Home**, **Revenue** and **Subscriptions**
* 9 DAX measures and 3 calculated columns
* Slicers for gender, partner, dependents, senior citizen, churn status and each subscribed service
* Page navigation buttons ("Back to Home", "Revenue Charts", "Subscription Charts")

The dashboard is the visual companion to my SQL analysis of the same dataset (see [Related Project](https://github.com/kuldeepsaini-git/TELCO_CUSTOMER_CHURN_ANALYSIS-SQL)).

## Problem Statement

The company is losing roughly one in four customers. Management needs to know:

* How many customers and how much revenue are affected by churn?
* Which contracts, services, payment methods and customer groups churn the most?
* How does churn change as customers stay longer, or subscribe to more services?
* Where should the retention team focus first?

## Dataset

**Source:** [Telco Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (file: `WA\_Fn-UseC\_-Telco-Customer-Churn.csv`)

|Item|Detail|
|-|-|
|Rows|7,043 customers|
|Original columns|21|
|Calculated columns added|3|
|Churned / retained|1,869 / 5,174|

|Group|Columns|
|-|-|
|Demographics|`gender`, `SeniorCitizen`, `Partner`, `Dependents`|
|Account|`tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`|
|Services|`PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`|
|Charges|`MonthlyCharges`, `TotalCharges`|
|Target|`Churn` (Yes / No)|

## Tools and Technologies

|Tool|Purpose|
|-|-|
|**Power BI Desktop**|Data modelling and dashboard design|
|**Power Query**|Data loading and cleaning|
|**DAX**|Measures and calculated columns|
|**Kaggle**|Dataset source|
|**Microsoft PowerPoint**|Presenting insights and decisions|

## Data Preparation (Power Query)

The data is loaded from the CSV and cleaned in Power Query:

1. Load the CSV and promote the first row to headers.
2. Set correct data types (text, whole number, decimal).
3. Replace the blank `TotalCharges` values (11 customers with tenure 0) with `0`.
4. Sort rows by `TotalCharges`.

## Data Model: Calculated Columns and DAX Measures

**Calculated columns**

|Column|Logic|
|-|-|
|`tenure round`|Groups tenure into 10-month bands: 0-10, 10-20, ... 60-70, and above 70|
|`SeniorCitizen\_Label`|Converts the 1 / 0 flag into Yes / No for readable slicers|
|`subscription\_counts`|Counts how many services a customer has (phone, multiple lines, internet, security, backup, protection, support, streaming TV, streaming movies)|

**DAX measures**

|Measure|Purpose|
|-|-|
|`Count of customerId`|Total customers|
|`churn customers count`|Customers where Churn = "Yes"|
|`Nochurn customers count`|Customers where Churn = "No"|
|`avg\_monthly\_charge`|Average monthly charge|
|`customer\_count > avg monthly charge`|Customers paying more than the average monthly charge|
|`% Churn by contract`|Share by contract within the current selection|
|`% Churn by internetService`|Share by internet service within the current selection|
|`% totalCharge by subscription\_count`|Revenue share by number of services|
|`% customer\_count by subscription\_count`|Customer share by number of services|

## Dashboard Pages

|Page|What it shows|
|-|-|
|**Home**|KPI cards (total customers, churned customers, total charges), churn vs no-churn pie chart, customers by internet service and contract, a funnel of revenue by tenure band, and navigation buttons|
|**Revenue**|Monthly and total charges by contract, revenue share by internet service and contract, revenue by payment method, top 10 customers by revenue, customers above the average monthly charge|
|**Subscriptions**|Churn count and % by number of services, revenue by number of services, revenue by tenure band, and slicers for every individual service|

![Home Page](screenshots/home.png)
![Revenue Page](screenshots/revenue.png)
![Subscriptions Page](screenshots/subscriptions.png)


## Key Insights and Trends

All figures below come from the dashboard's data (7,043 customers, 16.06M lifetime revenue).

**Headline numbers**

* Overall churn is **26.5%** (1,869 customers). Churned customers hold **2.86M (17.8%)** of lifetime revenue.
* The average monthly charge is **64.76**, and 3,923 customers pay above that average.

**Trend 1: churn falls as tenure grows**

| Tenure (months)|0-10|10-20|20-30|30-40|40-50|50-60|60-70|70+|
|-|-|-|-|-|-|-|-|-|
|Churn rate|49.14%|31.17%|22.80%|21.86%|17.64%|13.61%|9.26%|2.26%|

Customers with 60+ months of tenure contribute **45.4% of total revenue**, while the first 10 months contribute only 2.9%.

**Trend 2: churn vs number of services**

* Churn peaks at **44.92%** for customers with 3 services and drops to **5.29%** for customers with 9 services.

**Contract and internet service**

* Month-to-month churn is **42.71%**, one-year **11.27%**, two-year **2.83%**.
* Fiber optic churns the most in every contract type. Month-to-month Fiber customers (2,128) churn at **54.61%** and hold **4.19M** in revenue.
* Fiber optic generates **61.8%** of revenue but has **41.9%** churn.

**Payment and billing**

* Electronic-check payers churn at **45.29%**, against 15.24% (credit card auto) and 16.71% (bank transfer auto).
* Paperless billing customers churn at 33.57% vs 16.33% for paper billing.

**Customer profile**

* Senior citizens churn at **41.68%** (vs 23.61%).
* Customers without dependents churn at 31.28% (vs 15.45%), and without a partner at 32.96% (vs 19.66%).
* Gender has no real effect (26.92% female vs 26.16% male).

**Add-on services**

* Customers without Online Security churn at 41.77% (14.61% with it). Without Tech Support, 41.64% (15.17% with it).

**Top customers**

* 9 of the top 10 customers by lifetime revenue are on two-year contracts. The single highest-revenue customer (a one-year contract, 8,684.80) churned.

## Business Decisions and Recommendations

|Insight|Decision|
|-|-|
|Month-to-month Fiber customers are the biggest revenue risk (54.61% churn, 4.19M)|Offer discounts or perks for moving to 1-2 year contracts|
|Half of new customers leave in the first 10 months|Build onboarding and early check-in programmes|
|Security and tech support cut churn by about 27 points|Bundle these add-ons into plans, especially for customers with only 2-4 services|
|Electronic-check payers churn 3x more than auto-pay customers|Reward customers for switching to automatic card or bank payments|
|Senior citizens and customers without family ties churn more|Create targeted support and loyalty offers for these groups|

## About the Presentation (PPT)

The `presentation/` folder contains two decks:

* **PPT1\_PowerBI\_Insights.pptx**: 12 slides covering the dashboard, key trends, insights and decisions from the Power BI project.
* **PPT2\_SQL\_and\_PowerBI\_Combined.pptx**: 10 slides combining the SQL and Power BI findings, showing where the two tools agree and what each one added.

## Project Structure

```
telco-churn-power-bi/
├── README.md
├── dashboard/
│   └── churn\_bi.pbix
├── data/                  <- Kaggle CSV (or link)
├── screenshots/           <- dashboard page images
└── presentation/
    ├── PPT1\_PowerBI\_Insights.pptx
    └── PPT2\_SQL\_and\_PowerBI\_Combined.pptx
```

## How to Open and Use the Dashboard

**Prerequisites:** Power BI Desktop (free, Windows).

1. Download `churn\_bi.pbix` and the Kaggle CSV.
2. Open the `.pbix` file in Power BI Desktop.
3. The file points to a CSV on the original author's computer. If you see a data-source error, go to **Home > Transform data > Data source settings > Change Source** and select your downloaded `WA\_Fn-UseC\_-Telco-Customer-Churn.csv`, then click **Refresh**.
4. Start on the **Home** page and use the buttons to move to the Revenue and Subscriptions pages.
5. Use the slicers (gender, partner, dependents, senior citizen, churn and services) to explore segments. All charts and cards update together.

## Conclusion

Churn in this dataset is concentrated in customers who are **new, on month-to-month contracts, on fiber optic plans, paying by electronic check, and without support add-ons**. Loyal, long-tenure customers on long contracts generate most of the revenue and almost never leave.

The dashboard gives business teams a quick way to see this, filter it for any segment, and decide where retention effort will pay off most.

## Related Project

SQL version of this analysis (18 queries in PostgreSQL, including a customer risk score): [telco-churn-sql-analysis](https://github.com/kuldeepsaini-git/TELCO_CUSTOMER_CHURN_ANALYSIS-SQL)

## Author and Contact

**NAME - KULDEEP SAINI **
Data Analyst | SQL | PostgreSQL | Power BI Developer

- 📧 Email: [kuldeepsaini11444@gmail.com]
- 💼 LinkedIn: [www.linkedin.com/in/thekuldeepsaini11444]
- 🐙 GitHub: [https://github.com/kuldeepsaini-git]
If you found this project useful, please give it a star on GitHub and feel free to connect with me.

