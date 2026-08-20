# HexSoftwares_Ecommerce_Customer_Order_Analysis

## 📌 Project Overview
This project is submitted as **Task 2 (Data Analytics Domain)** for the **Hex Softwares Pvt. Ltd. Internship Program**.

The goal is to analyze e-commerce order data to understand **sales performance, customer behavior, product trends, and regional order patterns**, and to build KPI dashboards that support business decision-making.

## 🎯 Objective
- Track key business KPIs: Total Sales, Total Orders, Quantity Sold, and Profit
- Identify top-performing products and categories
- Understand regional sales distribution across Pakistan
- Analyze monthly sales trends across the year
- Identify top customers and preferred payment/shipping modes

## 🗂️ Dataset
A synthetic but realistic e-commerce orders dataset (`ecommerce_orders_raw.csv`) was generated with **1,200 orders** covering:
- Order ID, Order Date, Ship Date
- Customer ID & Name, Region, City
- Product Category & Name, Quantity, Unit Price
- Discount %, Gross Sales, Net Sales, Cost, Profit
- Ship Mode, Payment Mode, Order Priority

Time period: **January 2024 – December 2024**

## 🛠️ Tools Used
- **Microsoft Excel** – Data cleaning, SUMIFS/COUNTIF-based analysis, pivot-style KPI tables, charts, and dashboard
- **Python (pandas)** – Dataset generation and validation

## 📊 Workbook Structure (`ecommerce_analysis.xlsx`)
| Sheet | Description |
|---|---|
| **Dashboard** | KPI summary cards + 4 key charts (Category, Region, Monthly Trend, Top Products) |
| **Raw Data** | Full 1,200-row order dataset (formatted as an Excel Table) |
| **Category Analysis** | Orders, quantity, sales, profit & margin by product category |
| **Region Analysis** | Orders, quantity, sales & profit by region |
| **Monthly Trend** | Month-wise orders, sales & profit trend (with line chart) |
| **Top Products** | Top 10 products ranked by net sales (with bar chart) |
| **Customer Insights** | Top 10 customers by sales + payment mode breakdown |

## 🔑 Key Insights
- **Total Sales:** ~Rs. 1.12 crore across 1,200 orders
- **Total Profit:** ~Rs. 32.7 lakh (avg. margin ~29%)
- **Top Category:** Furniture generates the highest net sales despite fewer orders (higher order value)
- **Electronics** has the highest order volume and profit margin
- Sales are fairly distributed across Sindh, Punjab, KPK, Balochistan & Islamabad, with **Punjab and Sindh** leading in order volume
- **Standard shipping** is the most preferred delivery mode

## 📁 Repository Structure
```
HexSoftwares_Ecommerce_Customer_Order_Analysis/
│
├── ecommerce_analysis.xlsx     # Full Excel workbook (Dashboard + Analysis)
├── ecommerce_orders_raw.csv    # Raw dataset
└── README.md                   # Project documentation
```

## 👤 Author
**Rahul Malhi**
Data Analytics Intern – Hex Softwares Pvt. Ltd.
BS Computer Science, University of Sindh, Jamshoro

## 🔗 Submission
- Internship: Hex Softwares Pvt. Ltd. – Task 02 (Data Analytics)
- LinkedIn: Project completion post tagging **@HexSoftwares**
