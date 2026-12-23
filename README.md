<h1 align="center">🛒 Olist E-commerce Data Analysis</h1>

<p align="center">
  <b>Exploring orders, customers, sellers and reviews from a Brazilian online marketplace</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-pandas-blue" alt="Python and pandas">
  <img src="https://img.shields.io/badge/Tool-Google%20Colab-orange" alt="Google Colab">
  <img src="https://img.shields.io/badge/Step%201-Done-brightgreen" alt="Step 1 done">
</p>

---

## Project Overview

This project looks at order and delivery data from the Brazilian e-commerce marketplace Olist. The aim is to understand how the business performs, how reliably orders reach customers, and what the data can tell us about customer experience and seller performance.

I am building the project step by step, starting with data preparation and then moving into SQL analysis and visualisation. The goal is to turn raw e-commerce data into clear findings that could help a business understand its performance and identify areas for improvement.

## Objectives

The analysis will focus on four areas:

- **Sales performance:** order trends over time, average order value, popular product categories, and seasonal patterns.
- **Delivery and customer satisfaction:** delivery delays, differences between estimated and actual delivery dates, and how delivery experience relates to review scores.
- **Customer behaviour:** repeat purchasing, purchase frequency, spending patterns, and first-purchase cohorts.
- **Product and seller performance:** category performance, seller activity, customer reviews, and freight costs compared with item prices.

These are the planned analysis areas. Findings and recommendations will be added as the analysis is completed and validated.

## Tools and Technologies

- **Python and pandas** — data inspection, cleaning, and preparation.
- **Jupyter Notebook** — documenting the analysis and cleaning decisions.
- **PostgreSQL** — storing the prepared orders data and carrying out SQL analysis.
- **Power BI** — planned for presenting the final findings through an interactive dashboard.
- **Git and GitHub** — tracking project changes and maintaining a public portfolio.

## Dataset

The project uses the Brazilian E-Commerce Public Dataset by Olist. The dataset contains information about orders placed through a Brazilian online marketplace, including order status, purchase timestamps, delivery timestamps, and estimated delivery dates.

The first dataset being prepared for analysis is the orders table.

After the initial cleaning work, the orders dataset contains **99,441 rows and 8 columns**. The columns cover order ID, customer ID, order status, purchase time, approval time, carrier handoff time, customer delivery time, and estimated delivery time.

The source dataset is available through [Kaggle's Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Please refer to the dataset page for its source information and terms.


## 🔍 Step 1: Exploratory Data Analysis

Before doing any cleaning or analysis, I wanted to understand what is in each file and where the problems are.

### What I did

I made one notebook for each table in Google Colab. In each one I loaded the CSV with pandas and created a profiling report (using `fg-data-profiling`). The report shows row counts, data types, missing values, duplicates and how the values are spread.

### The tables

| Table | Rows | Columns | What it holds |
|---|---|---|---|
| orders | 99,441 | 8 | Order status and dates |
| order_items | 112,650 | 7 | Products in each order, price and freight |
| order_payments | 103,886 | 5 | Payment type, installments and amount |
| order_reviews | 99,224 | 7 | Review score and comments |
| customers | 99,441 | 5 | Customer ID and location |
| sellers | 3,095 | 4 | Seller ID and location |
| products | 32,951 | 9 | Category, size and weight |
| geolocation | 1,000,163 | 5 | Zip code, latitude and longitude |

### What I found

**Orders**
- 96,478 orders (97%) are delivered. The rest are shipped, canceled, unavailable and so on.
- Some dates are empty: approval (160), handover to carrier (1,783) and delivery to customer (2,965).

**Order items**
- No missing values.
- Price goes from 0.85 to 6,735, with an average of about 121 (Brazilian reais).
- 383 rows have zero freight.
- The latest shipping limit date is in 2020, although purchases stop in 2018. This looks wrong.

**Payments**
- Credit card is used the most (about 74% of payment rows), then boleto.
- A few odd rows: 3 with payment type `not_defined`, 2 with zero installments and 9 with zero value.

**Reviews**
- About 77% of reviews are 4 or 5 stars.
- Most people don't write much. The title is missing in 88% of rows and the message in 59%.
- `review_id` is not unique, so I need to be careful when joining.

**Customers**
- `customer_id` is different for every order. To find repeat customers, I have to use `customer_unique_id` (96,096 unique people).
- About 42% of customer records are from São Paulo (SP).

**Sellers**
- No missing values.
- About 60% of sellers are in SP.

**Products**
- 610 products have no category, name length, description length or photo count.
- 2 products have no size or weight, and 4 have a weight of zero.
- Two column names are misspelled (`lenght` instead of `length`).

**Geolocation**
- 128,174 rows (12.8%) are exact duplicates.
- Some latitude and longitude values fall outside Brazil.

### What needs fixing next

- Remove duplicate rows in geolocation and check the wrong coordinates.
- Check whether the empty order dates match the order status.
- Decide what to do with products that have no category.
- Look into the odd payment rows and the 2020 shipping date.
- Rename the misspelled columns.

### Files

- `*_Profiling.ipynb`: the notebooks, one per table
- `*.html`: the profiling reports. Download one and open it in a browser.

### How to run

1. Open a notebook in Google Colab.
2. Run the cells and upload the matching CSV when asked.
3. The report downloads when it is done.

---

<!-- Add Step 2 below this line -->
