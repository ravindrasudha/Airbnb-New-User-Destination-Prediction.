# Retail Sales & Customer Segmentation Analysis

> What makes customers buy, subscribe and come back?

An end-to-end analytics project on 3,900 retail purchases: data cleaning and feature engineering in **Python**, business analysis in **PostgreSQL**, and an interactive **Power BI** dashboard with recommendations.

## Project Overview

A retail company has seen its customers' buying patterns shift across demographics, product categories and sales channels. Management wants to know which factors drive purchases and repeat business: discounts, reviews, seasons, shipping and payment preferences.

**Central question:** How can the company use its shopping data to uncover behavioural trends, strengthen customer engagement, and optimise its marketing and product strategy?

## Dataset

- **3,900 rows, 18 columns** (`customer_shopping_behavior.csv`)
- **Customer:** age, gender, location, subscription status
- **Purchase:** item, category, purchase amount, size, colour, season
- **Behaviour:** discount applied, promo code used, previous purchases, frequency of purchases, review rating, shipping type, payment method
- **Missing data:** 37 values in `Review Rating`

## Business Objectives

- Understand who the highest-value customers are
- Compare subscribers and non-subscribers
- Measure how much customers depend on discounts
- Find the best-rated and best-selling products
- Segment customers into New, Returning and Loyal
- Turn the findings into clear marketing recommendations

## Workflow

### 1. Data Preparation (Python)
- Loaded the data with pandas and checked its structure with `df.info()` and `df.describe()`
- Filled the 37 missing review ratings with the **median rating of each product category**
- Renamed columns to snake_case (for example `purchase_amount_(usd)` to `purchase_amount`)
- Created `age_group` by splitting age into quartiles (Young Adult, Adult, Middle-aged, Senior)
- Created `purchase_frequency_days` from the purchase frequency text
- Found that `promo_code_used` was identical to `discount_applied` and dropped it
- Loaded the cleaned data into PostgreSQL with SQLAlchemy

### 2. Data Analysis (SQL)
Ten business questions answered in PostgreSQL:

| # | Question |
|---|----------|
| 1 | Total revenue from male vs. female customers |
| 2 | Customers who used a discount but still spent above the average |
| 3 | Top 5 products by average review rating |
| 4 | Average spend: Standard vs. Express shipping |
| 5 | Do subscribers spend more? Average spend and total revenue |
| 6 | The 5 products with the highest share of discounted purchases |
| 7 | New, Returning and Loyal customer segments |
| 8 | Top 3 most purchased products in each category |
| 9 | Are repeat buyers (more than 5 purchases) more likely to subscribe? |
| 10 | Revenue contribution of each age group |

### 3. Dashboard (Power BI)
- Connected live to the PostgreSQL `customer` table
- **KPI cards:** Number of Customers, Average Purchase Amount, Average Review Rating (DAX measures)
- **Slicers:** subscription status, gender, category and shipping type
- **Charts:** subscription split, revenue and sales by category, revenue and sales by age group

## Dashboard Highlights

- **3.9K** customers, **$59.76** average purchase and **3.75** average review rating
- About **27%** of customers are subscribed and 73% are not
- **Clothing** is the leading category by both sales count (1,737 purchases) and revenue
- Young Adults are the highest-revenue age group, and all four age groups are close

## Business Recommendations

- **Boost subscriptions:** promote exclusive subscriber benefits to raise the subscribed share
- **Loyalty programs:** reward repeat buyers to move them into the Loyal segment
- **Review discount policy:** balance the sales lift against margin
- **Product positioning:** feature top-rated and best-selling products in campaigns
- **Targeted marketing:** focus on high-revenue age groups and Express-shipping users

## Tech Stack

Python, pandas, SQLAlchemy, PostgreSQL, SQL (CTEs, window functions), Power BI, DAX, Jupyter Notebook

## How to Run

1. Install the libraries:
   ```bash
   pip install pandas sqlalchemy psycopg2-binary
   ```
2. Create a PostgreSQL database named `customer_behavior`.
3. Open the notebook and set your database details. Keep the password out of the code, for example by reading it from an environment variable.
4. Run the notebook to clean the data and load the `customer` table.
5. Run the queries in `sql_queries.sql` in pgAdmin or any SQL client.
6. Open the `.pbix` file in Power BI Desktop and point it at your database.

## Repository Structure

```
Retail-Sales-Customer-Segmentation
│
├── Dataset
├── Notebook
│   └── Retail_Sales_Customer_Segmentation_Analysis.ipynb
├── SQL
│   └── Retail_Sales_Customer_Segmentation_sql_queries.sql
├── Dashboard
│   └── Retail_Sales_Customer_Segmentation.pbix
├── Documentation
│   ├── Business_Problem_Document.docx
│   └── Retail_Sales_Customer_Segmentation_Analysis.pdf
├── Images
└── README.md
```

## Author

<Sudha Ravindra>

GitHub: <[your GitHub link](https://github.com/ravindrasudha/Airbnb-New-User-Destination-Prediction.)>


