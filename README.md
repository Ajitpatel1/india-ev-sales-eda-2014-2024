# Electric Vehicle (EV) Sales Analysis in India | EDA (2014–2024)

## 📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of Electric Vehicle (EV) sales in India from 2014 to January 2024.

The objective is to analyze EV sales trends, understand monthly demand patterns, identify top-performing states, and extract meaningful business insights that can help an EV company make better business decisions.

## 🎯 Business Objectives

- Analyze yearly EV sales growth from 2014 to 2024.
- Identify the highest and lowest sales years.
- Understand monthly EV demand patterns.
- Identify the top 10 states based on EV sales.
- Calculate each state's percentage contribution to total EV sales.
- Generate actionable business insights and recommendations.

## 📂 Dataset Information

- **Dataset:** EV_Dataset.csv
- **Total Records:** 96,845
- **Total Columns:** 8
- **Time Period:** 2014–January 2024
- **Total EV Sales Recorded:** 3,593,811

### Key Features

| Column | Description |
|---|---|
| Month_Name | Name of the month |
| State | State or Union Territory |
| Vehicle_Class | Classification of vehicles |
| Vehicle_Category | Vehicle category |
| EV_Sales_Quantity | Number of EVs sold |
| year | Year of sales |
| month | Month number |
| day | Day of the month |

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Analysis Performed

### 1. Yearly EV Sales Analysis
- Calculated total EV sales for each year.
- Identified the highest and lowest sales years.
- Analyzed yearly sales growth and decline.

### 2. Monthly EV Sales Analysis
- Calculated total EV sales for each month.
- Identified months with the highest and lowest demand.
- Analyzed monthly demand patterns.

### 3. State-wise EV Sales Analysis
- Calculated total EV sales for each state.
- Identified the top 10 and bottom 5 states.
- Calculated percentage contribution of each state.
- Visualized the top-performing states using bar charts.

## 📊 Key Business Insights

1. **Highest Sales Year:** 2023 recorded the highest EV sales with 1,525,179 units.

2. **Lowest Sales Year:** 2014 recorded the lowest EV sales with 2,392 units.

3. **Market Growth:** EV sales increased significantly between 2014 and 2023.

4. **Sales Decline:** EV sales declined by approximately 25% in 2020 compared to 2019.

5. **Monthly Demand:** November recorded the highest monthly sales with 382,217 units.

6. **Top Performing State:** Uttar Pradesh ranked first with 732,074 EV sales, contributing approximately 20.4% of total sales.

7. **Top 3 States:** Uttar Pradesh, Maharashtra, and Karnataka together contributed approximately 40.3% of total EV sales.

8. **Market Concentration:** The top 10 states accounted for approximately 78.7% of total EV sales.

## 💡 Business Recommendations

- **Market Expansion:** Prioritize evaluating Uttar Pradesh, Maharashtra, and Karnataka for business expansion.
- **Marketing Strategy:** Plan marketing campaigns and inventory around October to December, when monthly sales are relatively high.
- **Regional Analysis:** Investigate charging infrastructure, income levels, and population in low-sales states before making investment decisions.
- **Product Strategy:** Analyze vehicle category demand in individual states before selecting products for expansion.

## ⚠️ Data Limitations

- The 2024 dataset contains partial-year data and should not be directly compared with complete calendar years.
- Telangana is missing from the state-wise dataset.
- State-wise sales are absolute quantities and are not adjusted for population or total vehicle sales.
- Monthly totals across different years may be affected by overall market growth.

## 📁 Project Files

- `EV_car_sales_Analysis.ipynb` – Jupyter Notebook containing the complete analysis.
- `EV_Dataset.csv` – Dataset used for analysis.
- `EV_Sales_EDA_Report.pdf` – Detailed EDA report with visualizations, findings, and business recommendations.

## 🚀 Learning Outcomes

Through this project, I practiced:

- Data cleaning and preprocessing.
- Data aggregation using Pandas `groupby()`.
- Sorting and filtering datasets.
- Calculating percentage contributions.
- Exploratory Data Analysis.
- Data visualization using Matplotlib and Seaborn.
- Interpreting data from a business perspective.
- Converting analytical findings into business recommendations.

## 👨‍💻 Author

**Ajit Patel**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | Machine Learning

**GitHub:** [Ajitpatel1](https://github.com/Ajitpatel1)
