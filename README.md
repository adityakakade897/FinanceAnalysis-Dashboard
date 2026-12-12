# 💰 Finance Analytics Dashboard | Power BI

An interactive financial analytics dashboard built using Microsoft Power BI to explore 50,000 financial transactions worth INR 455.53 million. The dashboard provides insights into transaction trends, customer segments, transaction categories, payment statuses, and financial performance through interactive visualizations.

## 1. 📌 Project Overview

The Finance Analytics Dashboard is an interactive Power BI report designed to analyze financial transaction data and provide a consolidated view of transaction activity and customer patterns.

The dashboard helps users explore financial performance through key performance indicators (KPIs), transaction trends, customer segmentation, and transaction status analysis.

It focuses on answering important questions such as:

- How does transaction activity change over time?
- Which transaction categories contribute the most to total transaction value?
- Which customer segments contribute the highest transaction value?
- What proportion of transactions are successful, failed, or pending?
- How do financial transaction patterns vary across different categories and customer groups?

## 2. 🛠️ Tech Stack

The dashboard was developed using the following tools and technologies:

- 📊 **Power BI Desktop** – Main platform used for dashboard development and data visualization.
- 📂 **Power Query** – Used for data cleaning, transformation, and preparation.
- 🧠 **DAX (Data Analysis Expressions)** – Used to create measures, calculated columns, KPIs, and analytical calculations.
- 🔗 **Data Modeling** – Established relationships between transaction and customer datasets to support integrated analysis.
- 📁 **File Formats** – CSV for source datasets, PBIX for the Power BI dashboard, and PNG for dashboard previews.

## 3. 📂 Data Source

The project uses two CSV datasets:

| Dataset | Records | Columns |
|---|---:|---:|
| finance_transactions.csv | 50,069 | 15 |
| customers.csv | 5,000 | 11 |

**Data Coverage:** January 2023 – April 2026

The transaction dataset contains financial transaction information, while the customer dataset provides customer-related attributes for segmentation and analysis.

After data cleaning and transformation, the transaction dataset contained **50,000 records and 50,000 unique transaction IDs**.

### Data Preparation & Cleaning

Data preparation was performed using Power Query.

Key transformation steps included:

- Removed duplicate records using `transaction_id`.
- Converted date columns into appropriate date formats.
- Replaced missing transaction fee values with zero.
- Standardized transaction amount and tax values using absolute values.
- Converted currency values into uppercase.
- Trimmed unnecessary spaces from text fields.
- Standardized inconsistent transaction channel entries, including `M@bile App`.
- Merged customer name fields for cleaner customer information.

These steps improved data consistency and prepared the datasets for analysis and visualization.

## 4. ✨ Dashboard Features & Highlights

### 🔍 Business Problem

Financial transaction datasets often contain large volumes of records, making it difficult to monitor transaction activity, understand customer contribution, identify category-level patterns, and track changes over time.

Without a consolidated analytical view, users may struggle to answer questions such as:

- Which transaction categories account for the largest share of transaction value?
- Which customer segments contribute the most?
- What percentage of transactions fail or remain pending?
- How does transaction value change year over year?
- Which financial KPIs require closer monitoring?

### 🎯 Goal of the Dashboard

To develop an interactive financial analytics dashboard that:

- Provides a consolidated overview of financial transaction activity.
- Tracks important financial KPIs.
- Identifies transaction trends across different periods.
- Analyzes customer segment and category-level contributions.
- Monitors successful, failed, and pending transactions.
- Enables users to explore transaction data through interactive filters.

### 📊 Walkthrough of Key Visuals

The dashboard consists of two report pages:

**1. Overview Analysis**

Provides a consolidated view of financial transaction performance.

**Key Performance Indicators (KPIs):**

- Total Transaction Amount
- Total Transactions
- Average Transaction Value
- Total Fees
- Total Tax

**Key Visualizations & Features:**

- **Transaction Trends:** Analyze transaction activity over time.
- **Year-over-Year Analysis:** Compare transaction performance across years.
- **Transaction Category Analysis:** Understand the contribution of different transaction categories.
- **Customer Segment Analysis:** Compare transaction value across customer segments.
- **Transaction Status Analysis:** Examine successful, failed, and pending transactions.
- **Interactive Slicers:** Filter the dashboard by Year, Dynamic Metric, Occupation, and Category.

**2. Transactions**

Provides a detailed view of individual financial transaction records.

Key features include:

- Detailed transaction-level data table.
- Interactive filtering and drill-down analysis.
- Exploration of individual transaction records.
- Detailed examination of transaction patterns.

### 📈 Key Business Insights

The analysis of 50,000 cleaned financial transactions revealed the following insights:

**1. Overall Financial Performance**

- Total Transaction Value: INR 455.53 Million
- Total Transactions: 50,000
- Average Transaction Value: INR 9,110.68
- Total Transaction Fees: INR 725,893.72
- Total Transaction Tax: INR 130,736.35

**2. Transaction Category Analysis**

Loan EMI and Transfers together accounted for **55.22% of total transaction value**, indicating that these categories represented a substantial share of overall transaction activity.

**3. Customer Segment Analysis**

Retail customers contributed **54.46% of total transaction value**, making them the largest customer segment by transaction value.

**4. Transaction Status Analysis**

- Successful Transactions: 42,869 (85.74%)
- Failed Transactions: 5,096 (10.19%)
- Pending Transactions: 2,035 (4.07%)

Successful transactions represented the majority of transaction volume.

**5. Year-over-Year Analysis**

Transaction value increased by approximately **1.41% in 2025 compared with 2024**.

The 2026 dataset covers January through April only, so it represents a partial year and should not be directly compared with full-year figures.

### 💡 Business Impact & Potential Applications

The dashboard provides a consolidated view of financial transaction activity, helping users:

- **Financial Monitoring:** Track transaction KPIs, fees, and taxes.
- **Customer Analysis:** Understand customer segment contributions.
- **Category Analysis:** Identify transaction categories contributing significantly to total transaction value.
- **Transaction Monitoring:** Examine successful, failed, and pending transaction patterns.
- **Performance Tracking:** Compare transaction activity across different reporting periods.

These insights can support financial reporting, transaction monitoring, and further business analysis.

## 5. 📸 Dashboard Preview

### Overview Analysis

![Finance Analytics Dashboard Preview](Dashboard.png)

## 6. 👨‍💻 Author

**Aditya Kakade**

Aspiring Data Analyst | Computer Engineering Student

- LinkedIn: [linkedin.com/in/aditya-kakade-09015532b](https://www.linkedin.com/in/aditya-kakade-09015532b)
- GitHub: [github.com/adityakakade897](https://github.com/adityakakade897)

---

**Project Type:** Independent Data Analytics Project

**Tools:** Power BI | Power Query | DAX

*This project demonstrates practical skills in data preparation, data modeling, financial analysis, KPI development, and interactive dashboard creation.*
