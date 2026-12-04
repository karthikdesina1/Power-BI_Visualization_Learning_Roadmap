# 📊 Power BI - DAX Functions

## 1. Overview

DAX (Data Analysis Expressions) is a formula language used in Power BI to perform calculations, implement business logic, create measures, and enable dynamic analytical reporting.

DAX calculations can respond to filters, slicers, relationships, and visual interactions.

---

## 2. Categories of DAX Functions

| Category | Functions |
|---|---|
| Aggregation | SUM, COUNT, AVERAGE |
| Iterators | SUMX, COUNTX, AVERAGEX |
| Counting | DISTINCTCOUNT, COUNTROWS |
| Logical | IF |
| Filter Context | CALCULATE, FILTER |

---

## 3. Aggregation Functions

Aggregation functions summarize column values into analytical results.

| Function | Purpose | Syntax |
|---|---|---|
| SUM | Adds numeric values | SUM(Sales[Amount]) |
| COUNT | Counts supported non-blank values | COUNT(Sales[OrderID]) |
| AVERAGE | Calculates mean | AVERAGE(Sales[Amount]) |
| DISTINCTCOUNT | Counts distinct values | DISTINCTCOUNT(Sales[CustomerID]) |
| COUNTROWS | Counts table rows | COUNTROWS(Sales) |

### Example Measures

```dax
Total Sales = SUM(Sales[Amount])
```

```dax
Total Orders = DISTINCTCOUNT(Sales[OrderID])
```

```dax
Total Customers = DISTINCTCOUNT(Sales[CustomerID])
```

---

## 4. Iterator Functions

Iterator functions evaluate an expression for each row of a table and aggregate the results.

### SUMX

```dax
Total Revenue =
SUMX(Sales, Sales[Quantity] * Sales[Price])
```

### COUNTX

```dax
Transaction Count =
COUNTX(Sales, Sales[Amount])
```

### AVERAGEX

```dax
Average Transaction Revenue =
AVERAGEX(Sales, Sales[Quantity] * Sales[Price])
```

### Aggregation vs. Iterator Functions

| Aggregation | Iterator |
|---|---|
| SUM | SUMX |
| COUNT | COUNTX |
| AVERAGE | AVERAGEX |
| Evaluates a column | Evaluates an expression per row |
| Simple aggregation | Expression-based aggregation |

Use iterators when calculations require evaluating an expression across multiple rows.

---

## 5. Logical Functions

Logical functions implement conditions and business rules.

### IF Function

Syntax:

`IF(condition, value_if_true, value_if_false)`

Example calculated column:

```dax
Order Type =
IF(Sales[Amount] > 1000, "High", "Regular")
```

Applications:

- Customer classification
- Sales categorization
- Performance indicators
- Conditional business rules

---

## 6. FILTER Function

FILTER returns a table containing rows that satisfy a specified condition.

Syntax:

`FILTER(table, condition)`

Example:

```dax
FILTER(Sales, Sales[Amount] > 1000)
```

This returns sales records with an amount greater than 1,000.

FILTER is particularly useful when a calculation requires a table-based filtering expression.

---

## 7. CALCULATE Function

CALCULATE evaluates an expression in a modified filter context.

### Syntax

`CALCULATE(expression, filter1, filter2, ...)`

### Example: East Region Sales

```dax
East Sales =
CALCULATE(
    [Total Sales],
    Sales[Region] = "East"
)
```

### Example: High-Value Sales

```dax
High Value Sales =
CALCULATE(
    [Total Sales],
    Sales[Amount] > 1000
)
```

### Why CALCULATE Matters

- Modifies filter context
- Applies specific business conditions
- Creates customized measures
- Enables context-aware KPI calculations
- Supports interactive reporting

---

## 8. CALCULATE + FILTER

Combining CALCULATE and FILTER supports more complex filtering requirements.

```dax
High Value East Sales =
CALCULATE(
    [Total Sales],
    FILTER(
        Sales,
        Sales[Amount] > 1000 &&
        Sales[Region] = "East"
    )
)
```

This calculates sales for qualifying East region transactions.

Use direct Boolean filter arguments when possible, and FILTER when more complex table-based conditions are required.

---

## 9. Understanding Evaluation Context

### Row Context

Represents the current row being evaluated.

Commonly used in calculated columns and iterator functions.

### Filter Context

Represents the filters affecting a calculation through:

- Slicers
- Visuals
- Page and report filters
- Model relationships
- DAX expressions

CALCULATE can modify the existing filter context.

---

## 10. Practical Business Measures

### Average Order Value

```dax
Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

### Profit Margin

```dax
Profit Margin =
DIVIDE(SUM(Sales[Profit]), [Total Sales], 0)
```

Format Profit Margin as a percentage.

---

## 11. Real-World Applications

| Business Area | Application |
|---|---|
| Sales Analytics | Revenue and regional performance |
| Finance | Profit and margin calculations |
| Customer Analytics | Unique customers and segmentation |
| Marketing | Campaign performance |
| Operations | High-value transactions |
| Executive Reporting | Dynamic KPI monitoring |

---

## 12. Power Query vs. DAX

| Power Query | DAX |
|---|---|
| Data preparation | Analytical calculations |
| Data cleaning | Business logic |
| Power Query M | DAX language |
| Data transformation | Context-aware measures |

### Power BI Workflow

`Get Data → Power Query → Data Model → DAX → Visualizations → Reports`

---

## 13. Frequently Asked Questions

**What is the difference between SUM and SUMX?**

SUM aggregates a numeric column, while SUMX evaluates an expression for each row before summing the results.

**What is the difference between COUNT and COUNTROWS?**

COUNT counts supported non-blank column values. COUNTROWS counts rows in a table.

**What is the difference between FILTER and CALCULATE?**

FILTER returns a filtered table, while CALCULATE evaluates an expression in a modified filter context.

**Why are DAX measures dynamic?**

They are evaluated based on the applicable filter context.

---

## Key Takeaways

- Aggregations summarize data.
- Iterators evaluate row-level expressions.
- Logical functions implement business rules.
- FILTER returns qualifying rows.
- CALCULATE modifies filter context.
- DAX enables interactive business analysis.

## Tools & Concepts

Power BI | DAX | Measures | Aggregations | Iterators | CALCULATE | FILTER | Row Context | Filter Context | Power Query | Business Intelligence
