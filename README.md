# Customer Shopping Behavior Analysis — End-to-End Data Analytics Project

An end-to-end data analytics project simulating a real-world business workflow—from raw data cleaning and exploratory analysis in **Python**, to business-focused querying in **SQL**, and interactive stakeholder reporting in **Power BI**.

---

## Project Overview

The objective of this project is to analyze retail customer shopping behavior and translate raw transaction data into actionable business insights regarding **customer segmentation, loyalty, spending patterns, and purchase drivers**.

### Tech Stack & Workflow
* **Python (Pandas, NumPy):** Data import, cleaning, handling missing values, feature engineering, exploratory data analysis (EDA), and database loading.
* **SQL (PostgreSQL / MySQL / MS SQL Server):** Structured querying to answer key business questions around revenue drivers, discount usage, subscriptions, and customer segments.
* **Power BI (DAX):** Interactive dashboard design highlighting trends, KPIs, and segment comparisons for non-technical stakeholders.
* **Reporting & Presentation:** Executive summary report and slide deck translating technical findings into strategic recommendations.

---

## Key Business Questions Answered
*(Update or expand these to match your final SQL queries)*

1. How does revenue differ across **demographics** (age groups, gender) and **product categories**?
2. What is the spending and retention difference between **subscribed vs. non-subscribed** customers?
3. How do **discounts and promo codes** impact average purchase value and customer behavior?
4. Which **shipping types, payment methods, and seasons** drive the highest sales volume?
5. How can customers be segmented into **new, returning, and loyal** groups based on purchase history?

---

## Repository Structure

```text
├── data/                                    # Raw and cleaned datasets (if public)
├── Customer_Shopping_Behavior_Analysis.ipynb # Data cleaning, EDA & SQL connection
├── customer_behavior_sql_queries.sql        # Business queries in SQL
├── customer_behavior_dashboard.pbix         # Interactive Power BI dashboard
├── reports/                                 # Project report & presentation deck
└── README.md
