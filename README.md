# Length of Stay Optimization Dashboard

**Ignite2 – Project 09** | An interactive Power BI dashboard that analyzes hospital patient Length of Stay (LOS) across departments, admission types and time periods, to help hospital management plan beds and resources.

## Overview
Length of Stay is a key hospital performance metric. Longer stays tie up beds, raise costs and reduce capacity for new patients. This project builds a multi-page Power BI report that shows where and when LOS is higher than expected, so administrators can act on it.

## Dashboard Preview

### Executive Overview
![Executive Overview](Executive-Overview.png)

### Department-Wise LOS Analysis
![Department Analysis](department-analysis.png)

### Time-Series Trends
![Time-Series Trends](time-series-trends.png)

## Objectives
- Visualize LOS across departments, diagnosis, age group and time period
- Calculate key metrics with DAX: Average LOS (ALOS), LOS Variance, High LOS Cases, Readmission Rate % and a 3-month moving average of ALOS
- Identify departments and patient categories with consistently higher-than-average LOS
- Provide KPI indicators that flag when LOS exceeds set thresholds
- Support cross-filtering and drill-through for deeper exploration
- Show LOS and admission trends across months and quarters
- Turn the findings into recommendations for resource and capacity planning

## Dashboard Pages
| Page | What it shows |
|------|---------------|
| **Project Info** | Project title, objectives and learning outcomes |
| **Executive Overview** | KPI cards (Total Admissions, ALOS, High LOS Cases, Readmission Rate %), Year and Quarter slicers, monthly ALOS vs. admissions volume (2023–2024), and a department summary |
| **Department-Wise LOS Analysis** | ALOS by department, admissions by department and admission type, a matrix of ALOS, admissions and LOS variance, and a department slicer |
| **Time-Series Trends** | Admissions vs. ALOS with a 3-month moving average, admissions over time, and ALOS by year and quarter (ribbon chart) |
| **College Info** | College details |

## Data Model
- **Fact table:** `FactAdmissions` (admission records, including admission type)
- **Dimension tables:** `DimDepartment`, `DimDate`, `DimDiagnosis`, `DimPatient`
- **Measures table:** `__Measures` (Total Admissions, ALOS, High LOS Cases, Readmission Rate %, LOS Variance, ALOS 3M Moving Avg, LOS Status)

## Tools & Techniques
- **Power BI Desktop**: report design and interactive visuals
- **Power Query**: data import, cleaning and transformation
- **DAX**: measures, KPIs and time-series calculations
- **Visuals used:** KPI cards, line charts, clustered bar charts, combo charts, ribbon chart, matrix, slicers (including a custom Chiclet Slicer)

## Key Findings
- Cardiology has the highest ALOS (6.8 days); Dermatology has the lowest (2.1 days)
- Overall ALOS is 4.5 days, with a readmission rate of 8.2%
- ALOS increased from 2023 to 2024, peaking in March 2024
- Emergency admissions stay longer (5.9 days) than Elective ones (3.4 days)

## Recommendations
- Focus discharge-planning efforts on ICU and Neurology, which have the longest stays
- Review the 388 High LOS cases to find common causes of delays
- Prepare extra bed capacity for the peak months (June and August)
- Monitor the 10.33% readmission rate so that shorter stays don't lead to more readmissions

## Files in this Repository
- `Ignite2 - Project 09 - Length of Stay Optimization Dashboard.pbix`: the Power BI report (open with Power BI Desktop)

## How to Open
1. Download the `.pbix` file from this repository
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the page tabs and slicers to explore

## Author
**Dedeepya Bannela**
GitHub: [@dedeepyabannela](https://github.com/dedeepyabannela)
