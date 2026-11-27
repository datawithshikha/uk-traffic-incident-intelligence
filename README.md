[Click here to Download Interactive Excel Dashboard] https://docs.google.com/spreadsheets/d/1I8MtUOEg9yqtMr03OhDuL8eOMOyapO02/edit?usp=sharing&ouid=107804346571660557287&rtpof=true&sd=true
# UK Road Accident Analysis (2021-2022)

## Project Overview
This project is an end-to-end Road Accident Data Analytics Dashboard built using real-world accident data to uncover critical insights related to casualties, accident severity, vehicle types, road conditions, and geographical trends.

The main objective of this project is to analyze accident patterns and build interactive dashboards that help stakeholders make data-driven decisions for improving road safety.

This project was developed using industry-standard analytics tools including SQL, MS Excel, Power BI, and Tableau.

## 🏬 1. Business Design & Strategic Context

### Why is this project critical?
Traffic accidents impose heavy financial and social costs on governments annually, impacting healthcare systems, infrastructure, and citizen safety. This project simulates an enterprise-level analytics solution developed for the **Ministry of Transport**. Instead of reviewing raw, disconnected accident logs, this framework aggregates complex data structures to shape actionable public safety policies.

### Core Business Objectives:
* **Identify High-Risk Correlators:** Isolate the exact environmental variables (weather, road types, lighting conditions) that amplify accident severity.
* **Temporal Patterns:** Map monthly and seasonal spikes to optimize emergency responder positioning and highway patrol schedules.
* **Data-Driven Policy Making:** Provide executive leadership with a single source of truth to justify infrastructure modernization budgets (e.g., street lighting, traffic calming measures).

---

## 🎯 2. KPI Architecture & Deep Insights

The analytics engine focuses on evaluating performance indicators across two primary timelines: **Current Year (CY)** vs. **Previous Year (PY)** to measure real-time safety trajectories.

| Metric | Business KPI Definition | Strategic Value / Actionable Insight |

| **Total Casualties** | Aggregated count of injuries/fatalities across CY vs PY. | Measures the macro-level impact of ongoing traffic safety mandates. |
| **Accident Count** | Total unique crash incidents recorded. | Distinguishes between high-volume minor crashes and low-volume mass-casualty events. |
| **Severity Segmentation** | Dynamic ratio of **Fatal**, **Serious**, and **Slight** accidents. | Crucial for trauma-center resource allocation and highway structural adjustments. |
| **Environmental Impacts** | Breakdown by Road Type, Weather, and Light Conditions. | Influences public works decisions (e.g., adding high-friction surfaces or active signage on high-risk roads). |

---

## 🛠 3. Tech Stack & Skills Mastery

To simulate a real-world corporate environment, this project explicitly avoids single-tool dependency. The business logic was meticulously built across three core visual analytics suites and verified at the database layer.

* **MS SQL Server (Data Governance):** Served as our core source of truth. Structured complex `CASE WHEN` conditioning, string transformations, and nested aggregations to extract baseline numbers.
* **Power BI Desktop (Enterprise DAX Modeling):** Modeled a robust star schema. Engineered custom **DAX** calculations for Time Intelligence, generated relational calendar tables, and deployed advanced conditional formatting alerts.
* **Tableau Desktop (Dynamic App Design):** Implemented Level of Detail (**LOD**) expressions to secure aggregate metrics against local interactive dashboard filters. Built parameter-driven visual states and sparklines.
* **Microsoft Excel (Executive Summary):** Crafted a quick-access dashboard optimized for C-suite presentations utilizing Pivot Tables, advanced lookup arrays, and interactive slicers.

---

## 🧼 4. Data Cleaning & Transformation Pipeline

Raw real-world data is inherently messy. Before any visualization was built, the data underwent a strict ETL process:

1. **Date Standardization:** Transformed inconsistent text strings into clean relational date values to properly map advanced Time-Intelligence functions.
2. **Handling Missing Profiles:** Missing or unrecorded weather/light classifications were explicitly grouped under `"Unknown/Other"` to safeguard metric distribution integrity.
3. **Data Type Correction:** Converted spatial metrics and numeric casualty values from raw text types to proper integers/decimals to optimize processing speeds.
4. **Cross-Checking Logic (Governance):** Created an internal verification step where dashboard KPIs were cross-verified against standalone SQL queries to confirm 0% variance between platforms.

---
## 📊 5. dashboard preview and interfaces

1.Power BI Analysis
  Our primary interactive dashboard traking key performance indicators (KPIs) and monthly trends.
! [power_bi_dashboard](power_bi_dashboard.png)

2.Tableau Map & visualizations
  Advanced geospatial analysis showing localized accident hotspots and filter view.
! [Tableau Dashboard](tableau_dashboard.png)
! [Tableau Map Tooltip](dashboard_map_tooltip_view.png)
! [Tableau fatal casualties](tableau_fatal_casualties_filter.png)

3. Excel Processing & Pivot Table
   Inital data preparation , year-on-year (YoY) metrics, andanalysis sheets.
! [Excel Dashboard](excel_dashboard.png)
! [Excel Data Processing](dashboard_map_tooltip_view.png)
! [Excel Analysis Sheet](excel_data_analysis_sheet.png)
! [Excel YoY Trends](excel_data_analysis_sheet.png)
 
## 📂 6. Repository Folder Structure

⊢ README.md
⊢ Road_Accident_Querirs.sql
⊢ UK_Road_Accident_Dashboard.twb
⊢ dashboard_map_tooltip_view.png
⊢ data_processing_pivot_view.png
⊢ excel_dashboard.png
⊢ excel_data_analysis_sheet.png
⊢ excel_yoy-casualty_trends.png
⊢ power_bi_dashboard.png
⊢ road_accident_dashboard.pbix
⊢ tableau_dashboard.png
⊢ tableau_fatal_casualties_filter.png

  ##  🤝  Connect with Me
If you have any questions, feedback, or want to discuss data analytics opportunities, feel free ti reach out!
** Linkdin:**[Shikha Bawra](www.linkedin.com/in/shikha-bawra-72b8793b0)
** Email :**[shikhabawra@gmail.com](shikhabawra@gmail.com)





  
