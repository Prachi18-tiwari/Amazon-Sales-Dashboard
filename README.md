Amazon Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyses about 120,000 Amazon India orders (31 Mar 2022 to 29 Jun 2022) to find which products, states and delivery types drive revenue, and where orders are lost to cancellations.

Dashboard screenshot

Business Questions
Which product categories earn the most revenue?
Which states sell the most?
How do daily sales change over time?
What percentage of orders are cancelled, and does it differ by fulfilment type?
Dataset
Source: Amazon Sale Report (Kaggle)
Size: 128,975 rows and 24 columns, covering orders, categories, shipping states, status and amounts (in INR)
Period: 31 March 2022 to 29 June 2022 (March and June are partial months)
Tools Used
Power Query for data cleaning
DAX for measures
Power BI Desktop for the dashboard
Data Cleaning Steps
Removed unused columns: index, Unnamed: 22, promotion-ids, fulfilled-by and ship-country
Renamed columns to a consistent style (for example Sales_Channel, Ship_State)
Converted Date from text to a proper date type (month-day-year format)
Removed 6 fully duplicate rows
Converted state and city names to Proper Case
Added an Is_Cancelled flag column
Kept blank Amount values as they are, because most belong to cancelled orders, and excluded cancelled orders from revenue
DAX Measures
Total_Sales = CALCULATE(SUM('Amazon Sale Report'[Amount]), 'Amazon Sale Report'[Is_Cancelled] = "No")

Total_Orders = DISTINCTCOUNT('Amazon Sale Report'[Order ID])

Cancel_Rate = DIVIDE(
    CALCULATE(DISTINCTCOUNT('Amazon Sale Report'[Order ID]), 'Amazon Sale Report'[Is_Cancelled] = "Yes"),
    [Total_Orders]
)
Dashboard Features
KPI cards: Total Sales, Total Orders and Cancel Rate
Revenue by Category (bar chart)
Top 10 States by Revenue (bar chart)
Daily Sales Trend (line chart)
Slicers for Category, Ship State and Fulfilment
Key Insights
Two categories drive most of the revenue. Set brings in about ₹35.7M (roughly 50%) and kurta about ₹19.4M (roughly 27%). Together they make up about 77% of sales, and Western Dress adds another 14%.
Sales are concentrated in a few states. Maharashtra leads with about ₹12.2M, followed by Karnataka (about ₹9.7M), Telangana, Uttar Pradesh and Tamil Nadu. These top 5 states bring in about 56% of revenue.
Sales peaked on 4 May 2022 at about ₹1.1M in a day, while a typical day was about ₹0.8M.
14.28% of orders are cancelled. Merchant-fulfilled orders are cancelled more often (17.5%) than Amazon-fulfilled ones (12.8%).
Recommendations
Focus inventory and marketing on Set and kurta, the two best-selling categories.
Prioritise the top states, especially Maharashtra and Karnataka.
Move more orders to Amazon fulfilment to reduce cancellations.
Data Notes
A small number of orders marked "Shipped" have a blank Amount.
Some state names in the raw data are misspelled (for example Rajsthan, Pb, Nl). These are small in volume and are not in the Top 10 chart.
Files
Amazon_Sales_Dashboard.pbix is the Power BI file
dashboard.png is the dashboard screenshot
README.md is this file
