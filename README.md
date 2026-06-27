# Customer and Product Data Analysis on TPC-H Dataset

## Overview
This project builds a silver-layer analytics solution on top of the TPC-H dataset using Databricks, PySpark, and Delta Lake. It curates two customer-facing and product-facing analytical datasets and stores them as Slowly Changing Dimension Type 2 (SCD2) tables for historical tracking.

The workflow is designed to answer two business questions:
- How do customer purchasing behaviors evolve over time?
- How can products be classified by demand pattern for inventory and planning purposes?

## Project Objective
The project ingests TPC-H source tables, computes business metrics, and writes curated tables into a target analytics database using Delta tables and SCD2 logic.

## Business Use Cases
- Customer segmentation based on order frequency, purchasing cadence, and lifetime value
- Product demand classification using ADI and CV2 metrics
- Historical tracking of metric changes over time

## Technology Stack
- Apache Spark / PySpark
- Databricks Notebooks
- Delta Lake
- SQL
- Python

## Repository Structure
```text
customer_Product_Data_Analysis_TPC_H_Dataset/
├── src/
│   ├── customer_curation.py
│   ├── product_curation.py
│   └── helper_function/
│       └── helper_functions.py
└── README.md
```

## Source Data
The pipelines read source tables from the TPC-H sample database:

### Source Database
- Database: `samples.tpch`

### Source Tables
- `orders`
  - Stores customer order information, including order dates and order keys
- `lineitem`
  - Stores order line details, including quantity, price, and discounts
- `part`
  - Stores product dimension information
- `customer`
  - Stores customer dimension information

## Target Data
The curated datasets are written to the analytics database:

### Target Database
- Database: `s3catalog.tpch_star_silver`

### Target Tables

1. `customer_metrics_scd`
   - Purpose: Stores customer-level behavioral metrics with SCD2 history
   - Key business metrics:
     - `avg_days_between_orders`
     - `purchase_freq_per_year`
     - `lifetime_value`
     - `interval_bucket`
   - Historical tracking columns:
     - `_start_ts`
     - `_end_ts`
     - `is_current`

2. `product_demand_scd`
   - Purpose: Stores product demand metrics with SCD2 history
   - Key business metrics:
     - `ADI`
     - `cv2`
     - `avg_qty`
     - `demand_class`
   - Historical tracking columns:
     - `_start_ts`
     - `_end_ts`
     - `is_current`

## Pipeline Details

### 1. Customer Curation Pipeline
File: `src/customer_curation.py`

This pipeline creates customer-level purchase behavior metrics.

#### Steps
1. Read source tables:
   - `orders`
   - `lineitem`
   - `customer`
2. Compute order cadence metrics using window functions:
   - Average days between orders
   - First and last order dates
   - Order count
   - Purchase frequency per year
3. Compute lifetime spend using net price:
   - `net_price = extendedprice * (1 - discount)`
4. Join customer and order metrics into a single customer metric dataset
5. Bucket customers into purchase frequency segments:
   - `≤30 days`
   - `31–90 days`
   - `91–180 days`
   - `>180 days`
6. Write results to `customer_metrics_scd` using Delta Lake and SCD2 logic

#### Output Metrics
- `c_custkey`
- `avg_days_between_orders`
- `purchase_freq_per_year`
- `lifetime_value`
- `interval_bucket`

### 2. Product Curation Pipeline
File: `src/product_curation.py`

This pipeline evaluates product demand patterns and classifies each product into a demand class.

#### Steps
1. Read source tables:
   - `orders`
   - `lineitem`
   - `part`
2. Determine the date range from the order data
3. Generate a calendar series for the observed period
4. Build a daily product demand timeline by joining the calendar with product and shipment data
5. Compute product statistics:
   - `total_days`
   - `nonzero_days`
   - `avg_qty`
   - `var_samp(qty) / avg(qty)^2` as `cv2`
6. Derive demand behavior metrics:
   - `ADI = total_days / nonzero_days`
7. Classify each product into one of the following demand classes:
   - `Smooth`
   - `Intermittent`
   - `Erratic`
   - `Lumpy`
8. Write results to `product_demand_scd` using Delta Lake and SCD2 logic

#### Output Metrics
- `partkey`
- `ADI`
- `cv2`
- `avg_qty`
- `demand_class`

## Important Functions

### Helper File
File: `src/helper_function/helper_functions.py`

#### `create_db(db_name: str, location: str | None = None)`
Creates a database if it does not already exist.

#### `scd2_merge(target_full_name: str, source_df, business_key_cols: list[str], compare_cols: list[str], ts_col: str = "_start_ts", end_ts_col: str = "_end_ts", current_flag_col: str = "is_current")`
Implements SCD2 merge logic using Delta Lake.

This function:
- Merges new data into the target Delta table
- Closes the current row when tracked attributes change
- Inserts a new row for new business keys
- Preserves historical versions of the same entity

## Data Quality and Processing Notes
- The pipelines use Delta Lake with change data feed enabled for auditability
- SCD2 is used to preserve historical changes rather than overwrite the latest values
- The project uses a target database designed for curated silver analytics tables

## How to Run
This repository is structured for Databricks execution. The scripts are written in a notebook-style format and should be executed in a Databricks environment with Spark and Delta support enabled.

Recommended flow:
1. Open the project in a Databricks workspace
2. Upload or attach the files under `src/`
3. Run `customer_curation.py` to build customer metrics
4. Run `product_curation.py` to build product demand metrics
5. Validate the target tables in the analytics database

## Expected Output
After execution, the following curated tables should be available:
- `s3catalog.tpch_star_silver.customer_metrics_scd`
- `s3catalog.tpch_star_silver.product_demand_scd`

## Notes
- The project is intended as a data engineering demonstration of curated analytics pipelines on TPC-H data
- The logic is simple, transparent, and suitable for learning and extension
- The implementation can be extended to include more dimensions such as region, supplier, or order priority

## Summary
This project demonstrates a practical end-to-end analytics workflow:
- ingest TPC-H source data
- transform it into business-ready metrics
- store it in Delta tables
- preserve history using SCD2

It is a strong example of a modern silver-layer data engineering pattern for customer and product analytics.
