# Retail Sales Performance Dashboard (Power BI)

## 📌 Project Overview
An interactive, single-page Power BI dashboard built to analyze retail sales performance across shopping malls, product categories, customer demographics, and payment methods. It enables stakeholders to monitor revenue, order volume, and seasonal trends dynamically.

## 🛠️ Tools & Skills Used
* **Power BI Desktop** (Interactive Dashboarding & Visual Design)
* **Power Query** (Data Cleaning & Transformation)
* **Data Modeling** (1:N Relationship between `customer_data` and `sales_data`)
* **DAX** (Custom Measures including `Total Revenue = SUMX(sales_data, sales_data[quantity] * sales_data[price])`)

## 📊 Dashboard Preview
![Retail Sales Dashboard](image.png)

## 📈 Key Metrics (Current View: Male Segment)
* **Total Revenue:** 67.28M
* **Total Orders:** 26K
* **Total Quantity Sold:** 79K
* **Total Customers:** 26K

## 💡 Key Insights & Recommendations
* **Top Revenue Categories:** **Clothing** leads total revenue by a wide margin, followed by **Shoes** and **Technology**, while **Souvenir**, **Food & Beverage**, and **Books** contribute minimally. Prioritize inventory and targeted promotions around the top 3 categories.
* **Mall Performance:** **Mall of Istanbul** and **Kanyon** are the top-performing locations, followed by **Metrocity**. Lower-performing malls such as **Forum Istanbul** and **Zorlu Center** should be evaluated for footfall and localized marketing campaigns.
* **Payment Preferences:** **Cash** is the dominant payment method (**44.53% / 29.96M**), followed by **Credit Card (34.84% / 23.44M)** and **Debit Card (20.63% / 13.88M)**. Offering card-based cashback or loyalty incentives could increase average order value.
* **Seasonal Trends:** Revenue peaks sharply in **January (~8M)** before dropping in **April** and **November**. Align promotional campaigns and staffing to capitalize on Q1 demand and lift slower mid-year and November periods.

## 📂 Files Included
* `Sales analysis.pbix` — Complete Power BI report file
* `image.png` — High-resolution dashboard preview
