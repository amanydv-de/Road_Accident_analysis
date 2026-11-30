Road Accident Analysis | Power BI Dashboard
Project Overview
This project analyzes UK road accident data for 2021 and 2022 using Microsoft Power BI. The dashboard provides insights into road accident casualties, accident trends, vehicle types, road conditions, geographic distribution, and casualty severity.
The objective is to identify patterns in road accidents and turn raw data into insights through interactive visualizations.
Dashboard Preview
![Road Accident Analysis Dashboard](images/road_analysis.png)
Project Objectives
Analyze year-over-year changes in road casualties and accidents.
Identify the most affected vehicle types.
Analyze casualties by road type and road conditions.
Compare casualties in urban and rural areas.
Analyze casualties by light and weather conditions.
Explore accident distribution geographically.
Build an interactive Power BI dashboard.
Key Performance Indicators (KPIs)
KPI	2022 Value	YoY Change
Total Casualties	195.7K	-11.9%
Total Accidents	144.4K	-11.7%
Fatal Casualties	2.9K	-33.3%
Serious Casualties	27.0K	-16.2%
Slight Casualties	165.8K	-10.6%
Key Insights
1. Year-over-year trend
Total casualties decreased by 11.9% in 2022 compared with 2021.
Total accidents declined by 11.7%.
Fatal casualties decreased by 33.3%.
2. Casualties by vehicle type
Cars accounted for approximately 77.6% of total casualties.
Vans, motorcycles and buses contributed smaller proportions.
3. Casualties by road type
Single carriageways: approximately 73.9% of casualties.
Dual carriageways: approximately 16.3%.
Roundabouts: approximately 6.5%.
4. Urban vs rural
Urban areas: approximately 61.9% of casualties.
Rural areas: approximately 38.1%.
5. Light condition
Daylight accounted for approximately 73.8% of casualties, and darkness for the remainder.
6. Road surface
Road Surface	Casualties	Share
Dry	131,976	67.4%
Wet/Damp	50,365	25.7%
Frost/Ice	9,190	4.7%
Snow	4,028	2.1%
Flooded	178	0.1%
7. Weather condition
Fine weather without high winds accounted for approximately 80% of casualties.
Rainy weather without high winds accounted for approximately 12.6%.
8. Speed limit
30 mph roads: approximately 61.7% of casualties.
60 mph roads: approximately 16.2%.
40 mph roads: approximately 9%.
9. Day of week
Friday recorded the highest casualty total, and Sunday the lowest.
Conclusion
The analysis shows a notable decrease in recorded road accidents and casualties in 2022 compared with 2021. Fatal casualties had the largest percentage reduction among the severity categories.
Single carriageways, cars, urban areas and 30 mph roads account for substantial casualty totals. Daylight, dry road surfaces and fine weather also account for the majority of casualty records.
These findings are descriptive and can help guide further investigation into road safety. However, casualty totals alone do not measure relative risk, because traffic volume, distance travelled and other exposure factors are not included in this analysis.
Dashboard Features
Year, Road Surface, Weather Condition and Vehicle Type filters
Year-over-year casualty comparison
Monthly casualty trends
Casualties by road type
Urban and rural casualty analysis
Light condition analysis
Geographic accident distribution map
Data
Source: [add the dataset name and link here]
Period: 2021 and 2022, UK road accidents
The dataset is larger than 30 MB, so it is not included in this repository. Download it from the source above and load it into the `.pbix` file with Get data.
Project Files
`RoadAccidentAnalysis.pbix`: Power BI dashboard [use your real file name]
`images/road_accident_dashboard.png`: dashboard screenshot
`README.md`
Limitations
The analysis focuses on absolute casualty counts, not exposure-adjusted risk.
Traffic volume and distance travelled were not included.
Missing values in some dataset columns may limit some analyses.
Correlation and causation cannot be established from descriptive analysis alone.
Future Improvements
Deeper analysis using SQL.
An accident severity prediction model using Python.
Accident risk analysis using traffic volume data.
Advanced time-series analysis.
Additional KPIs for road safety monitoring.
Tools
Microsoft Power BI, Microsoft Excel, data cleaning, data visualization, exploratory data analysis, KPI analysis, dashboard design.
