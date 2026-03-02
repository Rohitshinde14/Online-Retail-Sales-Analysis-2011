
# ONLINE RETAIL SALES ANALYSIS 2011

![image alt](https://github.com/Rohitshinde14/Online-Retail-Sales-Analysis-2011/blob/main/Online_retail_sales_analysis_2011_dashboard_image.png)


## Project Overview
Analyzed transactional retail data to identify revenue trends, top-performing countries and customers, and regional demand patterns to support executive-level decision making.
## Problem Statement
To clean and analyze 2011 online retail transactional data by removing invalid quantities and pricing errors, and to generate insights on monthly revenue trends, top revenue-generating countries and customers, and regional demand patterns, enabling leadership to improve forecasting accuracy, retain high-value customers, and identify international expansion opportunities.
## Dataset
Dataset contains ~541k rows and 8 columns.
## Tools Used
- Power BI – Data modeling, DAX measures, interactive dashboards

- Excel / Power Query – Data cleaning and transformation

- DAX – Revenue, Quantity, Top-N calculations

- Data Visualization – Line charts, bar charts, stacked bars, map visuals

## Data Cleaning and Preparation
- Removed invalid transactions using conditional logic:
   - Excluded records where Quantity < 1 (returns/incorrect entries)

   - Excluded records where Unit Price ≤ $0 (data entry errors)
- Applied filter conditions and Power Query transformations to ensure clean, analysis-ready data.
- Standardized date fields and derived Month-Year for time series analysis.

## Key Insights By Visuals with Metrics 
**Question 1: Revenue Trend – 2011 (Monthly Time Series)**

![image alt](https://github.com/Rohitshinde14/Online-Retail-Sales-Analysis-2011/blob/main/Screenshot%202025-12-24%20103743.png)

- Revenue increased from ~$0.56M in Jan to a peak of ~$1.46M in Nov
- Strong Q4 seasonality, with revenue growing ~160% from Aug to Nov
- Slight dip observed in April (~$0.45M), indicating post-Q1 slowdown

**Insight:** Clear seasonal pattern driven by festive and year-end demand.





**Question 2: Top 10 Countries by Revenue & Quantity (Excluding UK)**

![image alt](https://github.com/Rohitshinde14/Online-Retail-Sales-Analysis-2011/blob/main/Screenshot%202025-12-24%20103818.png)


- Netherlands led with ~$0.28M revenue and ~0.20M units sold
- EIRE, Germany, France together contributed ~55% of top-10 revenue
- Higher revenue aligned closely with higher quantity sold (strong demand correlation)


**Insight:**  Western European countries are major revenue drivers outside the UK.




**Question 3: Top 10 Customers by Revenue**

![image alt](https://github.com/Rohitshinde14/Online-Retail-Sales-Analysis-2011/blob/main/Screenshot%202025-12-24%20103839.png)

- Highest revenue customer generated ~$279K
- Top 3 customers contributed ~$720K+, showing revenue concentration
- Gradual revenue decline confirms a Pareto (80/20) pattern

**Insight:** A small customer segment contributes a significant share of revenue.




**Question 4: Demand by Country (Map – Units Sold, Excluding UK)**

![image alt](https://github.com/Rohitshinde14/Online-Retail-Sales-Analysis-2011/blob/main/c09951d6-472e-445e-85f1-b6e42f45ecb0.png)

- Highest demand observed in Netherlands, Germany, France, EIRE
- Central and Western Europe showed dense demand clusters
- Single-view map enabled easy comparison without scrolling or hovering

**Insight:** Strong regional demand hotspots suitable for market expansion.




## Business Recommendations 
- Inventory Planning: Stock aggressively for Q4 based on strong seasonal spikes
- Customer Retention: Launch loyalty programs for top 10 revenue customers
- Market Expansion: Prioritize Netherlands, Germany, France, EIRE for regional growth
- Sales Strategy: Align pricing and promotions with high-volume countries

## Conclusion
Delivered a clean, executive-ready Power BI dashboard by applying robust data validation rules and advanced visual analytics, uncovering seasonal revenue trends, key international markets, high-value customers, and demand hotspots, enabling leadership to drive forecasting, retention, and expansion strategies.
