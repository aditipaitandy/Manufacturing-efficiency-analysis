<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=230&section=header&text=Manufacturing%20Efficiency%20Analysis&fontSize=40&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Production%20Intelligence%20%7C%20Factory%20Benchmarking%20%7C%202023-2024&descAlignY=58&descSize=18" width="100%" alt="header"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=900&color=4A9AE8&center=true&vCenter=true&width=700&lines=5+factories.+2.71M+units.+1%2C000+production+runs.;Yield+is+uniform.+Downtime+is+the+real+lever.;Insights+that+recommend%2C+not+just+describe." alt="Typing animation"/></a>

<br/>

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-4A9AE8?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-1F2F4A?style=for-the-badge)
![Pages](https://img.shields.io/badge/Report_Pages-5-82947E?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-2EA44F?style=for-the-badge)

**[Overview](#-project-overview) · [Findings](#-key-findings) · [Pages](#-report-pages) · [DAX](#-dax-measures) · [Run it](#-how-to-use)**

</div>

---

<div align="center">

| ⚙️ Efficiency | 📦 Total Units | ❌ Defect Rate | ⏱️ Downtime | 🏆 Top Factory |
|:---:|:---:|:---:|:---:|:---:|
| **99.09%** | **2.71M** | **0.91%** | **18.31%** | **F001** |

<img src="screenshots/01_home.png" alt="Home dashboard" width="95%"/>

</div>

---

## 📌 Project Overview

A manufacturer runs **five factories (F001–F005)** producing **five product lines** (Component, Gadget, Machine, Tool, Widget). This interactive Power BI report benchmarks them on efficiency, defect rate, downtime and monthly production, then closes every page with a takeaway leadership can act on.

> 💡 **Design goal:** a dashboard that *recommends*, not one that only describes.

## ❓ Business Questions

| # | Question |
|---|---|
| 1 | What is overall efficiency, defect rate and downtime %? |
| 2 | Which factory is most efficient, and is the gap meaningful? |
| 3 | Which factory loses the most time to downtime, and what is that worth in units? |
| 4 | How do efficiency and defects vary across factory × product? |
| 5 | What drove the mid-2024 surge and the November drop? |

## 📊 Key Findings

| | Insight |
|---|---|
| ⚙️ **Primary lever** | Efficiency is uniformly high (99.05%–99.14%, a 0.09-point spread), so F001's lead is marginal. **Downtime (18.31%) is the real operational driver.** |
| 🎯 **Opportunity** | Bringing F002 downtime (18.84%) down to the network average recovers **~3,947 units**. |
| 🔍 **Quality watchlist** | F003 has the highest defect rate (0.95%) with the lowest downtime (17.41%), which may indicate a speed-vs-quality trade-off worth investigating. |
| 📈 **Mid-2024 step-up** | Production roughly doubled Jun → Jul 2024 (peak **168,237 units**, **+97.73%**), stayed elevated, then fell **−36.93%** in Nov. |

**Downtime by factory**

```text
F002  ██████████████████▉  18.84%  ← highest
F004  ██████████████████▋  18.70%
F005  ██████████████████▋  18.69%
F001  █████████████████▊   17.85%
F003  █████████████████▍   17.41%  ← lowest
```

<details>
<summary><b>🏆 Factory Scorecard</b> (click to expand)</summary>

<br/>

| Rank | Factory | Efficiency | Defect Rate | Downtime | Total Units |
|:---:|:---:|:---:|:---:|:---:|---:|
| 🥇 1 | F001 | 99.14% | 0.86% | 17.85% | 547,157 |
| 🥈 2 | F004 | 99.13% | 0.87% | 18.70% | 507,588 |
| 🥉 3 | F005 | 99.08% | 0.92% | 18.69% | 530,148 |
| 4 | F002 | 99.06% | 0.94% | 18.84% | 601,924 |
| 5 | F003 | 99.05% | 0.95% | 17.41% | 525,082 |

</details>

<details>
<summary><b>🔬 Surge and decline breakdown</b> (click to expand)</summary>

<br/>

**July 2024: production surge**
- F002 led factory growth: **+30,639 units**
- Gadget led product growth: **+31,728 units**
- F002 × Widget was the largest single contributor: **+15,862 units**

**November 2024: production decline**
- F005 had the biggest factory drop: **−22,940 units**
- Gadget had the biggest product drop: **−20,132 units**
- F003 × Gadget was the largest individual decline: **−12,620 units**

</details>

## 🗂️ Report Pages

| Page | What it does |
|---|---|
| 🏠 **Home** | KPI cards, efficiency benchmark, downtime by factory, factory × product matrix, growth trend, scorecard, insight boxes |
| 🔎 **Factory Details** *(drill-through)* | Right-click a factory to see product-wise efficiency, defect rate and monthly trend |
| 💬 **Factory Tooltip** | Hover snapshot: units, defect rate, efficiency, downtime |
| 📅 **Monthly Production Analysis** | Peak, highest growth, largest decline, with factory and product comparisons |
| 🧭 **Production Drilldown** | Factory × product monthly contribution with biggest movers |

<table>
  <tr>
    <td align="center"><b>Factory Details</b><br/><img src="screenshots/02_factory_details.png" width="100%"/></td>
    <td align="center"><b>Monthly Analysis</b><br/><img src="screenshots/03_monthly_analysis.png" width="100%"/></td>
  </tr>
  <tr>
    <td align="center"><b>Factory Tooltip</b><br/><img src="screenshots/04_tooltip.png" width="60%"/></td>
    <td align="center"><b>Production Drilldown</b><br/><img src="screenshots/05_drilldown.png" width="100%"/></td>
  </tr>
</table>

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Modelling & visuals | Power BI Desktop: drill-through, tooltip pages, slicers, reset-filter bookmark |
| Data prep | Power Query |
| Calculations | DAX: `SUMX`, `DIVIDE`, `RANKX`, `PREVIOUSMONTH`, dynamic text measures |

## 🧮 DAX Measures

> ⚠️ Replace the column names below with the ones in your model before publishing.

<details>
<summary><b>Show measures</b></summary>

```DAX
-- Core KPIs
Total Units   = SUM ( Manufacturing[UnitsProduced] )
Total Defects = SUM ( Manufacturing[Defects] )
Defect Rate   = DIVIDE ( [Total Defects], [Total Units] )

-- Efficiency and downtime (use your exact definitions)
Efficiency %  = DIVIDE ( [Good Units], [Total Units] )
Downtime %    = DIVIDE ( SUM ( Manufacturing[DowntimeHours] ), SUM ( Manufacturing[ScheduledHours] ) )

-- Ranking
Efficiency Rank = RANKX ( ALL ( Manufacturing[FactoryID] ), [Efficiency %], , DESC )

-- Month-over-month
Prev Month Units = CALCULATE ( [Total Units], PREVIOUSMONTH ( 'Date'[Date] ) )
MoM Growth %     = DIVIDE ( [Total Units] - [Prev Month Units], [Prev Month Units] )
```

</details>

**Definitions**
- **Efficiency %:** _add one line explaining exactly how it is calculated._
- **Downtime %:** downtime hours ÷ scheduled hours
- **Defect Rate:** total defects ÷ total units

## 📁 Repository Structure

```text
manufacturing-efficiency-analysis/
├── 📂 data/
│   └── Manufacturing_Data.csv
├── 📂 report/
│   └── Manufacturing_Efficiency_Analysis.pbix
├── 📂 screenshots/
│   ├── 01_home.png
│   ├── 02_factory_details.png
│   ├── 03_monthly_analysis.png
│   ├── 04_tooltip.png
│   └── 05_drilldown.png
└── 📄 README.md
```

## 🚀 How to Use

```bash
git clone https://github.com/aditipaitandy/manufacturing-efficiency-analysis.git
```

1. Open `report/Manufacturing_Efficiency_Analysis.pbix` in **Power BI Desktop**.
2. If prompted, point the data source to `data/Manufacturing_Data.csv` (*Transform data → Data source settings*).
3. Use the **Year, Product, FactoryID and Scheduled Hours** slicers, or right-click a factory in the scorecard → **Drill through → Factory Details**.

## 📈 Dataset

- **File:** `Manufacturing_Data.csv`, 1,000 production runs
- **Scope:** 5 factories × 5 products, Jan 2023 – Dec 2024
- **Fields:** FactoryID, Product, date, units produced, defects, scheduled hours, downtime _(adjust to your columns)_

## ⚠️ Notes and Limitations

- Efficiency gaps between factories are tiny (0.09 points), so rankings are indicative, not conclusive.
- Monthly Analysis and Drilldown focus on the biggest surge/decline months (Jun, Jul, Oct, Nov 2024); use the slicers to explore others.
- The F003 speed-vs-quality point is a hypothesis; confirming it needs shift- or machine-level data.

## 🔮 Next Steps

- [ ] Add a cost-per-unit layer to put a monetary value on downtime
- [ ] Split downtime into planned vs unplanned
- [ ] Add production forecasting

---

<div align="center">

### 👩‍💻 Aditi Paitandy
MCA (Data Science) · Data Analyst

[![GitHub](https://img.shields.io/badge/GitHub-aditipaitandy-181717?style=for-the-badge&logo=github)](https://github.com/aditipaitandy)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/your-profile)

⭐ *If you found this useful, consider starring the repo.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer" width="100%" alt="footer wave"/>

</div>
