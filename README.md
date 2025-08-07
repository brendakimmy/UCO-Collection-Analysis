Used Cooking Oil (UCO) Collection Analysis
Overview
This project presents an analysis of Used Cooking Oil (UCO) collection data to identify trends, patterns, and performance metrics across different time frames. It is aimed at supporting data-driven decision-making, optimizing field operations, and tracking progress over time.

The analysis covers:
Year-to-Date (YTD), Month-to-Date (MTD), and Week-to-Date (WTD) summaries
Monthly and weekly aggregation of collected quantities
A breakdown by collection date, allowing stakeholders to assess trends and identify areas of improvement or concern

Tools Used
Microsoft Excel	Initial data capture and storage
Power Query (M Language)	Data transformation, cleaning, and column derivation
DAX (Data Analysis Expressions)	Creation of dynamic time-based measures
Power BI / Excel Pivot Tables	Data visualization and dashboarding

The data used in this analysis was captured via an internal UCO collection form and exported to Excel. Each row in the dataset represents a collection entry with:
Collection Date
Quantity Collected (in KGs)
Additional metadata like captions and agent notes
For privacy reasons, raw data files are not shared in this repository. Sample or anonymized data may be made available upon request.

Data Preparation Process
Import & Clean
Loaded the dataset into Power Query from Excel
Removed empty or null rows
Standardized column names and data types
Feature Engineering
Derived Year, Month, Week, and Day columns from the collection date
Added Month Name and Week Number using custom M code for readability
Aggregation Logic
Grouped data by Month and Week for total quantity collected
Calculated cumulative metrics for:
MTD: Total collected from the start of the month to the current day
WTD: Total collected from the start of the week to the current day
YTD: Total collected from January 1st to the current day
Output Tables
Created pivot tables showing:
Monthly total quantities
Weekly total quantities
Cumulative YTD, MTD, and WTD totals

Visualizations

<img width="1367" height="477" alt="image" src="https://github.com/user-attachments/assets/81b4b88a-aa54-4edd-9423-2ef77555c042" />

Outcomes
This project helped:
Track field performance over time by standardizing time-based metrics
Improve operational planning by identifying peak and low collection periods
Simplify reporting using structured pivot tables and visuals
