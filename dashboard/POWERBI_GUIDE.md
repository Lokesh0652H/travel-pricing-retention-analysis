# 📊 Power BI Dashboard — Step-by-Step Guide

> **Project:** Hotel Booking Cancellation & Retention Analysis  
> **Data Files Location:** `dashboard/` folder  
> **Estimated Time:** 45–60 minutes

---

## 🛠️ Prerequisites

1. **Download Power BI Desktop** (Free):  
   👉 [https://powerbi.microsoft.com/desktop](https://powerbi.microsoft.com/desktop)
2. **CSV Files Ready** (already generated in `dashboard/` folder):
   - `powerbi_monthly_summary.csv` — Monthly bookings, cancellations, ADR by hotel
   - `powerbi_customer_segments.csv` — Customer type breakdown
   - `powerbi_country_stats.csv` — Country-wise stats
   - `powerbi_market_segments.csv` — Market segment analysis
   - `powerbi_lead_time_buckets.csv` — Lead time distribution
   - `powerbi_deposit_type.csv` — Deposit type impact
   - `powerbi_day_of_week.csv` — Day of week patterns
   - `powerbi_model_performance.csv` — ML model comparison

---

## 📥 Step 1: Load Data into Power BI

1. Open **Power BI Desktop**
2. Click **Home → Get Data → Text/CSV**
3. Navigate to `project-2/dashboard/` folder
4. Load **each CSV file** one by one:
   - Select file → Click **Load** (not Transform)
   - Repeat for all 8 CSV files
5. After loading, you'll see all 8 tables in the **Fields pane** (right side)

---

## 🎨 Step 2: Set Up the Dashboard Theme

1. Go to **View → Themes → Customize current theme**
2. Set these colors:
   | Element | Color Code |
   |---------|-----------|
   | Primary Blue | `#4361EE` |
   | Accent Orange | `#F7931A` |
   | Accent Green | `#2EC4B6` |
   | Background | `#F0F4F8` |
   | Card Background | `#FFFFFF` |
   | Dark Text | `#1A1D2E` |
   | Muted Text | `#9CA3AF` |

3. Set the **canvas background** to `#F0F4F8`
4. Change default font to **Segoe UI** (Power BI default, closest to Inter)

---

## 📐 Step 3: Create the Dashboard Layout

### Page Settings
- Right-click the canvas → **Canvas Settings**
- Set **Type:** Custom → **Width:** 1920, **Height:** 1080
- Background color: `#F0F4F8`

### Card Layout (matching reference image)
The dashboard has 3 rows:

```
┌──────────┬──────────┬──────────────┬────────────────┐
│ Booking  │ ADR      │ Cancel Rate  │ Key Metrics    │
│ Overview │ Trend    │ Breakdown    │ & Gauge        │
├──────────┴──────────┼──────────────┼────────────────┤
│ General Stats       │ Main         │ Calendar +     │
│ (Area Chart)        │ Schedule     │ Account        │
│                     │ (Bar Chart)  │ Metrics        │
├──────────┬──────────┼──────────────┼────────────────┤
│ Hotel    │ Lead     │ Market       │                │
│ Monthly  │ Time     │ Segment      │                │
└──────────┴──────────┴──────────────┘                │
```

---

## 📊 Step 4: Create Each Visual

### 4.1 — KPI Card: Booking Overview (Donut Chart)

1. Click empty space on canvas
2. From **Visualizations**, select **Donut Chart**
3. Drag from `powerbi_monthly_summary`:
   - **Legend:** `hotel`
   - **Values:** `total_bookings` (Sum)
4. Format:
   - Title: "Booking Overview"
   - Colors: City Hotel → `#4361EE`, Resort Hotel → `#F7931A`
   - Inner radius: 75%
   - Data labels → ON → Show percentage

### 4.2 — KPI Card: ADR Trend (Line Chart)

1. Select **Line Chart** visualization
2. Drag from `powerbi_monthly_summary`:
   - **X-axis:** `arrival_date_month`
   - **Y-axis:** `avg_adr` (Average)
   - **Legend:** `hotel`
3. Format:
   - Title: "Average Daily Rate Trend"
   - Line colors: City → `#4361EE`, Resort → `#F7931A`
   - Line width: 2.5px
   - Show markers: ON

### 4.3 — KPI Card: Cancellation Rate (Stacked Bar)

1. Select **Stacked Bar Chart**
2. Drag from `powerbi_monthly_summary`:
   - **Y-axis:** `hotel`
   - **X-axis:** `cancel_rate` (Average)
3. Add a **Card** visual next to it:
   - Value: `cancel_rate` from monthly summary → Average
   - Format: Large font, append "%" suffix
4. Title: "Cancellation Rate — 37.04%"

### 4.4 — KPI Card: Key Metrics (Cards)

Create 3 separate **Card** visuals:
1. **Total Bookings:** Sum of `total_bookings` → Display as "119K"
2. **Avg Lead Time:** Average of `avg_lead_time` → Display as "104 days"  
3. **Avg ADR:** Average of `avg_adr` → Format as currency "$101.79"

Add a **Gauge** visual:
- Value: Average `cancel_rate` = 37
- Min: 0, Max: 100
- Target: 25 (industry benchmark)
- Colors: Green (good) → Red (bad)

---

### 4.5 — General Stats (Area Chart — Large)

1. Select **Area Chart** visualization
2. Drag from `powerbi_monthly_summary`:
   - **X-axis:** `arrival_date_month`
   - **Y-axis:** `total_bookings` (Sum) AND `total_canceled` (Sum)
3. Format:
   - Title: "General Stats — Monthly Booking Trend"
   - Total Bookings color: `#4361EE` with 20% opacity fill
   - Cancellations color: `#F7931A` with 15% opacity fill
   - Line style: Smooth
   - Show data markers: ON

### 4.6 — Main Schedule (Grouped Bar Chart)

1. Select **Clustered Bar Chart**
2. Drag from `powerbi_monthly_summary`:
   - **X-axis:** `arrival_date_month` (filter to Jan–Jun only)
   - **Y-axis:** `avg_adr` (Average)
   - **Legend:** `hotel`
3. Format:
   - Title: "Main Schedule — ADR by Hotel"
   - City Hotel: `#4361EE`, Resort Hotel: `#F7931A`
   - Border radius: 6px (if supported)
   - Show data labels: ON

### 4.7 — Right Panel: Calendar + Account

1. Add a **Text Box** with today's date styled as a calendar
2. Add 3 **horizontal bar chart** visuals for Day/Week/Month metrics:
   - Use `powerbi_day_of_week` table
   - Show cancel rates as progress bars

---

### 4.8 — Bottom Row: Hotel Monthly (Bar Chart)

1. Select **Clustered Column Chart**
2. From `powerbi_monthly_summary`:
   - **X-axis:** `arrival_date_month` (filter Jan–Jun)
   - **Y-axis:** `total_bookings` (Sum)
   - **Legend:** `hotel`
3. Format: Both series in shades of blue (`#4361EE` at 75% and 35% opacity)
4. Title: "Account — Hotel Type"

### 4.9 — Bottom Row: Lead Time (Bar Chart)

1. Select **Clustered Column Chart**
2. From `powerbi_lead_time_buckets`:
   - **X-axis:** `lead_time_bucket`
   - **Y-axis:** `total_bookings` (Sum)
3. Format: All bars `#4361EE`
4. Title: "Account — Lead Time"
5. Add tooltip showing `cancel_rate`

### 4.10 — Bottom Row: Market Segment (Bar Chart)

1. Select **Clustered Column Chart**
2. From `powerbi_market_segments`:
   - **X-axis:** `market_segment`
   - **Y-axis:** `total_bookings` (Sum)
3. Format: All bars `#4361EE`
4. Title: "Account — Market Segment"

---

## 🎛️ Step 5: Add Slicers (Filters)

Add these **Slicer** visuals at the top:
1. **Hotel Type:** `hotel` field → Dropdown slicer
2. **Year:** `arrival_date_year` → Dropdown slicer
3. **Customer Type:** From `powerbi_customer_segments` → `customer_type`

This makes the entire dashboard interactive!

---

## 🔗 Step 6: Create a Second Page — Model Performance

1. Add a new page: "ML Model Comparison"
2. From `powerbi_model_performance`:

   **Clustered Bar Chart:**
   - X-axis: `Model`
   - Y-axis: `Accuracy`, `Precision`, `Recall`, `F1_Score`
   
   **Table Visual:**
   - All columns from model_performance table
   
   **Card Visuals:**
   - Best Accuracy: "86.57% (Gradient Boosting)"
   - Best ROC-AUC: "0.9428 (Gradient Boosting)"

---

## 💾 Step 7: Save & Export

1. **Save:** File → Save As → `Hotel_Analytics_Dashboard.pbix`
2. **Export to PDF:** File → Export → Export to PDF
3. **Publish (optional):** Home → Publish → Select workspace

---

## 📋 Quick Reference: Which CSV → Which Visual

| CSV File | Dashboard Section | Visual Type |
|----------|------------------|-------------|
| `powerbi_monthly_summary.csv` | Top KPIs, General Stats, Main Schedule, Hotel Monthly | Donut, Area, Bar, Cards |
| `powerbi_customer_segments.csv` | Right Panel, Slicers | Bar, Slicer |
| `powerbi_country_stats.csv` | Optional: Country Map | Map, Table |
| `powerbi_market_segments.csv` | Bottom: Market Segment | Column Chart |
| `powerbi_lead_time_buckets.csv` | Bottom: Lead Time | Column Chart |
| `powerbi_deposit_type.csv` | Cancellation Breakdown | Stacked Bar |
| `powerbi_day_of_week.csv` | Right Panel: Account | Horizontal Bars |
| `powerbi_model_performance.csv` | Page 2: ML Models | Bar, Table, Cards |

---

## 🎯 Pro Tips

1. **Conditional Formatting:** Right-click a column → Conditional Formatting → Color Scale to highlight high cancellation rates in red
2. **Bookmarks:** Use bookmarks to create "City Hotel" and "Resort Hotel" views
3. **Drill-through:** Enable drill-through on country/market segment for detailed analysis
4. **Custom Tooltips:** Create a tooltip page showing detailed stats on hover
5. **Mobile Layout:** View → Mobile Layout to create a phone-friendly version

---

*Generated for the Travel, Tourism & Hospitality Analytics Project*
