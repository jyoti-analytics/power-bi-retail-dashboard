# 📊 Online Retail Sales Intelligence & Fraud Detection Dashboard
### Power BI | DAX | Data Modeling | Anomaly Detection

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

---

## 📌 Project Overview

A 4-page enterprise-grade Power BI dashboard built on the **UCI Online Retail Dataset** (541,909 transactions, 38 countries, Dec 2010 – Dec 2011). This project demonstrates end-to-end analytics engineering — from raw data cleaning in Power Query to DAX-powered KPIs, customer segmentation, and a dedicated fraud & anomaly detection page inspired by real-world cybersecurity analysis.

---

## 📁 Dataset

| Property | Detail |
|---|---|
| Source | UCI Machine Learning Repository — Online Retail Dataset |
| Rows | 541,909 (406,829 after cleaning) |
| Columns | InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country |
| Period | December 2010 – December 2011 |
| Countries | 38 |

---

## 🗂️ Dashboard Pages

### Page 1 — Executive Summary
> High-level KPIs for business stakeholders

- **Total Revenue** — £8M+
- **Total Orders** — 22K+
- **Average Order Value (AOV)** — £374
- **Return Rate** — 16.47%
- Monthly Revenue Trend line chart

**DAX measures:** `Total Revenue`, `Total Orders`, `AOV`, `Return Rate`

---

### Page 2 — Sales Intelligence
> Product performance and geographic distribution

- **Top 10 Products by Revenue** — Clustered bar chart with Top N filter
- **Country Revenue Map** — Bubble map across 38 countries
- **Monthly Revenue Trend** — Time intelligence line chart

**DAX measures:** `Total Revenue` with time-based filtering

---

### Page 3 — Customer Analytics
> Customer segmentation and retention analysis

- **Top 10 Customers by Revenue** — Clustered bar chart
- **Repeat vs One-Time Customers** — Pie chart segmentation
- **Key RFM Metrics** — Avg Order Frequency, Repeat Customers count, One-Time Customers count

**DAX measures:** `Repeat Customers`, `One Time Customers`, `Avg Order Frequency`

---

### Page 4 — 🔐 Fraud & Anomaly Detection
> Cybersecurity-inspired anomaly detection on transactional data

- **Total Cancellations KPI** — 4K+ cancelled orders detected
- **Suspicious Transactions KPI** — 40 zero/negative price anomalies flagged
- **Cancellation Spikes by Month** — Line chart revealing unusual patterns
- **Cancellations by Country** — Top 10 countries with highest cancellation rates
- **Suspicious Transactions Table** — Drilldown into flagged invoices with zero-price items

**DAX measures:** `Total Cancellations`, `Suspicious Transactions`, `Cancellation Rate by Month`

> 💡 Inspired by Deloitte Australia Cybersecurity Job Simulation — applying pattern detection and anomaly flagging concepts to e-commerce transactional data.

---

## 🛠️ Technical Implementation

### Power Query (Data Cleaning)
- Removed 135,080 rows with null `CustomerID`
- Fixed data types (InvoiceDate → DateTime, CustomerID → Text)
- Engineered new columns: `Revenue`, `IsCancelled`, `IsSuspiciousPrice`, `Year`, `Month`, `MonthName`, `YearMonth`

### DAX Measures
```
Total Revenue = SUM(Sales[Revenue])
Total Orders = DISTINCTCOUNT(Sales[InvoiceNo])
AOV = DIVIDE([Total Revenue], [Total Orders])
Return Rate = DIVIDE(CALCULATE(DISTINCTCOUNT(Sales[InvoiceNo]), Sales[IsCancelled] = "1"), DISTINCTCOUNT(Sales[InvoiceNo]))
Repeat Customers = CALCULATE(DISTINCTCOUNT(Sales[CustomerID]), FILTER(VALUES(Sales[CustomerID]), CALCULATE(DISTINCTCOUNT(Sales[InvoiceNo])) > 1))
Total Cancellations = CALCULATE(DISTINCTCOUNT(Sales[InvoiceNo]), Sales[IsCancelled] = "1")
Suspicious Transactions = CALCULATE(COUNTROWS(Sales), Sales[IsSuspiciousPrice] = "1")
```

---

## 💡 Key Insights

- **REGENCY CAKESTAND** is the top revenue-generating product
- **United Kingdom** accounts for ~85% of total revenue
- **16.47% return rate** indicates significant order cancellation activity worth investigating
- **Cancellation spikes** observed in specific months — potential fraud or operational issues
- **40 zero-price transactions** flagged as suspicious — possible data entry errors or fraud attempts
- **99%+ customers** are repeat buyers — strong customer retention

---

## 🚀 Skills Demonstrated

- Power Query data transformation & cleaning
- DAX measure engineering (aggregations, CALCULATE, DIVIDE, FILTER)
- Time intelligence & date hierarchy
- RFM customer segmentation
- Anomaly detection & fraud pattern analysis
- Data storytelling for executive and technical audiences
- Interactive dashboard design (Top N filters, cross-filtering)

---

## 📂 Repository Structure

```
power-bi-retail-dashboard/
│
├── Online_Retail_Dashboard.pbix    # Power BI Dashboard file
├── Online_Retail_Data_Set.xlsx     # Source dataset
└── README.md                       # Project documentation
```

---

## 👩‍💻 Author

**Jyoti Sharma** — Data Analyst | CS Graduate, University of Delhi 2026

[![GitHub](https://img.shields.io/badge/GitHub-jyoti--analytics-181717?style=flat&logo=github)](https://github.com/jyoti-analytics)

---

*Built as part of a Data Analyst portfolio project demonstrating Power BI, DAX, and business intelligence skills.*
