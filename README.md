🛒 Retail Sales & Customer Analytics using Python
## Project Overview

This project analyzes an e-commerce retail dataset to uncover key insights into sales performance, customer behavior, and product trends.
The goal was to clean and prepare raw transactional data, perform exploratory analysis, and generate meaningful business insights using Python.

## Data Cleaning

-Removed duplicates based on InvoiceNo and StockCode.
-Handled missing values in CustomerID and Description.
-Filtered out irrelevant rows (non-sales transactions, stock codes with alphabets, and zero-price entries).
-Created a new column Amount = Quantity × UnitPrice to calculate revenue per transaction.

## Exploratory Data Analysis (EDA)

-Top-Selling Products — identified the products generating the highest revenue.
-Country-wise Sales — analyzed top 10 countries contributing to total revenue.
-Sales Trend Over Time — visualized monthly sales to detect seasonal patterns.
-Sales Returns — examined negative quantities to identify return patterns.

## Customer Analysis

-RFM Analysis — segmented customers based on Recency, Frequency, and Monetary value to find high-value customers.
-Pareto Analysis (80/20 Rule) — found that ~20% of customers/products contribute to ~80% of total sales.

## Tech Stack

-Languages: Python
-Libraries: Pandas, NumPy, Matplotlib, Seaborn
-Environment: Jupyter Notebook / PyCharm

## Key Insights

-Sales were concentrated in a few countries, with the UK contributing the most.
-A small number of products generated the majority of revenue.
-Returns accounted for a minor portion of total sales, indicating high product satisfaction.
-Seasonal spikes observed during festive periods.