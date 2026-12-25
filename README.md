# Tableau From Scratch

A hands-on learning journal for building Tableau skills from the ground up. Work through the modules in order, keep notes in your own words, and save a workbook or screenshot for each practice task.

## Learning roadmap

### 1️⃣ Tableau Foundations
- Learn the difference between Tableau Desktop, Tableau Public, and Tableau Cloud/Server.
- Install Tableau Public or use the Tableau product available to you.
- Explore the Data pane, worksheet tabs, shelves, Marks card, Show Me, and toolbar.
- Understand workbooks, worksheets, dashboards, and stories.
- **Practice:** Open a sample workbook and identify where fields, filters, and chart types live.

> Tableau Public is a free way to practice, but anything you publish there is publicly visible. Do not publish private, sensitive, or confidential data.

### 2️⃣ Connect & Prepare Data
- Connect to spreadsheets, text files, databases, and other available data sources.
- Inspect the Data Source page; review field names, data types, and geographic roles.
- Compare live connections and extracts, and learn when to use each.
- Understand relationships, joins, unions, and data blending.
- **Practice:** Connect a small dataset, correct a field's data type, and relate two tables.

### 3️⃣ Worksheets & Chart Basics
- Distinguish dimensions and measures, and discrete and continuous fields.
- Learn how aggregation works with `SUM`, `AVG`, `MIN`, `MAX`, and `COUNT`.
- Build text tables, bars, lines, areas, scatter plots, and highlight tables.
- Use the Marks card to control color, size, labels, detail, and tooltips.
- Sort, group, filter, and use hierarchies to explore the view.
- **Practice:** Compare a measure across categories and show how it changes over time.

### 4️⃣ Calculated Fields & Functions
- Create calculated fields; use operators, parentheses, and the calculation editor.
- Understand row-level calculations, aggregate calculations, and data types.
- Use logical expressions such as `IF`, `ELSEIF`, `CASE`, `AND`, `OR`, and `NOT`.
- Apply numeric functions such as `ABS`, `ROUND`, `CEILING`, and `FLOOR`.
- Work with strings using functions such as `CONTAINS`, `LEFT`, `RIGHT`, `TRIM`, and `SPLIT`.
- Use date functions such as `DATEPART`, `DATETRUNC`, `DATEADD`, and `DATEDIFF`.
- Handle missing values with `ISNULL`, `IFNULL`, and `ZN`; compare aggregate functions such as `SUM`, `AVG`, `COUNT`, and `COUNTD`.
- Explore table calculations such as running totals, percent of total, rank, and moving averages.
- Learn Level of Detail expressions: `FIXED`, `INCLUDE`, and `EXCLUDE`.
- **Practice:** Create a KPI calculation, a conditional label, and a year-over-year comparison.
- **Full guide:** [Tableau Calculations & Functions From Scratch](docs/tableau-calculations.md)

### 5️⃣ Analytics, Maps & Advanced Views
- Add reference lines, bands, distributions, trend lines, and forecasts.
- Build geographic views with generated latitude/longitude, map layers, and spatial roles.
- Use bins, sets, groups, and parameters to explore different segments.
- Understand table-calculation addressing and partitioning.
- **Practice:** Create a map or analytical view that answers a specific question.

### 6️⃣ Dashboards & Stories
- Combine worksheets in a dashboard and arrange them in a clear reading order.
- Add and format titles, legends, filters, containers, and device layouts.
- Create filter, highlight, and navigation actions.
- Use parameters with calculated fields to let viewers change a view.
- Build a story to explain findings in sequence.
- **Practice:** Make a one-page dashboard with two complementary charts and at least one working action.

### 7️⃣ Data Modeling & Tableau Prep
- Review relationships, joins, unions, pivots, and data blending in more depth.
- Clean, reshape, and combine data with Tableau Prep when available.
- Understand extracts, refreshes, and basic performance considerations.
- **Practice:** Document a small cleaning flow and validate its output against the source.

### 8️⃣ Polish, Publish & Collaborate
- Choose chart types that fit the question; use color consistently and label only what helps.
- Validate totals, calculations, and filters against the source data.
- Add context, definitions, and clear titles so a dashboard can stand on its own.
- Save a packaged workbook when appropriate and learn the publishing options available to you.
- **Practice:** Ask someone to use the dashboard without instructions; improve anything confusing.

### 📊 Project #1 — Sales Dashboard
Use a public, non-sensitive dataset to build an interactive dashboard. Include a KPI, a trend over time, a category comparison, and at least one filter or action. Document the question, key findings, and calculation choices.

### 📊 Capstone Project
Pick a public, non-sensitive dataset and answer one concrete question. Create a workbook with a prepared data source, at least three useful views, and an interactive dashboard or story. Document the question, key findings, design choices, and anything you would improve next.

## Progress tracker

- [ ] Explore Tableau and connect to a dataset
- [ ] Prepare data and build basic charts
- [ ] Create calculated fields, including logical, date, and table calculations
- [ ] Work through the [Tableau calculations guide](docs/tableau-calculations.md)
- [ ] Build an analytical view, map, or advanced chart
- [ ] Create an interactive dashboard or story
- [ ] Validate, publish, and share a project

## Notes template

Copy this for each topic or practice session:

```text
### Topic / date

**What I learned**
- 

**Steps I tried**
1. 

**What confused me**
- 

**Practice dataset / workbook**
- 

**Next thing to try**
- 
```

## Suggested repository structure

```text
.
├── README.md
├── notes/       # Session notes and topic summaries
└── projects/    # Dataset links, workbook files, and project write-ups
```

Keep datasets small and non-sensitive. If you add workbook files, include a short note describing the data source and what the workbook demonstrates.
