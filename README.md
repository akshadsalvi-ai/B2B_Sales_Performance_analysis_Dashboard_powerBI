# 📊 FY2017 B2B Sales & Pipeline Performance Dashboard

An interactive multi-page **Power BI** business intelligence solution analyzing full-year FY2017 B2B sales operations across **8,800 pipeline opportunities** and **$10.01M in closed revenue**. Designed for sales leadership and operations teams, this report connects top-line revenue performance with sales cycle velocity, representative productivity, and industry account coverage.

---

## 🎯 Business Objectives

* **Evaluate Revenue & Product Demand:** Track closed-won revenue, average deal value, and product performance across the **GTX** and **MG** hardware series.
* **Improve Sales Cycle Velocity:** Analyze deal-closing speeds, pipeline conversion funnels, and win/loss rates to identify bottlenecks.
* **Benchmark Sales Team Execution:** Compare closed revenue, deal volume, and win efficiency across regional offices, team managers, and 35 sales representatives.
* **Identify High-Value Market Segments:** Pinpoint top-performing B2B industry sectors and key client accounts to guide targeted account coverage.

---

## 🗂️ Data Model & Architecture

The report is built on a relational star-schema data model connecting transactional deal records with core business dimensions:

* **`sales_pipeline` (Fact Table):** 8,800 deal records tracking `Deal_id`, `Deal_stage`, `Deal_Status`, `Start_date`, `Close_date`, `Deal_value`, `day to close`, and `Deal_speed` (`Fast`, `Moderate`, `Slow`).
* **`products` (Dimension Table):** Product catalog covering 7 models across the **GTX** and **MG** series along with unit sales prices.
* **`sales_teams` (Dimension Table):** Organizational hierarchy mapping **35 Sales Representatives** to their respective **Team Managers** and **Regional Offices** (`Central`, `East`, `West`).
* **`accounts` (Dimension Table):** B2B client directory segmented by industry sector and company profile.

---

## 🖥️ Dashboard Pages & Features

### 1. Introduction
* Executive summary of the FY2017 sales analysis and core business objectives.
* Vertical **Page Navigator** sidebar providing one-click access to all analytical views.

### 2. Executive Sales Overview (`Sales Dashboard`)
* **KPI Cards:** Total Revenue (**$10.01M**), Average Deal Value (**$1.49K**), Total Deals (**8,800**), and Total Closed Deals (**4,238**) styled with bottom color accent bars and drop shadows.
* **Total Closed Revenue by Month:** Two-tone area chart tracking monthly revenue trends and seasonal peaks across FY2017.
* **Total Closed Revenue by Regional Office:** Donut chart comparing revenue share across **West**, **Central**, and **East** offices.
* **Product Performance Breakdown:** Column chart and summary matrix displaying unit price, total deals, won deals, win rate, and closed revenue per product.
![Screenshot 2026-11-27 123454.png](https://github.com/akshadsalvi-ai/B2B_Sales_Performance_analysis_Dashboard_powerBI/blob/main/Screenshot%202026-11-27%20123454.png)

### 3. Sales Cycle & Velocity
* **Pipeline Funnel:** Visualizes deal progression and drop-off across pipeline stages.
* **Win vs. Loss Ratio by Product:** 100% stacked horizontal bar chart comparing conversion success across every GTX and MG model.
* **Closed Deal Volume by Speed & Outcome:** Breaks down won and lost deals across `Fast`, `Moderate`, and `Slow` closing tiers.
![Screenshot 2026-11-27 123526.png](https://github.com/akshadsalvi-ai/B2B_Sales_Performance_analysis_Dashboard_powerBI/blob/main/Screenshot%202026-11-27%20123526.png)

### 4. Team Performance Dashboard
* **Team Productivity KPIs:** Total Sales Reps (**35**), Deals Per Rep (**251.43**), Won Deals Per Rep (**121.09**), and Revenue Per Rep (**$285.87K**).
* **Revenue by Manager Team:** Column chart comparing total closed revenue generated under each sales manager.
* **Sales Representative Leaderboard & Detail Grid:** Conditional-formatted performance table and efficiency quadrant analysis evaluating deal volume against win rate.
![Screenshot 2026-11-27 123619.png](https://github.com/akshadsalvi-ai/B2B_Sales_Performance_analysis_Dashboard_powerBI/blob/main/Screenshot%202026-11-27%20123619.png)

### 5. Client & Market Segmentation
* **Industry Sector Analysis:** Evaluates revenue concentration, account coverage, and top B2B client accounts across industry verticals.
![Screenshot 2026-11-27 123655.png](https://github.com/akshadsalvi-ai/B2B_Sales_Performance_analysis_Dashboard_powerBI/blob/main/Screenshot%202026-11-27%20123655.png)

### 6. Interactive Drill-Through & Custom Tooltips
* **Product & Deal Drill-Through:** Dedicated detail page allowing users to right-click any product or deal category to inspect granular deal records and top reps, complete with a dynamic `←` Back button.
* **Custom Report Page Tooltip:** Hovering over product visuals displays a compact floating card with `Total Revenue`, `Win Rate`, `Won Deals`, and `Lost Deals`.

---

## 📈 Key Insights & Findings

* **Strong Overall Conversion:** Closed **4,238 won deals** out of **8,800 opportunities**, achieving a **63.2% win rate** (36.8% loss rate) and **$10,005,534** in total closed revenue.
* **Flagship Product Dominance:** **GTX Pro** generated the highest revenue at **$3.51M** (729 won deals, 63.6% win rate), followed by **GTX Plus Pro** (**$2.63M**, 64.3% win rate) and **MG Advanced** (**$2.22M**, 60.3% win rate). Together, these three models accounted for **83.5%** of total revenue.
* **End-of-Quarter Revenue Spikes:** Monthly closed revenue peaked in **June ($1.34M)** and **September ($1.24M)**—aligning with Q2 and Q3 quarter-end closures—while dipping in **April ($0.72M)** and **July ($0.70M)**.
* **Balanced Regional Distribution:** Revenue was evenly distributed across all three regional offices: **West ($3.57M | 35.67%)**, **Central ($3.35M | 33.44%)**, and **East ($3.09M | 30.89%)**.
* **Top Representative Benchmarks:** Top individual contributors such as **Vito Latanzana ($673.16K)** and **Hayden Natera ($572.71K)** more than doubled the team average of **$285.87K per representative**.

---

## ⚙️ Technical Highlights

* **DAX Measures:** Built custom measures for `Total Closed Revenue`, `Win Rate`, `Loss Rate`, `Average Deal Value`, `Deals Per Rep`, `Won Deals Per Rep`, `Revenue Per Rep`, and `Deal Speed` tiering.
* **Drill-Down Hierarchies:** Enabled multi-level in-chart drill-downs (`Series` → `Product`, `Manager` → `Sales Representative`, and `Quarter` → `Month`).
* **Bookmarks & Custom Navigation:** Configured **Bookmarks** to power a one-click **Reset Filters** action alongside uniform `←` (Back), `INTRO` (Home), and `→` (Next) header navigation buttons across every report page.

---

## 🛠️ Tools Used

* **Power BI Desktop** (Data Modeling, DAX, Interactive Visualizations, Bookmarks, Drill-Through, Custom Tooltips)
* **Power Query** (Data Cleaning & Transformation)

---

## 📁 Repository Structure

```text
├── FY2017_B2B_Sales_Pipeline.pbix    # Main Power BI report file
├── data/                             # Source CSV tables (sales_pipeline, accounts, products, sales_teams)
├── screenshots/                      # High-resolution exports of all dashboard pages
└── README.md                         # Project documentation
