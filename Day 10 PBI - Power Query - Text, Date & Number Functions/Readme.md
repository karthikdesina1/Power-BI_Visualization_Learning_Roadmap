Power Query in Power BI — Text, Date & Number Functions
Overview
Power Query prepares raw data for analysis through repeatable cleaning, conversion, and transformation steps. Text, date, and number functions help create consistent datasets before loading them into a Power BI data model.
1. Power Query Editor
- Connect to data sources and preview tables.
- Clean and transform columns.
- Assign appropriate data types.
- Handle errors and missing values.
- Track transformations in Applied Steps.
- Select Close & Apply to load changes.
2. Text Functions
M Function	Purpose	Input → Output
Text.Upper	Uppercase	john doe → JOHN DOE
Text.Lower	Lowercase	SALES → sales
Text.Trim	Trim surrounding spaces	" Alice " → "Alice"
Text.Clean	Remove control characters	John#(lf)Doe → JohnDoe
Text.Length	Count characters	PowerBI → 7
Text.Combine	Join text values	John, Doe → John Doe
Text.Start	Extract first N characters	Customer123, 4 → Cust
Text.End	Extract last N characters	Invoice2026, 4 → 2026


Use cases: customer name standardization, removing unwanted spaces, combining names, and extracting product or invoice codes.
3. Date Functions
M Function	Purpose	Example Result
Date.Year	Extract year	2025
Date.Month	Extract month number	3
Date.Day	Extract day	15
Date.MonthName	Return month name	March
Date.WeekOfYear	Return week number	Depends on week convention
Date.AddDays	Add days	15-Mar-2025 + 7 → 22-Mar-2025
Date.AddMonths	Add months	15-Mar-2025 + 2 → 15-May-2025
Duration.Days	Days from a date difference	15-Mar minus 1-Mar → 14


Use cases: monthly sales reports, delivery durations, due dates, and time-based reporting.
4. Number Functions
M Function	Purpose	Input → Output
Number.FromText	Parse numeric text	"12,500" → 12500 (en-US)
Number.From	Convert compatible values	"250.75" → 250.75
Number.Round	Round to nearest	258.756, 2 → 258.76
Number.RoundUp	Round upward	258.751, 2 → 258.76
Number.RoundDown	Round downward	258.759, 2 → 258.75
Number.Abs	Absolute value	-420 → 420
Number.IntegerDivide	Integer quotient	17, 5 → 3
Number.Mod	Remainder	17, 5 → 2


Use cases: sales conversion, financial rounding, inventory quantities, and numerical calculations.
5. Hands-On Practice: Power Query M
Create custom columns or apply transformations with these expressions (adjust column names to match your data):
Text.Upper(Text.Trim([Customer Name]))
Date.Year(Date.From([Order Date]))
Date.MonthName(Date.From([Order Date]))
Duration.Days(Date.From([Delivery Date]) - Date.From([Order Date]))
Number.FromText([Sales], "en-US")
Number.Round([Profit], 2)
6. Before and After Transformation
Field	Raw Data	Clean Data
Customer Name	" john doe "	JOHN DOE
Order Date	15-Mar-2025	Year: 2025; Month: March
Sales (Text)	"12,500"	12500 (Number)
Profit	-420.756	-420.76
Product Code	Customer123	Cust (first 4 characters)


7. Best Practices
- Assign correct data types before calculations.
- Use the appropriate locale when parsing numbers and dates.
- Validate results and investigate conversion errors.
- Replace nulls or errors with zero only when business rules justify it.
- Preserve precision and signed values when needed.
- Use Text.Replace or Text.Remove for specific printable symbols; Text.Clean removes control characters.
8. Overall Workflow
Get Data → Transform Data → Apply Functions → Validate → Load Data → Build Reports
Key Takeaway
Text functions standardize data, date functions support time-based reporting, and number functions enable numerical transformations. Together, they prepare reliable datasets for Power BI analysis.
Tools & Concepts
Microsoft Power BI | Power Query Editor | M Language | ETL | Data Cleaning | Data Transformation | Data Types | Business Intelligence
