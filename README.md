# 📊 India Sales & Audience Intelligence — MIS Dashboard

[![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](#%EF%B8%8F-tools--techniques-used)
[![MIS Reporting](https://img.shields.io/badge/Domain-MIS%20%26%20BI-8B2635?style=for-the-badge)](#%EF%B8%8F-project-overview)
[![Dataset](https://img.shields.io/badge/Records-2%2C200%20Rows%20%7C%204%2C347%20Users-1F2937?style=for-the-badge)](#%EF%B8%8F-workbook-architecture)
[![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=for-the-badge)](#%EF%B8%8F-project-overview)

An end-to-end **Excel MIS & Business Intelligence** workbook analyzing pan-India sales, profit margins, regional performance, product-level traction, and multi-dimensional audience behavior across **2,200 dataset rows**, **953 orders**, and **4,347 users**[cite: 1, 2, 3, 4, 5].

---

## 🎯 Project Overview

Built to convert granular order and user-session data into executive-ready reporting—combining **Raw Data**, **Pivot Tables**, **State & Audience Summaries**, a **Static Executive Dashboard**, and an **Active MIS Dashboard** with interactive slicers and geo-mapping[cite: 1, 2, 3, 4, 5].

### Key Performance Indicators (KPIs)

| Metric | Value | Notes / Context |
| :--- | :--- | :--- |
| **Total Revenue** | **₹2,43,89,146** | Across all states, categories & channels |
| **Total Profit** | **₹81,24,955** | ~33.3% overall profit margin |
| **Total Orders** | **953** | Across 6,590 total sessions |
| **Total Users** | **4,347** | Mobile-dominant audience |
| **Top Selling State** | **Gujarat** | ₹20,58,624 revenue \| ₹6,82,290 profit \| 333 users |
| **Top Selling Product** | **Pressure Cooker** | ₹3,40,916 profit (₹10,42,512 revenue) |
| **Top Revenue Category** | **Electronics** | ₹34,35,346 revenue \| ₹11,88,564 profit |
| **Top Channel (Users & Orders)** | **Retail Store** | 1,246 users \| 269 orders \| ₹70,99,367 revenue[cite: 1, 2, 3, 4, 5] |

---

## 📸 Visual Showcase & Workbook Views

### 1. Active MIS Dashboard (Slicers, Trend Chart & India Map)
![Active MIS Dashboard](screenshots/Active-Dashboard.png)[cite: 2, 7]

### 2. Static Executive Dashboard (KPIs, Top 10 States & Category Share)
![Static Executive Dashboard](screenshots/Static-board.png)[cite: 3, 7]

### 3. State Summary Matrix (Revenue, Profit, AOV, Margin % & Share %)
![State Summary Data](screenshots/State-Summary-DATA.png)[cite: 4, 7]

### 4. Pivot Tables & Aggregations
![Pivot Data Sheet](screenshots/Pivot-Sheet.png)[cite: 6, 7]

### 5. Raw Data Schema & Transactional Records
![Raw Data Sheet](screenshots/Raw-DATA.png)[cite: 5, 7]

---

## 🗂️ Workbook Architecture

| Tab / Sheet | Role in MIS Workflow | Key Fields & Components |
| :--- | :--- | :--- |
| **Raw Data** | Base transactional & session table | `Order ID`, `Date`, `State`, `Region`, `City`, `Category`, `Product`, `Channel`, `Age Group`, `Gender`, `Device`, `Sessions`, `Users`, `Orders`, `Qty`, `Unit Price`, `Revenue`, `Profit`, `Month` |
| **Pivot DATA** | Dynamic multi-table aggregation layer | Monthly profit, state-wise revenue & profit, product profit ranking, gender/device/region user counts, channel breakdown |
| **State Summary** | State-level KPI & margin matrix | `State`, `Region`, `Total Revenue (₹)`, `Total Profit (₹)`, `Total Orders`, `Total Users`, `Avg Order Value (₹)`, `Profit Margin %`, `Revenue Share %` |
| **Audience Analysis** | User demographics & behavior | Breakdown by `Gender`, `Device`, `Region`, and `Age Group` (`18-24`, `25-34`, `35-44`, `45-54`, `55+`) |
| **Dashboard (Static)** | Snapshot view for quick review | Top KPI cards, Top 10 States by Revenue, Revenue by Category, Category Revenue Share |
| **Active MIS Dashboard** | Interactive reporting view | **Month** & **Category** slicers, monthly profit column chart, Bing choropleth map of India, and donut charts[cite: 1, 2, 3, 4, 5, 6] |

---

## 📈 Performance Breakdown Tables

### Top 10 States by Revenue

| Rank | State | Revenue (₹) | Profit (₹) | Orders | Users |
| :---: | :--- | :---: | :---: | :---: | :---: |
| 1 | **Gujarat** | ₹20,58,624 | ₹6,82,290 | 65 | 333 |
| 2 | **Rajasthan** | ₹19,97,397 | ₹6,54,399 | 84 | 352 |
| 3 | **Tamil Nadu** | ₹17,81,977 | ₹6,03,860 | 74 | 297 |
| 4 | **Karnataka** | ₹17,73,389 | ₹5,90,387 | 65 | 316 |
| 5 | **Uttar Pradesh** | ₹16,35,160 | ₹5,38,083 | 67 | 333 |
| 6 | **Maharashtra** | ₹15,96,952 | ₹5,44,625 | 67 | 283 |
| 7 | **Delhi** | ₹15,74,209 | ₹5,25,261 | 63 | 261 |
| 8 | **Madhya Pradesh** | ₹15,35,705 | ₹4,87,877 | 67 | 338 |
| 9 | **Telangana** | ₹15,26,294 | ₹5,29,040 | 64 | 289 |
| 10 | **West Bengal** | ₹14,89,253 | ₹4,85,430 | 60 | 276[cite: 3, 4, 5] |

### Category Performance Summary

| Category | Revenue (₹) | Profit (₹) | Orders |
| :--- | :---: | :---: | :---: |
| **Electronics** | ₹34,35,346 | ₹11,88,564 | 127 |
| **Grocery** | ₹33,80,781 | ₹11,03,639 | 120 |
| **Sports & Fitness** | ₹33,42,767 | ₹11,04,843 | 136 |
| **Mobiles & Accessories** | ₹32,59,636 | ₹10,97,550 | 127 |
| **Beauty & Personal Care** | ₹29,48,290 | ₹9,87,453 | 115 |
| **Home & Kitchen** | ₹28,74,778 | ₹9,31,943 | 109 |
| **Fashion & Apparel** | ₹27,84,117 | ₹9,34,992 | 116 |
| **Books & Stationery** | ₹23,63,431 | ₹7,75,971 | 103[cite: 3, 5] |

### Channel & Top Profitable Products

| Channel | Revenue (₹) | Profit (₹) | Orders | Users |
| :--- | :---: | :---: | :---: | :---: |
| **Retail Store** | ₹70,99,367 | ₹23,46,016 | 269 | 1,246 |
| **Online App** | ₹60,09,099 | ₹20,27,205 | 236 | 1,019 |
| **Website** | ₹59,47,324 | ₹20,05,339 | 235 | 1,084 |
| **Marketplace** | ₹53,33,356 | ₹17,46,394 | 213 | 998[cite: 1, 5] |

- **Top Profitable Products:** **Pressure Cooker** (₹3,40,916 profit), **Laptop Bag** (₹3,18,238 profit), **Cricket Bat** (₹3,18,049 profit), **LED TV 43"** (₹3,14,811 profit), and **Mobile Cover** (₹3,11,169 profit).

---

## 🔍 Key Analytical Insights

- **Regional Revenue Leaders:** **Gujarat** generates the highest revenue (**₹20,58,624**), while **Rajasthan** records the highest order volume (**84 orders**) and user count (**352 users**) among the top states.
- **High Order Volume vs. Revenue:** **Sports & Fitness** leads in total orders (**136**), while **Electronics** generates the highest total revenue (**₹34,35,346**) and profit (**₹11,88,564**).
- **Audience & Device Trends:** Out of **4,347 users**, **Mobile** drives the majority of traffic (**2,984**), ahead of **Desktop** (**1,036**) and **Tablet** (**327**). Gender distribution stands at **2,238 Male**, **2,001 Female**, and **108 Other**, with **25–34** being the largest age bracket (**1,368 users**).
- **Multi-Channel Balance:** **Retail Store** leads in revenue (**₹70,99,367**) and orders (**269**), while **Online App**, **Website**, and **Marketplace** contribute substantial digital volume.

---

## 🛠️ Tools & Techniques Used

- **Microsoft Excel:** Pivot Tables, Slicers, Conditional Formatting, KPI Cards, Bar/Donut Charts, and Bing Geo Map Visualization
- **MIS & Data Analysis:** Profit Margin %, Revenue Share %, Average Order Value (AOV), Regional & Demographic Segmentation, Multi-Tab Dashboard Architecture

---

## 📂 Repository Structure

```text
├── screenshots/
│   ├── Active-Dashboard.png
│   ├── Pivot-Sheet.png
│   ├── Raw-DATA.png
│   ├── State-Summary-DATA.png
│   └── Static-board.png
├── MIS_FinalProject.xlsx
└── README.md
```[cite: 7]
