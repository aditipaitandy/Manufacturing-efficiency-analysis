
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0B1628&height=220&section=header&text=Manufacturing%20Efficiency%20Analysis&fontSize=38&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn&desc=Production%20Intelligence%20%7C%20Factory%20Benchmarking%20%7C%202023-2024&descAlignY=60&descSize=15" width="100%" />

# MANUFACTURING EFFICIENCY ANALYSIS

### Turning Production Data into Operational Intelligence

An interactive Power BI project exploring manufacturing efficiency, factory performance, production trends and operational improvement opportunities.

<br/>

[![Power BI](https://img.shields.io/badge/POWER%20BI-Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Calculations-2471A3?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/POWER%20QUERY-Data%20Transformation-287A73?style=for-the-badge)](https://learn.microsoft.com/en-us/power-query/)
![Pages](https://img.shields.io/badge/REPORT%20PAGES-5-526D82?style=for-the-badge)
![Status](https://img.shields.io/badge/PROJECT-COMPLETE-347A65?style=for-the-badge)

<br/>

[Overview](#-project-overview) · [Insights](#-key-business-insights) · [Report Pages](#-report-pages) · [Technical Details](#-technical-implementation) · [About Me](#-about-me)

</div>

---

## 📌 Project Overview

Manufacturing performance is not determined by production volume alone. Understanding efficiency, defects, downtime and factory-level variations is essential for identifying operational bottlenecks.

This project analyzes **1,000 production runs across five factories and five product categories**, using Power BI to transform manufacturing data into an interactive performance-monitoring and decision-support dashboard.

**Project Objectives**

- Evaluate production efficiency and quality performance.
- Benchmark operational performance across factories.
- Identify production trends, peaks and declines.
- Investigate downtime and potential improvement opportunities.
- Translate analytical findings into actionable business recommendations.

> **Project Philosophy:** Move beyond reporting numbers and identify where operational improvements can create measurable value.

## 📊 Executive Performance Snapshot

| Performance Indicator | Result |
|:---|---:|
| Total Production | **2.71M units** |
| Overall Efficiency | **99.09%** |
| Defect Rate | **0.91%** |
| Downtime Indicator | **18.31%** |
| Factories Analyzed | **5** |
| Production Runs | **1,000** |
| Analysis Period | **2023–2024** |

## ❓ Business Questions

1. What are the overall efficiency, defect rate and downtime indicators?
2. Which factory performs best in terms of efficiency?
3. Which factory records the highest downtime?
4. How do efficiency and defects vary across factories and product categories?
5. What contributed to the production surge in July 2024 and the decline in November 2024?

## 🔍 Key Business Insights

### 01. Consistently High Manufacturing Efficiency

Factory efficiency ranges from **99.05% to 99.14%**, representing a difference of only 0.09 percentage points.

F001 ranks first, but the difference between factories is marginal.

**Business takeaway:** Management should investigate operational factors beyond efficiency rankings when identifying improvement opportunities.

### 02. Downtime Is an Important Improvement Opportunity

F002 records the highest downtime indicator at **18.84%**, while F003 records the lowest at **17.41%**.

Reducing F002 downtime towards the network average could potentially recover approximately **3,947 units**, based on the project's recovery calculation.

**Business takeaway:** F002 deserves attention for downtime-reduction initiatives.

### 03. Quality Performance Requires Attention

F003 has the highest defect rate at **0.95%**, despite recording the lowest downtime.

This creates an opportunity to investigate whether production processes, machine settings or quality-control practices differ across factories.

### 04. July 2024 Production Surge

Production increased by **97.73%** between June and July 2024, reaching a monthly peak of **168,237 units**.

Key contributors:

- F002 recorded the largest factory-level increase: **+30,639 units**.
- Gadget recorded the largest product-level increase: **+31,728 units**.
- F002 × Widget was the largest individual contributor: **+15,862 units**.

### 05. November 2024 Production Decline

Production declined by **36.93%** compared with the previous month.

Key contributors:

- F005 recorded the largest factory-level decline: **−22,940 units**.
- Gadget recorded the largest product-level decline: **−20,132 units**.
- F003 × Gadget was the largest individual decline: **−12,620 units**.

**Management recommendation:** Investigate factory-level capacity, product demand and machine availability to understand the changes in production volume.

## 🏭 Factory Performance Scorecard

| Rank | Factory | Efficiency | Defect Rate | Downtime | Total Units |
|:---:|:---:|---:|---:|---:|---:|
| 🥇 1 | F001 | 99.14% | 0.86% | 17.85% | 547,157 |
| 🥈 2 | F004 | 99.13% | 0.87% | 18.70% | 507,588 |
| 🥉 3 | F005 | 99.08% | 0.92% | 18.69% | 530,148 |
| 4 | F002 | 99.06% | 0.94% | 18.84% | 601,924 |
| 5 | F003 | 99.05% | 0.95% | 17.41% | 525,082 |

**Key observation:** F002 produces the highest volume but also records the highest downtime indicator. F001 demonstrates the strongest efficiency and quality performance.

## 🗂️ Report Pages

The Power BI report contains five interconnected analytical pages.

| Report Page | Description |
|---|---|
| 🏠 **Home Dashboard** | Executive KPIs, factory benchmarking, production trends, factory-product matrix and business takeaways. |
| 🔎 **Factory Details** | Interactive drill-through analysis of factory-level efficiency, defects and production trends. |
| 💬 **Factory Tooltip** | Contextual performance snapshot displayed when hovering over factory visuals. |
| 📅 **Monthly Production Analysis** | Monthly production movements, growth, production peaks and major declines. |
| 🧭 **Production Drilldown** | Factory-product contribution analysis and identification of the biggest production movers. |

### Interactive Features

- Dynamic report slicers.
- Factory-level drill-through navigation.
- Custom report-page tooltips.
- Reset-filter bookmark.
- Interactive factory and product comparisons.
- Dynamic DAX-based insights.

## 🛠️ Technical Implementation

| Layer | Technology | Application |
|---|---|---|
| Data Source | CSV | Manufacturing production records |
| Data Transformation | Power Query | Data cleaning and preparation |
| Data Modelling | Power BI | Analytical data structure |
| Calculations | DAX | KPIs, rankings and time intelligence |
| Visualization | Power BI Desktop | Interactive dashboards |
| Navigation | Bookmarks & Drill-through | Interactive report experience |

### DAX Concepts Applied

- `SUMX()` – Row-level calculations.
- `DIVIDE()` – Safe ratio calculations.
- `RANKX()` – Factory performance ranking.
- `CALCULATE()` – Context-based calculations.
- `PREVIOUSMONTH()` – Previous-month comparisons.
- Dynamic text measures – Context-aware business insights.

<details>
<summary><strong>📐 View Sample DAX Measures</strong></summary>

```dax
Total Units =
SUM(Production[UnitsProduced])

Total Defects =
SUM(Production[DefectiveUnits])

Good Units =
SUMX(
    Production,
    Production[UnitsProduced] -
    Production[DefectiveUnits]
)

Efficiency % =
DIVIDE(
    [Good Units],
    [Total Units]
)

Defect Rate =
DIVIDE(
    [Total Defects],
    [Total Units]
)

Efficiency Rank =
RANKX(
    ALL(Production[FactoryID]),
    [Efficiency %],
    ,
    DESC
)

Previous Month Units =
CALCULATE(
    [Total Units],
    PREVIOUSMONTH('DateTable'[Date])
)

MoM Growth % =
DIVIDE(
    [Total Units] - [Previous Month Units],
    [Previous Month Units]
)
```

**Metric Definitions**

- **Efficiency:** Good Units ÷ Total Units × 100.
- **Defect Rate:** Total Defects ÷ Total Units × 100.
- **Downtime:** Use the exact calculation implemented in the report.

*Note: The source dataset does not contain scheduled-hours data. The downtime calculation should therefore be interpreted according to the actual measure implemented in the PBIX file.*

</details>

## 📁 Repository Structure

```text
manufacturing-efficiency-analysis/
│
├── data/
│   └── Manufacturing_Data.csv
│
├── report/
│   └── Manufacturing_Efficiency_Analysis.pbix
│
└── README.md
```

## 📈 Dataset Information

**Dataset:** `Manufacturing_Data.csv`

| Attribute | Description |
|---|---|
| Records | 1,000 production runs |
| Factories | F001–F005 |
| Product Categories | Component, Gadget, Machine, Tool, Widget |
| Date Range | January 2023 – December 2024 |
| Missing Values | 0 |
| Duplicate Records | 0 |

**Important Fields**

- `FactoryID`
- `Product`
- `ProductionDate`
- `UnitsProduced`
- `DefectiveUnits`
- `DowntimeHours`

## 🚀 How to Run the Project

**Prerequisite:** Power BI Desktop.

Clone the repository:

```bash
git clone https://github.com/aditipaitandy/manufacturing-efficiency-analysis.git
```

1. Open the cloned repository.
2. Navigate to the `report` folder.
3. Open `Manufacturing_Efficiency_Analysis.pbix` using Power BI Desktop.
4. If required, update the CSV source path through Data Source Settings.
5. Refresh the dataset.
6. Explore the dashboard using slicers, tooltips and drill-through navigation.

## ⚠️ Limitations & Future Improvements

**Current Limitations**

- Factory efficiency differences are relatively small, so rankings should be interpreted carefully.
- Shift-level and machine-level information is unavailable.
- The possible speed-versus-quality relationship requires further investigation.
- Production trends alone cannot establish the causes of monthly changes.

**Future Roadmap**

- [ ] Introduce production cost and cost-per-unit analysis.
- [ ] Separate planned and unplanned downtime.
- [ ] Add machine-level performance monitoring.
- [ ] Develop production forecasting.
- [ ] Introduce predictive quality analytics.

---

## 👩‍💻 About Me

<div align="center">

### Aditi Paitandy

**Aspiring Data Analyst | Power BI Developer | MCA – Data Science**

MCA in Data Science  
Alliance University, Bengaluru

I enjoy working with data, building analytical dashboards and transforming complex datasets into meaningful business insights.

**Technical Skills**

`SQL` `Python` `Power BI` `DAX` `Excel` `Power Query` `Pandas` `MySQL` `BigQuery` `LangChain`

**Areas of Interest**

Business Intelligence · Data Analytics · Product Analytics · Generative AI

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-aditipaitandy-181717?style=for-the-badge&logo=github)](https://github.com/aditipaitandy)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/your-profile)

<br/>

*Building practical projects. Learning continuously. Making data useful.*

</div>

---

<div align="center">

**Thank you for exploring this project!**

If you found this project useful, consider giving the repository a ⭐.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0B1628&height=100&section=footer" width="100%" />

</div>
