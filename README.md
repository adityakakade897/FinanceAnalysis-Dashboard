# FinanceAnalysis-Dashboard
# Finance Analytics Dashboard | Power BI

An interactive financial analytics dashboard built using **Microsoft Power BI, Power Query, and DAX** to analyze financial transactions, monitor key performance indicators (KPIs), and identify transaction trends and customer patterns.

## 📌 Project Overview

This project focuses on analyzing financial transaction data to understand transaction activity, customer behaviour, payment patterns, and financial trends over time.

Using Power Query for data cleaning and transformation and Power BI for visualization, I developed an interactive dashboard that provides an overview of financial performance and allows users to explore transaction-level details through dynamic filters.

### Project Objectives

- Analyze financial transaction trends over time.
- Monitor key financial performance indicators.
- Understand transaction patterns across categories and customer segments.
- Examine transaction success, failure, and pending statuses.
- Enable interactive filtering and detailed transaction analysis.

## 🛠️ Tools & Technologies

- **Power BI:** Dashboard development and data visualization.
- **Power Query:** Data cleaning, transformation, and preparation.
- **DAX:** Measures, calculated columns, and analytical calculations.
- **Data Modeling:** Establishing relationships between transaction and customer data.

## 📂 Dataset Description

The project uses two CSV datasets:

| Dataset | Records | Columns |
|---|---:|---:|
| finance_transactions.csv | 50,069 | 15 |
| customers.csv | 5,000 | 11 |

**Data coverage:** January 2023 – April 2026.

The transaction dataset contains financial transaction details, while the customer dataset provides customer-related information for segmentation and analysis.

After data cleaning and transformation, the transaction dataset contained **50,000 records and 50,000 unique transaction IDs**.

## 🧹 Data Cleaning & Transformation

Data preparation was performed using Power Query.

Key steps included:

- Removed duplicate records using `transaction_id`.
- Converted date fields into appropriate date formats.
- Handled missing transaction fee values by replacing nulls with zero.
- Standardized transaction amount and tax values using absolute values.
- Converted currency values to uppercase.
- Trimmed unnecessary spaces from text fields.
- Standardized inconsistent transaction channel entries, including `M@bile App`.
- Merged customer name fields for cleaner customer information.

These transformations improved data consistency and prepared the datasets for analysis.

## 📊 Dashboard Structure

The dashboard contains two report pages.

### 1. Overview Analysis

Provides a high-level view of financial transaction activity.

**Key Performance Indicators:**
- Total Transaction Amount
- Total Transactions
- Average Transaction Value
- Total Fees
- Total Tax

**Analysis includes:**
- Transaction trends over time.
- Year-over-year (YoY) analysis.
- Transaction distribution by category.
- Customer segment analysis.
- Transaction status analysis.
- Interactive filtering using Year, Dynamic Metric, Occupation, and Category slicers.

### 2. Transactions

Provides a detailed view of individual transaction records.

**Features:**
- Transaction-level data table.
- Detailed transaction information.
- Interactive filtering and drill-down analysis.
- Exploration of transaction patterns and records.

## 📈 Key Findings & Insights

The analysis of 50,000 cleaned financial transactions revealed the following:

| Metric | Result |
|---|---:|
| Total Transaction Value | INR 455.53 Million |
| Total Transactions | 50,000 |
| Average Transaction Value | INR 9,110.68 |
| Total Transaction Fees | INR 725,893.72 |
| Total Transaction Tax | INR 130,736.35 |

### Important Business Insights

**1. Transaction Category Concentration**

Loan EMI and Transfers together accounted for **55.22% of total transaction value**, indicating that these categories represented a substantial share of transaction activity.

**2. Customer Segment Contribution**

Retail customers contributed **54.46% of total transaction value**, making them the largest customer segment by transaction value.

**3. Transaction Status Analysis**

- Successful transactions: 42,869 (85.74%)
- Failed transactions: 5,096 (10.19%)
- Pending transactions: 2,035 (4.07%)

Successful transactions represented the majority of transaction volume.

**4. Year-over-Year Analysis**

Transaction value increased by approximately **1.41% in 2025 compared with 2024**.

The 2026 dataset covers only January through April, so it is a partial-year period and should not be directly compared with full-year figures.

## 💡 Business Value

The dashboard provides a consolidated view of transaction activity and customer segments, helping users:

- Monitor financial transaction KPIs.
- Identify categories contributing significantly to transaction value.
- Understand customer segment contribution.
- Track transaction success and failure patterns.
- Compare transaction performance across reporting periods.

## 📁 Project Files

The repository contains the following project assets:

- `finance_transactions.csv` – Transaction dataset.
- `customers.csv` – Customer dataset.
- `Finance_Analytics_Dashboard.pbix` – Power BI dashboard file.
- `screenshots/` – https://github.com/adityakakade897/FinanceAnalysis-Dashboard/blob/main/Dashboard.png
- `README.md` – Project documentation.

*Adjust the file names and folder structure to match the actual files uploaded to the repository.*

## 🚀 How to Explore the Project

1. Clone or download this repository.
2. Install Microsoft Power BI Desktop.
3. Open the `.pbix` dashboard file.
4. If prompted, update the CSV file paths to their local locations.
5. Refresh the data if required.
6. Explore the Overview Analysis and Transactions pages using the available slicers and filters.

## 📌 Limitations

- The analysis is based on the provided transaction and customer datasets.
- The dataset covers January 2023 through April 2026; 2026 represents a partial year.
- The dashboard presents descriptive analysis and does not establish causal relationships.
- Transaction value represents the value of transactions analyzed, not business revenue or profit.

## 👨‍💻 Author

**Aditya Kakade**

Computer Engineering Student | Aspiring Data Analyst

- LinkedIn: [linkedin.com/in/aditya-kakade-09015532b](https://www.linkedin.com/in/aditya-kakade-09015532b)
- GitHub: [github.com/adityakakade897](https://github.com/adityakakade897)

---

*This project was developed as an independent data analytics project to demonstrate practical skills in data preparation, Power BI dashboard development, DAX, and financial data analysis.*
