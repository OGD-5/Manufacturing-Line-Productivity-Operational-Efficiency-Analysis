# Manufacturing Line Productivity & Operational Efficiency Analysis

**Author:** Olabode Goodness Daniel (OGD Analytics)  
**Programme:** AnalystLab Africa Experience Lab Internship, Week 8 Capstone  
**Tools:** Python, Pandas, NumPy, Jupyter Notebook, Power BI, Power Query, DAX

## 1. Project Overview

This project analyses production efficiency, downtime causes, operator performance and product-level operational performance across a soda bottling production line.

The analysis covers **38 production batches across six production days (29 August – 3 September 2024)**, involving six products, four operators and 12 downtime factors.

Using Python, production records were cleaned, transformed and validated before being modelled into a star schema for Power BI.

The goal was to identify production bottlenecks, understand the causes of delays and recommend practical improvements.

## 2. Business Problem & Objectives

Production delays, equipment failures, operator-related errors and inventory shortages can reduce manufacturing efficiency and increase operational costs.

This project investigates where production time was lost, what contributed most to downtime and which areas require management attention.

**Key objectives:**
- Measure overall production efficiency.
- Identify major downtime contributors.
- Compare operator-related and non-operator-related downtime.
- Evaluate product-level downtime.
- Compare operator performance.
- Develop an interactive dashboard and actionable recommendations.

## 3. Dataset & Tools

**Dataset overview**

| Attribute | Details |
|---|---|
| Production period | 29 Aug – 3 Sep 2024 |
| Production batches | 38 |
| Products | 6 |
| Operators | 4 |
| Downtime factors | 12 |
| Downtime incidents | 61 |
| Actual production time | 3,858 minutes |
| Standard production time | 2,470 minutes |

**Tools and applications**

- **Python (Pandas, NumPy):** Data cleaning, transformation and validation.
- **Jupyter Notebook:** Analytical workflow.
- **Power Query:** Data preparation.
- **DAX:** KPI calculations.
- **Power BI:** Interactive dashboard development.
- **Star Schema:** Analytical data modelling.

## 4. Data Preparation & Methodology

The original Excel dataset was inspected, cleaned and transformed into structured production and downtime tables.

A data quality issue was identified in batch `422148`, where a production end time after midnight was incorrectly stored as a 1900 timestamp. The 24-hour crossover was corrected, giving an actual duration of 130 minutes against a standard of 98 minutes.

The cleaned data was organised into a star schema consisting of:

**Fact tables**
- `fact_production_batches`
- `fact_line_downtime`

**Dimension tables**
- `dim_products`
- `dim_downtime_factors`

The model supports analysis across production batches, products and downtime categories.

## 5. Dashboard Preview

An interactive Power BI dashboard was developed to explore production performance across four analytical areas.

**Page 1: Production Overview**

![Production Overview](03_Dashboard/screenshots/REPLACE_WITH_PAGE_1_FILENAME.png)

**Page 2: Downtime Analysis**

![Downtime Analysis](03_Dashboard/screenshots/REPLACE_WITH_PAGE_2_FILENAME.png)

**Page 3: Product Performance**

![Product Performance](03_Dashboard/screenshots/REPLACE_WITH_PAGE_3_FILENAME.png)

**Page 4: Operator Performance**

![Operator Performance](03_Dashboard/screenshots/REPLACE_WITH_PAGE_4_FILENAME.png)

*Replace the screenshot placeholders with the actual exported dashboard image filenames.*

## 6. Key Findings

### Overall Production Performance

| KPI | Result |
|---|---:|
| Actual production time | 3,858 minutes |
| Standard production time | 2,470 minutes |
| Excess production time | 1,388 minutes |
| Average excess per batch | 36.53 minutes |
| Production efficiency | 64.02% |
| Downtime incidents | 61 |
| Unexplained time variance | 0 minutes |

Production efficiency was calculated as:

`Standard Production Time / Actual Production Time × 100`

### Downtime Analysis

Operator-related errors accounted for **776 minutes (55.91%)** of downtime, while non-operator-related issues accounted for **612 minutes (44.09%)**.

The three largest downtime contributors were:

| Downtime Factor | Minutes | Share |
|---|---:|---:|
| Machine adjustment | 332 | 23.92% |
| Machine failure | 254 | 18.30% |
| Inventory shortage | 225 | 16.21% |
| **Combined** | **811** | **58.43%** |

The top five downtime factors accounted for 80.40% of total downtime.

### Product Performance

CO-600 recorded the highest downtime burden:

- Total downtime: 494 minutes.
- Share of total downtime: 35.59%.
- Operator-related downtime: 208 minutes.
- Non-operator-related downtime: 286 minutes.

### Operator Performance

| Operator | Batches | Avg. Excess per Batch | Efficiency |
|---|---:|---:|---:|
| Charlie | 11 | 34.91 min | 66.84% |
| Dee | 11 | 33.64 min | 64.08% |
| Dennis | 8 | 37.75 min | 63.17% |
| Mac | 8 | 41.50 min | 60.94% |

Charlie recorded the highest efficiency, while Mac recorded the lowest efficiency and highest average excess time per batch.

Operator comparisons should account for differences in batch volumes and product assignments.

## 7. Business Recommendations

1. **Standardise machine adjustments and batch changeovers:** Introduce SOP checklists, structured changeover procedures and operator coaching to reduce avoidable delays.

2. **Strengthen preventive maintenance:** Target machine failures, which accounted for 254 minutes across 11 incidents.

3. **Improve inventory verification:** Introduce pre-shift checks to prevent material shortages, which contributed 225 minutes of downtime.

4. **Improve coding and labelling controls:** Introduce pre-run verification procedures to reduce coding errors, labelling errors and label switches.

5. **Use operator benchmarking for coaching:** Investigate performance differences and identify training opportunities while accounting for product assignments and workload.

## 8. Repository Structure & Deliverables

```text
manufacturing-line-productivity-analytics/
│
├── 01_Data/
│   ├── Manufacturing Line Productivity.xlsx
│   ├── data_dictionary_mlp.csv
│   ├── fact_production_batches.csv
│   ├── fact_line_downtime.csv
│   ├── dim_products.csv
│   └── dim_downtime_factors.csv
│
├── 02_Scripts/
│   └── week8_manufacturing_productivity.ipynb
│
├── 03_Dashboard/
│   ├── Manufacturing_Line_Productivity_Dashboard.pbix
│   └── screenshots/
│
├── 04_Report/
│   └── Manufacturing_Line_Productivity_Executive_Report.pdf

```

**Project Deliverables**
- Cleaned and transformed datasets.
- Python analysis notebook.
- Power BI dashboard.
- Executive report.
- Structured production and downtime data tables.

---

**Project:** Manufacturing Line Productivity & Operational Efficiency Analysis  
**Author:** Olabode Goodness Daniel (OGD Analytics)  
**Programme:** AnalystLab Africa Experience Lab Internship, Week 8 Capstone – Track A: Data Analytics

*Note: This analysis covers six production days and is based on the supplied production records. Operator comparisons are observational and should not be treated as standalone measures of individual performance.*
