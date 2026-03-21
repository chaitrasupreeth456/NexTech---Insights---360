# NexTech Insights 360

**NexTech Insights 360** is an end-to-end Power BI analytics project built for **NexTech Peripherals**, a growing global hardware company. The solution brings together Finance, Sales, Marketing, Supply Chain, and Executive reporting into one interactive dashboard.

Built on **1.8M+ rows of data**, the project demonstrates how raw business data can be transformed into actionable insights for business decision-making.

---

## 📌 Business Overview

NexTech Peripherals sells computers and accessories through retailers, distributors, and direct channels across global markets. As the business scaled, Excel-based analysis became difficult to manage, limiting visibility into profitability, sales performance, and supply chain efficiency.

This project uses Power BI to create a centralized analytics solution for tracking business performance across key functions.

---

## 🎯 Project Objective & Dashboard Views

The objective of this project is to provide a 360-degree view of business performance and answer stakeholder questions across finance, sales, marketing, supply chain, and executive leadership.

The solution includes five dashboard views:

- **Finance View** – P&L analysis, Net Sales, Gross Margin %, and Net Profit %
- **Sales View** – customer, product, and regional sales performance
- **Marketing View** – product and regional profitability analysis
- **Supply Chain View** – Forecast Accuracy, Net Error, ABS Error, and inventory risk
- **Executive View** – revenue, market share, top customers, top products, and channel mix

<p align="center">
  <img src="images/Home_Page.png" alt="NexTech Insights Home Page" width="900"/>
</p>

> Additonal dashboard screenshots are available in the `images/` folder.

---

## 🗂️ Dataset Overview

The dashboard is built using a mix of transactional, forecast, pricing, cost, and master data.

### Dimension Tables
These tables provide descriptive business information used for slicing and filtering the analysis:

- **dim_customer** – customer details across markets and platforms
- **dim_market** – market, sub-zone, and region mapping
- **dim_product** – division, segment, and category hierarchy

### Fact Tables
These tables store business transactions and forecast records:

- **fact_sales_monthly** – monthly sales transactions
- **fact_forecast_monthly** – monthly demand forecasts

### Supporting Tables
These tables help calculate pricing, cost, and profitability metrics:

- **gross_price**
- **manufacturing_cost**
- **freight_cost**
- **pre_invoice_deductions**
- **post_invoice_deductions**

The data model enables analysis across customer, market, product, and time dimensions to support financial, commercial, marketing, and operational reporting.

---

## 🛠️ Tech Stack

- Power BI Desktop
- MySQL
- SQL
- DAX
- Power Query
- DAX Studio
- Excel / CSV

---

## 🚀 Skills Demonstrated

- Data cleaning and transformation
- Data modeling and relationship management
- DAX measures and calculated columns
- KPI dashboard design
- Conditional formatting
- Data validation techniques
- Using Bookmarks for visual switching,Page Navigation.
- Report optimization using DAX Studio
- Setting Dynamic titles

---

## 📊 Top Business Insights

- NexTech grew from **$823.85M** in 2021 to **$3.74bn** in 2022 Est, delivering **353.5% YoY revenue growth**.

- Gross Margin % improved from **36.49%** to **38.08%**, while Net Profit % declined from **-6.63%** to **-13.98%**.

- APAC was the largest region by revenue with **$1.92bn** in Net Sales, while NA generated **$1.02bn** and delivered stronger margin quality at **44.97% GM%** versus **35.88%** in APAC.

- Amazon was the largest customer by revenue with **$496.88M** in Net Sales, while NexTech Exclusive generated **$361.12M** and delivered stronger margin quality at **46.01% GM%** versus **36.78%** for Amazon.

- Notebook was the largest product segment with **$1.58bn** in Net Sales, but also the largest net profit drag at **-$222.16M** and **-14.06% NP%**.

- Forecast Accuracy improved from **72.99%** in 2021 to **81.17%** in 2022, while ABS Error reduced from **9,780.7K** to **6,899.0K**, a **29.46% improvement** in forecast precision.

- NexTech moved from minimal market presence in 2018–2019 to **9.9% PC market share** in 2022.

---
