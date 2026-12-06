# 🛍️ IKEA Gifting – Customer Analytics & RFM Segmentation

### An End-to-End Data Analytics Project Using Excel, SQL Server, Python & Power BI

Transforming 1M+ retail transactions into actionable business insights through data cleaning, customer segmentation, churn analysis, and interactive business intelligence dashboards.

---

## 📌 Project Overview

This project focuses on analyzing customer purchasing behavior for a fictional UK-based e-commerce and gifting retailer, **IKEA Gifting**.

The objective is to identify valuable customers, understand purchasing patterns, analyze customer churn, and discover opportunities to improve customer retention and business performance.

The project follows a complete end-to-end data analytics lifecycle, starting with business requirement gathering and data exploration, followed by data cleaning, transformation, RFM segmentation, churn analysis, and interactive dashboard development.

**The project demonstrates how Excel, SQL Server, Python, and Power BI can work together to transform raw transactional data into meaningful business insights.**

---

## ⚠️ Disclaimer

IKEA Gifting is a fictional company name used exclusively for this educational portfolio project. This project is not affiliated with or endorsed by the real IKEA corporation.

All business metrics and financial figures are calculated from the publicly available Online Retail II dataset and do not represent IKEA's actual business performance.

---

## 🎯 Business Problem

The business wants to understand customer purchasing behavior and identify opportunities to improve customer retention.

However, it lacks a structured approach to identifying high-value customers, monitoring customer churn, and understanding revenue contributions across different customer segments.

The analysis aims to answer the following business questions:

- Who are the most valuable customers?
- Which customer segments generate the highest revenue?
- How many customers are at risk of churning?
- What percentage of customers have become inactive?
- How does revenue change over time?
- Which countries contribute the most revenue?
- What customer retention strategies can improve business performance?

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Excel | Initial data exploration, cleaning, validation, and preparation |
| SQL Server | Data import, transformation, cleaning, deduplication, and data exploration |
| SQL Server Management Studio (SSMS) | Executing SQL queries and managing databases |
| Python | Customer segmentation and churn analysis |
| Pandas | Data manipulation, RFM calculations, and customer scoring |
| Jupyter Notebook | Python development and analysis |
| Anaconda | Python environment management |
| Power BI Desktop | Interactive dashboard development and data visualization |
| DAX | Creating calculated measures and business KPIs |
| Canva | Designing dashboard backgrounds |

---

## 📂 Dataset Information

**Dataset:** Online Retail II

**Source:** UCI Machine Learning Repository

**Dataset Period:** December 2009 – December 2011

**Industry:** E-commerce & Retail

**Total Raw Records:** 1,067,371+

The dataset contains historical transactional information from a UK-based online retailer selling gifts and household products.

### Key Dataset Columns

| Column | Description |
|---|---|
| Invoice | Unique transaction invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of items purchased |
| InvoiceDate | Transaction date and time |
| Price | Unit price of the product |
| Customer ID | Unique customer identifier |
| Country | Customer's country |

---

## 🔄 Project Workflow

The project is divided into four major analytical stages.

### 1️⃣ Business Requirements Document (BRD)

Started by understanding the business problem and preparing a Business Requirements Document before working with the dataset.

Activities:
- Defined business objectives and project scope.
- Identified key business questions.
- Documented analytical requirements.
- Identified important business KPIs.
- Studied the dataset and its structure.
- Established customer segmentation and churn definitions.

### 2️⃣ Data Cleaning & Preparation – Excel and SQL Server

**Microsoft Excel:**
- Explored the raw transaction datasets.
- Identified missing values and duplicate records.
- Checked inconsistent data entries and formatting.
- Used filtering, sorting, and validation techniques.
- Performed initial data quality checks.

**SQL Server (SSMS):**

Imported two historical datasets:
- Online_Retail_1
- Online_Retail_2

Performed the following operations:

- Created a SQL database and imported both datasets.
- Verified the total number of imported records.
- Combined historical datasets using `UNION ALL`.
- Converted data types using `TRY_CONVERT`.
- Handled missing values using `COALESCE`.
- Validated date and price conversions.
- Checked missing Customer IDs.
- Identified negative and zero quantities.
- Checked missing product descriptions.
- Identified exact duplicate transactions.
- Removed 32,907 duplicate rows.
- Created the final cleaned dataset.
- Exported the cleaned data for Python analysis.

**SQL Concepts Used:**

`CREATE DATABASE` | `SELECT` | `WHERE` | `CASE WHEN` | `COALESCE` | `TRY_CONVERT` | `UNION ALL` | `ROW_NUMBER()` | `GROUP BY` | `HAVING`

### 3️⃣ Customer Segmentation & Churn Analysis – Python

Used Python, Pandas, and Jupyter Notebook to perform customer-level analysis.

**Activities:**

- Imported the cleaned dataset into Jupyter Notebook.
- Performed data filtering and preprocessing.
- Calculated Recency, Frequency, and Monetary values.
- Assigned RFM scores to individual customers.
- Created customer segments based on RFM scores.
- Identified inactive customers using a 90-day threshold.
- Calculated customer churn indicators.
- Merged customer segmentation results with transaction-level data.
- Exported the final analytical dataset to Excel for Power BI.

**RFM Analysis:**

| Metric | Description |
|---|---|
| Recency (R) | Number of days since the customer's last purchase |
| Frequency (F) | Total number of purchases made by the customer |
| Monetary (M) | Total amount spent by the customer |

**Customer Segments Identified:**

| Segment | Description |
|---|---|
| Champions | Highest-value and most engaged customers |
| Loyal Customers | Customers who purchase frequently |
| At Risk | Previously active customers who have become inactive |
| New Customers | Recently acquired customers |
| Needs Attention | Customers showing declining engagement |
| Lost Customers | Customers with extended purchase inactivity |

**Churn Definition:**

Customers who have not made a purchase for more than 90 days are classified as churned for this analysis.

### 4️⃣ Interactive Dashboard Development – Power BI

Developed a three-page interactive Power BI dashboard to present business performance and customer analytics.

**Dashboard Pages:**

**🏠 Page 1 – Home**
- Project introduction.
- Dashboard navigation.
- Key metrics glossary.
- Definitions of Recency, Frequency, Monetary, Customer Value, and Churn.
  
  <img width="1447" height="811" alt="Screenshot 2026-12-06 202703" src="https://github.com/user-attachments/assets/61fe6708-c4a7-45f3-a45d-aef6adbda4ef" />


**📊 Page 2 – Business Overview**
- Total Revenue.
- Total Customers.
- Customer Churn Percentage.
- Average Customer Value.
- Revenue and customer trends.
- Customer segment performance.
- Country-level analysis.
- Customer and revenue toggle.

<img width="1311" height="817" alt="Screenshot 2026-12-06 202802" src="https://github.com/user-attachments/assets/97039a0d-0153-4e57-8baa-bb3074e7a654" />

<img width="1308" height="822" alt="Screenshot 2026-12-06 202824" src="https://github.com/user-attachments/assets/3b83930e-a8b1-4118-a9fa-ad7255d3277b" />


**🎯 Page 3 – RFM Analysis**
- Customer segment distribution.
- Revenue contribution by segment.
- Average customer value by segment.
- Customer count by segment.
- Average Recency, Frequency, and Monetary scores.
- Customer churn trends.

<img width="1307" height="822" alt="Screenshot 2026-12-06 202909" src="https://github.com/user-attachments/assets/f3d25b37-0d28-4fe8-8aa5-e7d42a40518d" />

<img width="1315" height="818" alt="Screenshot 2026-12-06 202848" src="https://github.com/user-attachments/assets/77ecf092-9cda-48a9-adca-3630ad43cde3" />


---

## 📈 Key Performance Indicators (KPIs)

The following DAX measures were developed to monitor business performance.

| KPI | Description |
|---|---|
| Total Revenue | Total revenue generated from transactions |
| Total Customers | Number of unique customers |
| Churned % | Percentage of customers classified as churned |
| Average Customer Value | Average monetary value per customer |
| Customer Segment | Classification based on RFM scores |

---

## ⚙️ Power BI Features & Visualizations

Implemented various Power BI features to improve dashboard usability and interactivity.

- KPI Cards for business performance monitoring.
- Custom dashboard themes and formatting.
- Thousand separators for numerical values.
- Interactive slicers for Month, Quarter, Year, Country, and Segment.
- Date hierarchy for time-based analysis.
- Stacked Column Charts for revenue analysis.
- Line Charts for monthly and quarterly trends.
- Pie Charts for customer segment contribution.
- Matrix visuals for detailed performance analysis.
- Top N filtering for identifying key contributors.
- Bookmarks and Bookmark Navigator.
- Customer/Revenue toggle functionality.
- Page navigation buttons.
- Clear All Slicers functionality.
- Text boxes for dashboard descriptions and insights.
- Custom dashboard background designed using Canva.

---

## 💡 Key Business Insights

The analysis revealed several important business insights:

| Business Metric | Result |
|---|---:|
| Total Customers | 5,881 |
| Total Revenue | Approximately $17M |
| Customer Churn Rate | 50.86% |
| Average Customer Value | Approximately $2.95K |
| Duplicate Records Removed | 32,907 |

**Key Findings:**

1. **Revenue Concentration:** Champions represent approximately 22% of the customer base while contributing close to 68% of total revenue.

2. **Customer Churn:** The overall churn rate of 50.86% highlights a significant customer retention challenge.

3. **Customer Value:** Customer value varies considerably across segments, with Champions contributing substantially more revenue than lower-value segments.

4. **Seasonal Trends:** Revenue shows noticeable seasonal spikes during Q4, indicating stronger purchasing activity during the gifting season.

5. **Retention Opportunities:** RFM segmentation helps identify high-value customers and inactive customers who may require targeted retention strategies.

---

## 📁 Project Structure

```text
IKEA-Gifting-Customer-Analytics/
│
├── 01_Business_Requirements/
│   └── Business_Requirements_Document.pdf
│
├── 02_Dataset/
│   ├── Online_Retail_1.xlsx
│   └── Online_Retail_2.xlsx
│
├── 03_Excel/
│   └── Data_Exploration_and_Cleaning.xlsx
│
├── 04_SQL/
│   ├── Database_Creation.sql
│   ├── Data_Import.sql
│   ├── Data_Cleaning.sql
│   └── Data_Exploration.sql
│
├── 05_Python/
│   └── IKEA_RFM_Segmentation.ipynb
│
├── 06_PowerBI/
│   ├── IKEA_Customer_Analytics.pbix
│   └── EcommerceDashboardData.xlsx
│
├── 07_Dashboard_Images/
│   ├── Home.png
│   ├── Business_Overview.png
│   └── RFM_Analysis.png
│
└── README.md
```

---

## 🚀 How to Reproduce This Project

Follow these steps to recreate the complete project:

1. Download the Online Retail II dataset from the UCI Machine Learning Repository.
2. Explore and perform initial data validation using Microsoft Excel.
3. Import both historical datasets into SQL Server.
4. Execute the SQL scripts to clean, transform, combine, and validate the data.
5. Export the final cleaned dataset to CSV.
6. Open the Python Jupyter Notebook and perform RFM segmentation and churn analysis.
7. Export the final analytical dataset to Excel.
8. Open the Power BI dashboard file.
9. Connect the dashboard to the exported Excel dataset.
10. Refresh the report and explore the interactive dashboard.

---

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Understanding business requirements and translating them into analytical objectives.
- Cleaning and validating large datasets using Excel and SQL Server.
- Writing SQL queries for data transformation and exploration.
- Performing customer segmentation using RFM analysis.
- Using Python and Pandas for customer analytics.
- Understanding customer churn and retention metrics.
- Creating DAX measures and interactive Power BI dashboards.
- Converting raw transactional data into meaningful business insights.
- Presenting analytical findings to support business decision-making.

---

## 👨‍💻 About Me

I am an aspiring **Data Analyst** with a strong foundation in SQL, Microsoft Excel, Python, Power BI, and Microsoft Fabric.

I enjoy working with data, solving business problems, building interactive dashboards, and transforming raw datasets into meaningful insights.

I am continuously improving my analytical and technical skills through practical projects.


⭐ If you find this project useful, consider giving this repository a star!

#DataAnalytics #DataAnalyst #SQL #Python #Excel #PowerBI #CustomerAnalytics #RFMSegmentation #ChurnAnalysis #BusinessIntelligence
