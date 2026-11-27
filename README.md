# 📊 Telecom Customer Churn Analysis

An end-to-end Data Analytics project investigating customer churn, identifying high-churn customer segments, understanding the reasons behind customer attrition, and quantifying the associated monthly revenue exposure using **MySQL, Power BI, and DAX**.

---

## 1. Business Problem

Customer churn is a major challenge for telecom companies. Losing customers affects recurring revenue and increases the need to acquire replacements.

The objective of this project is to analyze customer churn data to answer five key business questions:

1. How many customers are leaving the company?
2. Which customer segments have the highest churn rates?
3. What are the primary reasons customers are leaving?
4. How much monthly recurring revenue is associated with churned customers?
5. What retention strategies should the business investigate?

The analysis focuses on turning customer data into actionable business insights rather than simply presenting dashboard metrics.

---

## 2. Dataset Overview

| Attribute | Details |
|---|---|
| Dataset | Telecom Customer Churn |
| Total Records | 6,418 |
| Total Columns | 32 |
| Churned Customers | 1,732 |
| Stayed Customers | 4,275 |
| Newly Joined Customers | 411 |
| Eligible Historical Customers | 6,007 |
| Tenure Range | 1–36 months |

**Important metric definition:**

Newly joined customers are excluded from historical churn-rate calculations.

Eligible customers = Churned customers + Stayed customers.

Overall Churn Rate:

`1,732 / 6,007 × 100 = 28.83%`

---

## 3. Tech Stack

| Tool | Purpose |
|---|---|
| MySQL | Database creation, data cleaning, SQL analysis |
| Power BI | Interactive three-page dashboard |
| DAX | KPI calculations and business metrics |
| CSV | Original customer dataset |

---

## 4. Project Structure

```text
Customer-churn-analysis/
│
├── data/
│   └── raw/
│       └── Customer_Data.csv
│
├── images/
│   ├── page1_summary.png
│   ├── page2_churn_analysis.png
│   └── page3_demographics.png
│
├── power bi/
│   ├── Churn Analysis.pbix
│   └── ChurnTheme_Fixed.json
│
├── sql/
│   ├── schema.sql
│   ├── data_cleaning.sql
│   ├── views.sql
│   └── analysis_queries.sql
│
└── README.md
```

---

## 5. Data Cleaning and SQL Workflow

### Database and schema creation

Created a MySQL database named `churn_db` and defined the customer table with appropriate column data types.

### Data cleaning

Created an analytics-ready table named `cleaned_churn`.

Key preparation steps:

- Handled NULL values using `IFNULL()`.
- Replaced missing categorical values with appropriate default categories.
- Standardized missing service-related values.
- Prepared customer information for analysis.
- Retained customer status and churn-related information.

### Analytical views

Created two SQL views:

**vw_churn_data**

Contains Churned and Stayed customers for historical churn analysis.

**vw_join_data**

Contains newly joined customers separately.

### SQL Business Analysis

Created `analysis_queries.sql` containing five business-focused analyses:

1. Churn rate by tenure group.
2. Churn rate by contract type.
3. Churn rate by contract and internet service.
4. Monthly revenue lost by contract segment.
5. Customer segment ranking using CTEs and window functions.

Additional analysis was performed to investigate individual churn reasons.

---

## 6. Power BI Dashboard

The project contains three existing interactive dashboard pages.

### Page 1 — Executive Summary

**Purpose:** Understand the overall customer situation and quantify churn.

KPI cards:
- Total Customers
- Churned Customers
- Stayed Customers
- New Joined Customers
- Churn Rate
- Monthly Revenue Lost
- High Risk Customers

Visualizations:
- Churn by Contract Type
- Churn by Internet Type
- Customer Status Distribution
- Average Monthly Charge by Contract
- Tenure Distribution — Churned vs Stayed

### Page 2 — Churn Analysis

**Purpose:** Investigate why customers are leaving.

Slicers:
- Contract
- Internet Type
- Gender
- State

Visualizations:
- Top 10 Churn Reasons
- Churn by Category
- Churn by Payment Method
- Churn by Premium Support
- Churn by Online Security

### Page 3 — Customer Demographics

**Purpose:** Understand customer characteristics and their relationship with churn.

Visualizations:
- Churn by Gender
- Churn by Age Group
- Churn by Marital Status
- Top 10 States by Churn
- Churn by Number of Referrals
- Churn by Tenure Group

The original three-page dashboard layout has been retained while correcting key metric calculations.

---

## 7. Key Business Metrics

The following metrics were verified using the original dataset and SQL analysis.

| Metric | Verified Result |
|---|---:|
| Total Customers | 6,418 |
| Eligible Customers | 6,007 |
| Churned Customers | 1,732 |
| Stayed Customers | 4,275 |
| Newly Joined Customers | 411 |
| Overall Churn Rate | 28.83% |
| Monthly Revenue Lost | $126,613.10 |
| Active High-Risk Customers | 576 |

### Metric Definitions

**Churn Rate**

Churned customers divided by eligible historical customers.

**Monthly Revenue Lost**

Sum of Monthly_Charge for customers whose status is Churned.

This represents monthly charges associated with churned customers, not cumulative historical revenue loss.

**High-Risk Customers**

Active customers (Stayed) satisfying all three conditions:

- Month-to-Month contract
- No Online Security
- No Premium Support

This is a rule-based segment, not a predictive churn model.

---

## 8. Key Business Findings

### Finding 1 — Overall Customer Churn

Out of 6,007 eligible customers:

- 1,732 customers churned.
- 4,275 customers stayed.

The overall churn rate is **28.83%**.

This means approximately 29 out of every 100 eligible customers left the company.

### Finding 2 — Contract Type Is Strongly Associated With Churn

| Contract Type | Eligible Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| Month-to-Month | 2,919 | 1,529 | 52.38% |
| One Year | 1,389 | 156 | 11.23% |
| Two Year | 1,699 | 47 | 2.77% |

**Business insight:**

Month-to-Month customers have a substantially higher churn rate than customers with longer-term contracts.

The Month-to-Month segment accounts for 1,529 of the 1,732 churned customers.

This makes contract type an important area for retention investigation.

### Finding 3 — Contract and Internet Service Combination

| Contract | Internet Service | Eligible Customers | Churned | Churn Rate |
|---|---|---:|---:|---:|
| Month-to-Month | Yes | 2,596 | 1,434 | 55.24% |
| Month-to-Month | No | 323 | 95 | 29.41% |
| One Year | Yes | 1,072 | 147 | 13.71% |
| Two Year | Yes | 1,116 | 42 | 3.76% |
| One Year | No | 317 | 9 | 2.84% |
| Two Year | No | 583 | 5 | 0.86% |

**Business insight:**

The highest churn rate occurs among Month-to-Month customers with internet service, at 55.24%.

This segment contains 1,434 churned customers and deserves particular attention in retention analysis.

### Finding 4 — Tenure and Churn

| Tenure Group | Eligible Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| 0–12 Months | 2,378 | 693 | 29.14% |
| 13–24 Months | 1,795 | 507 | 28.25% |
| 25–36 Months | 1,834 | 532 | 29.01% |

**Business insight:**

Churn rates are remarkably similar across all three tenure groups.

Although the 0–12 month group has the highest churn volume, the difference in churn rate is small.

Therefore, the analysis does not support the conclusion that early-tenure customers are substantially more likely to churn.

### Finding 5 — Monthly Revenue Exposure

| Contract Type | Churned Customers | Monthly Revenue Lost |
|---|---:|---:|
| Month-to-Month | 1,529 | $109,400.45 |
| One Year | 156 | $13,142.85 |
| Two Year | 47 | $4,069.80 |
| **Total** | **1,732** | **$126,613.10** |

**Business insight:**

Month-to-Month customers account for approximately 86.4% of the monthly charges associated with churned customers.

This indicates that the Month-to-Month segment represents the largest area of monthly revenue exposure.

### Finding 6 — Primary Reasons for Customer Churn

The individual churn reasons reveal important competitive and service-related issues.

**Top 10 Churn Reasons**

| Churn Reason | Customers | Percentage |
|---|---:|---:|
| Competitor had better devices | 289 | 16.69% |
| Competitor made better offer | 274 | 15.82% |
| Attitude of support person | 208 | 12.01% |
| Don't know | 124 | 7.16% |
| Competitor offered more data | 106 | 6.12% |
| Attitude of service provider | 93 | 5.37% |
| Competitor offered higher download speeds | 92 | 5.31% |
| Price too high | 72 | 4.16% |
| Product dissatisfaction | 71 | 4.10% |
| Network reliability | 66 | 3.81% |

**Business insight 1 — Competitive pressure**

Combining competitor-related reasons:

| Competitor-Related Reason | Customers |
|---|---:|
| Better devices | 289 |
| Better offers | 274 |
| More data | 106 |
| Higher download speeds | 92 |
| **Total** | **761** |

761 customers, representing **43.94% of all churned customers**, cited one of these competitor-related reasons.

**Business insight 2 — Customer support**

Support-related reasons:

| Reason | Customers |
|---|---:|
| Attitude of support person | 208 |
| Attitude of service provider | 93 |
| **Total** | **301** |

These account for **17.38% of churned customers**.

Customer support quality is therefore another important area for investigation.

---

## 9. Business Recommendations

Based on the analysis, the following retention strategies are proposed for further testing.

### Recommendation 1 — Improve Month-to-Month Customer Retention

**Finding:** Month-to-Month customers have a 52.38% churn rate and account for approximately 86.4% of monthly revenue associated with churned customers.

**Suggested action:**
- Introduce targeted incentives for longer-term contracts.
- Offer annual contract discounts where financially viable.
- Communicate the benefits of longer-term plans.
- Test different retention offers across customer segments.

**Success metrics to monitor:**
- Month-to-Month churn rate.
- Annual contract conversion rate.
- Monthly recurring revenue retained.

### Recommendation 2 — Address Competitive Pressure

**Finding:** 43.94% of churned customers cited competitor-related reasons.

**Suggested action:**
- Review competitor device offerings.
- Compare pricing and data allowances.
- Investigate download-speed competitiveness.
- Develop targeted retention offers for customers showing competitive-switching signals.

**Success metrics to monitor:**
- Competitor-related churn.
- Retention offer acceptance rate.
- Customer retention rate.

### Recommendation 3 — Improve Customer Support Experience

**Finding:** 301 customers, or 17.38% of churned customers, cited support-related reasons.

**Suggested action:**
- Improve customer support staff training.
- Monitor complaint resolution times.
- Introduce customer satisfaction feedback after support interactions.
- Investigate recurring complaints about support staff attitude.

**Success metrics to monitor:**
- Support-related churn.
- Customer satisfaction scores.
- Complaint resolution time.
- Repeat complaints.

### Recommendation 4 — Prioritize High-Risk Customer Segments

**Finding:** 576 active customers meet the project's rule-based high-risk criteria. Month-to-Month customers with internet service also have a 55.24% churn rate.

**Suggested action:**
- Prioritize retention outreach to customers meeting the high-risk criteria.
- Investigate service-related dissatisfaction.
- Test targeted service bundles and retention offers.
- Monitor changes in churn among these segments.

**Success metrics to monitor:**
- High-risk customer count.
- Churn rate within the identified segment.
- Retention campaign conversion rate.

**Note:** These recommendations are proposed actions based on observed associations. Their effectiveness would need to be validated through business experiments.

---

## 10. Business Impact

This project helps a telecom business understand where customer attrition is concentrated and where retention efforts could be prioritized.

The analysis highlights three important areas:

1. **Contract retention:** Month-to-Month customers represent the largest churn and monthly revenue exposure.
2. **Competitive positioning:** Competitor-related reasons account for 43.94% of customer churn.
3. **Customer experience:** Support-related issues account for 17.38% of churn.

Rather than assuming a single cause of churn, the project connects customer segments, churn reasons and monthly revenue exposure to support more informed retention decisions.

No actual revenue savings or churn reduction has been claimed because retention campaigns have not been implemented or tested.

---

## 11. Dashboard Preview

### Page 1 — Executive Summary

![Executive Summary Dashboard](images/page1_summary.png)

### Page 2 — Churn Analysis

![Churn Analysis Dashboard](images/page2_churn_analysis.png)

### Page 3 — Customer Demographics

![Customer Demographics Dashboard](images/page3_demographics.png)

---

## 12. How to Run the Project

### MySQL Setup

1. Clone or download the repository.
2. Open MySQL Workbench.
3. Run `schema.sql` to create the database and customer table.
4. Import `Customer_Data.csv` into `customer_data`.
5. Run `data_cleaning.sql` to create `cleaned_churn`.
6. Run `views.sql` to create analytical views.
7. Run `analysis_queries.sql` to reproduce the business analysis.

### Power BI Setup

1. Open `Churn Analysis.pbix`.
2. Update the MySQL connection if required.
3. Refresh the dataset.
4. Explore the three dashboard pages.

---

## 13. Skills Demonstrated

**SQL & Data Analysis**
- MySQL
- Database and table creation
- Data cleaning
- NULL handling
- Views
- Aggregations
- CASE statements
- CTEs
- Window functions
- Business-focused SQL analysis

**Power BI & Business Intelligence**
- Power BI dashboards
- DAX measures
- KPI development
- Data visualization
- Interactive slicers
- Customer segmentation
- Churn analysis

**Business & Analytical Skills**
- Business problem definition
- Metric validation
- Customer behavior analysis
- Revenue exposure analysis
- Root-cause investigation
- Insight generation
- Evidence-based recommendations
- Business storytelling

---

## 14. Conclusion

This project demonstrates an end-to-end approach to telecom customer churn analysis, from raw customer data and SQL preparation to interactive Power BI reporting and business recommendations.

The analysis identifies Month-to-Month contracts as the largest churn and monthly revenue exposure segment, highlights competitive pressure as the most prominent group of reported churn reasons, and identifies customer support as another important area for improvement.

The objective is not just to report how many customers left, but to understand the patterns behind customer churn and help the business identify where retention efforts should be focused.

**Tools:** MySQL · Power BI · DAX · SQL · Data Analytics
