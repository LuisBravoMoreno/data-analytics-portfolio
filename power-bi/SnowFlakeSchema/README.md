# Snowflake Schema - Power BI

This project demonstrates the implementation of a Snowflake Schema in Power BI, 
focusing on data normalization, dimensional modeling, table relationships, and cardinality.

# Data Model Transformation
The original data model was structured as a Star Schema and subsequently transformed into a Snowflake Schema 
by normalizing dimension tables into multiple related tables. In this specific lab we normalized table Producto into 2 related tables
which are Subcategory and Category the relation between this two tables with Product tables are single and the cardinality is 1(Subcategory/Category) 
to Many(Category)

# Key Concepts
Star Schema to Snowflake Schema transformation
Data normalization
Dimensional modeling
Primary and foreign keys
One-to-many relationships
Cross-filter direction

# Tool Used
● Microsoft Power BI Desktop
● Power Query
● Model View> Manage Relationships 

## Data Model Visualization

![Snowflake Schema](./SnowFlake.png)
