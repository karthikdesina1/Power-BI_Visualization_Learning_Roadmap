# 📊 DAX Date Functions in Power BI

## 1. Overview

DAX (Data Analysis Expressions) Date Functions are used to create, extract, manipulate, and analyze date and time values in Power BI.

These functions support time-based calculations, period comparisons, KPI tracking, and interactive business reporting.

---

## 2. Important DAX Date Functions

| Function | Purpose | Syntax |
|---|---|---|
| DATE | Creates a date | DATE(year, month, day) |
| YEAR | Extracts year | YEAR(date) |
| MONTH | Extracts month number | MONTH(date) |
| DAY | Extracts day | DAY(date) |
| TODAY | Returns current date | TODAY() |
| NOW | Returns current date and time | NOW() |
| DATEADD | Shifts dates by an interval | DATEADD(dates, number, interval) |
| EOMONTH | Returns month-end date | EOMONTH(date, months) |

---

## 3. Date Creation and Extraction

### DATE()

Creates a date using year, month, and day.

```dax
Order Date = DATE(2026, 12, 1)
```

Result: 01-Dec-2026

### YEAR()

```dax
Order Year = YEAR(Sales[OrderDate])
```

### MONTH()

```dax
Order Month = MONTH(Sales[OrderDate])
```

### DAY()

```dax
Order Day = DAY(Sales[OrderDate])
```

These functions are useful for grouping data into different reporting periods.

---

## 4. Current Date and Time Functions

### TODAY()

Returns the current date.

```dax
Current Date = TODAY()
```

### NOW()

Returns the current date and time.

```dax
Current DateTime = NOW()
```

### Applications

- Customer aging
- Deadline tracking
- Invoice monitoring
- Employee tenure
- Order processing analysis

Calculated column results using these functions update during model refresh rather than continuously.

---

## 5. DATEADD Function

DATEADD returns a table of dates shifted forward or backward by a specified interval.

### Syntax

`DATEADD(dates, number_of_intervals, interval)`

### Total Sales Measure

```dax
Total Sales = SUM(Sales[Amount])
```

### Previous Month Sales

```dax
Previous Month Sales =
CALCULATE(
    [Total Sales],
    DATEADD('Date'[Date], -1, MONTH)
)
```

### Previous Year Sales

```dax
Previous Year Sales =
CALCULATE(
    [Total Sales],
    DATEADD('Date'[Date], -1, YEAR)
)
```

### Applications

- Period-over-period comparisons
- Monthly revenue analysis
- Annual performance tracking
- Historical trend analysis

---

## 6. EOMONTH Function

Returns the last date of a month before or after a specified number of months.

```dax
Month End =
EOMONTH(Sales[OrderDate], 0)
```

| Expression | Result |
|---|---|
| EOMONTH(DATE(2026,12,1),0) | 31-Dec-2026 |
| EOMONTH(DATE(2026,12,1),-1) | 30-Nov-2026 |
| EOMONTH(DATE(2026,12,1),1) | 31-Jan-2027 |

### Applications

- Financial closing periods
- Monthly reporting
- Billing cycles
- Invoice due-date calculations

---

## 7. Understanding Date Context

Date context determines which dates are included when evaluating a DAX calculation.

It can be influenced by:

- Date slicers
- Visual-level filters
- Page-level filters
- Report-level filters
- Table relationships
- CALCULATE expressions

A dedicated Date Table supports consistent time intelligence calculations.

### Creating a Date Table

```dax
Date =
CALENDAR(
    MIN(Sales[OrderDate]),
    MAX(Sales[OrderDate])
)
```

Ensure the Date Table contains unique, continuous dates covering the required reporting periods.

Create a relationship between:

`Date[Date] → Sales[OrderDate]`

Mark it as a Date Table where required.

---

## 8. Practical Transformation Example

| Field | Result |
|---|---|
| Order Date | 01-Dec-2026 |
| YEAR | 2026 |
| MONTH | 12 |
| DAY | 1 |
| EOMONTH | 31-Dec-2026 |
| Previous Month Context | November 2026 |

---

## 9. Time-Based Business KPIs

### Month-over-Month Growth

```dax
MoM Growth % =
DIVIDE(
    [Total Sales] - [Previous Month Sales],
    [Previous Month Sales]
)
```

### Year-over-Year Growth

```dax
YoY Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales]
)
```

Format both measures as percentages.

---

## 10. Power Query vs. DAX Date Functions

| Power Query | DAX |
|---|---|
| Cleans date columns | Performs analytical calculations |
| Converts data types | Supports time intelligence |
| Handles invalid dates | Compares reporting periods |
| Prepares source data | Creates dynamic measures |

### Power BI Workflow

`Raw Data → Power Query → Date Table → Relationships → DAX Measures → Reports`

---

## 11. Real-World Applications

| Business Area | Application |
|---|---|
| Sales Analytics | Monthly sales performance |
| Finance | Annual revenue and closing periods |
| Marketing | Campaign period comparison |
| Customer Analytics | Customer behavior trends |
| Inventory | Historical product demand |
| Executive Reporting | Time-based KPI monitoring |

---

## 12. Frequently Asked Questions

**What is the difference between DATE and DATEADD?**

DATE creates a single date, while DATEADD returns a shifted table of dates.

**What is the difference between TODAY and NOW?**

TODAY returns the current date. NOW includes the current time.

**Why is a Date Table important?**

It provides a consistent date dimension for filtering, relationships, and time intelligence calculations.

**How does CALCULATE work with DATEADD?**

CALCULATE evaluates a measure using the shifted date context returned by DATEADD.

---

## 13. Key Takeaways

- DATE creates date values.
- YEAR, MONTH, and DAY extract date components.
- TODAY and NOW provide current date information.
- DATEADD supports period comparisons.
- EOMONTH supports month-end calculations.
- Date Tables enable consistent time-based analysis.
- Power Query and DAX complement each other.

## Tools & Concepts Covered

Power BI | DAX | Date Functions | Time Intelligence | CALCULATE | DATEADD | EOMONTH | Date Table | Filter Context | Power Query | Data Modeling | Business Intelligence
