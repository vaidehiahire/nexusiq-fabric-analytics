# NexusIQ — Project Handover & Backup Guide

**Project:** NexusIQ – E-Commerce Analytics  
**Platform:** Microsoft Fabric, Power BI  
**Dataset:** Brazilian Olist E-Commerce Dataset  
**Repository:** https://github.com/vaidehiahire/nexusiq-fabric-analytics  
**Workspace:** NexusIQ  
**Status:** Development completed; Power BI report published as an App.

---

## 1. Project Overview

NexusIQ is an end-to-end e-commerce analytics solution built using Microsoft Fabric and Power BI.

The project transforms raw Brazilian e-commerce data into analytical datasets through a Medallion Architecture and presents business insights through an interactive Power BI dashboard.

### Technology Stack

- Microsoft Fabric
- Fabric Lakehouse
- PySpark and Python
- Fabric Notebooks
- Metadata-driven Data Pipelines
- Delta Lake / Parquet
- Power BI
- DAX
- Git and GitHub

## 2. Architecture

The project follows the Medallion Architecture:

**Bronze → Silver → Gold → Semantic Model → Power BI Report**

- **Bronze:** Raw source data ingestion.
- **Silver:** Data cleaning, standardization and transformation.
- **Gold:** Business-ready fact and dimension tables.
- **Semantic Model:** Relationships, calculated columns and DAX measures.
- **Power BI:** Interactive analytics and reporting.

## 3. Microsoft Fabric Artifacts

**Workspace:** `NexusIQ`

**Lakehouse:** `NexusIQ_Lakehouse`

**Semantic Model:** `NexusIQ_Semantic_Model`

### Notebooks

1. `NexusIQ_Metadata_Setup`
2. `NexusIQ_Bronze_Validation`
3. `NexusIQ_Silver_Transformation`
4. `NexusIQ_Gold_Transformation`

### Pipelines

- `pl_nexusiq_bronze_ingestion_dynamic` — primary dynamic ingestion pipeline.
- `NexusIQ_Ingestion_Pipeline` — archived pipeline.
- `pl_test_order_reviews_csv` — test pipeline.

## 4. Gold Layer — Final Data Model

| Table | Approximate row count |
|---|---:|
| gold_dim_customers | 99,441 |
| gold_dim_products | 32,951 |
| gold_dim_sellers | 3,095 |
| gold_dim_date | 800 |
| gold_fact_orders | 99,441 |
| gold_fact_order_items | 112,650 |
| gold_fact_payments | 103,886 |
| gold_fact_reviews | 99,224 |

All final Gold-layer audit checks passed.

The semantic model contains 9 tables, 32 measures and 11 relationships.

## 5. Power BI Report

**Report:** NexusIQ – E-Commerce Analytics Dashboard

The report contains four pages:

1. Executive Overview
2. Product & Seller Performance
3. Customer & Delivery Insights
4. Marketplace Economics & Operations

The report includes business KPIs and interactive visualizations covering sales, products, sellers, customer satisfaction, delivery performance, payment methods and marketplace economics.

The report was published as a Power BI App.

## 6. Backup Locations

### GitHub Repository

https://github.com/vaidehiahire/nexusiq-fabric-analytics

The repository contains:

- Four exported Fabric notebooks.
- Three pipeline ZIP backups.
- Power BI report PBIX.
- Semantic model TMDL definition.
- Updated `.gitignore`.

Latest backup commit:

`fa168d6`

Commit message:

`Add NexusIQ Fabric project backups`

### Local Computer

Root directory:

`D:\NexusIQ`

Important backup paths:

- `D:\NexusIQ\notebooks`
- `D:\NexusIQ\pipelines`
- `D:\NexusIQ\powerbi\report`
- `D:\NexusIQ\powerbi\semantic-model\model-definition`
- `D:\NexusIQ\data\lakehouse_backup`

### External Pendrive

A second copy of the Lakehouse backup is stored in:

`NexusIQ_Backup\lakehouse_backup`

The copied folder's size and file/folder counts were compared with the original and matched.

**Important:** Keep both Lakehouse backup copies. The data folder is intentionally excluded from GitHub through `.gitignore`.

## 7. Important Restoration Considerations

If the Fabric trial expires, the saved files preserve important project assets, but they do not preserve active Fabric capacity or guarantee that the original workspace remains operational.

To reconstruct the project:

1. Activate or obtain access to an appropriate Microsoft Fabric environment.
2. Create a new workspace and Lakehouse.
3. Restore the Lakehouse data and verify the Delta tables.
4. Recreate or import the notebooks.
5. Configure Lakehouse references and connections.
6. Recreate or import the pipelines and configure their connections.
7. Recreate or restore the semantic model using the TMDL definition.
8. Verify relationships, measures and DirectLake connectivity.
9. Reconnect the Power BI report to the restored semantic model.
10. Publish the report and configure the Power BI App again.

**Important technical notes:**

- The PBIX is a live-connection report, not a standalone report containing the Lakehouse data.
- The TMDL definition includes environment-specific Lakehouse connection identifiers. These may need updating when restoring into a different workspace.
- Pipeline ZIP files and notebook exports may require connection and environment reconfiguration.
- Verify restored data and table counts before publishing.

## 8. Known Data Considerations

- The product dimension has 623 missing English category mappings.
- Some order delivery timestamps are naturally null.
- The `Unknown` delivery outcome is retained in the analytical model.
- Review score differences across delivery outcomes indicate an association, not proof of causation.

## 9. Final Project Status

The following work has been completed:

- [x] Bronze ingestion and validation
- [x] Silver transformations and audits
- [x] Gold transformations and audits
- [x] Semantic model creation
- [x] DAX measures and relationships
- [x] Four-page Power BI report
- [x] Power BI App publication
- [x] Notebook backups
- [x] Pipeline backups
- [x] Semantic model TMDL backup
- [x] Power BI report backup
- [x] GitHub commit and push
- [x] Local Lakehouse backup
- [x] Second Lakehouse backup on pendrive

---

**Project:** NexusIQ – E-Commerce Analytics  
**Repository:** vaidehiahire/nexusiq-fabric-analytics  
**Purpose:** Portfolio project demonstrating end-to-end data engineering, data modeling and business intelligence using Microsoft Fabric and Power BI.