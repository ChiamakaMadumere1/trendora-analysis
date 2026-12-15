# Trendora Customer Purchase & Performance Report

![Header Image](header_image.jpeg)

## Executive Summary
An exploratory and descriptive analysis of 3,900 customer transactions at Trendora generated $233,081.00 in total revenue and an average review rating of 3.75 (3.749948718 exact). 
Revenue performance is anchored by core apparel items led by Blouses ($10,410.00) and peaks during the Fall season ($60,018.00). Customer spending is strongest among mature adult cohorts (specifically the 50–59 age group at $43,916.00 and 60–70 at $43,909.00) alongside active working-age shoppers (20–29 at $40,624.00 and 30–39 at $40,249.00), while checkout preferences are balanced across Cash, Credit Card, Debit Card, and Bank Transfer.

## Business Context
Trendora is a growing fashion brand serving both online and in-store customers. To support leadership decision-making, this project translates raw customer purchase records into an interactive Excel dashboard that tracks core business health, product demand, demographic purchasing patterns, seasonal revenue shifts, and payment behavior.

## Objectives
- Ensure Data Readiness: Audit, clean, and standardize the raw transaction dataset prior to modeling.
-	Track Core KPIs: Calculate and display Total Purchase Amount (USD), Average Review Rating, and Total Number of Unique Customers.
-	Analyze Customer & Sales Drivers: Build four PivotCharts covering Top 5 Items Purchased, Purchase Distribution by Age Group, Purchase Amount by Season, and Payment Method Breakdown.
-	Enable Interactive Exploration: Integrate Gender slicers on a single consolidated dashboard sheet so stakeholders can filter insights dynamically.

## Data Overview
The dataset comprises 3,900 customer purchase records organized across 18 attributes:
- Customer Demographics: Customer ID, Age Group, Gender, Location
- Product & Order Details: Item Purchased, Category, Size, Color, Season, Purchase Amount (USD)
- Engagement & Fulfillment: Review Rating, Subscription Status, Shipping Type, Promo Code Used, Previous Purchases, Payment Method, Discount Value

## Data Preview
![Data Preview](data_preview.PNG)
  
## Key Findings
- Total Revenue: $233,081.00 across 3,900 unique customers (average spend of $59.76 per customer).
- Customer Satisfaction: Average review rating sits at 3.75 / 5.00 (3.749948718), indicating moderate-to-positive satisfaction with room to improve.
- Top Revenue-Generating Items: Blouse leads all products at $10,410.00, followed by Shirt ($10,332.00), Dress ($10,320.00), Pants ($10,090.00), and Jewelry ($10,010.00).
- Demographic & Seasonal Drivers: The 50–59 age bracket leads spending at $43,916.00 (virtually tied with 60–70 at $43,909.00), while Fall represents the strongest revenue season at $60,018.00.
- Payment Diversity: Revenue is distributed evenly across Cash ($60,333.00), Credit Card ($60,276.00), Debit Card ($55,928.00), and Bank Transfer ($56,544.00).

## Dashboard
![Dashboard Image](dashboard.jpg)

## Data Cleaning and Transformation
Before building PivotTables and visuals, the raw dataset (Raw data) was prepared into a structured analysis table (Shopping Data):
- Data Audit & Standardization: Checked for missing values, duplicate entries, and inconsistent formatting across text and categorical columns.
-	Data Type Formatting: Formatted Purchase Amount (USD) as currency ($) and verified numeric precision for Review Rating, Previous Purchases, and Discount Value.
-	Structured Table Conversion: Converted the cleaned dataset into an Excel Table to ensure reliable dynamic referencing for downstream PivotTables and slicers.

## . Detailed Findings & Analysis
- Top 5 Purchased Items ($51,162.00 Combined): Apparel staples dominate Trendora's top revenue mix, generating 21.95% of total company revenue across just five items:
  Blouse: $10,410.00,
  Shirt: $10,332.00,
  Dress: $10,320.00,
  Pants: $10,090.00,
  Jewelry: $10,010.00.
- Purchase Distribution by Age Group ($233,081.00 Total): Mature adult cohorts account for the largest revenue share, followed closely by core working-age buyers:
    50–59: $43,916.00,
    60–70: $43,909.00,
    20–29: $40,624.00,
    30–39: $40,249.00,
    40–49: $39,755.00,
    0–9: $16,359.00,
    10–19: $8,269.00.
- Purchase Amount by Season ($233,081.00 Total): Revenue peaks in Fall and remains resilient across Spring and Winter, with Summer recording the lowest seasonal total:
  Fall: $60,018.00,
  Spring: $58,679.00,
  Winter: $58,607.00,
	Summer: $55,777.00.
- Payment Method Breakdown ($233,081.00 Total): Customers show balanced adoption across cash and digital payment channels:
	Cash: $60,333.00,
	Credit Card: $60,276.00,
	Bank Transfer: $56,544.00,
	Debit Card: $55,928.00.
- Gender Slicer Interactivity: Connecting the Gender slicer (Female, Male, Not Specified) across all KPIs and PivotCharts allows managers to isolate segment-specific item preferences, seasonal spikes, and payment habits in real time.

## Recommendations
-	Prioritize Fall Inventory & Marketing: Increase stock allocation and promotional campaigns for top-performing items (Blouses, Shirts, Dresses, Pants, and Jewelry) ahead of the $60,018.00 Fall peak, while introducing targeted promotions to boost Summer ($55,777.00) sales.
-	Run Targeted Demographic Campaigns: Focus retention and loyalty offers on high-spending adult cohorts (50–59 and 60–70, which together generate $87,825.00), while creating starter bundles to grow share among younger shoppers (10–19 and 20–29).
- Elevate Product & Post-Purchase Experience: Investigate product categories or shipping tiers associated with lower review scores to lift the overall 3.75 rating above 4.00.
-	Maintain Multi-Channel Checkout Support: Keep Cash, Credit Card, Bank Transfer, and Debit Card seamless across online and in-store channels to prevent checkout friction.

## Tools Used
### Microsoft Excel: 
Data cleaning, Excel Tables, PivotTables, KPI summary cards, PivotCharts, 
and interactive Slicers.

## Conclusion
This analysis report gives Trendora a clear, interactive view of how product mix, customer age demographics, seasonality, and payment options drive its $233,081.00 revenue base. By aligning inventory with Fall demand and tailoring marketing to its highest-value customer segments, Trendora can strengthen both revenue growth and customer satisfaction.







