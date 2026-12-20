  # Enterprise FMCG Data Integration and Lakehouse Pipeline

An end-to-end data engineering project that integrates an acquired company's daily order data into an existing FMCG reporting model, using **Databricks, AWS S3 and Delta Lake** with a Bronze → Silver → Gold (medallion) architecture.

---

## Business Problem

**Atlikon** (parent company) acquired **Sports Bar** (child company).

| Company | Data available |
|---|---|
| Atlikon (parent) | Monthly sales records with standardised customer, product and price dimensions |
| Sports Bar (child) | Daily order CSV files with duplicates, inconsistent formats, invalid IDs and missing values |

**Objective:** Clean and integrate both datasets so the business gets one consolidated view for sales reporting.

## Tech Stack

- **Cloud storage:** AWS S3
- **Platform:** Databricks (Unity Catalog)
- **Processing:** PySpark, SQL
- **Storage format:** Delta Lake

## Datasets

| Dataset | Key fields |
|---|---|
| Customers | Customer ID, name, city |
| Products | Product ID, name, category, variant |
| Gross price | Product ID, month, price |
| Orders | Order ID, date, customer ID, product ID, quantity |

## Architecture

```
AWS S3  →  Bronze  →  Silver  →  Gold  →  Reports
(CSV)      (raw)     (clean)    (facts &    (SQL analytics
                                 dims)       view)
```

The child company's Gold data is merged with the parent company's existing standardised tables to produce the consolidated reporting layer.

| Layer | Purpose |
|---|---|
| **Bronze** | Stores raw source CSV records with ingestion timestamp, file name and file size |
| **Silver** | Removes duplicates, corrects city names, parses dates, validates IDs |
| **Gold** | Builds fact and dimension tables and merges them with existing business data |

## Data Cleaning and Standardisation

| Raw input | Transformation | Cleaned output |
|---|---|---|
| `Bengalore` | City mapping | `Bengaluru` |
| Duplicate customer ID | `dropDuplicates()` | One record per ID |
| `Tuesday, July 01, 2025` | Parse multiple date formats | `2025-07-01` |
| Invalid product ID (e.g. `999999`) | Validate numeric IDs | Flagged / filtered |
| Negative price (`-500`) | Convert to positive | `500` |

> Unmatched or invalid records need additional review before production use.

## Data Model

- `dim_customers`: customer, market, platform, channel
- `dim_products`: product, division, category, variant
- `dim_date`: month, year, quarter
- `dim_gross_price`: product code, year, price
- `fact_orders`: month, product code, customer code, sold quantity

## Load Strategy

- **Full load (July–November 2025):** reads all historical order files, cleans them and aggregates at monthly grain.
- **Incremental load (December 2025):** reads only new files into a staging table, merges changes and recalculates only the affected months.

### Delta Lake MERGE (upsert)

Matching rows are updated and new rows are inserted using business keys. For the product-price table the merge condition also includes the **year**.

## Monthly Aggregation and Revenue

Daily child-company orders are grouped by **month, product code and customer code** to match the parent's monthly reporting grain.

```
Revenue = sold quantity × product price
```

Example: 450 units × ₹500 = ₹225,000

## Dashboard Results

Reported metrics from the dashboard output (all filters):

| Metric | Value |
|---|---|
| Total revenue | ₹105.34B |
| Units sold | 34.13M |
| Unique customers | 54 |
| Avg. selling price | ₹4,043.16 |

**Top customers by revenue (₹ billion):** FitnessWorld 9.53 · FastTrack Sports 8.21 · Fitness Mania 5.96 · Active Gear 5.87 · Atlikon Official 5.80

## Repository Structure

```
fmcg-lakehouse-pipeline/
├── notebooks/
│   ├── 1_setup/
│   │   ├── setup_catalog.ipynb
│   │   ├── utilities.ipynb
│   │   └── dim_date_table_creation.ipynb
│   ├── 2_dimension_data_processing/
│   │   ├── 1_customers_data_processing.ipynb
│   │   ├── 2_products_data_processing.ipynb
│   │   └── 3_pricing_data_processing.ipynb
│   └── 3_fact_data_processing/
│       ├── 1_full_load_fact.ipynb
│       └── 2_incremental_load_fact.ipynb
├── data/
│   ├── full_load/              # dim_customers, dim_products, dim_gross_price, fact_orders (CSV)
│   └── incremental_load/       # fact_orders (CSV) + incremental query
├── dashboard/
│   ├── denormalise_table_query_fmcg.txt
│   └── fmcg_dashboard.pdf
└── README.md
```

## How to Run

1. Upload the source CSV files to an AWS S3 bucket and update the S3 path in the notebooks.
2. Import the notebooks into your Databricks workspace.
3. Run `1_setup` notebooks first (catalog, utilities, date dimension).
4. Run `2_dimension_data_processing` notebooks (customers, products, pricing).
5. Run `3_fact_data_processing/1_full_load_fact.ipynb` for the historical load (July to November 2025).
6. Add new order files and run `2_incremental_load_fact.ipynb` (December 2025).
7. Run the denormalised view query in `dashboard/` and open the dashboard.

## Future Improvements

- Configurable S3 paths (no hard-coded locations)
- Automated reconciliation tests
- Error quarantine for invalid records
- Pipeline monitoring and alerting

## Key Takeaway

The pipeline converts inconsistent CSV records into a shared analytics model, giving the business one reporting view for sales, products, customers and channel performance.

