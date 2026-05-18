# 🏨 Hotel Analytics Dashboard — Tableau Project

![Tableau](https://img.shields.io/badge/Tableau-Public-blue)
![Data](https://img.shields.io/badge/Records-95%2C215-green)
![Tables](https://img.shields.io/badge/Tables-5-orange)
![Dashboards](https://img.shields.io/badge/Dashboards-3-purple)

---

## 📊 Live Dashboard
🔗 **[View Live on Tableau Public](https://public.tableau.com/app/profile/deepanshu.bardiya/viz/TableauProject_17786571177970/Dashboard2)**

---

## 📌 Project Overview

This project is a complete **Hotel Analytics Dashboard** built in Tableau Public for an international hotel chain operating **15 hotels** across **5 countries** — India, UAE, Singapore, UK and Thailand.

As a Data Analyst, I received raw messy data with 95,215 records across 5 related tables. I cleaned the data, performed analysis and built **3 interactive dashboards** with **14 different visualizations** to help hotel management make smart data-driven decisions.

---

## 🗂️ Dataset Description

| Table | Records | Description |
|-------|---------|-------------|
| Bookings | 52,000 | Main fact table — all booking transactions |
| Guests | 8,000 | Guest profiles and loyalty information |
| Hotels | 15 | Hotel details — city, country, star rating |
| Staff | 200 | Staff records per hotel |
| Reviews | 35,000 | Guest ratings and feedback |
| **Total** | **95,215** | **Complete hotel database** |

### Data Issues Cleaned:
- Mixed date formats (dd/mm/yyyy, yyyy-mm-dd, mm-dd-yyyy)
- Inconsistent text case in categorical fields
- Negative revenue values
- Invalid ratings (above 5 or below 1)
- Null values and duplicate records
- Trailing spaces in dimension values

---

## 🛠️ Tools & Techniques Used

| Category | Details |
|----------|---------|
| **Tool** | Tableau Public |
| **Data Source** | Microsoft Excel (.xlsx) |
| **Connection** | 5 tables joined using Left Joins |
| **Calculated Fields** | TRIM, ABS, DATEDIFF, IF/ELSE, CASE, ISNULL |
| **Parameters** | Select Metric, Top N Hotels |
| **Filters** | Dimension, Measure, Context, Action Filters |
| **Sets** | High Performing Hotels (Dynamic Set) |
| **Hierarchies** | Country → State → City (Geographic) |
| **Analytics** | Forecasting, Trend Lines, Reference Lines |

---

## 📈 Dashboards

### Dashboard 1 — Bookings & Overview

**Charts:**
- 5 KPI Cards — Total Bookings, Total Revenue, Avg Stay Days, Cancellation Rate, Avg Rating
- Dynamic Bar Chart with Parameters (Select Metric + Top N Hotels)
- Booking Trends Line Chart with Forecast
- Donut Chart — Booking Source Distribution
- Heatmap — Bookings by Month and Day of Week

**Interactive Features:**
- Select Metric parameter switches between Revenue, Avg Room Rate, Avg Rating
- Top N Hotels slider controls number of hotels shown
- Action Filters — clicking any chart filters all others

---

### Dashboard 2 — Revenue Analysis

**Charts:**
- Waterfall Chart — Cumulative Revenue by Room Type
- Lollipop Chart — Revenue by Booking Source
- Revenue Map — Geographic Revenue with Drill Down
- Scatter Plot — Rating vs Revenue with Sets Highlighting

**Interactive Features:**
- Action Filters connecting all 4 charts
- Geographic Drill Down — Country → State → City
- Sets highlighting — High Performing Hotels in blue

---

### Dashboard 3 — Advanced Analysis

**Charts:**
- KPI Row — Quick performance snapshot
- Motion Chart — Animated Hotel Revenue Over Time
- Scatter Plot — Advanced Sets Analysis

**Interactive Features:**
- Motion chart animation with play button
- Show History trails for hotel performance paths
- Action Filters for hotel selection

---

## 🎨 Custom Visualizations Built

| Chart | How Built |
|-------|-----------|
| Donut Chart | Dual Axis with two Pie charts + white center |
| Lollipop Chart | Dual Axis with thin Bar + Circle marks |
| Waterfall Chart | Gantt Bar + Negative Revenue calculated field + Running Total |
| Motion Chart | Pages Shelf with Check In Date + Show History |

---

## 🧮 Calculated Fields Created

| Field Name | Formula | Purpose |
|------------|---------|---------|
| Clean Room Type | TRIM([Room_Type]) | Remove trailing spaces |
| Clean Total Amount | ABS([Total_Amount]) | Fix negative values |
| Revenue After Discount | [Total_Amount] - ([Total_Amount] * [Discount_Percent] / 100) | Actual revenue after discount |
| Stay Duration Check | DATEDIFF('day', [Check_In_Date], [Check_Out_Date]) | Validate stay lengths |
| Booking Status | IF ISNULL([Is_Cancelled]) THEN "Active" ELSEIF [Is_Cancelled] = "Yes" THEN "Cancelled" ELSE "Active" END | Clean cancellation status |
| Valid Rating | IF [Rating] >= 1 AND [Rating] <= 5 THEN [Rating] ELSE NULL END | Exclude invalid ratings |
| Cancellation Rate | SUM(IF [Booking Status] = "Cancelled" THEN 1 ELSE 0 END) / COUNT([Booking_ID]) * 100 | Cancellation percentage |
| Selected Metric | CASE [Select Metric] WHEN "Revenue" THEN SUM([Revenue After Discount]) WHEN "Avg Room Rate" THEN AVG([Room_Rate_Per_Night]) WHEN "Average Rating" THEN AVG([Valid Rating]) END | Dynamic metric switching |

---

## 💡 Key Business Insights

- **Suite room type** generates highest revenue despite fewer bookings due to premium pricing
- **Online booking channel** contributes the largest revenue share
- **India** generates maximum revenue with 10 hotels in operation
- **Cancellation rate** of 11.70% indicates room for improvement in booking retention
- **Average guest rating** of 3.00 suggests moderate satisfaction — opportunity for service improvement
- **Booking trends** show consistent monthly patterns with forecast indicating stable future demand

---

## 🚀 How to View

**Option 1 — Tableau Public (Recommended):**
Click the live dashboard link above to interact with all 3 dashboards directly in your browser.

**Option 2 — Tableau Desktop/Public App:**
1. Download the .twbx file from this repository
2. Open Tableau Public or Tableau Desktop
3. Open the .twbx file
4. All 3 dashboards will load with full interactivity

---

## 📁 Repository Structure

```
Hotel-Analytics-Dashboard/
│
├── README.md                    ← Project documentation
├── Hotel_Database.xlsx          ← Raw dataset (5 tables)
├── Tableau Project.twbx         ← Tableau packaged workbook
├── Dashboard1.png               ← Bookings & Overview screenshot
├── Dashboard2.png               ← Revenue Analysis screenshot
└── Dashboard3.png               ← Advanced Analysis screenshot
```

---

## 👨‍💻 Author

**Deepanshu Bardiya**
- GitHub: [@deepanshu2003123](https://github.com/deepanshu2003123)
- Tableau Public: [View Profile](https://public.tableau.com/app/profile/deepanshu.bardiya)

---

## 📝 Course

This project was built as part of a **Data Analysis course** covering:
- Business Intelligence concepts
- Data cleaning and transformation
- Tableau fundamentals to advanced
- Dashboard design and best practices

---

*Built with ❤️ using Tableau Public*
