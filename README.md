# ShopEase-Databricks-Analytics# ShopEase E-Commerce Data Analytics Pipeline (Databricks)

An end-to-end data engineering and business analytics project built on **Databricks** using the **Medallion Architecture (Bronze, Silver, Gold)**, **Unity Catalog**, **PySpark**, **Delta Lake**, and **Databricks SQL**.

## Business Problem
ShopEase faces margin erosion from heavy discounting, reverse-logistics losses from product returns, and declining repeat purchases. This pipeline ingests 5,000+ daily raw e-commerce transactions, enforces automated data quality checks, models a Star Schema with RFM customer segmentation, and powers an executive AI/BI dashboard.

## Architecture & Tech Stack
- **Governance & Storage:** Databricks Unity Catalog (`shopease_catalog`), Managed Volumes, Delta Lake
- **Processing & Transformation:** PySpark & Databricks SQL
- **Orchestration:** Databricks Workflows (`ShopEase_Daily_Medallion_ETL`) on Serverless Compute
- **Visualization:** Databricks AI/BI Dashboards & Governed SQL Views

### Medallion Layers
1. **Bronze Layer (`bronze_layer`):** Raw ingestion of `customers`, `products`, and `daily_sales` into Delta tables with `_ingested_at` and `_source_file` audit metadata.
2. **Silver Layer (`silver_layer`):** Deduplication, city casing standardization, multi-format date parsing, pricing validation, and a **quarantine framework** (`quarantine_sales`) that isolates corrupt records (null customer IDs, negative quantities, >100% discounts).
3. **Gold Layer (`gold_layer`):** Star Schema (`fact_sales`, `gold_customer_summary`) and governed SQL Views (`vw_executive_kpis`, `vw_category_performance`, `vw_customer_rfm_segments`) calculating net profit and RFM customer tiers (*Champions*, *Loyal*, *Potential Loyalists*, *At Risk*).

## Repository Structure
- `00_Setup_and_Data_Gen.ipynb` — Unity Catalog setup and synthetic dataset generator with intentional data flaws
- `01_Bronze_Ingestion.ipynb` — Raw CSV to Delta Lake ingestion
- `02_Silver_Transformation.ipynb` — Data cleaning, standardization, and bad-record quarantining
- `03_Gold_Modeling_and_SQL.ipynb` — Star Schema modeling, RFM segmentation, and business SQL views
