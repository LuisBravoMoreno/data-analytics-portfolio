# USING DAX EXPRESSIONS AND QUICK MEASURES
## Overview
The purpose of this exercise is to apply Dax Expressions and Quick Measures to derive meaningful insights from the Adventure Works datasets. 
By leveraging these techniques, we aim to enhance data visualizations, improve analytical capabilities, and answer specific business questions.
The follow measures will be focused on the **Total for Sales** of Adventure Works product line. 
This accumulated data will help the company analyze its sales trend based on various factors, like **time, categories, salespersons, and resellers**.

## Schema
The Schema which i'm going to work is over an **Star Schema** as shown in the image below. We can observe that the relationships between the fact table 
and the dimension tables have a **one-to-many (1:*) cardinality** 
with a **single cross-filter direction**.
The Sales table serves as the central fact table, while Salesperson, Region, Date, and Products serve as dimension tables.
![Start_Schema_model](Schema_model.png)

## 1. Quick Measure-Running Total in Year
By leveraging Power BI's Quick Measure feature, we created a measure to calculate cumulative sales across years 
without manually writing the DAX expression.

**QUICK MEASURE CONFIGURATION**
- Calculation: Running total
- Base value: Sum of Total Sales
- Field: Year (Date table)
- Direction: Ascending
- Format: Currency
- Decimal places: 2
Power BI automatically generates the corresponding DAX expression based on the selected configuration.

## Impact On Data Analysis
- Enables cumulative sales analysis over time.
- Facilitates the identification of long-term sales trends.
- Helps evaluate accumulated sales performance across different years.
- Enhances data visualizations by displaying cumulative sales growth.
- Supports the analysis of cumulative sales across different business dimensions.

## 2. New Measure - Total Revenue
A custom measure was created using a DAX expression to calculate the total revenue generated from product sales.
Unlike Quick Measures, this approach allows us to manually define the calculation logic according to specific business requirements.
**DAX EXPRESSION**
```dax
Total Revenue = SUMX(Sales,Sales[Quantity]*Sales[Unit Price])
```
## Function Explanation 
The SUMX() function iterates over each row of the Sales table, multiplies the unit price by the quantity sold, 
and sums the resulting values to calculate total revenue.
- **Sales:** The table being evaluated.
- **Unit Price:** The price per unit.
- **Quantity:** The number of units sold.
- **SUMX():** An iterator function that evaluates an expression for each row of a table and sums the results.
- 
## IMPACT ON DATA ANALYSIS
- Enables dynamic revenue calculations based on the current filter context.
- Facilitates revenue comparisons across product categories, regions, and salespersons.
- Helps identify the products that generate the most revenue.
- Supports the development of key performance indicators (KPIs).
- Provides a foundation for additional financial calculations, such as gross profit and profit margin.


## CONCLUSION
By leveraging Power BI's Quick Measures and custom DAX expressions, we enhanced the analytical capabilities of the Adventure Works data model.

The implementation of the Running Total in Year and Total Revenue measures enables cumulative sales analysis, dynamic revenue calculations, and performance evaluation across multiple business dimensions.

These measures provide a foundation for developing interactive dashboards, monitoring business performance, and supporting data-driven decision-making.

![Comparative_Table](Comparing_DAX_Expression.png)                
![Trend](comparing_trend_cumulative_vs_revenue_calculation.png)












