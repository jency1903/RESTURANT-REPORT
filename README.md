# Restaurant Sales Report (Power BI)

A single-page Power BI dashboard that analyzes restaurant sales performance — revenue, profit, quantity, discounts, and ratings — across regions, categories, and time, built on top of a `16_Restaurant_Sales` dataset.

## 📄 File

- **`RESTURANT_REPORT.pbix`** — Power BI Desktop report file

## 📊 Data Model

The report is built on a single table:

| Table | Fields |
|---|---|
| `16_Restaurant_Sales` | Category, Sub_Category, Region, Status, Transaction_Date, Revenue, Profit, Quantity, Discount, Rating |

`Transaction_Date` uses Power BI's built-in Date Hierarchy (Year → Month) to power the time-based visuals.

## 🖥️ Report Page — "Report of Restaurant Sales"

The page (7000 × 4000) contains the following visuals:

| Visual | Type | Details |
|---|---|---|
| **KPI Card** | Card | Displays Sum of Profit, Sum of Quantity, Sum of Discount, and Sum of Rating |
| **Sales on Region** | Pie Chart | Count of Region broken down by Sub_Category |
| **Discount by Category in Region** | Clustered Column Chart | Sum of Discount by Category, split by Transaction Year |
| **Revenue by Year** | Line Chart | Sum of Revenue trended across Transaction Date (Year) |
| **Sales by year in sub-categories** | Line & Stacked Column Combo Chart | Status and Region analyzed against Transaction_Date counts |
| **Report in Region** | Decomposition Tree | Breaks down Sum of Quantity by Category, Sub_Category, and Region |
| **Profit by Year and Month** | Line Chart | Sum of Profit trended by Transaction Date (Year and Month) |
| **Slicer** | Slicer | Filter by Category |
| **Slicer** | Slicer | Filter by Region |
| **Slicer** | Slicer | Filter by Status |
| **Title Textbox** | Textbox | "Report of Restaurant Sales" |
| **Bookmark Navigation Button** | Action Button | Bookmark-linked navigation icon |
| **Background Shape** | Rounded Rectangle | Decorative layout element |

## 🎨 Theme

Custom Power BI theme (`Custom5203708759902319.json`) applied to the report for consistent colors and styling across visuals.

## 🔍 Key Insights the Report Enables

- Track **profit, quantity, discount, and rating** at a glance via KPI cards
- Compare **regional sales distribution** across sub-categories
- Analyze how **discounts vary by category and region** over time
- Monitor **revenue and profit trends** year-over-year and month-over-month
- Drill down into **quantity sold** by category, sub-category, and region using the decomposition tree
- Filter the entire report interactively by **Category, Region, and Status**

## 🛠️ Requirements

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) to open and edit `RESTURANT_REPORT.pbix`
- No external data source connections required beyond the embedded dataset

## 📂 Usage

1. Clone/download this repository
2. Open `RESTURANT_REPORT.pbix` in Power BI Desktop
3. Use the slicers (Category, Region, Status) to filter the report
4. Explore the decomposition tree for drill-down analysis by Category → Sub_Category → Region
