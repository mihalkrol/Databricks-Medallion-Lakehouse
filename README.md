# Retail Lakehouse Pipeline on Databricks

End-to-end data engineering project built on Databricks using Medallion Architecture.

The pipeline ingests raw CRM and ERP data from CSV files, processes it through Bronze, Silver and Gold layers, validates data quality and exposes analytics-ready tables for reporting dashboards.

Silver layer transformations use Delta Lake `MERGE INTO` operations to support incremental upserts and avoid full table rebuilds.

This approach improves scalability and better reflects production-style data engineering workflows.

---

## Architecture

The project follows the Medallion Architecture pattern:

```text
CSV Files
↓
Bronze Layer
(raw ingestion)
↓
Silver Layer
(cleaning and standardization)
↓
Gold Layer
(star schema + analytics tables)
↓
Dashboard / Reporting
```

### Layers

#### Bronze
Raw ingestion layer storing source data with minimal transformations.

#### Silver
Cleaned and standardized data:
- incremental loading
- duplicate handling
- null validation
- schema normalization
- business rule transformations

#### Gold
Analytics-ready dimensional model:
- fact_sales
- dim_customers
- dim_products

---

## Workflow

The pipeline is orchestrated using Databricks Workflows.

Pipeline stages:
1. Bronze ingestion
2. Silver transformations
3. Gold layer modeling
4. Data quality validation
5. Analytics reporting

The workflow supports task dependency execution and monitoring through Databricks Jobs & Pipelines.

---

## Dashboard

![Dashboard](analytics/Dashboard%20screen.png)

The dashboard presents:
- total revenue
- total orders
- revenue trends over time
- sales by country
- product category performance

Example insights:
- Australia generated the highest revenue
- Revenue increased significantly during 2013
- BI_RB category contributed the largest sales share

---

## Technologies

- Databricks
- Apache Spark
- Delta Lake
- SQL
- Unity Catalog
- Databricks Workflows

---

## Data Model

### Fact Table
#### fact_sales
Contains transactional sales data:
- order dates
- customer references
- product references
- sales values
- quantities

### Dimension Tables

#### dim_customers
Customer demographics and business attributes.

#### dim_products
Product hierarchy and category information.

---

## Data Quality Checks

Implemented validations include:
- null checks
- duplicate detection
- referential integrity checks
- schema consistency validation

Example validation:

```sql
SELECT *
FROM gold.fact_sales f
LEFT JOIN gold.dim_customers c
ON f.customer_key = c.customer_key
WHERE c.customer_key IS NULL;
```

---

## Repository Structure

```text
├── notebooks/
│   ├── 00_create_schemas.ipynb
│   ├── 01_bronze_ingestion.ipynb
│   ├── 02_silver_transformation.ipynb
│   ├── 03_gold_marts.ipynb
│   ├── 04_data_quality_checks.ipynb
│   └── 05_analytics_reporting.ipynb
│
├── data/
│   ├── source_crm/
│   └── source_erp/
│
├── analytics/
│   └── Dashboard screen.png
│
├── architecture/
│   ├── data mart.jpg
│   ├── integration_model.jpg
│   └── sql_database_vis.jpg
│
├── LICENSE
└── README.md
```

---

## Project Goal

The purpose of this project was to practice building a modern lakehouse pipeline using Databricks and Delta Lake while following data engineering best practices.
