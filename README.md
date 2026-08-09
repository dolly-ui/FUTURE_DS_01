# FUTURE_DS_01
Sales Dashboard 2025

A retail sales dataset and dashboard covering 1,287 orders from January to December 2025.

Overview

This repo/workbook contains a year of retail sales transactions, plus a summary dashboard built on top of that data. The source file, Sales_Dashboard_2025.xlsx, has three sheets: Dashboard, Raw Data, and Pivot Data.

Sheet Guide
Dashboard

A one-page summary view with four headline KPI tiles (Total Revenue, Total Profit, Total Orders, Avg Order Value, Profit Margin), plus two supporting tables:

Table	Contents
High-Value Categories (by Profit)	Electronics, Furniture, and Clothing broken out by Revenue, Profit, and Margin %
Regional Snapshot	North, South, and West broken out by Revenue, Orders, and Avg Order Value
Raw Data

The transaction-level source data — 1,287 rows, one per order. This is what the Dashboard and Pivot Data sheets are built from.

Column	Description
Order_ID	Unique order number (1001–2287)
Order_Date	Date the order was placed (Jan 1 – Dec 31, 2025)
Customer_Name	Customer who placed the order
City / Region	Delivery city and region (North / South / West)
Product_Category	Electronics, Furniture, or Clothing
Product_Name	Specific item sold (e.g. Headphones, Sofa, Jeans)
Sales_Rep	Rep who handled the sale
Units_Sold	Quantity sold in the order
Unit_Price	Price per unit (₹)
Total_Sales	Revenue for the order after discount (₹)
Payment_Method	Cash, Credit Card, Debit Card, or UPI
Discount_%	Discount applied to the order
Profit	Profit earned on the order (₹)
Pivot Data

A pivot-table sheet summarizing Raw Data (used to feed the Dashboard tiles and charts). Refresh it after editing Raw Data if you add or change transactions.

Key Figures at a Glance
Metric	Value
Total Revenue	₹9,33,03,189.60
Total Profit	₹1,86,60,578.11
Total Orders	1,287
Average Order Value	₹72,496.65
Overall Profit Margin	20.0%
How to Use This Workbook
Start on the Dashboard sheet for the headline numbers.
Drill into Raw Data to filter or slice by rep, region, category, or date.
To add new orders: append rows to the bottom of Raw Data using the same column order, then refresh Pivot Data.
Margin is calculated as Profit ÷ Total Sales.
Related File

See REPORT.md for a written analysis of the trends, top performers, and takeaways found in this data.
