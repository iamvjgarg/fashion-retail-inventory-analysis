# 👗 Fashion Retail Inventory & Sales Analysis

## 📌 Project Overview

This project analyses inventory and sales for a small fashion retail store selling men's, women's and unisex clothing. It covers 12 months, from November 2025 to October 2026.

It identifies slow-moving products, potential overstock and the money tied up in unsold stock.

> **Note:** The dataset is synthetic. I generated it with Python Faker for learning and portfolio purposes. It does not contain real customer or business records.

## 🎯 Business Problem

Excess inventory and unsold clothing can significantly affect a store's profitability and cash flow.

This project aims to answer important business questions:

- Which products are selling the most and the least?
- Which clothing categories generate the highest revenue?
- How much inventory is currently available?
- Which products have high remaining stock?
- Which products have low sell-through?
- How much money is tied up in potential overstock?

## 🎯 Project Objectives

- Analyse overall inventory and sales performance.
- Identify best-selling and least-selling products.
- Evaluate category-wise sales performance.
- Calculate current stock and inventory value.
- Identify potential overstock and low sell-through products.
- Present actionable business insights through an interactive dashboard.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data model, Power Pivot measures and PivotTables |
| MySQL | Database creation, data management and SQL analysis |
| Python | Data checks, analysis and CSV export using Pandas |
| Power BI | Interactive dashboard and data visualisation |

## 📂 Dataset Description

The project uses four interconnected datasets:

| Dataset | Description |
|---|---|
| Products | Product details, categories, sizes, colours and pricing |
| Opening Inventory | Initial stock quantities and stock values |
| Purchases | Purchase transactions, suppliers, quantities and costs |
| Sales | Sales transactions, quantities, discounts and revenue |

**Product categories include:**
- T-Shirts
- Shirts
- Jeans
- Trousers
- Kurtas
- Dresses
- Sweaters
- Jackets

## 🔍 Analysis Performed

### 1. Excel Analysis
- Data loading and preparation.
- Data model relationships.
- KPI calculations.
- Best-selling and least-selling product analysis.
- Category-wise sales performance.
- Inventory and potential overstock analysis.
- PivotTables and Power Pivot measures.

### 2. SQL Analysis – MySQL
- Database and table creation.
- Primary and foreign key relationships.
- Data aggregation using SUM and GROUP BY.
- Data joining using INNER JOIN and LEFT JOIN.
- Top 4 best-selling and least-selling products.
- Category-wise sales analysis.
- Current stock calculations.
- Potential overstock identification.

### 3. Python Analysis
- Data loading using Pandas.
- Missing value and duplicate checks.
- Inventory calculations.
- Product-wise and category-wise sales analysis.
- Potential overstock analysis.
- Sell-through calculations.
- Data validation.
- Exporting analysis results into CSV files.

### 4. Power BI Dashboard

The final interactive report contains two pages.

**Page 1 – Inventory & Sales Performance Overview**

- Total Units Purchased
- Total Sales Revenue
- Total Units Sold
- Current Stock
- Current Inventory Value
- Category-wise Sales Revenue
- Monthly Revenue Trend
- Top 4 Best-Selling Products
- Category and Season slicers

**Page 2 – Overstock & Inventory Risk Analysis**

- Potential Overstock Units
- Potential Overstock Value
- Potential Overstock by Product
- Sell-Through % by Product
- Stock Summary by Product
- Category and Season slicers

### How overstock is defined

- **Sell-through %** = units sold ÷ (opening stock + units purchased)
- **Potential overstock** = products with stock remaining and sell-through below 30%, checked for each size (SKU)

## 📊 Power BI Dashboard Preview

### Page 1 – Inventory & Sales Performance Overview

![Sales overview](dashboard_page1.png)

### Page 2 – Overstock & Inventory Risk Analysis

![Overstock analysis](dashboard_page2.png)

## 💡 Key Findings

- **Total revenue was ₹7.91 lakh** from 970 units sold.
- **Shirts and jeans brought in 49% of revenue.**
- **Potential overstock is ₹12.02 lakh**, which is 82% of the total inventory value. It sits in 16 of the 36 SKUs.
- **Winter wear is the biggest risk.** Jackets and sweaters hold 54% of the inventory value, but sold only 45 units in 12 months.
- **Winter stock was bought too late.** The store bought 399 winter units in February and March 2026, costing ₹2.88 lakh, and sold only 1 in those two months.

## ✅ Recommendations

- Stop buying winter wear after January.
- Clear the existing jackets and sweaters before placing new orders.
- Buy fewer dresses and kurtas in the sizes with low sell-through.
- Review sell-through every month before reordering.

## 📈 Business Value

This project demonstrates how data analytics can support small retail businesses in making better inventory decisions.

By combining sales and purchase information with current stock calculations, store owners can identify potential inventory risks and make more informed decisions about future purchases.

## 🧠 Skills Demonstrated

- Data Quality Checks
- Data Modelling
- SQL Queries
- Data Aggregation
- Python Data Analysis
- Pandas
- Inventory Analysis
- Sales Performance Analysis
- Business Problem Solving
- Power BI Dashboard Development

## ▶️ How to Run

1. Download or clone this repository.
2. **Python:** run `pip install pandas`, then `python inventory_analysis.py`.
3. **SQL:** run the `CREATE` statements in `Inventory_Analysis.sql`, import the four CSV files (products first), then run the queries.
4. **Excel and Power BI:** open `Inventory_Analysis.xlsx` and `Inventory_Analysis.pbix`. The data is already loaded.

## 👨‍💻 Author

**Varun Garg**

Data Analyst | Excel | SQL | Python | Power BI

This project represents my practical learning journey in data analytics and my interest in applying data-driven solutions to real-world retail business problems.

---

⭐ If you find this project interesting, feel free to explore the repository!
