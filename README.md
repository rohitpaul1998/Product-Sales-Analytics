# Product Sales Analytics: E2E Azure Data Pipeline

## Business Scenario
An electronics retailer has sales, product, store, category and warranty data in separate CSV files. The business needs this data ingested into one place, cleaned and joined, so it's ready for analytics and reporting.

## Architecture
Source CSVs → ADF (Lookup + ForEach + Copy) → ADLS Gen2 (bronze) → Databricks PySpark → ADLS Gen2 (silver, Parquet)

## Tech Stack
| Layer | Tool |
|---|---|
| Ingestion | Azure Data Factory |
| Storage | Azure Data Lake Storage Gen2 |
| Processing | Azure Databricks, PySpark |
| Security | Microsoft Entra ID |

## Pipeline Steps
*(In progress..)*

## What I Learned
*(In progress..)*
