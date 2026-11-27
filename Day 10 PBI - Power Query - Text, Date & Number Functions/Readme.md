# 📊 Power Query in Power BI - Text, Date & Number Functions

## 📌 Overview

Power Query is a powerful data preparation and transformation tool in Microsoft Power BI. It helps convert messy raw data into clean, consistent, and analysis-ready datasets.

Text, Date, and Number functions play an important role in data cleaning, transformation, reporting, and business analytics.

---

## 1. ⚙️ Power Query Editor

Power Query Editor allows users to:

- Connect to multiple data sources
- Clean and transform raw data
- Change column data types
- Handle errors and missing values
- Apply built-in transformation functions
- Track transformations using Applied Steps
- Load clean data into Power BI using Close & Apply

---

## 2. 🔤 Text Functions in Power Query

Text functions are used to clean, modify, extract, and standardize textual data.

| Function | Purpose | Input → Output |
|---|---|---|
| Text.Upper | Convert to uppercase | john doe → JOHN DOE |
| Text.Lower | Convert to lowercase | SALES → sales |
| Text.Trim | Remove surrounding spaces | " Alice " → "Alice" |
| Text.Clean | Remove control characters | John#(lf)Doe → JohnDoe |
| Text.Length | Count characters | PowerBI → 7 |
| Text.Combine | Combine text values | John, Doe → John Doe |
| Text.Start | Extract first N characters | Customer123, 4 → Cust |
| Text.End | Extract last N characters | Invoice2026, 4 → 2026 |

### Real-World Applications

- Cleaning customer names
- Removing unnecessary spaces
- Standardizing text formats
- Combining first and last names
- Extracting product and invoice codes

---

## 3. 📅 Date Functions in Power Query

Date functions help extract, modify, and analyze date-based information for time-based reporting.

| Function | Purpose | Example Output |
|---|---|---|
| Date.Year | Extract year | 2025 |
| Date.Month | Extract month number | 3 |
| Date.Day | Extract day | 15 |
| Date.MonthName | Return month name | March |
| Date.WeekOfYear | Return week number | Based on week convention |
| Date.AddDays | Add days | 15-Mar + 7 → 22-Mar |
| Date.AddMonths | Add months | 15-Mar + 2 → 15-May |
| Duration.Days | Extract days from a duration | 15-Mar − 1-Mar → 14 |

### Real-World Applications

- Monthly and quarterly sales reporting
- Delivery duration calculations
- Financial period analysis
- Invoice due-date calculations
- Time-based performance reporting

---

## 4. 🔢 Number Functions in Power Query

Number functions help convert, calculate, round, and transform numerical values.

| Function | Purpose | Input → Output |
|---|---|---|
| Number.FromText | Convert numeric text | "12,500" → 12500 |
| Number.From | Convert compatible values | "250.75" → 250.75 |
| Number.Round | Round to nearest value | 258.756, 2 → 258.76 |
| Number.RoundUp | Round upward | 258.751, 2 → 258.76 |
| Number.RoundDown | Round downward | 258.759, 2 → 258.75 |
| Number.Abs | Return absolute value | -420 → 420 |
| Number.IntegerDivide | Integer division | 17, 5 → 3 |
| Number.Mod | Return remainder | 17, 5 → 2 |

### Real-World Applications

- Converting text-formatted sales into numbers
- Rounding revenue and profit values
- Managing inventory quantities
- Performing financial calculations
- Standardizing numerical data

---

## 5. 💻 Hands-On Power Query M Expressions

### Clean and standardize customer names

`Text.Upper(Text.Trim([Customer Name]))`

### Extract year and month

`Date.Year(Date.From([Order Date]))`

`Date.MonthName(Date.From([Order Date]))`

### Calculate delivery duration

`Duration.Days(Date.From([Delivery Date]) - Date.From([Order Date]))`

### Convert sales text into numbers

`Number.FromText([Sales], "en-US")`

### Round profit to two decimal places

`Number.Round([Profit], 2)`

---

## 6. 🔄 Before and After Transformation

| Field | Raw Data | Transformed Data |
|---|---|---|
| Customer Name | " john doe " | JOHN DOE |
| Order Date | 15-Mar-2025 | Year: 2025 |
| Month | 15-Mar-2025 | March |
| Sales | "12,500" | 12500 (Number) |
| Profit | -420.756 | -420.76 |
| Customer Code | Customer123 | Cust |

---

## 7. ✅ Best Practices

- Assign appropriate data types.
- Standardize text formats.
- Validate date and number conversions.
- Use the correct locale when converting data.
- Investigate missing values and conversion errors.
- Replace nulls with zero only when business rules justify it.
- Preserve numerical precision when necessary.
- Use Text.Replace or Text.Remove for specific printable symbols.

---

## 8. 📈 Business Benefits

- Improved data quality
- Accurate financial calculations
- Consistent reporting
- Faster data preparation
- Reusable transformation steps
- Reliable dashboards
- Better business decision-making

---

## 9. 🔄 Power Query Workflow

**Get Data → Transform Data → Apply Functions → Validate Data → Load Data → Build Reports**

---

## 🎯 Key Takeaway

Text functions standardize information, date functions enable time-based analysis, and number functions support numerical transformations.

Together, these functions help transform raw data into reliable, structured, and analysis-ready datasets for Power BI reporting.

---

## 🧰 Tools & Concepts Covered

- Microsoft Power BI
- Power Query Editor
- Power Query M Language
- Text Functions
- Date Functions
- Number Functions
- Data Cleaning
- Data Transformation
- Data Types
- ETL
- Business Intelligence
- Data Analytics
