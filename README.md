# Telco Customer Churn Analysis

**End-to-end data analytics portfolio project | PostgreSQL, DBeaver, Tableau**

What customer groups should a telecommunications company prioritize for retention? This independent project uses the IBM Telco Customer Churn sample dataset to examine customer churn, identify high-priority segments, estimate monthly charge exposure, and develop practical retention recommendations.

[**Explore the interactive Tableau dashboard**](https://public.tableau.com/views/TelcoCustomerChurnAnalysis_17983710827320/FinancialImpactRetention)

## Project Overview

In the sample dataset, **1,869 of 7,043 customers (26.54%) had churned**. I explored how contract type, tenure, internet services, payment methods, and other customer characteristics were associated with churn. The analysis covers the complete workflow from raw data preparation to an interactive dashboard and business recommendations.

## Business Objectives

- Measure overall observed churn and customer distribution.
- Compare churn across customer and subscription segments.
- Estimate monthly charge exposure associated with churned customers.
- Identify priority segments for retention investigation.
- Build an interactive dashboard that supports business decisions and hypothetical recovery analysis.

## Dataset

| Attribute | Description |
|---|---|
| Source | IBM Telco Customer Churn sample dataset |
| Records | 7,043 customers |
| Original variables | 21 |
| Granularity | One record per customer |
| Main fields | Customer profile, tenure, contract, services, billing, charges, and churn status |

This is a sample dataset for educational and portfolio purposes, not verified operational company data.

## Tools and Skills

| Tool | Application |
|---|---|
| PostgreSQL | Data preparation, SQL analysis, CTEs, aggregation, segmentation, and analytical views |
| DBeaver | Database management, query execution, and validation |
| Tableau Public | Interactive dashboards, calculated fields, filters, parameters, and visual storytelling |

## Analytical Workflow

```text
Raw CSV → Data Understanding → Data Quality Assessment
        → Data Cleaning → Exploratory Data Analysis
        → Dashboard-Ready View → Tableau → Business Recommendations
```

The PostgreSQL database is organized into three schemas: `raw`, `cleaned`, and `analytics`. The final customer-level view, `analytics.vw_customer_churn_dashboard`, contains 32 analytical columns, including derived customer segments and churn flags.

All 7,043 records were retained, no duplicate customer IDs were found, and 11 missing total charge values were preserved as `NULL` instead of replaced with unsupported estimates. Final SQL and dashboard KPI reconciliation and functional validation were completed.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total customers | 7,043 |
| Churned customers | 1,869 |
| Non-churned customers | 5,174 |
| Observed churn rate | **26.54%** |
| Total monthly charges | $456,116.60 |
| Estimated monthly charge exposure | **$139,130.85** |
| Charge exposure share | 30.50% |

Observed churn rate = churned customers ÷ total customers × 100.

Estimated monthly charge exposure = sum of monthly charges for customers classified as churned. This is a financial exposure proxy, not verified accounting loss or profit.

## Key Findings

### 1. Contract type and tenure

Month-to-month customers had **42.71%** observed churn, compared with 11.27% for one-year contracts and 2.83% for two-year contracts. Customers within their first 12 months had 47.44% observed churn, suggesting that early customer engagement warrants further investigation.

### 2. A priority customer segment

Customers with both month-to-month contracts and fiber optic internet represent the clearest retention priority identified in the analysis.

| Segment metric | Result |
|---|---:|
| Total customers | 2,128 |
| Churned customers | 1,162 |
| Observed churn rate | **54.61%** |
| Estimated monthly charge exposure | **$100,482.00** |
| Share of total estimated monthly charge exposure | **72.22%** |

This segment has approximately twice the overall observed churn rate and represents a substantial share of estimated monthly charge exposure.

### 3. Payment and service experience

Electronic check users had 45.29% observed churn, compared with 15.98% across automatic payment users. Among internet subscribers, online security and technical support adoption were associated with lower observed churn. These are areas for further investigation, not proven causes of churn.

## Financial Impact and Recovery Scenario

An illustrative 10% recovery assumption applied to the total estimated monthly charge exposure of $139,130.85 yields **$13,913.09 in potential gross monthly charges recovered**.

The recovery parameter is interactive in Tableau. This is a hypothetical what-if calculation, not a revenue forecast; it excludes discounts, retention program costs, and intervention effectiveness.

## Tableau Dashboard

The workbook contains four interactive dashboard views:

| Dashboard | Purpose |
|---|---|
| Executive Overview | Monitor overall churn, customer KPIs, tenure, contracts, and key segments |
| Customer Demographics | Explore customer characteristics and tenure patterns |
| Service, Contract & Payment | Compare churn across services, contracts, billing, and payment methods |
| Financial Impact & Retention | Explore charge exposure, priority segments, and recovery scenarios |

[**Open the live Tableau workbook**](https://public.tableau.com/views/TelcoCustomerChurnAnalysis_17983710827320/FinancialImpactRetention)

<!-- Optional dashboard preview: upload images/executive-overview.png and remove the comment markers from the next line. -->
<!-- ![Executive Overview Dashboard](images/executive-overview.png) -->

<!-- Optional: upload the final portfolio PDF to presentation/telco-customer-churn-analysis.pdf and uncomment the link below. -->
<!-- [View the business analysis presentation (PDF)](presentation/telco-customer-churn-analysis.pdf) -->

## Business Recommendations

1. **Investigate the priority segment first.** Review the service experience, affordability, and subscription needs of month-to-month fiber optic customers.
2. **Improve early customer engagement.** Test onboarding, proactive check-ins, and timely support for eligible new customers.
3. **Evaluate contract options.** Test suitable, voluntary longer-term offers and measure incremental retention.
4. **Investigate billing and support friction.** Explore whether payment convenience, online security, and technical support improvements meet customer needs.

The proposed actions should be evaluated with eligible active customers and an appropriate comparison group before scaling. No retention interventions or business outcomes have been implemented or measured in this portfolio project.

## Repository Structure

```text
telco-customer-churn-analysis/
├── README.md
├── data/
│   ├── raw/
│   └── processed/
├── sql/
│   ├── 01_dataset_setup.sql
│   ├── 02_data_import.sql
│   ├── 03_data_understanding.sql
│   ├── 04_data_quality_assessment.sql
│   ├── 05_data_cleaning.sql
│   ├── 06_exploratory_data_analysis.sql
│   └── 07_dashboard_views.sql
├── documentation/
│   ├── data_dictionary.xlsx
│   ├── data_quality_report.md
│   ├── data_cleaning_report.md
│   ├── exploratory_data_analysis_report.md
│   ├── final_validation_report.md
│   ├── dashboard_validation_report.md
│   └── final_business_analysis_report.md
└── dashboard/
```

The documentation contains the detailed methodology, data quality results, exploratory findings, validation checkpoints, and final business analysis. The dashboard folder contains the Tableau workbook.

## Reproducing the Analysis

1. Create a dedicated PostgreSQL database for this project and open it in DBeaver.
2. Set up the `raw`, `cleaned`, and `analytics` schemas and raw staging table using `01_dataset_setup.sql`.
3. Update the CSV path to a location accessible to your PostgreSQL server and import `data/raw/customer_churn_analysis.csv` once using `02_data_import.sql`. The original setup script also contains a table reset and import example; do not execute that example a second time.
4. Run scripts `03_data_understanding.sql` through `07_dashboard_views.sql` in order. Review the outputs and validation checks after each stage.
5. Export `analytics.vw_customer_churn_dashboard` as a CSV and connect Tableau to the exported analytical data, or use the published interactive dashboard.

## Limitations

- The dataset represents a customer snapshot rather than a time series; the observed churn proportion is not a monthly churn rate.
- Segment-level associations do not establish causality or predict individual churn.
- Monthly charge exposure is not actual financial loss, and recovery scenarios are illustrative assumptions.
- Further analysis would require dated customer events, churn reasons, service feedback, and pilot results.

## Author

**Fahrunnisa Indah**  
Independent Data Analytics Portfolio Project

