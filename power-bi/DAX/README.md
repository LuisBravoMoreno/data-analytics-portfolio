# WORKING IN POWER BI USING DAX EXPRESSIONS
## Overview
The purpose of this exercise is to enhance the data model
by creating calculated columns and calculated tables using
DAX, improving time-based analysis, product performance
analysis, and data visualization.

**1. Quarter Column (Qtr)**
**DAX formula:**

``` dax
Qtr = QUARTER('Date'[Date])
```

The QUARTER() function extracts the quarter number (1–4) from a date.

**Impact on data analysis:**

- Enables quarterly performance analysis.

- Facilitates comparisons between quarters.

- Supports seasonal trend identification.

- Provides an additional level of granularity for date hierarchies.

**2. Short Month Column**

**DAX formula:**

```dax
Short_Month = LEFT('Date'[Month], 3)
```

The LEFT() function extracts the first three characters of the month name.

Example: January → Jan, February → Feb

**Impact on data analysis:**
- Improves dashboard readability.

- Reduces space occupied by chart labels.

- Provides cleaner and more consistent visualizations.
**Note:** The Short_Month column should be sorted by the MonthNum column to maintain chronological order instead of alphabetical order.

## 3. Calculated Table Using ADDCOLUMNS()

**DAX formula:**

```dax
Yearly_Sales_by_Color =
ADDCOLUMNS(
    Table_Sales,
    "Color", RELATED(Products[Color]),
    "Year", RELATED('Date'[Year])
)
```

The ADDCOLUMNS() function creates a new calculated table
by retaining the original columns from Table_Sales and
adding two new columns: Color and Year.

The RELATED() function retrieves values from related
dimension tables using existing model relationships.

- Color: Retrieves the product color from the Products table.
- Year: Retrieves the corresponding year from the Date table.

**Impact on data analysis:**

- Enables sales analysis by product color and year.
- Helps identify the best-selling product colors.
- Facilitates year-over-year product performance comparisons.
- Supports customer preference and sales trend analysis.
- Preserves the original granularity of the sales data.
- Demonstrates the use of relationships between fact
  and dimension tables in DAX.
![Year_Sales_by_Color](Year_Sales_by_Color.png)

**Note:** Creating a calculated table using ADDCOLUMNS()
does not aggregate the sales data. It may also increase
the model size by duplicating existing data. In production
environments, using existing table relationships and DAX
measures may be a more efficient approach.





