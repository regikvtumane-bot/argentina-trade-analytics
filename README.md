# Argentina Trade Analytics

Data engineering project focused on international trade,
product classification and e-commerce market analysis in Argentina.

## Project Overview

The project aims to build an automated data platform that
integrates international trade statistics, product catalogs
and economic indicators to explore the Argentine market.

## Business Objectives

- Analyze import and export dynamics.
- Identify major trading partners.
- Explore product categories and market opportunities.
- Evaluate import dependency.
- Analyze seasonal trends.
- Compare international trade and domestic market indicators.

## Data Sources

| Source | Data | Status |
|---|---|---|
| UN Comtrade | Imports and exports | Implemented |
| HS Classification | Product hierarchy | Implemented |
| Mercado Libre API | Product categories and authorized metrics | Planned |
| BCRA | Exchange rates | Planned |
| INDEC | Inflation indicators | Planned |
| World Bank | Economic indicators | Planned |

## Current Progress

- Monthly international trade data extraction.
- Historical data ingestion for 2025–2026.
- Import and export data processing.
- HS classification containing 6,940 records.
- API authentication and error handling.
- Retry mechanisms.
- Incremental file processing.
- Memory-efficient Parquet storage.
- Data availability and quality checks.

## Technology Stack

### Implemented

- Python
- Pandas
- PyArrow
- REST API
- JSON
- CSV
- Apache Parquet
- Jupyter Notebook

### Planned

- Apache Airflow
- S3-compatible object storage
- Apache Spark
- Apache Iceberg
- Trino
- PostgreSQL
- dbt
- Apache Superset

## Target Architecture

    Data Sources
         ↓
    Python / Apache Airflow
         ↓
    S3 — Bronze Layer
         ↓
    Apache Spark
         ↓
    Apache Iceberg — Silver Layer
         ↓
    Trino / dbt
         ↓
    Gold Layer — Data Marts
         ↓
    Apache Superset

## Data Quality

- Schema validation
- Duplicate detection
- Missing value analysis
- Referential integrity checks
- Data availability verification

## Mercado Libre Integration

Educational integration under development.

The planned application will explore product classifications
and authorized API resources to study relationships between
international trade and e-commerce categories.

Any use of marketplace data will be subject to the applicable
API terms and required permissions.

## Resumen en español

Proyecto educativo de ingeniería de datos orientado al
análisis del comercio exterior y del mercado argentino.

El objetivo es desarrollar una plataforma que permita
integrar estadísticas oficiales de importación y exportación,
clasificaciones de productos e indicadores económicos.

Se prevé integrar la API de Mercado Libre para consultar
categorías y otros recursos autorizados, respetando las
condiciones de uso de la plataforma.

## Project Status

In active development.

## Author

Regina Krymova

Data Engineering | Argentina
