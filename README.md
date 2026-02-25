<img width="1634" height="838" alt="image" src="https://github.com/user-attachments/assets/c6a445a2-b234-4681-8b4d-7722114cc53b" />
<img width="1633" height="841" alt="image" src="https://github.com/user-attachments/assets/f0e64be2-327a-4b1a-9b11-43ec34bfba7a" />
<img width="1639" height="845" alt="image" src="https://github.com/user-attachments/assets/14719af3-6861-4877-926d-6e765a9b97bb" />



# Cloud9-Superstore-PowerBi-Dashboard-
This project is a multi-page Power BI dashboard developed to analyze overall business performance across sales, profit, product categories, and regional markets.


📊 Sales & Profit Performance Analysis – Power BI Dashboard
📌 Project Overview

This project is a multi-page Power BI dashboard designed to analyze sales performance, profitability, and regional distribution of a retail dataset.

The objective of this case study was to:

1. Monitor overall business performance

2. Identify top-performing and underperforming categories

3. Analyze product-level profitability

4. Evaluate regional sales contribution

5. Enable interactive exploration using filters and cross-filtering


🔹The report is structured into three business-focused pages:

1. Executive Overview

2. Product & Sales Analysis

3. Regional & Market Performance



📂 **Dataset Information**

🔹 Data Source

Public retail sales dataset (Superstore-style structured dataset used for BI practice).

🔹 Main Table Columns

Order ID

Order Date

Ship Date

Customer Name

Segment

Country

Region

Market

State

Category

Sub-Category

Product Name

Sales

Quantity

Discount

Profit

The dataset was initially in a single fact table format.



🛠** Data Preparation & Modeling**

**🔹 Data Loading**

Imported dataset into Power BI

Verified data types (Date, Decimal, Text)

🔹** Data Cleaning**

Checked null values

Formatted numeric columns

Converted discount to percentage format

🔹 **Data Modeling**

Used a single fact table structure

Created calculated measures for business KPIs

No complex relationships were required for this foundational project



**📐 Measures Created (DAX)**

The following key measures were created:

Total Sales

Total Profit

Total Quantity

Total Orders (Distinct Count of Order ID)

Profit Margin %

Average Discount %

Return Rate % (if applicable)

**Example:

Profit Margin % =
DIVIDE(
    SUM(Sales[Profit]),
    SUM(Sales[Sales])
)**

These measures were used consistently across visuals to ensure dynamic filtering.




📊 **Business Requirements & Questions Answered**

The dashboard was designed to answer structured business questions.

🥇 **Page 1 – Executive Overview**
🎯 Objective:

Provide a high-level health check of the business.

**Key Questions Answered:**

What is the total revenue and profit?

Is the company profitable?

Which categories drive the most sales?

What is the monthly sales and profit trend?

Which products are top contributors?

**Visuals Used:**

KPI Cards (Sales, Profit, Margin, Orders)

Sales & Profit Trend (Line Chart)

Sales by Category (Bar Chart)

Top 5 Products

Geographic Distribution (Map)

This page supports quick executive decision-making.


**🥈Page 2 – Product & Sales Analysis**
🎯 Objective:

Analyze product-level performance and efficiency.

**Key Questions Answered:**

Which subcategories contribute most to revenue?

Are high sales generating high profit?

Which products are less profitable?

How does quantity impact profitability?

**Visuals Used:**

Subcategory Sales Breakdown (Bar Chart)

Scatter Plot (Sales vs Profit vs Quantity)

Performance Matrix (Subcategory/Product View)

Monthly Trend

This page supports product managers and analysts.


**🥉 Page 3 – Regional & Market Performance
🎯 Objective:**

Understand geographical distribution and market contribution.

**Key Questions Answered:**

Which countries generate the highest revenue?

Which regions have lower profitability?

How does performance vary across markets?

Which regional segments need attention?

**Visuals Used:**

Country-Level Sales Map

Market/Region Performance Matrix

Regional Profitability Analysis

Interactive filtering across visuals

This page supports regional managers and strategic planning.




🔄 **Interactivity & Report Features**

The dashboard includes:

Cross-filtering between visuals

Hierarchical filtering (Category → Subcategory → Product)

Independent page-level slicers

Dynamic KPI updates

Interactive scatter plot analysis

Slicer syncing was intentionally not applied to maintain independent page-level analysis.

🎯 **Key Insights**

Some example findings from the analysis:

Certain subcategories generate high revenue but low profit margin.

Discount levels impact profitability significantly.

Regional sales distribution varies widely across markets.

A small number of products contribute disproportionately to revenue.

🚀** Tools & Technologies Used
**
Microsoft Power BI Desktop

DAX (Data Analysis Expressions)

Data Modeling & Visualization Techniques



📈 **Project Outcome
**
**This project demonstrates:**

Foundational Power BI dashboard design

KPI-based performance monitoring

Business-oriented data storytelling

Structured page-level report architecture

Interactive visual analytics

**This serves as a foundational BI portfolio project, with future enhancements planned including:**

Advanced DAX (YoY, YTD, Ranking)

Time Intelligence

Row-Level Security (RLS)

Drillthrough navigation

Advanced modeling (Star Schema)



**📎 Author**

Ananya Kushwaha
Aspiring Power BI Analyst
Focused on Data Analytics, Business Intelligence & Dashboard Design


