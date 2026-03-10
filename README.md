# 📊 Sales Performance Dashboard — Tableau

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Status](https://img.shields.io/badge/Status-Live%20on%20Tableau%20Public-brightgreen?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-abd--elfatah--gaber-181717?style=for-the-badge&logo=github)

> An interactive Tableau dashboard delivering deep insights into retail sales performance, profitability, and product trends across the United States — enabling data-driven decision-making at a glance.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Screenshots](#-screenshots)
- [Dataset Description](#-dataset-description)
- [Technical Stack](#-technical-stack)
- [Insights & Findings](#-insights--findings)
- [How to View](#-how-to-view)
- [Contact](#-contact)

---

## 🔍 Project Overview

The **Sales Performance Dashboard** is a comprehensive business intelligence solution built with Tableau, powered by real retail transaction data covering the full year of **2024**. It provides a 360° view of sales operations by tracking key metrics such as total revenue, profit margins, order volumes, and regional performance — all in one unified, interactive interface.

This dashboard is designed for business stakeholders, sales managers, and analysts who need a fast and intuitive way to monitor KPIs, spot trends, and identify growth opportunities across different dimensions: time, geography, product category, and customer demographics.

---

## ✨ Key Features

- **📈 KPI Summary Cards** — Snapshot of Total Revenue ($1.28M), Total Profit ($641K), Total Orders (6,135), and Profit Margin (50%)
- **📅 Time-Series Analysis** — Monthly trend lines showing revenue and profit evolution throughout 2024
- **🗺️ Geographic Heatmap** — Sales distribution across 5 U.S. regions and 9 states, visualized on an interactive map
- **🛍️ Category & Sub-Category Breakdown** — Revenue comparison across 5 product categories (Electronics, Home Appliances, Hardware, Accessories, Office Supplies)
- **👥 Customer Demographics View** — Segmentation by age group (18–70) and gender (Male/Female)
- **🔽 Dynamic Filters** — Interactive filters for Region, Category, Gender, and Date range
- **📊 Top Products Analysis** — Ranking of best-performing products by revenue contribution
- **🏙️ City-Level Drill-Down** — Performance breakdown across top cities including Miami, Chicago, and Los Angeles

---

## 📸 Screenshots

> *Place your dashboard screenshots in a `/screenshots` folder and update the paths below.*

### 🖥️ Main Dashboard View
![Main Dashboard](screenshots/main-dashboard.png)

### 📊 Sales Trend & Category Analysis
![Sales Trend](screenshots/sales-trend.png)

### 🗺️ Regional Performance Map
![Regional Map](screenshots/regional-map.png)

> 💡 **Tip:** Take clear screenshots from Tableau Public and place them in a `/screenshots` folder in this repository to make your work shine!

---

## 🗃️ Dataset Description

| Attribute          | Details                                                                 |
|--------------------|-------------------------------------------------------------------------|
| **Source**         | Retail Transactions Dataset (Superstore-style)                          |
| **Format**         | Microsoft Excel `.xlsx`                                                 |
| **Time Period**    | January 2024 – December 2024 (Full Year)                               |
| **Total Records**  | 6,135 transactions                                                      |
| **Geographies**    | 5 U.S. Regions · 9 States · Multiple Cities                            |
| **Categories**     | Electronics, Home Appliances, Hardware, Accessories, Office Supplies    |

**Key Fields:**

| Field           | Description                                  |
|-----------------|----------------------------------------------|
| `Customer_ID`   | Unique customer identifier                   |
| `Name / Age / Gender` | Customer demographic info             |
| `Region / City / State` | Geographic location                  |
| `Date`          | Transaction date                             |
| `Product_Name / Category` | Product details                    |
| `Quantity / Price / Discount` | Sales figures               |
| `Cost_Price`    | Product cost (used to calculate profit)      |
| `Supplier_Name` | Supplier information                         |

---

## 🛠️ Technical Stack

| Tool                      | Purpose                                          |
|---------------------------|--------------------------------------------------|
| **Tableau Desktop**       | Dashboard design, data visualization, publishing |
| **Tableau Public**        | Cloud hosting & sharing of the dashboard         |
| **Microsoft Excel**       | Data source (`.xlsx` — 6,135 rows, 20 columns)   |
| **Calculated Fields**     | Profit = Revenue − Cost · Profit Margin %        |

---

## 💡 Insights & Findings

Based on real analysis of the 2024 retail dataset:

1. **💰 Total Revenue hit $1.28M with a 50% profit margin** — The business generated $641,825 in profit across 6,135 transactions, reflecting a healthy and consistent margin across all categories.

2. **📦 Electronics & Home Appliances dominate revenue** — Electronics led with **$472,528** (37%) followed by Home Appliances at **$441,020** (34%), together accounting for over 70% of total revenue.

3. **🏙️ Miami is the top-performing city** — Miami generated **$252,000** in revenue, significantly ahead of Chicago ($200K) and Los Angeles ($189K), making it the key market to prioritize.

4. **📍 Midwest leads regionally** — The Midwest region topped all 5 regions with **$307,937** in revenue, while the North region recorded the lowest at $223,939.

5. **📆 January was the strongest month** — Revenue peaked in January at **$119,410**, while November recorded the lowest at $99,715 — suggesting opportunities for Q4 promotional campaigns.

6. **👥 Nearly equal gender split** — Male customers (51.2%) and Female customers (48.8%) are almost evenly distributed, indicating the brand appeals broadly across genders.

7. **🎂 Average customer age is 45.8 years** — The customer base spans ages 18–70, with a middle-aged core demographic that should inform product positioning and marketing messaging.

8. **💸 Discounts are conservatively applied** — The average discount is only **4.9%** (max 10%), which contributes to maintaining the strong 50% profit margin across all categories.

---

## 🌐 How to View

Explore the **live interactive dashboard** directly on Tableau Public — no installation required:

### 🔗 [👉 Open the Sales Dashboard on Tableau Public](https://public.tableau.com/app/profile/abd.elfatah.gaber/viz/final_17728164343740/SalesDashboard)

> **To interact with the dashboard:**
> - Use the **filter panels** to slice data by region, category, or date
> - **Hover** over any chart element to see detailed tooltips
> - **Click** on chart elements to cross-filter other views dynamically

---

## 📁 Repository Structure

```
📦 Tableau-Projects/
├── 📊 SalesDashboard.twbx              # Tableau packaged workbook
├── 📄 data/
│   └── Retail_Data_for_Lab1.xlsx       # Source dataset (6,135 rows · 20 columns)
├── 🖼️ screenshots/
│   ├── main-dashboard.png
│   ├── sales-trend.png
│   └── regional-map.png
└── 📝 README.md
```

---

## 📬 Contact

| Platform              | Link |
|-----------------------|------|
| 💼 **GitHub**         | [github.com/abd-elfatah-gaber](https://github.com/abd-elfatah-gaber) |
| 📊 **Tableau Public** | [public.tableau.com/profile/abd.elfatah.gaber](https://public.tableau.com/app/profile/abd.elfatah.gaber) |
| 📧 **Email**          | [abdelfatahgaber21@gmail.com](mailto:abdelfatahgaber21@gmail.com) |
| 💼 **LinkedIn**       | [Abd Elfatah Gaber Ebrahim](https://www.linkedin.com/in/abd-elfatah-gaber-ebrahim-6914501b8) |

---

<div align="center">

⭐ *If you found this project useful or insightful, consider giving it a star!* ⭐

**Made with ❤️ using Tableau · Data Analysis by Abd Elfatah Gaber**

</div>
