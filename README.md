# ✈️ Commercial Aircraft Market Analytics

An interactive, multi-page **Microsoft Power BI** business intelligence dashboard analyzing global commercial aircraft **orders, deliveries, unfilled backlogs, and orders-to-deliveries ratios** across six major manufacturers and three market segments.

---

## 📌 Project Overview

Built with a custom aviation interface, this report is designed to function like an interactive web application. It combines single-click navigation, dynamic Year and Aircraft Model slicers, custom fleet lineups, and model-level deep dives to turn complex aviation market data into clear executive insights.

| Attribute | Details |
| :--- | :--- |
| **Domain** | Commercial Aviation & Fleet Market Intelligence |
| **Manufacturers Covered** | Airbus, Boeing, COMAC, Embraer, ATR, De Havilland |
| **Market Segments** | Large Passenger Jets, Short-Haul Regional Planes, Regional Turboprops |
| **Core KPIs** | Total Aircraft Ordered, Total Aircraft Delivered, Current Unfilled Backlog, Orders vs. Deliveries Ratio |
| **Primary Tool** | Microsoft Power BI Desktop & Service |

---

## 🖼️ Dashboard Walkthrough

### 1. Landing Page — Global Commercial Aircraft Market Intelligence
*Hangar-themed navigation hub providing single-click access to all three market segments.*
![Landing Page](screenshots/01_landing.png)

### 2. Large Passenger Jets — Overview
*Executive summary comparing flagship manufacturers (Airbus, Boeing, COMAC) with dynamic Year slicing and KPI tracking.*
![Large Passenger Jets Overview](screenshots/02_Large_passenger_jets_overview.png)

### 3. Manufacturer Fleet View (Boeing)
*Dedicated brand view featuring custom fleet lineups, annual order/delivery trends, and direct model selection.*
![Boeing Fleet View](screenshots/03_boeing.png)

### 4. Model-Level Deep Dive
*Granular inspection of Top Customers by Orders, Annual Order & Delivery Trends, and Regional Order & Delivery Distributions.*
![Model Deep Dive](screenshots/04_model_deep_dive.png)

### 5. Short-Haul Regional Planes — Overview
*Comparative market overview covering regional jet performance and manufacturer breakdowns.*
![Short-Haul Regional Planes Overview](screenshots/05_Short_haul_regional_planes_overview.png)

### 6. Regional Turboprops — Overview
*Segment analysis highlighting orders, deliveries, and backlogs across turboprop manufacturers.*
![Regional Turboprops Overview](screenshots/06_Regional_turboprops_overview.png)

---

## ✨ Key Features

- **Single-Click App Navigation:** Custom logo buttons, back arrows, and category cards built for seamless browsing in Power BI Service Full Screen mode.
- **Dynamic Filtering & Slicers:** Filter KPIs, bar charts, and trend visuals in real time by **Year** and **Aircraft Model**.
- **Multi-Level Drilldown Flow:** Structured progression from **Market Segment → Manufacturer → Specific Aircraft Model**.
- **Executive UI/UX:** Consistent `#0A2540` navy theme, high-contrast orange/blue data accents, and custom aircraft fleet visuals for immediate visual clarity.

---

## 🛠️ Tools & Skills Demonstrated

- **Microsoft Power BI Desktop & Service:** Data Modeling, DAX Measures, Interactive Slicers, Bookmarks, Dynamic Navigation, Custom UI/UX Design
- **Business Intelligence:** KPI Tracking, Comparative Benchmarking, Trend & Regional Distribution Analysis
- **Version Control:** Git & GitHub

---

## 📂 Repository Structure

```text
Commercial-Aircraft-Market-Analytics/
├── Commercial_Aircraft_Market_Analytics.pbix   # Main Power BI Desktop file
├── README.md                                   # Project documentation
└── screenshots/                                # High-resolution dashboard previews
    ├── 01_landing.png
    ├── 02_Large_passenger_jets_overview.png
    ├── 03_boeing.png
    ├── 04_model_deep_dive.png
    ├── 05_Short_haul_regional_planes_overview.png
    └── 06_Regional_turboprops_overview.png
