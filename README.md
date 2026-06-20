# Small Business Sales and Budget Analysis

## Project Overview

This project analyzes sales, customer activity, expenses, marketing activity, and estimated profitability for a small café business. Since real café business data is not currently available, this version uses a synthetic dataset created in Python.

The goal of this project is to build a simple business analysis workflow that summarizes daily business performance, visualizes sales and profit trends, and compares business outcomes between marketing campaign days and non-campaign days.

## Tools Used

* Python
* pandas
* NumPy
* Matplotlib
* Google Colab

## Dataset

The dataset contains synthetic daily café business records from January 1, 2025 to June 30, 2025.

Main variables include:

* `date`: business date
* `customers`: number of daily customers
* `average_order_value`: average amount spent per customer
* `marketing_campaign`: whether a marketing campaign was active
* `ad_spending`: daily advertising spending
* `ingredient_cost`: daily ingredient cost
* `labor_cost`: daily labor cost
* `fixed_cost`: daily fixed cost
* `sales`: estimated daily sales
* `total_cost`: total daily cost
* `estimated_profit`: estimated daily profit
* `profit_margin`: estimated profit as a percentage of sales

## Analysis Performed

This project includes:

* Daily sales trend analysis
* Summary statistics for key business variables
* Monthly sales, cost, and profit analysis
* Daily estimated profit analysis
* Profit margin calculation
* Marketing campaign comparison
* Identification of highest-profit and lowest-profit days
* CSV export for future Excel-style analysis

## Initial Findings

The analysis shows that daily sales fluctuate based on customer activity and average order value. Monthly summaries provide a clearer view of overall business performance by grouping daily data into total sales, total costs, and total estimated profit.

The marketing campaign comparison suggests that campaign days may have slightly higher average sales. However, sales alone do not fully explain business performance because advertising expenses, labor costs, ingredient costs, and fixed costs also affect estimated profit.

The profit margin analysis provides a better view of profitability by showing what percentage of sales remains after costs. High sales days generally perform better, but cost levels still affect final profit.

## Project Files

* `data/synthetic_cafe_data.csv`: full synthetic café dataset
* `data/monthly_summary.csv`: monthly summary table
* `data/campaign_summary.csv`: marketing campaign comparison table
* `notebooks/small_business_sales_budget_analysis.ipynb`: main analysis notebook

## Project Status

Completed beginner version. Future improvements may include using real small-business data, adding Excel analysis, creating a dashboard, and expanding the business insights section.
