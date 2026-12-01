# 📊 Power BI - DAX Functions

## 1. What is DAX?

DAX (Data Analysis Expressions) is a formula language used in Power BI to create calculations, implement business logic, and analyze data within semantic models.

DAX supports:

- Calculated columns
- Measures
- Calculated tables
- Aggregations
- Conditional logic
- Dynamic KPI calculations
- Context-based analysis

---

## 2. Common DAX Functions

| Function | Purpose | Example |
|---|---|---|
| SUM | Adds numeric values | SUM(Sales[Amount]) |
| COUNT | Counts non-blank supported values | COUNT(Sales[OrderID]) |
| COUNTROWS | Counts table rows | COUNTROWS(Sales) |
| DISTINCTCOUNT | Counts distinct values | DISTINCTCOUNT(Sales[CustomerID]) |
| AVERAGE | Calculates mean | AVERAGE(Sales[Amount]) |
| IF | Applies conditional logic | IF([Amount]>1000,"High","Low") |
| AND | Evaluates two conditions | AND([Amount]>500,[Profit]>0) |
| CONCATENATE | Combines two text values | CONCATENATE([First],[Last]) |
| UPPER | Converts text to uppercase | UPPER(Customer[Name]) |
| YEAR | Extracts year | YEAR(Sales[Date]) |
| MONTH | Extracts month number | MONTH(Sales[Date]) |
| TODAY | Returns current date | TODAY() |

---

## 3. Calculated Columns

A calculated column creates a new field by evaluating a DAX expression for each row.

In Import models, calculated column results are stored in the data model and recalculated during refresh.

### Example: Sales Amount

```dax
Sales Amount =
Sales[Quantity] * Sales[Price]
```

| Product | Quantity | Price | Sales Amount |
|---|---:|---:|---:|
| A | 2 | 100 | 200 |
| B | 3 | 150 | 450 |
| C | 1 | 200 | 200 |

### Example: Sales Classification

```dax
Sales Category =
IF(Sales[Sales Amount] > 300, "High", "Low")
```

### Applications

- Customer segmentation
- Product classification
- Conditional flags
- Age groups
- Row-level calculations

---

## 4. Measures

A measure is a DAX calculation evaluated dynamically based on the current filter context.

Its formula is stored in the model, but its calculated results are not materialized as a column.

### Total Sales

```dax
Total Sales =
SUM(Sales[Sales Amount])
```

Result: 850

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT(Sales[OrderID])
```

### Average Sales

```dax
Average Sales =
AVERAGE(Sales[Sales Amount])
```

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT(Sales[CustomerID])
```

### Profit Margin

```dax
Profit Margin =
DIVIDE(SUM(Sales[Profit]), [Total Sales], 0)
```

Format Profit Margin as a percentage in Power BI.

---

## 5. Calculated Columns vs. Measures

| Feature | Calculated Column | Measure |
|---|---|---|
| Calculation | Row by row | Based on filter context |
| Evaluation | During Import model refresh | When queried |
| Result storage | Stored column values | Calculated as needed |
| Model size | Can increase storage | No materialized result column |
| Filter interaction | Values remain unchanged | Recalculates dynamically |
| Slicers and grouping | Can be used | Generally not directly |
| Best for | Categories and row logic | KPIs and aggregations |

Measures are generally preferred for dynamic analytical calculations.

---

## 6. Row Context vs. Filter Context

### Row Context

Represents the current row being evaluated.

Example:

```dax
Sales Amount =
Sales[Quantity] * Sales[Price]
```

### Filter Context

Represents the filters applied to a calculation through slicers, visuals, relationships, or DAX expressions.

Example:

```dax
Total Sales =
SUM(Sales[Sales Amount])
```

Selecting Product B changes the Total Sales measure from 850 to 450.

---

## 7. Power Query vs. DAX

| Power Query | DAX |
|---|---|
| Data preparation | Analytical calculations |
| Power Query M | DAX language |
| Cleaning and transformation | Business logic |
| Applied transformation steps | Context-based evaluation |
| Prepares source data | Analyzes model data |

Use Power Query for upstream data cleaning and transformation. Use DAX for calculations that depend on the data model and analytical context.

### Power BI Workflow

`Get Data → Power Query → Data Modeling → DAX → Visualizations → Reports`

---

## 8. Real-World Applications

| Business Area | Application |
|---|---|
| Sales | Revenue and sales growth |
| Finance | Profit and profit margins |
| Marketing | Campaign performance |
| Customer Analytics | Customer segmentation |
| HR Analytics | Employee metrics |
| Inventory | Stock and quantity analysis |
| Executive Reports | Dynamic KPI monitoring |

---

## 9. Hands-On Practice

1. Import a sales dataset.
2. Clean data using Power Query.
3. Create model relationships.
4. Create a Sales Amount calculated column.
5. Create Total Sales and Average Sales measures.
6. Display measures using Card visuals.
7. Add product and region slicers.
8. Observe how measures respond to filters.

---

## 10. Frequently Asked Questions

**Why use DAX?**

To create analytical calculations, business logic, and dynamic KPIs.

**When should a calculated column be used?**

When a persistent row-level value or category is required.

**When should a measure be used?**

When calculations need to respond dynamically to filters and report interactions.

**Do measures increase model storage like calculated columns?**

No. Measure definitions are stored, but their results are calculated as needed.

**Can Power Query replace DAX?**

Not entirely. They serve complementary purposes.

---

## 11. Key Takeaways

- DAX enables analytical calculations.
- Calculated columns support row-level logic.
- Measures enable dynamic analysis.
- Filter context determines measure results.
- Power Query prepares data before analysis.
- Choosing the right calculation improves model design.

---

## Tools & Concepts Covered

Microsoft Power BI | DAX | Calculated Columns | Measures | Row Context | Filter Context | Aggregation Functions | Power Query | Data Modeling | KPI Reporting | Business Intelligence
