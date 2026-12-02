# E-Commerce-Dashboard-Major-Project
Using Power BI

## Overview
The attached dataset contains ecommerce orders of a company from multiple countries in 2023. It is a mobile accessories ecommerce company with a global footprint. The company is headquartered in Bangalore in India. The supply chain of the company is very strong: customers are located in 14 countries and they receive orders within a week.

There are various ways in which a customer can order. An order can be placed using the company’s app, its website, using WhatsApp and also via other sources (for example: dialing in the 24*7 support helpline number). Customers are divided into 5 categories: A, B, C, D, E.

The sales team in the company is structured into 5 teams: Alpha, Beta, Gamma, Delta and Epsilon. Every team has multiple Sales Managers and a few Sales POCs, typically 3-4. Every sales POC is given individual targets and the sum of the targets of the sales POCs is the target of the Sales Manager.

## Dataset
There are 3 tables within the Excel file: Orders, Customers and Sales Targets.
1. Orders: It contains data corresponding to orders in 14 countries. The Order ID is unique for every order. One customer can place more than one order. The Order Datetime specifies the timestamp (GMT) when the order was placed. The Order Source specifies the source of the order: App, Website, WhatsApp or Other. Every order has a Sales POC associated with it. The Order Value is in rupees.
2. Customers: The Customer ID is a unique ID for each customer. The age, gender, country and category which the customer is classified into is given in this table.
3. Sales Targets: This table contains the Sales POC to Sales Manager mapping as well as the Sales Team of every Sales POC (Point of Contact). It also contains the targets that each Sales POC has been given.

Note that Sales POCs are not limited to any customer or country. This means that a Sales POC can be responsible for orders placed by Customer A in Country X as well as for orders placed by Customer B in Country Y.

## Detailed Problem Statement (Stepwise)
As an analyst, your goal is to help the company derive insights from the data. These insights will help the company take decisions w.r.t. Orders. Eventually it will help the company increase the number of orders, value of orders and hence revenue. Your manager asks you to perform the following operations and get answers to key questions.
1. Import all the tables in Power BI Desktop.
2. At the start of the new financial year, there was a bug in the system which led to inadequate capturing of the Sales Channel.
* Identify the first and last timestamps when we were capturing this data.
* Handle missing values appropriately.
* Why did you use the above approach for imputing the missing values?
3. Combine the first name and last name to create a Sales Manager Column in Power Query.
4. Create a Data Model with the three tables.
5. We want to understand the Sales Targets and their completion rates.
* Define three buckets: Target not met, Target Met, Exceeded Target for Sales POCs and plot the three categories on an appropriate chart to see the counts.
* Which Sales Teams were given how much total sales targets in total. Plot on a chart to see the comparison. Which sales manager was given the highest target? Did he/she meet that target?
* On average, how much short were actual sales from targets for the Sales POCs who did not complete them.
* Plot the % target reached per Sales Manager in each team.
6.  In each country, display which Sales Managers have been most successful.
* in terms of sales value
* in terms of number of orders and customers
7. We want to understand the order patterns to forecast demand better. Create an Orders trend (number of orders as well as value) across months. This will allow us to gauge which months were best for the company from a sales standpoint.
8. We want to understand which country fared how well in terms of number of orders and average order value. Plot both values by country on a map.
9. In each category and gender of customers, what % of customers did not place an order.
10. Which order source proved to be most used by customers across various countries? Plot an appropriate chart to demonstrate the same.
11. The category of customers stores a lot of hidden insights. Which Category of customers:
* Has most Indian males
* Is the youngest on average
* Has the highest sales
* Has the greatest number of Sales POCs in the Delta team
Show all this data using Appropriate Charts.
12.	Create a ‘Sales Targets’ page. Create a KPI chart w.r.t actual sales and target sales. The page must include Sales POC, Sales Manager and Sales Team slicers.
13.	Add a Q&A for increasing interactivity of the report.
14.	Create a Drill Through report from a Map of Total Sales in each country to the Sales Managers’ individual sales in those countries.
15.	Beautify the report using colours, themes, buttons, borders, shadows and more.
16.	To present the sales data to stakeholders, create a Slideshow using Bookmarks (a bookmark for each Sales team).
17.	Many of your report viewers will see the report on their mobile. Create a compelling Mobile View for them. It should only include the top 4-5 visuals per page.
18.	Create roles for all Sales teams for row level security. Each sales team must view the data only for their team and only for the POCs whose Sales Target was not met.
19.	Create an Admin role: who can see all the data corresponding to all teams.
20.	Save and share the PBIX file.

## Solution Approach
### Data Cleaning & Transformation (Power Query)
1.  Handle datatype inconsistencies in all tables.
2.	We deleted unwanted blank rows in the dataset sheet of Orders.
3.	Order Datetime was sorted in ascending order. First and last time stamps were 12:44 AM and 11:34 PM respectively.
4.	Then we saw how many missing values we have in Order Source column (categorical variable) by applying filter to that.
5.	We then replaced all null values to Website. Since null values were 1%, we used mode to replace null values.
6.	Then from transform tab, we applied merge column feature for combining first and last name of the sales manager and also removed these separated columns from the dataset.

### Data Analysis Expressions (DAX)

In Customers,
* Eye Icon = " 👁 "
* Create a new column as follows:
Gender Image URL =
IF(
    'Customers'[Gender] = "M",
    "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTkPCUtgW-Rb_artTzuWD0zKFiNPcCR-Ld-k4sxl9dd-Q&s=10",
    "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQhLp1xkO62guS08MPCZ4-glreKOSr0Zwss32BDQwHIEA&s=10"
)

In Table View, select data type as Text and Data Category as Image URL.

* %_Customers_Didn't_Order = 
VAR TotalCustomers = 
  COUNTROWS(Customers)
VAR CustomersOrdered = 
  CALCULATE(DISTINCTCOUNT(Orders[Customer ID]),
            CROSSFILTER(Orders[Customer ID],
            Customers[Customer ID],Both))
VAR CustomerDidNotOrder = 
  TotalCustomers - CustomersOrdered
RETURN
  DIVIDE(CustomerDidNotOrder, TotalCustomers, 0)

0 => alternate result

Under Measure Tools, select Format as Percentage.

In Sales Targets table,

Create these 3 new columns.
* Sales_By_POC = CALCULATE(SUM(Orders[Order Value]),FILTER(Orders, 'Sales Targets'[Sales POC]=Orders[Sales POC]))
* Sales_Difference = 'Sales Targets'[Sales_By_POC] - 'Sales Targets'[2023 Sales Target]
* Target_Bucket = SWITCH(True(),
'Sales Targets'[Sales_By_POC]<'Sales Targets'[2023 Sales Target], "Target Not Met",
'Sales Targets'[Sales_By_POC]='Sales Targets'[2023 Sales Target], "Target Met",
'Sales Targets'[Sales_By_POC]>'Sales Targets'[2023 Sales Target], "Exceeded Target"
)

Also, create these 2 measures.

* Target Achievement % = DIVIDE(SUM(Orders[Order Value]), SUM('Sales Targets'[2023 Sales Target])) Under Measure Tools, select Format as Percentage.
* Average Shortfall = AVERAGEX(filter('Sales Targets', 'Sales Targets'[Target_Bucket] = "Target not met"), 'Sales Targets'[2023 Sales Target] - 'Sales Targets'[Sales_By_POC])

Create a new table as follows:

Sales_Manager_Target_Completion = 
SUMMARIZE('Sales Targets','Sales Targets'[Sales Manager], 
"Total Sales", SUM('Sales Targets'[Sales_By_POC]), 
"Total Target", SUM('Sales Targets'[2023 Sales Target]), 
"% Target Completion", SUM('Sales Targets'[Sales_By_POC])/SUM('Sales Targets'[2023 Sales Target]))

For % Target Completion column, under Column Tools, select Format as Percentage.

### Further Steps
1. Data Model: In Model View, tables were already connected in Power BI as follows: Sales Targets to Orders Table via one to many relationship and Customers to Orders Table via one to many relationship because one sales manager can have multiple orders and one customer can place multiple orders.
2. In Sales Target table, we created Sales by POC column by using calculate function to sum up the orders value wherein sales POC was matched in Sales Target and Orders table by using filter function. (DAX)
3. Then, in Sales Target table, we created a bucket column for target not met, target met and exceeded target by using switch statement as there were multiple conditions to state true by comparing Sales By POC to Sales Target value. (DAX)
4. Add a card with value as Eye Icon measure. (Will display insights using tooltips)
5. Add a button slicer with Gender Image URL column as value. Remove title as well using Format visual -> General tab -> Title.
6. Plotted a pie chart to visualize the target bucket with count of values which concludes that there are not any targets that were just met, targets were not met with a count of 37(40.22%) POCs or the targets were exceeded with a count of 55(59.78%) POCs.
7. Plotted a column chart to visualize the total sales of each sales team and this concludes that Alpha team has the highest sales target of 3.7M.
8. By Clustered column chart visual, you can see Valarie Nelson (SALES POC) was behind the target by $223,165.
9. Sales Manager Target Completion table was created with columns as Sales Manager, Total Sales (sum of sales by POC), Total Target (sum of sales target), % Target Completion (total sales/total target). (DAX)
10. By Combination Chart (Line & Clustered Column), we can conclude that Noah Meier had the highest sales, and was able to achieve the sales 108% approx. of the target and exceeded the target by 8% approx.
11. As we plotted the matrix for finding the most successful sales manager in each country on the basis of sales values, count of orders and customers, we found Benjamin Chen in Austria, Germany, Singapore & Switzerland AND Noah Meier in Australia, Denmark, Finland, France, India, Ireland, Italy, Norway, Spain & USA as the most successful sales manager.
12. As we plotted line chart to understand the orders pattern, we found that February & November were the best for the company from sales standpoint because these months only have the higher order value amongst all months.
13. In map, bubble size represents the count of order ID and tooltips represents the average order value. According to this chart, the largest country found is USA as it has most profitable and high performing markets. However, it was found that SPAIN has the highest average order value even with less number of orders. Customers here purchase frequently and are comfortable making high-end or bulk purchases. Add conditional formatting for bubble color to highlight orders with average order value <= 5000 in pink and >= 5000 in green using fx button under Format Visual -> Visual tab -> Bubbles -> Colors.
14. By funnel chart, we can conclude that in all categories and considering both genders, out of overall 41.88% of customer’s who didn’t order, category E has the highest percentage due to high pricing, lack of product information or complicated logistics. If we speak of any particular gender, category E has the equal distribution and rest categories share a nominal difference.
15.	By stacked column chart visual, we can conclude that the App is the order source from where the most customer orders occur across various countries.
16.	From pie chart, we can say that customer category A has maximum male customers in India.
17.	By area chart visual, we can say that customer category D is youngest on average as 53.03 years.
18.	By column chart visual, it is found that customer category D has achieved the highest sales of 31,03,650.
19.	By Bar chart visual, we can conclude that Category D has the maximum count of Sales POC of 119 within delta team.
20.	We then Created a page 'Sales Targets' using import KPIs, button slicers and list slicer.
21.	For Q&A features, visual as well as button in Insert tab are deprecated and replaced by Copilot.
22.	To create a drill across report, create a page for country wise sales manager's sales and then scroll down in Visualizations pane, to enable Cross-report drill through for Customer Country data field. (Keep all countries selected) Then, go to map, hover over a particular country and then select Drill through to reach this new page.
23.	For bookmarks, go to View tab, click Bookmarks and then in Bookmarks pane, add one for each team by select a particular team in Dashboard. Use view option to preview as slideshow.
24.	Switch to mobile view for a particular page and create an optimized view for mobile users by limiting visuals so that relevant visuals are shown.
25.	For roles, go to Modeling tab and select Manage roles. Add a role and its respective rules based on particular table's column value.
26.	Create a page with narrative or a text box inserted for insights and then link it to Eye Icon card in main Dashboard page.
a. Set Up the Tooltip Page: Click blank space on the canvas/page (having insights), open the Format pane and expand Canvas settings. Set Type to Tooltip. In the Page information section, turn on Allow use as tooltip if it is not already enabled. Right-click the tooltip page tab and select Hide page.
b. Connect the Tooltip to Eye Icon card: Return to main Dashboard page and select the card. Open the Format section of the Visualizations pane and expand Tooltips. Set Type to Report page and select your tooltip page from the Page dropdown. Hover over the card to test how the tooltip works.

![Project Dashboard](dashboard.png)

## Key Insights
1. No POC exactly met its target: 59.78% (55) exceeded it and 40.22% (37) fell short.
2. Alpha team leads all teams with the highest sales at 3.7M.
3. Valarie Nelson (Sales POC) fell short of target by $223,165, the largest gap.
4. Noah Meier had the highest sales and the highest target, achieving about 108% of it (about 8% above target).
5. Benjamin Chen is the top manager in Austria, Germany, Singapore and Switzerland, while Noah Meier leads in Australia, Denmark, Finland, France, India, Ireland, Italy, Norway, Spain and the USA.
6. February and November are the strongest months, with the highest order values.
7. The USA is the strongest market, with frequent orders but Spain has high average order value, which points to bulk and high-end buying.
8. 41.88% of customers did not order, with Category E highest (possibly due to pricing, limited product information or logistics) and gender split being fairly even across all categories.
9. The App is the leading order source across countries.
10. Customer category A has maximum male customers in India.
11. Category D customers are the youngest, with an average age of 53.03 years.
12. Category D generates the highest sales value at 3,103,650.
13. Category D has the most Sales POCs (119) within Delta team.

Drilling through from the country map to the matrix shows each sales manager’s sales within that country.

Also, you can check the currency in Power BI by looking at the column’s format under Column tools, or at the source data’s currency field.

Note - To show insight in a visual, under Format Visual -> General tab -> Tooltips -> Options, select Report type and then add insight in sentence template (chart-specific tooltips is optional to be turned on in such case).

## Key Performance Indicators
* **Indicator 1:** Overall Actual Sales is 12.28M (sum of order value).
* **Indicator 2:** Total Sales Target was 12.81M  (sum of 2023 sales target).
* **Indicator 3:** Target Achievement % was 95.83% (overall actual sales divided by total sales target).
* **Indicator 4:** Average Shortfall was 21.70K (average of sales target - sales by POC from filtered data of target not met).
