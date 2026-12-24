# 📊 Business Intelligence Analytics Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📌 Project Overview

This repository contains an interactive **Power BI Analytics Dashboard** built to transform raw business data into clear, actionable insights. The report is structured across **1 Home Page** and **5 dedicated Analytical Pages**, featuring a clean modern layout, consistent navigation, dynamic filters, and accurate KPI calculations.

> **Note:** Replace the screenshot paths in the `screenshots/` folder with your actual dashboard images to display them automatically on GitHub.

---

## 🎯 Key Objectives

- Deliver a unified executive view of core business metrics and performance trends.
- Provide intuitive page-to-page navigation starting from a centralized **Home Page**.
- Maintain **100% data accuracy** with clean Power Query transformations and validated DAX measures.
- Enable interactive exploration through slicers, cross-filtering, drill-throughs, and tooltips.

---

## 📸 Dashboard Preview (Home Page + 5 Report Pages)

### 🏠 Home Page (Navigation & Overview)
Central landing page with quick navigation buttons to all 5 analytical pages, report summary, and key highlights.

<img width="1383" height="777" alt="image" src="https://github.com/user-attachments/assets/3372b56c-a5a3-45a5-b453-68b3a22d498c" />


---

### 📄 Page 1: Executive Summary
High-level KPI cards, overall performance snapshot, and key trend indicators for quick decision-making.
<img width="1371" height="783" alt="image" src="https://github.com/user-attachments/assets/9ce5bc0a-8d38-40ce-b319-29d4b58f1f90" />

---

### 📄 Page 2: Sales & Revenue Analysis
Detailed breakdown of revenue growth, monthly/quarterly trends, and period-over-period comparisons.

<img width="1367" height="778" alt="image" src="https://github.com/user-attachments/assets/322b8e3d-a11a-4bc4-9ae2-42c65d25f6f4" />


---

### 📄 Page 3: Category & Product Performance
Comparison of top-performing and underperforming categories/products using sorted visuals and contribution analysis.

<img width="1386" height="783" alt="image" src="https://github.com/user-attachments/assets/e1fe9029-195e-49fc-86bf-93cd6b26d0da" />


---

### 📄 Page 4: Regional / Customer Insights
Geographic and segment-level analysis highlighting customer behavior, distribution, and high-value segments.

<img width="1370" height="781" alt="image" src="https://github.com/user-attachments/assets/f9bdac89-a67a-47b6-bbb1-0fdc8efef9e8" />


---

### 📄 Page 5: Detailed Explorer & Data Table
Granular matrix/table view with multi-level filters and drill-down capabilities for deep-dive auditing.

<img width="1379" height="770" alt="image" src="https://github.com/user-attachments/assets/f3b00fbd-02d7-4c06-abbb-4e874ae2e0d8" />


---

## 📊 Key Metrics & KPIs

| Metric / KPI | Description | Purpose |
| :--- | :--- | :--- |
| **Total Revenue / Value** | Sum of primary business value across selected filters | Measures overall scale |
| **Growth Rate (%)** | Period-over-period percentage change | Tracks momentum & trend |
| **Average Order / Unit Value** | Mean value per transaction or unit | Monitors efficiency |
| **Category Share (%)** | Contribution of each category to the total | Identifies top drivers |
| **Top Performers** | Highest-ranking products, regions, or segments | Guides resource focus |

---


## video
[![Play Video](https://img.shields.io/badge/▶%20Play-Video-success?style=for-the-badge)](https://drive.google.com/file/d/1DLl20xGPpQ72SVOb-ehCRyiAsJEVnF0y/view?usp=sharing)

## 🛠️ Data Workflow & Architecture

```text
Raw Data Source (CSV / Excel / Database)
        │
        ▼
Power Query (ETL)
  • Data Cleaning & Null Handling
  • Data Type Standardization
  • Transformation & Applied Steps Validation
        │
        ▼
Data Model (Star Schema)
  • Fact Table & Dimension Tables
  • One-to-Many Relationships
  • Dedicated Date Table
        │
        ▼
DAX Measures & Calculations
  • Core KPIs, Time Intelligence, Rankings & Ratios
        │
        ▼
Power BI Report (1 Home Page + 5 Analytical Pages)
