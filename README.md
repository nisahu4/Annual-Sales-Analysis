# Annual Sales Analysis

An end-to-end data analysis and interactive dashboard project built in Microsoft Excel. This repository contains raw sales transaction data, data cleaning steps, pivot analysis, and an interactive dashboard summarizing performance across sales channels, demographics, geography, and order fulfillments.

---

## 📌 Project Overview

The **Annual Sales Analysis** project evaluates over 31,000 transaction records to analyze performance, understand purchasing behaviors, and uncover actionable insights to drive revenue growth in subsequent operational years.

---

## 🎯 Business Problem & Objective

* **Problem Statement:** The store required a comprehensive **Annual Sales Analysis** to understand customer purchasing patterns, fulfillment metrics, and platform performance to optimize marketing spend and inventory allocation for the upcoming year.
* **Objective:** Clean raw transaction data, build structured pivot models, and create an interactive executive Excel dashboard answering key business questions.

---

## ❓ Key Business Questions Addressed

1. How do overall sales trends fluctuate on a monthly basis alongside order volumes?
2. Which month recorded the highest sales and order volume?
3. What is the sales and buyer count distribution between male and female shoppers?
4. What are the key order fulfillment statuses (Delivered, Refunded, Returned, Cancelled)?
5. Which top 5 states contribute most to total revenue?
6. What is the relationship between customer age groups and gender purchasing power?
7. Which sales channel (e.g., Amazon, Flipkart, Myntra) drives maximum revenue?
8. Which product category generates the highest demand?

---

## 📊 Key Findings & Insights

* **Target Demographics:** Women drive **~65%** of total purchases compared to men.
* **Age Group Distribution:** The **Adult age group (30–49 years)** contributes maximum revenue (**~50%** of overall sales).
* **Geographic Breakdown:** **Maharashtra, Karnataka, and Uttar Pradesh** represent the top 3 state contributors, together generating **~35%** of total sales.
* **Top Channels:** **Amazon, Flipkart, and Myntra** channels account for maximum contribution (**~80%**).

---

## 💡 Strategic Recommendations

* **Primary Customer Persona:** Target **women** customers of age group **30–49 years** living in **Maharashtra, Karnataka, and Uttar Pradesh**.
* **Channel Strategy:** Allocate marketing budgets, ads, offers, and coupons across **Amazon, Flipkart, and Myntra**.
* **Promotional Execution:** Implement personalized offers and seasonal campaigns focusing on high-performing product categories.

---

## 🛠️ Tools & Excel Techniques Used

* **Data Cleaning & Preparation:** Removed duplicates, standardized gender representations (`W` -> `Women`, `M` -> `Men`), created custom calculated columns (Age Groups, Month extraction).
* **Pivot Tables & Formulas:** Calculated aggregated sales metrics, percentage allocations, and order status counts.
* **Interactive Visualization:** Dynamic Excel Dashboard utilizing Bar Charts, Pie Charts, Combination Line-Column Charts, dynamic slicers (Month, Channel, Category), and custom UI layouts.

---

## 📁 Repository Structure

```text
├── Data/
│   └── Raw_Sales_Data.xlsx            # Original dataset
├── Dashboards/
│   └── Annual_Sales_Analysis.xlsx     # Excel File with interactive dashboard
├── Reports/
│   └── Annual_Sales_Analysis_Report.pdf # Final PDF report for presentation
└── README.md                          # Documentation
