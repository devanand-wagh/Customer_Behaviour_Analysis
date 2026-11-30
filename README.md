# Customer Behaviour Analysis: End-to-End Data Analytics Project

An end-to-end analysis of customer shopping behaviour, covering data cleaning and feature engineering in **Python**, business analysis in **MySQL**, and an interactive 3-page dashboard in **Power BI**.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Business Questions](#business-questions)
3. [Dataset](#dataset)
4. [Tech Stack](#tech-stack)
5. [Project Workflow](#project-workflow)
6. [Step 1: Data Cleaning and Feature Engineering (Python)](#step-1-data-cleaning-and-feature-engineering-python)
7. [Step 2: Loading Data into MySQL](#step-2-loading-data-into-mysql)
8. [Step 3: SQL Analysis](#step-3-sql-analysis)
9. [Step 4: Power BI Dashboard](#step-4-power-bi-dashboard)
10. [Key Insights](#key-insights)
11. [Recommendations](#recommendations)
12. [Repository Structure](#repository-structure)
13. [How to Run](#how-to-run)
14. [Author](#author)

---

## Project Overview

Retail businesses collect large amounts of transaction data but often struggle to turn it into decisions. This project analyses customer shopping data to understand **who buys, what they buy, how they pay and ship, and what drives spending**, so that marketing, pricing and subscription strategies can be improved.

The project follows a complete analytics pipeline:

```
Raw CSV  →  Python (clean + engineer features)  →  MySQL (analyse with SQL)  →  Power BI (visualise)
```

## Business Questions

- How much revenue do male and female customers generate?
- Do discounts attract high spenders?
- Which products are rated highest by customers?
- Does shipping type affect the amount spent?
- Are subscribers more valuable than non-subscribers?
- Which products depend most on discounts?
- How are customers split into new, returning and loyal segments?
- Which products lead each category?
- Do repeat buyers subscribe more often?
- Which age groups contribute the most revenue?

## Dataset

| Property | Value |
|---|---|
| File | `customer_shopping_behavior.csv` |
| Rows | 3,900 customers / transactions |
| Columns | 18 (before processing) |
| Missing values | 37 in `Review Rating` |

**Main columns:** Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount (USD), Location, Size, Color, Season, Review Rating, Subscription Status, Shipping Type, Discount Applied, Promo Code Used, Previous Purchases, Payment Method, Frequency of Purchases.

Dataset facts from the notebook: customer ages range from 18 to 70 (mean about 44), there are 25 distinct products across 4 categories, and customers come from 50 locations.

## Tech Stack

| Tool | Purpose |
|---|---|
| Python (pandas, NumPy) | Data cleaning and feature engineering |
| SQLAlchemy + PyMySQL | Loading the cleaned data into MySQL |
| MySQL | Business analysis with SQL queries |
| Power BI | Interactive dashboard |
| Jupyter Notebook | Development environment |

## Project Workflow

1. **Explore** the raw data (`head`, `info`, `describe`, null counts).
2. **Clean** the data: handle missing values, remove redundant columns, standardise column names.
3. **Engineer features**: age groups and purchase frequency in days.
4. **Load** the cleaned table into a MySQL database.
5. **Analyse** with 10 business-focused SQL queries.
6. **Visualise** results in a 3-page Power BI dashboard.

---

## Step 1: Data Cleaning and Feature Engineering (Python)

Notebook: [`Customer_Behaviour_Analysis.ipynb`](Customer_Behaviour_Analysis.ipynb)

| Task | What was done | Why |
|---|---|---|
| Missing values | 37 missing `Review Rating` values filled with the **mode** | Keeps all 3,900 rows for analysis |
| Redundant column | `Promo Code Used` dropped after confirming it is identical to `Discount Applied` for every row | Removes duplicate information |
| Age groups | `Age` split into 4 quartile-based groups (`young adult`, `adult`, `mid_age`, `senior`) using `pd.qcut` | Enables age-segment analysis with balanced group sizes |
| Purchase frequency | `Frequency of Purchases` mapped to days (Weekly = 7, Bi-Weekly/Fortnightly = 14, Monthly = 30, Quarterly = 90, Annually = 365) | Converts a text label into a numeric field |
| Column names | Converted to lowercase with underscores; `purchase_amount_(usd)` renamed to `purchase_amount` | Makes the columns SQL-friendly |

```python
# Example: age group feature
labels = ['young adult', 'adult', 'mid_age', 'senior']
df['age_group'] = pd.qcut(df['Age'], q=4, labels=labels)
```

## Step 2: Loading Data into MySQL

The cleaned DataFrame is written to a MySQL table named `customer` in the `customer_behavior_analysis` database using SQLAlchemy and PyMySQL:

```python
df.to_sql("customer", engine, if_exists="replace", index=False)
```

> **Security note:** keep database credentials out of the notebook. Load them from environment variables or a `.env` file that is listed in `.gitignore`.

## Step 3: SQL Analysis

File: [`start_to_end_projject1.sql`](start_to_end_projject1.sql)

| # | Business question | SQL concepts used |
|---|---|---|
| 1 | Total revenue by gender | `GROUP BY`, `SUM` |
| 2 | Customers who used a discount but still spent above the average | Subquery, `WHERE` |
| 3 | Top 5 products by average review rating | `AVG`, `ORDER BY`, `LIMIT` |
| 4 | Average spend: Standard vs Express shipping | `GROUP BY`, `IN` |
| 5 | Subscribers vs non-subscribers (customers, average spend, revenue) | Multiple aggregates |
| 6 | Top 5 products by discount-purchase percentage | `CASE WHEN`, percentage calculation |
| 7 | Customer segments: New, Returning, Loyal | CTE, `CASE WHEN` |
| 8 | Top 3 products within each category | CTE, `ROW_NUMBER() OVER (PARTITION BY ...)` |
| 9 | Do repeat buyers (more than 5 purchases) subscribe? | Filtering, `GROUP BY` |
| 10 | Revenue contribution of each age | Subquery, percentage of total |

**Customer segmentation logic (Q7):**

```sql
CASE
  WHEN previous_purchases = 1 THEN 'New'
  WHEN previous_purchases BETWEEN 2 AND 10 THEN 'Returning'
  ELSE 'Loyal'
END AS customer_segment
```

## Step 4: Power BI Dashboard

File: [`customer_behaviour_analysis_dashboard.pbix`](customer_behaviour_analysis_dashboard.pbix)

The dashboard has **3 pages** with a dark theme and KPI cards at the top of each page.

**KPIs tracked:** Total Revenue, Total Customers, Average Purchase Amount, Average Rating, Discounted Purchases.

### Page 1: Business Overview
- Total revenue by **location** and by **category** (column charts)
- Revenue by **gender** (donut chart) and by **category** (pie chart)
- Revenue by **age group** (bar chart)
- Previous purchases by **season** (clustered column chart)

### Page 2: Customer Analysis
- Slicers: **subscription status, shipping type, category, gender**
- Customers by category and revenue by category
- Customers and revenue by **age group**
- Gender split and subscription split of customers (pie charts)

### Page 3: Product and Purchase Analysis
- Top 10 products by revenue
- Revenue by category (treemap)
- Purchases by season
- Payment method and shipping type distribution (donut charts)
- Discount vs non-discount purchases (pie chart)
- Slicers: **category, age group, payment method, shipping type**

> Add screenshots of each page to a `images/` folder and reference them here, for example `![Page 1](images/dashboard_page1.png)`.

---

## Key Insights

> Fill in the numbers below from your own query results and dashboard. Each line shows what the analysis is designed to reveal.

- **Gender:** revenue split between male and female customers (Q1). Males are 2,652 of the 3,900 customers, so a large share of revenue is expected to come from them.
- **Discounts:** how many discount users still spend above the average purchase amount (Q2), which shows whether discounts reduce order value.
- **Shipping:** whether Express shipping customers spend more than Standard shipping customers (Q4).
- **Subscriptions:** whether subscribers have a higher average spend and total revenue than non-subscribers (Q5).
- **Loyalty:** how many customers fall into New, Returning and Loyal segments (Q7), and whether repeat buyers subscribe (Q9).
- **Age:** which age group contributes the largest share of revenue (Q10).
- **Products:** the top-rated products (Q3) and the products most dependent on discounts (Q6).

## Recommendations

1. **Target high-value segments** identified in the age and gender analysis with focused campaigns.
2. **Review discount strategy** for products with a very high discount rate, and test whether lower discounts keep sales steady.
3. **Promote subscriptions** to repeat buyers if they are shown to subscribe less often than expected.
4. **Reward loyal customers** and move returning customers toward the loyal segment with offers.
5. **Promote top-rated products** and keep stock ready for season-driven demand.

## Limitations and Next Steps

- Missing ratings were filled with the mode; the median or a category-wise average could be tested.
- The dataset has no date column, so trend and forecasting analysis are not possible.
- Next steps: add a customer segmentation model (for example K-Means clustering), a churn or subscription prediction model, and an LLM-powered chat interface to ask questions about the data in plain language.

## Repository Structure

```
├── Customer_Behaviour_Analysis.ipynb          # Cleaning and feature engineering
├── start_to_end_projject1.sql                 # 10 business SQL queries
├── customer_behaviour_analysis_dashboard.pbix # Power BI dashboard
├── customer_shopping_behavior.csv             # Raw dataset (add if licence allows)
├── images/                                    # Dashboard screenshots
└── README.md
```

## How to Run

1. Clone the repository and install the requirements:
   ```bash
   pip install pandas numpy sqlalchemy pymysql jupyter
   ```
2. Create a MySQL database named `customer_behavior_analysis`.
3. Set your database credentials as environment variables.
4. Run `Customer_Behaviour_Analysis.ipynb` to clean the data and create the `customer` table.
5. Run the queries in `start_to_end_projject1.sql` in MySQL Workbench.
6. Open the `.pbix` file in Power BI Desktop and refresh the data source.

## Author

**Devanand**
Data Analytics student | Python, SQL, Power BI

Feel free to open an issue or connect with me for feedback.
