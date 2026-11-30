
# 🚦 Road Accident Analysis | Power BI Dashboard

## 📌 Project Overview

This project analyzes UK road accident data for 2021 and 2022 using Microsoft Power BI. The dashboard provides insights into road accident casualties, accident trends, vehicle types, road conditions, geographic distribution, and casualty severity.

The objective is to identify patterns in road accidents and transform raw data into meaningful insights through interactive visualizations.

---

## 📸 Dashboard Preview

![Road Accident Analysis Dashboard](images/road_accident_dashboard.png)

---

## 🎯 Project Objectives

- Analyze year-over-year changes in road casualties and accidents.
- Identify the most affected vehicle types.
- Analyze casualties by road type and road conditions.
- Compare casualties in urban and rural areas.
- Analyze casualties by light and weather conditions.
- Explore accident distribution geographically.
- Build an interactive Power BI dashboard.

---

## 📊 Key Performance Indicators (KPIs)

| KPI | 2022 Value | YoY Change |
|---|---:|---:|
| Total Casualties | 195.7K | -11.9% |
| Total Accidents | 144.4K | -11.7% |
| Fatal Casualties | 2.9K | -33.3% |
| Serious Casualties | 27.0K | -16.2% |
| Slight Casualties | 165.8K | -10.6% |

---

## 📈 Key Insights & Visualizations

### 1. Year-over-Year Casualty Trend

- Total casualties decreased by 11.9% in 2022 compared with 2021.
- Total accidents declined by 11.7%.
- Fatal casualties decreased by 33.3%.

```mermaid
xychart-beta
    title "Total Casualties: 2021 vs 2022"
    x-axis ["2021", "2022"]
    y-axis "Casualties" 0 --> 250000
    bar [222146, 195737]
```

### 2. Casualties by Vehicle Type

- Cars accounted for approximately 77.6% of total casualties.
- Vans, motorcycles and buses contributed smaller proportions.
- Cars represented the largest vehicle category in terms of absolute casualty numbers.

### 3. Casualties by Road Type

- Single carriageways accounted for approximately 73.9% of casualties.
- Dual carriageways accounted for approximately 16.3%.
- Roundabouts accounted for approximately 6.5%.

```mermaid
pie showData
    title Casualties by Road Type
    "Single Carriageway" : 144653
    "Dual Carriageway" : 31912
    "Roundabout" : 12683
    "One Way Street" : 3499
    "Slip Road" : 2990
```

### 4. Urban vs Rural Casualties

- Urban areas accounted for approximately 61.9% of casualties.
- Rural areas accounted for approximately 38.1%.

```mermaid
pie showData
    title Urban vs Rural Casualties
    "Urban" : 121251
    "Rural" : 74486
```

### 5. Casualties by Light Condition

- Daylight accounted for approximately 73.8% of casualties.
- Darkness conditions accounted for the remaining casualties.

### 6. Casualties by Road Surface

| Road Surface | Casualties | Share |
|---|---:|---:|
| Dry | 131,976 | 67.4% |
| Wet/Damp | 50,365 | 25.7% |
| Frost/Ice | 9,190 | 4.7% |
| Snow | 4,028 | 2.1% |
| Flooded | 178 | 0.1% |

### 7. Casualties by Weather Condition

- Fine weather without high winds accounted for approximately 80% of casualties.
- Rainy weather without high winds accounted for approximately 12.6%.

### 8. Casualties by Speed Limit

- 30 mph roads accounted for approximately 61.7% of casualties.
- 60 mph roads accounted for approximately 16.2%.
- 40 mph roads accounted for approximately 9%.

### 9. Casualties by Day of Week

- Friday recorded the highest casualty total.
- Sunday recorded the lowest casualty total.

---

## 💡 Business Conclusion

The analysis shows a notable decrease in recorded road accidents and casualties in 2022 compared with 2021. Fatal casualties experienced the largest percentage reduction among the severity categories.

The analysis identifies single carriageways, cars, urban areas and 30 mph roads as categories accounting for substantial casualty totals. Daylight, dry road surfaces and fine weather also account for the majority of casualty records.

These findings provide descriptive insights into road accident patterns and can help guide further investigation into road safety. However, casualty totals alone do not measure relative risk, as traffic volume, distance travelled and other exposure factors are not included in this analysis.

---

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- Data Cleaning
- Data Visualization
- Exploratory Data Analysis
- KPI Analysis
- Interactive Dashboard Design

---

## 📊 Dashboard Features

- Year filter
- Road surface filter
- Weather condition filter
- Vehicle type filter
- Year-over-year casualty comparison
- Monthly casualty trends
- Casualties by road type
- Urban and rural casualty analysis
- Light condition analysis
- Geographic accident distribution

---

## 📁 Project Files

- Power BI Dashboard (.pbix)
- Road Accident Dataset (.xlsx)
- Dashboard Screenshot (.png)
- README.md

---

## ⚠️ Limitations

- The analysis focuses on absolute casualty counts rather than exposure-adjusted risk.
- Traffic volume and distance travelled were not incorporated.
- Missing values in certain dataset columns may limit some analyses.
- Correlation and causation cannot be established from descriptive analysis alone.

---

## 🚀 Future Improvements

- Perform deeper analysis using SQL.
- Create accident severity prediction models using Python.
- Analyze accident risk using traffic volume data.
- Build advanced time-series analysis.
- Develop additional KPIs for road safety monitoring.

---

## 👤 Author

**Aman**

---
