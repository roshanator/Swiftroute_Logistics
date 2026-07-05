# 🚚 SwiftRoute Logistics — Power BI Dashboard

> A comprehensive **4-dashboard Power BI report** built to monitor and analyze end-to-end logistics operations for **SwiftRoute** — a Texas-based last-mile delivery network operating across 6 regional hubs. The report tracks **27,979 delivery orders** spanning **January 2023 to December 2024**, giving operations managers a 360° view of delivery efficiency, driver workforce, fleet condition, and hub throughput — all in one place.

---

## 📋 Table of Contents

- [Dashboard Preview](#-dashboard-preview)
- [Dashboards Overview](#-dashboards-overview)
- [Data Model](#️-data-model)
- [Key Metrics at a Glance](#-key-metrics-at-a-glance)
- [Dashboard Highlights](#-dashboard-highlights)
- [Tools & Tech](#️-tools--tech)
- [File Structure](#-file-structure)
- [How to Use](#-how-to-use)
- [Author](#-author)

---

## 🖼️ Dashboard Preview

### 🏠 1 · SwiftRoute Logistics — Main Dashboard
![Main Dashboard](screenshots/01_main_dashboard.png)
> Central overview with KPI cards (Total Orders, On-Time Rate, CSAT%, Avg Delivery Time) and mini previews of all 3 sub-dashboards — Hubs, Drivers, and Vehicles.

---

### 🧑‍✈️ 2 · Drivers Overview
![Drivers Overview](screenshots/02_drivers_overview.png)
> Driver-level performance analysis — Experience vs Ratings scatter plot, delay rankings, and individual driver profile with monthly delivery trend.

---

### 🏭 3 · Hubs Overview
![Hubs Overview](screenshots/03_hubs_overview.png)
> Hub capacity vs orders processed comparison, hub performance rankings, and day-wise processing time heatmap across all 6 Texas hubs.

---

### 🚛 4 · Vehicles Overview
![Vehicles Overview](screenshots/04_vehicles_overview.png)
> Fleet health dashboard — Vehicle Status donut chart, Vehicle Age vs Breakdown scatter, orders by vehicle model, and breakdown by vehicle type.

---

## 📊 Dashboards Overview

| # | Dashboard | Focus Area |
|---|-----------|------------|
| 1 | 🏠 **Main Dashboard** | Top-level KPIs — Total Orders, On-Time Rate, CSAT%, Avg Delivery Time with MoM comparison |
| 2 | 🧑‍✈️ **Drivers Overview** | Driver performance ratings, experience levels, delay rankings, individual driver profile |
| 3 | 🏭 **Hubs Overview** | Hub capacity utilization, performance rankings, day-wise processing time heatmap |
| 4 | 🚛 **Vehicles Overview** | Vehicle health status, age vs breakdown analysis, orders by model and type |

---

## 🗂️ Data Model

The report follows a **star schema** with `Orders` as the central fact table and 4 dimension tables connected via relationships.

### 📌 Tables

| Table | Key Columns | Description |
|-------|-------------|-------------|
| `Orders` | Order ID, Order Date, Actual Delivery Date, Driver ID, Hub Name, Vehicle Name, Is Delayed, Is On Time, Order Status, Customer Satisfaction Score, Delivery Time Hours | Core fact table — **27,979 records** covering all deliveries |
| `Drivers` | Driver ID, Driver Name, Employment Type, Hire Date, Experience Years, Performance Rating | Workforce data for **55 drivers** across Texas |
| `Vehicles` | Vehicle ID, Vehicle Code, Vehicle Model, Vehicle Status, Breakdown Count, Maintenance Count Alert, Vehicle Age | Fleet data for **45 vehicles** (Vans, Trucks, Pickups, Box Trucks) |
| `Hubs` | Hub ID, Hub Name, Hub Capacity | Info on **6 regional hubs** and their max handling capacity |
| `Date` | Date, Year, Month, Month Number, Day, Day Number | Standard date dimension covering **2023–2024** for time-based filtering |

### 🔗 Relationships

```
Orders ──► Drivers    (via Driver ID)
Orders ──► Vehicles   (via Vehicle Name / Code)
Orders ──► Hubs       (via Hub Name)
Orders ──► Date       (via Order Date)
```

All relationships are **Many-to-One** from `Orders` to each dimension table.

---

## 📈 Key Metrics at a Glance

| Metric | Value |
|--------|-------|
| 📦 Total Orders | **27,979** |
| ✅ On-Time Delivery Rate | **78.9%** |
| ⚠️ Delay Rate | **21.1%** |
| ⭐ Avg CSAT Score | **4.17 / 5** |
| ⏱️ Avg Delivery Time | **35.8 hours** |
| 🟢 Orders Delivered | **27,727** |
| 🔴 Orders Cancelled | **252** |
| 🧑‍✈️ Total Drivers | **55** |
| 🚛 Total Vehicles | **45** |
| 🏭 Distribution Hubs | **6** |

---

## 🔍 Dashboard Highlights

---

### 🏠 1 · Main Dashboard

The **entry point** of the report — gives a bird's-eye view of SwiftRoute's overall performance with real-time KPI cards and month-over-month comparisons.

**What it shows:**
- 📊 **4 KPI Cards** at the top — each showing current value + previous month (PM) comparison:
  - 📦 Total Orders
  - ✅ On Time Delivery Rate
  - ⭐ CSAT %
  - ⏱️ Average Delivery Time (Hrs)
- 🔗 **Quick-navigate cards** for Hubs, Drivers, and Vehicles — click the `➤` arrow to jump directly to that dashboard
- 📉 **Mini chart previews** embedded within each section card for at-a-glance trends
- 🎛️ **Year & Month slicers** to filter the entire report by time period

---

### 🧑‍✈️ 2 · Drivers Overview

Focuses on the **human side of logistics** — understanding the 55-driver workforce, their performance, and who is contributing most to delays.

**What it shows:**
- 🔵 **Experience vs Ratings** bubble scatter chart — plots each driver's years of experience against performance rating; bubble size = delivery volume
- 📉 **Drivers with Most Delays** — ranked bar chart showing delay % per driver (top delayed: Mary Rodriguez 45.5%, Michael Williams 43.8%)
- 👤 **Individual Driver Profile Card** — select any driver from dropdown to see:
  - 📛 Name, 📅 Hire Date, 🏅 Years of Experience
  - ⭐ Star rating (visual)
  - 📦 Monthly delivery count for selected month
- 📈 **Monthly On-Time Delivery Rate trend** — line chart showing selected driver's performance across all 12 months
- 👥 **Employment type breakdown** across 55 drivers:

  | Type | Count | Avg Rating | Avg Experience |
  |------|-------|------------|----------------|
  | Full-time | 47 | 3.56 / 5 | 4.3 years |
  | Part-time | 6 | 3.67 / 5 | 3.8 years |
  | Contract | 2 | 4.0 / 5 | 4.0 years |

---

### 🏭 3 · Hubs Overview

Tracks the **operational efficiency of all 6 Texas distribution hubs** — how well they handle order volumes relative to their capacity, and how fast they process shipments.

**What it shows:**
- 📊 **Orders Processed vs Hub Capacity** — dual bar chart comparing actual throughput vs max capacity per hub
- 🏆 **Hub Performance Ranking** — on-time delivery rate per hub:

  | Hub | On-Time Rate |
  |-----|-------------|
  | 🥇 Houston Hub | 83.4% |
  | 🥈 Dallas Main Hub | 82.9% |
  | 🥉 El Paso Hub | 82.7% |
  | Fort Worth Hub | 81.7% |
  | San Antonio Hub | 79.8% |
  | Austin Hub | 70.3% |

- 🗓️ **Day-wise Processing Time Heatmap** — shows avg hours taken per hub per day of the week (Mon–Sun); Austin Hub takes longest on Sundays (41 hrs)
- 🏭 **Hub capacity reference:**

  | Hub | Capacity |
  |-----|----------|
  | Houston Hub | 380 |
  | Dallas Main Hub | 250 |
  | Austin Hub | 220 |
  | San Antonio Hub | 200 |
  | Fort Worth Hub | 180 |
  | El Paso Hub | 150 |

---

### 🚛 4 · Vehicles Overview

Tracks the **health, workload, and reliability of all 45 vehicles** — from identifying breakdown-prone models to understanding how vehicle age impacts reliability.

**What it shows:**
- 🍩 **Vehicle Status Donut Chart** — 33 Active (73.33%) vs 12 in Maintenance (26.67%)
- 🔵 **Vehicle Age vs Breakdown** scatter chart — older vehicles show higher breakdown frequency; clear upward trend visible
- 📊 **Breakdown by Vehicle Model** — top breakdown models:
  - Freightliner M2: 153 breakdowns
  - Mercedes Sprinter: 92
  - Ford Transit: 68
- 📦 **Orders Delivered by Vehicle Model** — Mercedes Sprinter leads (229), followed by Freightliner M2 (208)
- 🔑 **Breakdown by Vehicle Code** — individual vehicle-level breakdown count (FT-010 highest at 28)
- 🍩 **Orders by Vehicle Type** donut:

  | Vehicle Type | Orders | Share |
  |---|---|---|
  | Van | 17,480 | 64.74% |
  | Truck | 6,531 | 22.91% |
  | Pickup | 2,837 | 8.01% |
  | Box Truck | 1,131 | 4.34% |

---

## 🛠️ Tools & Tech

| Component | Detail |
|-----------|--------|
| 📊 Visualization Tool | Microsoft Power BI Desktop |
| 🗄️ Data Source | Structured internal logistics dataset |
| 📅 Date Range | January 2023 – December 2024 |
| 🧮 DAX Measures | On-time rate, delay %, CSAT avg, hub utilization %, fleet health KPIs, driver performance scores, MoM % change |
| 🔗 Data Model | Star Schema — 1 Fact Table + 4 Dimension Tables |
| 🔢 Total Records | 27,979 orders |

---

## 📁 File Structure

```
Swiftroute-Logistics/
│
├── 📊 Swiftroute Logistics.pbix       ← Main Power BI report (all 4 dashboards)
├── 📄 README.md                        ← Project documentation (this file)
│
└── 📸 screenshots/
    ├── 01_main_dashboard.png           ← SwiftRoute Logistics Main Dashboard
    ├── 02_drivers_overview.png         ← Drivers Overview
    ├── 03_hubs_overview.png            ← Hubs Overview
    └── 04_vehicles_overview.png        ← Vehicles Overview
```

---

## 🚀 How to Use

1. **Open** `Swiftroute Logistics.pbix` in **Power BI Desktop** (free download from Microsoft)
2. **Start** on the Main Dashboard — get the overall KPI picture first
3. **Navigate** to individual dashboards using:
   - The `➤` arrow buttons on the Main Dashboard cards
   - Or the **page tabs** on the left sidebar (Drivers Overview, Hubs Overview, Vehicles Overview)
4. **Filter** using slicers on each page:
   - 📅 Year & Month
   - 🧑‍✈️ Driver Name (on Drivers page)
5. **Hover** over any chart for detailed tooltips
6. **Publish** to **Power BI Service** for online sharing and scheduled data refresh

---

## 👤 Author

**Roshan Kumar**
B.Tech Mechanical Engineering · MANIT Bhopal (NIT Bhopal)
📌 Data Analytics & Power BI Portfolio Project


