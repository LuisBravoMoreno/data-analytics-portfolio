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
![Start_Schema_model](Schema_model.png)
