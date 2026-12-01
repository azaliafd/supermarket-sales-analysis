# Supermarket Sales & Performance Analytics Dashboard

An end-to-end data analysis project covering data gathering, data quality assessment, comprehensive cleaning, Exploratory Data Analysis (EDA), and automated business intelligence reporting using Python and Looker Studio.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?logo=looker&logoColor=white)

---

## Project Overview
This project processes 1,000 supermarket transaction records to uncover actionable business insights across multiple branches (Naypyitaw, Mandalay, Yangon). The pipeline moves from raw data validation and cleaning in Google Colab (Python) to interactive dashboarding in Looker Studio.

- **Interactive Looker Studio Dashboard:** [View Dashboard](https://lookerstudio.google.com/reporting/307ac717-6c89-4ac4-9405-5afde8d3ed3f)
- **Detailed Case Study / Article:** [Read LinkedIn Pulse Article](https://www.linkedin.com/pulse/pengembangan-dashboard-analisis-penjualan-supermarket-fathimah-dinah-fe6oc/)

---

## Key Pipeline Stages

1. **Gathering & Assessing Data:**
   - Loaded and inspected a 1,000-row supermarket sales dataset.
   - Checked for structural anomalies, missing values, and duplicate transaction rows.

2. **Data Cleaning & Transformation:**
   - Standardized column names into `snake_case`.
   - Merged separate `date` and `time` columns into a unified `transaction_datetime` datetime format (`datetime64[ns]`).
   - Cleaned numeric columns containing currency/string separators and converted them into proper float/integer types.

3. **Exploratory Data Analysis (EDA) & Business Questions:**
   - **Branch Performance:** Evaluated total revenue and transaction counts across branches (A, B, C) in Naypyitaw, Mandalay, and Yangon.
   - **Product Line Popularity:** Analyzed total quantity sold and gross revenue per product line.
   - **Customer Segmentation:** Compared purchasing behavior (transactions and revenue) between 'Member' and 'Normal' customers across genders.
   - **Sales Trends:** Analyzed hourly transaction trends and monthly revenue fluctuations (Jan–Mar 2019).
   - **Payment Preferences:** Examined the distribution of payment methods (Cash, Ewallet, Credit Card).

4. **Data Export:**
   - Exported the cleaned dataset (`supermarket_sales_cleaned.csv`) for BI reporting tool ingestion.

---

## Dashboard Highlights
The processed dataset powers a **5-page interactive Business Intelligence dashboard** in Looker Studio featuring:
- Executive Summary & KPI Scorecards (Total Sales, Gross Income, Average Rating).
- Branch & City Comparison Metrics.
- Customer Demographics & Loyalty Member Analysis.
- Temporal Sales Trends (Hourly & Monthly).

---

## 🚀 How to Explore
1. Clone the repository:
   ```bash
   git clone https://github.com/azaliafd/supermarket-sales-analysis.git
2. Open the Jupyter Notebook (Supermarket_Sales_Analysis_Data_Cleaning_EDA_and_Business_Questions.ipynb) in Google Colab or Jupyter to inspect the code, data distributions, and Seaborn/Matplotlib charts.
