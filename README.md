# E-Commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard analyzing UK online retail data (2010–2011, 540K+ transactions), connected live to an **Azure SQL Database**. This project demonstrates analyst-side skills: data modeling, DAX measures, interactive visualizations, and business insight generation.

> Part of an end-to-end e-commerce data solution: **Python ETL → Azure ETL → Power BI Analytics.**

---

## 📊 Overview

This dashboard turns raw transactional retail data into an interactive analytics layer. Data is pulled directly from Azure SQL Database into Power BI, where KPIs and DAX measures power a clean, filterable report for business decision-making.

---

## 🛠️ Tech Stack

- **SQL** — querying and validation
- **Azure SQL Database** — cloud data source (live connection)
- **Power BI Desktop** — reporting and visualization
- **DAX** — custom measures (revenue, orders, AOV)

---

## 📈 Key Metrics (KPIs)

| Metric | Value |
|---|---|
| Total Revenue | 9.75M |
| Total Orders | 26K |
| Total Quantity Sold | 5M |
| Average Order Value | 376 |

---

## 🧮 DAX Measures

```dax
Total Revenue  = SUMX(sales, sales[quantity] * sales[unitprice])
Total Orders   = DISTINCTCOUNT(sales[invoiceno])
Total Quantity = SUM(sales[quantity])
Avg Order Value = [Total Revenue] / [Total Orders]
```

---

## 📉 Visuals

- **Monthly Revenue Trend** — revenue over time (line chart)
- **Top 10 Products by Revenue** — best-selling products (bar chart)
- **Revenue by Country** — geographic revenue breakdown (bar chart)
- **Interactive Slicers** — filter by date range and country

---

## 💡 Key Insights

1. **UK dominates revenue.** The large majority of total revenue comes from the United Kingdom, with all other countries contributing marginally. This signals heavy market concentration and a clear opportunity for international expansion.

2. **Strong seasonal trend.** Revenue rises sharply from September and peaks in November–December, reflecting the holiday shopping season — critical for inventory and marketing planning.

3. **A few products drive sales.** Top products such as the DOTCOM and REGENCY-line items generate a disproportionate share of revenue, a classic pattern where a small set of SKUs dominates.

4. **Healthy average order value.** Across ~26K orders generating ~9.75M in revenue, the average order value is ~376 — a useful baseline for upsell and bundling strategies.

---

## 🖼️ Dashboard Screenshot

![E-Commerce Sales Dashboard](dashboard.png)

---

## 📂 Repository Contents

| File | Description |
|---|---|
| `ecommerce-dashboard.pbix` | Power BI report file |
| `dashboard.png` | Dashboard screenshot |
| `README.md` | Project documentation |

---

## 🔗 Related Projects

This is the analytics layer of a three-part e-commerce data solution:

1. **End-to-End ETL Pipeline** — Python + Snowflake
2. **Cloud ETL Pipeline** — Azure Data Factory
3. **Analytics Dashboard** — Power BI *(this project)*
