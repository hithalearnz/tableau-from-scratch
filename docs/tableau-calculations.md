# Tableau Calculations & Functions From Scratch

This guide introduces Tableau calculated fields from the beginning and provides a practical reference to commonly used operators and functions. The available function set can vary by Tableau version and data connection; use the [official Tableau calculation function reference](https://help.tableau.com/current/pro/desktop/en-us/functions_all.htm) to confirm support and exact behavior for your environment.

Examples use the Sample - Superstore field names, such as `[Sales]`, `[Profit]`, `[Order Date]`, `[Category]`, and `[Customer Name]`. Replace these with fields from your own data. Field names in a calculation must be enclosed in square brackets.

## 1. What is a calculated field?

A calculated field is a formula that transforms, evaluates, or summarizes data. It can create a new value from existing fields without changing the original source data.

Examples:

```text
[Sales] - [Profit]
```

```text
IF [Profit] > 0 THEN "Profitable" ELSE "Loss" END
```

```text
DATETRUNC('month', [Order Date])
```

Calculated fields can be used in the view, filters, labels, tooltips, colors, and other calculations. They are saved with the Tableau data source or workbook.

## 2. Create and test a calculation

1. In a worksheet, choose **Analysis > Create Calculated Field** (or right-click in the Data pane and select **Create Calculated Field**).
2. Give the field a descriptive name, such as `Profit Margin`.
3. Enter the expression in the calculation editor. Use the field list to insert exact field names.
4. Read Tableau's validation message. Fix errors before saving.
5. Click **OK**, then drag the new field into a view.
6. Check a few records or compare the result with a known total to make sure it behaves as intended.

Use comments sparingly to explain non-obvious logic:

```text
// Classify orders by their profit
IF [Profit] >= 0 THEN "Profitable"
ELSE "Loss"
END
```

## 3. Formula building blocks

### Fields, literals, and quotes

- `[Sales]` refers to a field.
- `100` is a number.
- `"West"` is a text value.
- `TRUE` and `FALSE` are Boolean values.
- Date parts such as `'month'` are commonly written as text in single quotes.
- Use square brackets around field names, especially names with spaces or punctuation.

### Operators

| Purpose | Operators | Example |
| --- | --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%` | `[Sales] * 0.1` |
| Comparison | `=`, `<>`, `<`, `<=`, `>`, `>=` | `[Profit] > 0` |
| Boolean | `AND`, `OR`, `NOT` | `[Sales] > 100 AND [Profit] > 0` |
| Concatenation | `+` | `[First Name] + " " + [Last Name]` |

Use parentheses to make evaluation order explicit:

```text
([Sales] - [Cost]) / [Sales]
```

Without parentheses, multiplication and division are evaluated before addition and subtraction. Comparisons are evaluated before `AND` and `OR`; when in doubt, add parentheses.

### Comments

Use `//` for a single-line comment and `/* ... */` for a block comment. Comments explain the formula to people reading it; they do not change the result.

## 4. The most important concept: calculation level

Tableau calculations can operate at different levels. Knowing which level a formula uses prevents many common errors.

### Row-level calculations

A row-level calculation evaluates each source row before Tableau aggregates the result.

```text
[Sales] - [Profit]
```

This calculates the difference for every row. If you put it in a view, Tableau may then sum those row-level differences.

### Aggregate calculations

An aggregate calculation summarizes records in the current view's level of detail.

```text
SUM([Profit]) / SUM([Sales])
```

This returns the profit-to-sales ratio for each mark in the view. Moving dimensions in or out of the view can change the result.

### Aggregate and row-level expressions cannot usually be mixed

This is invalid because it combines an aggregate with a row-level field:

```text
SUM([Sales]) - [Profit]
```

Choose a consistent level. For a ratio of totals:

```text
SUM([Sales]) - SUM([Profit])
```

For a row-level condition, calculate it per row first:

```text
IF [Profit] > 0 THEN [Sales] END
```

Then aggregate the result in the view, for example with `SUM`.

### Table calculations

Table calculations operate on the marks already present in the visualization. Their results depend on the layout and on how Tableau addresses (computes across) and partitions (restarts within) the marks.

### Level of Detail (LOD) expressions

LOD expressions specify a data granularity in the formula, separately from the dimensions in the view. They are explained in section 12.

## 5. Logical functions and conditional formulas

### `IF`, `ELSEIF`, `ELSE`, `END`

Use `IF` when conditions may have several outcomes:

```text
IF [Profit] > 0 THEN "Profit"
ELSEIF [Profit] < 0 THEN "Loss"
ELSE "Break-even"
END
```

Tableau checks conditions from top to bottom and returns the first matching result. If there is no `ELSE` and no condition matches, the result is null.

### `CASE`

Use `CASE` to compare one expression with several known values:

```text
CASE [Region]
WHEN "East" THEN "Eastern"
WHEN "West" THEN "Western"
ELSE "Other"
END
```

Use `IF` for ranges and complex conditions; use `CASE` for a clear list of matching values.

### `IIF`

`IIF(test, then, else)` is a compact two-outcome conditional:

```text
IIF([Profit] >= 0, "Nonnegative", "Negative")
```

### Combine conditions

```text
IF [Sales] >= 1000 AND [Profit] > 0 THEN "High-value profit"
ELSE "Other"
END
```

Use parentheses when combining `AND` and `OR`:

```text
([Region] = "East" OR [Region] = "West") AND [Sales] > 100
```

## 6. Nulls and missing values

A null is not the same as zero or an empty string. Comparisons involving null may not evaluate to true or false.

| Function | What it does | Example |
| --- | --- | --- |
| `ISNULL(x)` | Returns true when `x` is null | `ISNULL([Discount])` |
| `IFNULL(x, replacement)` | Replaces a null with a value of a compatible type | `IFNULL([Discount], 0)` |
| `ZN(x)` | Replaces a numeric null with zero | `ZN([Profit])` |
| `ISNOTNULL(x)` | Returns true when `x` is not null | `ISNOTNULL([Customer Name])` |

Example:

```text
IF ISNULL([Region]) THEN "Unknown"
ELSE [Region]
END
```

Do not replace every null with zero automatically. A missing measurement and a measured value of zero can mean different things.

## 7. Numeric functions

| Function | What it does | Example |
| --- | --- | --- |
| `ABS(x)` | Absolute value | `ABS([Profit])` |
| `CEILING(x)` | Rounds up to an integer | `CEILING(2.2)` returns `3` |
| `FLOOR(x)` | Rounds down to an integer | `FLOOR(2.8)` returns `2` |
| `ROUND(x, digits)` | Rounds to a number of decimal places | `ROUND([Sales], 2)` |
| `DIV(a, b)` | Integer division | `DIV(7, 2)` returns `3` |
| `EXP(x)` | Raises e to the power `x` | `EXP(1)` |
| `LN(x)` | Natural logarithm | `LN([Sales])` |
| `LOG(x, base)` | Logarithm using a specified base | `LOG([Sales], 10)` |
| `POWER(x, y)` | Raises `x` to power `y` | `POWER([Quantity], 2)` |
| `SQRT(x)` | Square root | `SQRT([Sales])` |
| `SQUARE(x)` | Squares a value | `SQUARE([Quantity])` |
| `SIGN(x)` | Returns -1, 0, or 1 by sign | `SIGN([Profit])` |
| `PI()` | The value of pi | `2 * PI()` |
| `SIN`, `COS`, `TAN` | Trigonometric functions | `SIN([Angle])` |

Guard against division by zero:

```text
IF SUM([Sales]) = 0 THEN NULL
ELSE SUM([Profit]) / SUM([Sales])
END
```

## 8. String functions

| Function | What it does | Example |
| --- | --- | --- |
| `LEN(s)` | Number of characters | `LEN([Product Name])` |
| `LOWER(s)` / `UPPER(s)` | Changes letter case | `LOWER([Region])` |
| `TRIM(s)` | Removes leading and trailing spaces | `TRIM([Customer Name])` |
| `LTRIM(s)` / `RTRIM(s)` | Removes spaces from one side | `LTRIM([Code])` |
| `LEFT(s, n)` / `RIGHT(s, n)` | Takes characters from one end | `LEFT([Product Code], 3)` |
| `MID(s, start, length)` | Takes characters from within a string | `MID([Code], 2, 4)` |
| `CONTAINS(s, substring)` | Checks whether text occurs in a string | `CONTAINS([Product Name], "Desk")` |
| `STARTSWITH(s, prefix)` / `ENDSWITH(s, suffix)` | Checks the start or end | `STARTSWITH([Code], "A")` |
| `FIND(s, substring)` | Finds a substring position | `FIND([Email], "@")` |
| `REPLACE(s, find, replace)` | Replaces matching text | `REPLACE([Phone], "-", "")` |
| `SPLIT(s, delimiter, token)` | Returns a delimited token | `SPLIT([Code], "-", 1)` |
| `SPACE(n)` | Returns `n` spaces | `[First Name] + SPACE(1) + [Last Name]` |
| `STR(x)` | Converts a value to text | `STR([Order ID])` |

### Regular expressions

Regular expression support can depend on the data source. Common functions include:

- `REGEXP_MATCH(string, pattern)` — tests whether a pattern matches.
- `REGEXP_REPLACE(string, pattern, replacement)` — replaces matching text.
- `REGEXP_EXTRACT(string, pattern)` — extracts the first captured match.
- `REGEXP_EXTRACT_NTH(string, pattern, index)` — extracts a selected capture.

Example, extracting a simple email domain:

```text
REGEXP_EXTRACT([Email], "@(.+)$")
```

Check the function reference for supported pattern syntax and connector behavior.

## 9. Date and time functions

Date functions can return a date, a date part, or a date truncated to a chosen granularity. The date part is usually given as a quoted value such as `'year'`, `'quarter'`, `'month'`, `'week'`, or `'day'`.

| Function | What it does | Example |
| --- | --- | --- |
| `YEAR(d)`, `QUARTER(d)`, `MONTH(d)`, `DAY(d)` | Returns a numeric date part | `YEAR([Order Date])` |
| `DATEPART(part, d)` | Returns a numeric date part | `DATEPART('month', [Order Date])` |
| `DATENAME(part, d)` | Returns a name for a date part | `DATENAME('month', [Order Date])` |
| `DATETRUNC(part, d)` | Truncates a date to a boundary | `DATETRUNC('month', [Order Date])` |
| `DATEADD(part, n, d)` | Adds a number of date parts | `DATEADD('month', 1, [Order Date])` |
| `DATEDIFF(part, start, end)` | Counts date-part boundaries between dates | `DATEDIFF('day', [Order Date], TODAY())` |
| `TODAY()` | Current date | `TODAY()` |
| `NOW()` | Current date and time | `NOW()` |
| `MAKEDATE(y, m, d)` | Builds a date from components | `MAKEDATE(2025, 1, 15)` |
| `DATEPARSE(format, text)` | Parses text into a date | `DATEPARSE('yyyy-MM-dd', [Date Text])` |
| `ISDATE(value)` | Checks whether a value can be interpreted as a date | `ISDATE([Date Text])` |

`DATEDIFF` counts boundaries of the requested date part; it is not always the same as elapsed time divided by a fixed duration. For example, month difference counts month boundaries.

Example: days from an order date to today:

```text
DATEDIFF('day', [Order Date], TODAY())
```

Example: show sales by month:

```text
DATETRUNC('month', [Order Date])
```

## 10. Type conversion

Conversion functions help when source data has the wrong or inconsistent type.

| Function | Purpose | Example |
| --- | --- | --- |
| `INT(x)` | Convert to integer | `INT([Text Quantity])` |
| `FLOAT(x)` | Convert to decimal number | `FLOAT([Text Amount])` |
| `STR(x)` | Convert to text | `STR([Order ID])` |
| `DATE(x)` | Convert to date | `DATE([Date Time])` |
| `DATETIME(x)` | Convert to date and time | `DATETIME([Date Text])` |
| `DATEPARSE(format, text)` | Parse text using an explicit date format | `DATEPARSE('MM/dd/yyyy', [Date Text])` |

Conversions may fail or return null when the input cannot be interpreted. Correct the data type at the source when that is the right fix for every use of the field.

## 11. Aggregate functions

Aggregate functions summarize multiple rows. Their result depends on the dimensions and level of detail of the view.

| Function | What it does |
| --- | --- |
| `SUM(x)` | Adds values |
| `AVG(x)` | Calculates the average |
| `MIN(x)` / `MAX(x)` | Returns the smallest or largest value |
| `COUNT(x)` | Counts non-null values |
| `COUNTD(x)` | Counts distinct values |
| `MEDIAN(x)` | Returns the median |
| `ATTR(x)` | Returns the value when all underlying rows agree; otherwise displays `*` |
| `STDEV(x)` / `STDEVP(x)` | Sample or population standard deviation |
| `VAR(x)` / `VARP(x)` | Sample or population variance |
| `CORR(x, y)` | Correlation between two measures, where supported |
| `COVAR(x, y)` / `COVARP(x, y)` | Sample or population covariance, where supported |
| `PERCENTILE(x, p)` | Returns a percentile, where supported |

Examples:

```text
SUM([Sales])
```

```text
COUNTD([Customer Name])
```

```text
SUM([Profit]) / SUM([Sales])
```

`COUNT([Field])` excludes null values. To count rows regardless of whether a particular field is null, use a row identifier or an appropriate row-counting approach for the data source.

## 12. Level of Detail (LOD) expressions

LOD expressions explicitly control the dimensions used to calculate a result.

### `FIXED`

Calculates at the listed dimensions, independent of dimensions in the view:

```text
{ FIXED [Customer Name] : SUM([Sales]) }
```

This returns each customer's total sales, even when the view includes additional dimensions.

### `INCLUDE`

Adds a dimension to the view's level of detail for the calculation:

```text
{ INCLUDE [Customer Name] : SUM([Sales]) }
```

The result is then aggregated to the view's level.

### `EXCLUDE`

Removes a dimension from the view's level of detail for the calculation:

```text
{ EXCLUDE [Category] : SUM([Sales]) }
```

This can calculate a total across categories while the view displays category-level marks.

### Common uses

Average sales per customer:

```text
{ FIXED [Customer Name] : SUM([Sales]) }
```

Place that field in the view with `AVG` to get average customer sales.

Percent of total sales by category using a fixed total:

```text
SUM([Sales]) / ATTR({ FIXED : SUM([Sales]) })
```

LOD expressions have specific filter-order behavior. In particular, `FIXED` is evaluated before ordinary dimension filters; context filters can change which rows are included. Validate the result with the filters and dimensions used in your workbook.

## 13. Table calculation functions

Table calculations work across marks in the visualization. Add the calculation to a view, then use **Edit Table Calculation** to choose the dimensions it computes across and where it restarts.

| Function | What it does |
| --- | --- |
| `FIRST()` / `LAST()` | Position from the first or last mark in the partition |
| `INDEX()` | Sequential mark number in the partition |
| `SIZE()` | Number of marks in the partition |
| `LOOKUP(expression, offset)` | Reads a value at a relative mark position |
| `PREVIOUS_VALUE(expression)` | Refers to the previous result of a table calculation |
| `RANK(expression)` | Rank, with ties handled according to the chosen rank function |
| `RANK_DENSE(expression)` | Dense rank; ties do not leave gaps |
| `RANK_UNIQUE(expression)` | Unique rank for each mark |
| `RUNNING_SUM(expression)` | Running total |
| `RUNNING_AVG(expression)` | Running average |
| `RUNNING_COUNT(expression)` | Running count |
| `RUNNING_MIN(expression)` / `RUNNING_MAX(expression)` | Running minimum or maximum |
| `WINDOW_SUM(expression)` | Sum over a window of marks |
| `WINDOW_AVG(expression)` | Average over a window of marks |
| `WINDOW_MIN(expression)` / `WINDOW_MAX(expression)` | Minimum or maximum over a window |
| `WINDOW_COUNT(expression)` | Count over a window |
| `TOTAL(expression)` | Total across the current partition |

Examples:

```text
RUNNING_SUM(SUM([Sales]))
```

```text
SUM([Sales]) / TOTAL(SUM([Sales]))
```

```text
LOOKUP(SUM([Sales]), -1)
```

The last expression returns the previous mark's sales when the table calculation is set up to compute in the intended order. A calculation can be syntactically valid and still give the wrong answer if its addressing and partitioning are wrong.

## 14. Useful complete examples

### Profit margin

```text
IF SUM([Sales]) = 0 THEN NULL
ELSE SUM([Profit]) / SUM([Sales])
END
```

Format the field as a percentage.

### Sales band

```text
IF [Sales] >= 1000 THEN "High"
ELSEIF [Sales] >= 250 THEN "Medium"
ELSE "Low"
END
```

### Year-over-year sales difference

```text
SUM([Sales]) - LOOKUP(SUM([Sales]), -1)
```

Place a date at the desired level in the view and configure the table calculation to compute across the date marks.

### Year-over-year percent change

```text
IF LOOKUP(SUM([Sales]), -1) = 0 THEN NULL
ELSE
    (SUM([Sales]) - LOOKUP(SUM([Sales]), -1))
    / ABS(LOOKUP(SUM([Sales]), -1))
END
```

Format as a percentage and verify that the previous mark is the previous year, not a different mark.

### Customer name cleanup

```text
TRIM(UPPER([Customer Name]))
```

This removes leading and trailing spaces and standardizes letter case; it does not merge records unless the resulting field is used to group them.

### Order age in days

```text
DATEDIFF('day', [Order Date], TODAY())
```

### Label a selected region with a parameter

Create a string parameter named `p.Region`, then use:

```text
IF [Region] = [p.Region] THEN "Selected"
ELSE "Other"
END
```

Parameters are single values supplied by the user or workbook. They do not filter data by themselves; use them in a calculation, filter, or reference line to affect a view.

## 15. Common errors and how to fix them

| Error or symptom | Likely cause | What to try |
| --- | --- | --- |
| “Cannot mix aggregate and non-aggregate arguments” | An expression combines row-level and aggregate values | Make both sides row-level or aggregate both sides consistently |
| Red error underline | Misspelled field, wrong syntax, or incompatible types | Insert fields from the editor and check function argument types |
| Unexpected null result | Input is null, parsing failed, or no conditional branch matched | Test with `ISNULL`; add an explicit `ELSE` if appropriate |
| Wrong percent of total | The denominator or table calculation partition is wrong | Check the level of detail and **Compute Using** settings |
| Running total restarts unexpectedly | A dimension partitions the table calculation | Edit the table calculation and review addressing/partitioning |
| Date calculation is off by one or by a month | `DATEDIFF` counts date-part boundaries; date/time types or time zones differ | Inspect the underlying dates and use the intended date part |
| Divide-by-zero or invalid result | Denominator is zero or null | Add an `IF` guard before dividing |
| LOD total ignores a filter | `FIXED` is evaluated before ordinary dimension filters | Add the filter to context if appropriate, or use another calculation type |
| Duplicate counts or inflated totals | A join or data relationship changes row-level detail | Check the data model and compare counts at the source grain |
| Formula compiles but gives a surprising result | The calculation is evaluated at a different grain than expected | Test on a small text table and identify row, aggregate, table, or LOD level |

## 16. A reliable workflow for building formulas

1. State the question in plain language: what value should the formula return, and at what level?
2. Identify the input fields and confirm their data types.
3. Decide whether the answer is row-level, aggregate, table-calculated, or LOD.
4. Write the simplest expression that answers the question.
5. Handle nulls, zero denominators, and unmatched conditions intentionally.
6. Test on a small view with the relevant dimensions visible.
7. Compare the result with a hand-calculated example or source total.
8. Add the calculated field to a dashboard only after its behavior is verified.
9. Give the calculation a clear name and format the result (currency, percentage, date, etc.).

## Function coverage note

This guide is a learning reference for core Tableau calculation syntax and commonly used functions, not a guarantee that every function available across all Tableau versions, connectors, and products is listed here. Tableau also has specialized spatial, statistical, predictive, and connector-specific functions. Check the [official function reference](https://help.tableau.com/current/pro/desktop/en-us/functions_all.htm) for the complete, current catalog and product-specific details.
