# Customer Churn Analysis & Retention Insights

A data analyst project identifying why customers churn, which segments are most at risk, and what retention actions can reduce churn.

## Tools & Skills
- **SQL** — cohort construction, churn/retention calculations and segment analysis
- **Python (pandas, NumPy)** — data cleaning, exploratory analysis and cohort retention matrices
- **Tableau** — interactive dashboard, retention heatmap and churn trend reporting

## Project Overview
- Defined churn and analysed customer behaviour by tenure, plan/segment, usage and engagement
- Built monthly **cohort analysis** to track how each signup cohort retains over time
- Created a **retention heatmap** showing retention rate by cohort and months since signup
- Compared churn across segments to identify high-risk groups and early warning signals

## Dashboard Highlights
- KPI cards: total customers, churned customers, churn rate and retention rate
- Retention heatmap by signup cohort
- Churn trend over time and churn by segment, tenure and plan
- Filters for cohort, segment and time period

## Key Insights
- Churn is highest in the early months after signup, making onboarding and first-month engagement critical
- Customers with lower usage/engagement churn at materially higher rates than active customers
- Longer-tenure cohorts retain better, so moving customers past the early-risk window has outsized value

## Recommendations
- Strengthen onboarding with guided setup, check-ins and early value milestones
- Trigger targeted retention offers and support outreach for low-engagement, high-risk segments
- Monitor cohort retention monthly and investigate cohorts that drop faster than average
- A/B test retention campaigns and measure impact on cohort retention, not just overall churn

## Example SQL — Cohort Retention
```sql
WITH cohorts AS (
    SELECT
        customer_id,
        DATE_TRUNC('month', signup_date) AS cohort_month
    FROM customers
),
activity AS (
    SELECT
        c.cohort_month,
        DATE_DIFF('month', c.cohort_month, DATE_TRUNC('month', a.activity_date)) AS month_number,
        COUNT(DISTINCT a.customer_id) AS active_customers
    FROM cohorts c
    JOIN customer_activity a ON a.customer_id = c.customer_id
    GROUP BY c.cohort_month, month_number
)
SELECT
    cohort_month,
    month_number,
    active_customers,
    active_customers * 1.0 /
        FIRST_VALUE(active_customers) OVER (
            PARTITION BY cohort_month ORDER BY month_number
        ) AS retention_rate
FROM activity
ORDER BY cohort_month, month_number;
```

## Example Python
```python
import pandas as pd

cohorts = df.groupby(['cohort_month', 'month_number'])['customer_id'].nunique().reset_index()
retention = cohorts.pivot(index='cohort_month', columns='month_number', values='customer_id')
retention_rate = retention.div(retention.iloc[:, 0], axis=0)
print(retention_rate.round(3))
```

## Author
Souda Spurthi — Data Analyst
