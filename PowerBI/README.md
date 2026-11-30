Power BI dashboard and business insights.

Food Delivery Customer and Restaurant Analytics
An end-to-end cloud data engineering and business intelligence project analyzing order fulfillment speed, cancellation rates, and customer ratings across partner restaurants and cities.
Project Overview
This solution ingests food delivery operational data, transforms and validates records through an automated cloud ETL pipeline, models the data into a star schema in Azure SQL Database, and delivers an interactive single-page executive dashboard in Power BI Desktop.
Key Objectives
•	Fulfillment & SLA Diagnostics: Monitor average delivery turnaround times and cancellation rates across cities (Pune, Mumbai, Ahmedabad).
•	Customer Satisfaction Tracking: Evaluate both food quality ratings and delivery experience ratings across order volumes.
•	Partner Benchmarking: Compare individual restaurants by delivery speed, customer rating, and total order volume to identify top performers and operational bottlenecks.
•	Data Quality & Pipeline Reliability: Capture and isolate malformed or anomalous records during ingestion via an automated exception log (exception_report).
Architecture & Tech Stack
•	Cloud ETL & Orchestration: Azure Data Factory (ADF)
•	Cloud Data Warehouse: Azure SQL Database
•	Data Modeling & Analytics: Power BI Desktop (Star Schema, Power Query, DAX)
•	Visual Design: Custom dark-mode analytical layout featuring high-contrast cyan and emerald accents (#064E3B, #10B981, #38BDF8) on dark card containers
Data Model (Star Schema)
The Power BI semantic model connects to Azure SQL Database using a star schema paired with a dedicated food_measures DAX group:
•	fact_orders (Fact Table): Core order transactions containing order_id, delivery_id, order_date, order_amount, order_status, delivery_minutes, order_rating, and delivery_rating (80 total orders).
•	dim_customers (Dimension Table): Customer attributes and identifiers.
•	dim_restaurants (Dimension Table): Partner restaurant metadata including restaurant_name and city (Pune, Mumbai, Ahmedabad).
•	exception_report (Audit / Quality Log): Logs rejected or anomalous records flagged during pipeline execution.
•	food_measures (DAX Measure Group): Centralized repository of KPIs including Total Orders, Total Revenue, Average Order Value, Lost Revenue, Total Unique Customers, Avg Delivery Time (Mins), Cancellation Rate %, Avg Food Rating, and Avg Delivery Rating.
Dashboard Breakdown
Single-Page Executive Dashboard: Order Fulfillment Speed, Cancellation Rates & Customer Ratings
1.	Interactive Slicer Bar: Dynamic filtering by city, order_status, and order_rating.
2.	Executive KPI Row:
o	Avg Delivery Time (Mins): 42.59
o	Cancellation Rate %: 0.21 (21%)
o	Avg Food Rating: 3.05
o	Avg Delivery Rating: 3.22
3.	City Delivery Speed & Cancellation Rate (Line & Clustered Column Chart): Compares average delivery minutes (columns) against cancellation rate (trend line) across Pune, Mumbai, and Ahmedabad.
4.	Customer Order Rating Distribution (Donut Chart): Breaks down all 80 orders across rating tiers (1 through 5), showing 22.5% each for ratings 2 and 3, 21.25% for rating 4, 17.5% for rating 5, and 16.25% for rating 1.
5.	Delivery Speed vs. Rating & Volume by Restaurant (Bubble Scatter Chart): Plots Avg Delivery Time (Mins) (X-axis) against Avg Delivery Rating (Y-axis), sized by Total Orders and color-coded by city (Ahmedabad, Mumbai, Pune).
Key Analytical Insights
•	Delivery Speed vs. Cancellations: Across cities, average delivery times remain consistent (~40–44 minutes), while cancellation rates climb noticeably from Pune to Mumbai and peak in Ahmedabad.
•	Rating Spread: Customer ratings across the 80 orders are fairly evenly distributed across tiers 1–5, indicating clear opportunity to convert mid-tier (2 and 3 star) experiences into 4 and 5 star ratings.
•	Restaurant Performance Outliers: The scatter analysis highlights specific partner restaurants achieving high delivery ratings (~4.0+) despite 40–45 minute delivery windows, while several high-latency restaurants (>47 mins) cluster near the lowest delivery ratings (~2.2).
Repository Contents
•	Restaurant_food.pbix — Complete Power BI Desktop report file containing the star schema model, DAX measures, and interactive single-page dashboard.
•	README.md — Project documentation, architecture overview, and analytical summary.
How to Run Locally
1.	Clone or download this repository.
2.	Open Restaurant_food.pbix in Power BI Desktop.
3.	Use the top slicers (city, order_status, order_rating) or click directly on any chart element to cross-filter metrics dynamically.
