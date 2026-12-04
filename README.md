# 📊 Digital Marketing Data Analysis

## 📌 Project Overview

This project focuses on analysing digital marketing campaign performance using **Google Sheets**. The objective is to evaluate advertising expenditure, website traffic, conversions and marketing efficiency through data cleaning, KPI calculations, pivot tables and data visualizations.

## 🎯 Project Objectives

- Analyse digital marketing performance across different traffic sources and mediums.
- Evaluate campaign and content performance.
- Calculate important marketing KPIs.
- Compare advertising spend, clicks and conversions across different years and quarters.
- Identify opportunities to improve marketing efficiency.

## 🛠️ Tools & Technologies

- Google Sheets
- Pivot Tables
- Data Cleaning
- Data Analysis
- Charts & Data Visualization

## 📂 Dataset Description

The dataset contains the following columns:

- Date
- Source
- Medium
- Campaign
- Content
- Ad Spends
- Impressions
- Clicks / Traffic
- Sessions
- Pageviews
- Conversions
- Bounce Rate
- Average Session Duration

## 🧹 Data Cleaning

The following data preparation activities were performed:

- Applied filters to organize and inspect the data.
- Checked for duplicate records.
- Checked for missing values.
- Formatted dates consistently.
- Applied currency formatting to advertising expenditure.
- Formatted numerical columns and percentages.
- Prepared the dataset for further analysis.

## 📈 Key Performance Indicators (KPIs)

The following KPIs were calculated:

| KPI | Formula |
|---|---|
| CTR | Clicks / Impressions |
| CPC | Ad Spends / Clicks |
| CPM | (Ad Spends / Impressions) × 1,000 |
| Conversion Rate | Conversions / Sessions |
| CPA | Ad Spends / Conversions |
| Cost Per Session | Ad Spends / Sessions |
| Pages Per Session | Pageviews / Sessions |

`IFERROR` was used in the formulas to handle calculation errors such as division by zero.

## 📊 Analysis Performed

### 1. Source Analysis
Compared advertising spend, conversions and clicks across traffic sources.

### 2. Medium Analysis
Analysed conversions and advertising expenditure across different marketing mediums.

### 3. Campaign Analysis
Compared campaign performance based on conversions and advertising spend.

### 4. Content Analysis
Evaluated impressions, clicks, conversions and advertising expenditure for different content types.

### 5. Quarterly Analysis
Compared quarterly advertising spend, conversions and website traffic across 2021, 2022 and 2023.

### 6. Cost Efficiency Analysis
Compared average Cost Per Click (CPC) and Cost Per Acquisition (CPA) across traffic sources.

### 7. Direct Traffic Engagement
Analysed session duration for Direct traffic using Year-Quarter categories.

## 🔍 Key Business Questions & Findings

| Business Question | Finding |
|---|---|
| Which year had maximum Ad Spends? | 2022 – $8,564.13 |
| Which source had the third-lowest traffic? | Twitter – 150,206 |
| Total clicks in Q2 of 2023? | 115,265 |
| Best average CPC? | YouTube and Instagram – $0.03 (displayed tie) |
| Best Cost Per Conversion? | Twitter and YouTube – $0.32 (displayed tie) |
| Maximum Direct session duration? | 2022-Q3 and 2021-Q1 – 299.58 seconds (displayed tie) |
| Which source had the highest conversions? | Direct – 29,720 |

*Note: CPC and CPA values are displayed to two decimal places, so the ties should be checked using more decimal places. The session-duration pivot screenshot uses MAX aggregation; the average-duration question requires an AVERAGE aggregation to confirm the final answer.*

## 📉 Data Visualization

The project includes quarterly charts to compare:

- Quarterly Conversions (2021–2023)
- Quarterly Advertising Spend (2021–2023)
- Quarterly Website Traffic (2021–2023)

These visualizations help identify performance differences and trends across years.

## 💡 Conclusion

This project demonstrates how Google Sheets can be used for practical digital marketing data analysis.

By combining data cleaning, KPI calculations, pivot tables and charts, the project provides insights into advertising expenditure, traffic sources, campaign performance and conversion efficiency.

The analysis helps understand marketing performance and supports data-driven business decisions.

## 👨‍💻 Author

**Digital Marketing Data Analysis Project**

Tools Used: Google Sheets | Data Analysis | Pivot Tables | Data Visualization
