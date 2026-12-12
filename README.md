# Zepto E-commerce Inventory Analysis using SQL

A PostgreSQL project exploring Zepto product and inventory data to
understand pricing, discounts, stock availability, and category-level
inventory patterns.

## Project Overview

This project uses a product-level dataset inspired by Zepto's
quick-commerce catalogue. SQL queries are used to inspect the data,
identify data-quality issues, clean pricing fields, and answer
business-oriented questions about products and inventory.

The analysis covers the product catalogue and available inventory. It
does **not** use actual order or transaction data.

## Objectives

-   Explore the structure and quality of the product dataset.
-   Identify missing values, duplicate product names, and unusual price
    records.
-   Standardize product prices from paise to Indian rupees (INR).
-   Analyze discounts, product pricing, stock status, and inventory
    quantities.
-   Use SQL aggregations and conditional logic to derive category-level
    insights.

## Dataset

The dataset is provided as `zepto_v2.csv`. Each record represents a
product SKU.

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `sku_id`                            Unique identifier generated for
                                      each SKU

  `category`                          Product category

  `name`                              Product name

  `mrp`                               Maximum Retail Price, initially
                                      recorded in paise

  `discountPercent`                   Discount percentage

  `availableQuantity`                 Available inventory quantity

  `discountedSellingPrice`            Discounted selling price, initially
                                      recorded in paise

  `weightInGms`                       Product weight in grams

  `outOfStock`                        Indicates whether the product is
                                      out of stock

  `quantity`                          Product/package quantity
  -----------------------------------------------------------------------

**Dataset source:** [Zepto Inventory Dataset on
Kaggle](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset).
The dataset is described as having been collected from Zepto product
listings. Refer to the dataset page for its original details and usage
terms.

## Tools & Technologies

-   **PostgreSQL** -- database creation, data cleaning, and analysis
-   **pgAdmin** -- database management and CSV import
-   **SQL** -- filtering, aggregation, sorting, conditional expressions,
    and data manipulation
-   **CSV** -- source dataset format

## Project Workflow

### 1. Database and table creation

Created a PostgreSQL table named `zepto` with appropriate data types for
product identifiers, text fields, prices, quantities, weight, and stock
status.

### 2. Data import

Imported `zepto_v2.csv` into PostgreSQL using pgAdmin's import
functionality or the PostgreSQL `\copy` command.

### 3. Exploratory data analysis

-   Counted the total number of records.
-   Inspected sample rows.
-   Checked for NULL values across the columns.
-   Listed distinct product categories.
-   Compared in-stock and out-of-stock product counts.
-   Identified product names associated with multiple SKUs.

### 4. Data cleaning

-   Inspected records with zero MRP or discounted selling price.
-   Removed records where MRP was zero.
-   Converted MRP and discounted selling price from paise to INR by
    dividing by 100.

### 5. Business-oriented SQL analysis

The SQL script answers questions such as:

1.  Which products have the highest discount percentages?
2.  Which high-MRP products are currently out of stock?
3.  What is the estimated value of available inventory by category?
4.  Which products have an MRP above ₹500 and a discount below 10%?
5.  Which five categories have the highest average discount?
6.  What is the price per gram for products weighing at least 100 grams?
7.  How can products be grouped into Low, Medium, and Bulk weight
    categories?
8.  What is the total inventory weight for each category?

## Key SQL Concepts Practiced

-   `CREATE TABLE`, `DROP TABLE`, `UPDATE`, and `DELETE`
-   `SELECT`, `WHERE`, `DISTINCT`, and `ORDER BY`
-   `GROUP BY` and `HAVING`
-   Aggregate functions such as `COUNT()`, `SUM()`, and `AVG()`
-   Conditional logic using `CASE`
-   Numeric calculations and rounding using `ROUND()`
-   Filtering and sorting business data

## How to Run

1.  Clone this repository:

    ``` bash
    git clone <your-repository-url>
    cd <your-repository-folder>
    ```

2.  Create a PostgreSQL database.

3.  Open `Zepto_SQL_data_analysis.sql` in pgAdmin or another PostgreSQL
    client.

4.  Create the `zepto` table by running the table-creation section of
    the SQL script.

5.  Import `zepto_v2.csv` into the `zepto` table. Ensure the CSV columns
    are mapped to the corresponding table columns and that the file is
    read as UTF-8.

6.  Run the SQL script section by section to perform the exploration,
    cleaning, and analysis.

> **Note:** The script includes `DROP TABLE IF EXISTS zepto`, which
> deletes the existing `zepto` table before recreating it. Back up any
> data you need before running the full script. The CSV import step must
> be completed before running the analysis queries.

## Important Note on Revenue

The category-level `total_revenue` query calculates:

`SUM(discountedSellingPrice * availableQuantity)`

This is an estimate of the value of currently available inventory at
discounted selling prices. It should not be interpreted as actual
revenue or sales, because the dataset does not contain completed orders
or transaction records.

## Repository Structure

``` text
.
├── Zepto_SQL_data_analysis.sql
├── zepto_v2.csv
├── README.md
└── LICENSE
```

## What I Learned

Through this project, I practiced working with a product-level dataset
in PostgreSQL, handling basic data-quality issues, transforming price
fields, and writing SQL queries to answer practical inventory and
pricing questions.

## Author

**AIAHWARYA SRIGADHA**

------------------------------------------------------------------------

If you find this project useful, feel free to explore the SQL script and
suggest improvements.
