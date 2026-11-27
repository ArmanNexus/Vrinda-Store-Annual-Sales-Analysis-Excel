# Vrinda Store Annual Sales Analysis (2022)

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset & Workbook](#dataset--workbook)
- [Dashboard Preview](#dashboard-preview)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Key Insights](#key-insights)
- [Business Recommendations](#business-recommendations)
- [Tools & Skills Used](#tools--skills-used)

---

## Project Overview
This project analyzes the 2022 annual sales data for **Vrinda Store**, an apparel and retail brand. The objective is to evaluate customer purchasing behavior, identify top-performing sales channels and regions, and deliver actionable recommendations to grow revenue in 2023.

## Dataset & Workbook
- **Source:** Vrinda Store Annual Sales Dataset (2022) — 31,000+ transaction records covering order details, customer demographics, shipping states, sales channels, and product categories.
- **Download Complete Excel Workbook (Cleaned Data, Pivot Tables & Dashboard):** [vrinda-store-annual-sales-dashboard-2022.xlsx](https://github.com/<your-github-username>/Vrinda-Store-Annual-Sales-Analysis-Excel/blob/main/workbook/vrinda-store-annual-sales-dashboard-2022.xlsx)

## Dashboard Preview
<img width="1770" height="537" alt="vrinda-store-dashboard" src="https://github.com/user-attachments/assets/fc937ad7-3a26-4600-8f6a-9c4364ea5a28" />


## Data Cleaning & Preparation
Before building the visualizations, the raw sales data was cleaned and structured in Excel:
1. **Standardized Gender Values:** Unified inconsistent entries (`M` and `W`) into clear `Men` and `Women` labels using Find & Replace.
2. **Created Age Groups:** Added a helper column categorizing customer ages into `Teenager` (< 30), `Adult` (30–49), and `Senior` (50+) using nested `IF` formulas.
3. **Extracted Order Month:** Derived a dedicated `Month` column (`Jan`–`Dec`) from the order date field using the `TEXT` function for monthly trend analysis.
4. **Verified Data Integrity:** Checked for blank rows, duplicate order IDs, and formatted currency/numeric fields consistently.

## Key Insights
1. **Women Dominate Sales:** Female customers generate **69%** of total revenue, while male customers account for **31%**.
2. **Core Customer Demographic:** **Adult Women** (ages 30–49) represent the largest customer segment at **34.59%** of all orders, followed by Teenage Women at **21.13%**.
3. **Top Revenue States:** **Maharashtra (2.99M)**, **Karnataka (2.65M)**, and **Uttar Pradesh (2.10M)** lead all regions, contributing over **7.7M** combined.
4. **Leading E-Commerce Channels:** **Amazon (35.48%)**, **Myntra (23.36%)**, and **Flipkart (21.59%)** drive over **80%** of total order volume.
5. **Seasonal Sales Peak:** Order volume and revenue peak in **March** (~1.93M) and gradually taper off toward Q4 (October–December).
6. **High Fulfillment Rate:** **92%** of all orders were successfully delivered, keeping cancellations (**3%**), returns (**3%**), and refunds (**2%**) minimal.

## Business Recommendations
- **Target Core Demographic:** Focus paid marketing campaigns and seasonal promotions on **women aged 30–49** across **Maharashtra, Karnataka, and Uttar Pradesh**.
- **Prioritize Top Marketplaces:** Allocate higher inventory levels and exclusive product launches to **Amazon, Myntra, and Flipkart**, which generate the vast majority of orders.
- **Boost Q4 Revenue:** Introduce festive bundle discounts and loyalty offers between **October and December** to counter the year-end slowdown.

## Tools & Skills Used
- **Microsoft Excel:** Data Cleaning, `IF` & `TEXT` Formulas, Pivot Tables, Pivot Charts, Interactive Slicers, and Dashboard Design.
