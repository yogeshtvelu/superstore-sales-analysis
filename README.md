# Superstore Sales Analysis

## About this project
I analysed a retail sales dataset of about 9,800 orders using Google Sheets. I cleaned the data, built pivot tables and charts, and answered five business questions.

**Dataset:** [Sales Forecasting by rohitsahoo (Kaggle)](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting)
**Tool:** Google Sheets

## Data cleaning
- Checked for duplicate rows
- Fixed the Order Date column. The dates were in day/month/year format, but Google Sheets read some as month/day/year. I changed the locale to United Kingdom and re-imported the file so every date was read correctly.

## Questions and answers

### 1. Which region has the highest sales?
West ($710,219.68). South is the lowest ($389,151.46). Total sales: $2,261,536.78.

![Region sales](region_sales.png)

### 2. Which category earns the most?
Technology ($827,455.87). Office Supplies is the lowest ($705,422.33).

![Category sales](category_sales.png)

### 3. Which year had the highest sales?
2018 ($722,052.02). 2016 was the lowest ($459,436.01). Sales grew strongly in 2017 and 2018.

![Year sales](years_sales.png)
![Year chart](year_chart.png)

### 4. Who are the top customers?
Sean Miller is the top customer ($25,043.05), followed by Tamara Chand ($19,052.22).

![Top customers](top_customers.png)

### 5. Which customer segment has the highest sales?
Consumer ($1,148,060.53), about 50.8% of total sales. Corporate is second (30.4%) and Home Office is the lowest (18.8%).

![Segment sales](segment_sales%20segment_chart.png)

## Power BI Dashboard
I rebuilt the same analysis as an interactive dashboard in Power BI. I loaded the data with Power Query, checked that the dates were read correctly, and built five visuals: total sales card, sales by region, sales by segment, sales trend by year, and a category slicer. Clicking a category filters every chart at once. The total (2.26M) matches my Google Sheets result.

![Power BI dashboard](powerbi_dashboard.png)

**Power BI file:** [superstore_dashboard.pbix](superstore_dashboard.pbix) (open it with Power BI Desktop)
