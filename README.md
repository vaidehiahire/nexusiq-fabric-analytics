# NexusIQ – End-to-End E-Commerce Analytics Platform

**An end-to-end data engineering and business intelligence solution built using Microsoft Fabric and Power BI.**

NexusIQ is an e-commerce analytics platform developed using the Brazilian E-Commerce Public Dataset by Olist. It integrates data from multiple business domains into a unified analytical solution using Microsoft Fabric's Lakehouse architecture, PySpark transformations, dimensional modeling, and Power BI.

The platform follows the Medallion Architecture (Bronze, Silver, and Gold) to transform raw operational data into business-ready datasets and deliver actionable insights through interactive dashboards.

## Business Problem

E-commerce businesses generate large volumes of data across orders, customers, products, sellers, payments, deliveries, and customer reviews.

When this information is distributed across multiple datasets, understanding overall business performance, identifying operational inefficiencies, and evaluating customer satisfaction becomes challenging.

NexusIQ addresses this challenge by integrating these datasets into a unified analytical platform and providing business-focused insights through Power BI.

## Project Objectives

- Build an end-to-end analytics solution using Microsoft Fabric.
- Implement a Medallion Architecture for structured data processing.
- Develop metadata-driven data ingestion pipelines.
- Perform data cleaning, standardization, and transformation using PySpark.
- Create business-ready fact and dimension tables.
- Develop a semantic model with relationships and DAX measures.
- Build interactive Power BI dashboards for business analysis.
- Maintain project artifacts and version control using Git and GitHub.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Analytics Platform | Microsoft Fabric |
| Data Storage | OneLake, Fabric Lakehouse |
| Data Integration | Fabric Data Factory, Data Pipelines |
| Data Processing | Python, PySpark |
| Data Architecture | Medallion Architecture, Delta Lake |
| Data Modeling | Dimensional Modeling, Star Schema |
| Business Intelligence | Power BI |
| Analytical Expressions | DAX |
| Version Control | Git, GitHub |

## Data Source

**Brazilian E-Commerce Public Dataset by Olist**

The project uses the publicly available Olist dataset, containing approximately 100,000 orders and related information about customers, products, sellers, payments, reviews, and geolocation.

The dataset enables analysis across multiple aspects of e-commerce operations, including sales performance, product performance, customer behavior, delivery efficiency, and marketplace economics.

## Solution Architecture

NexusIQ implements a Medallion Architecture using Microsoft Fabric.

```text
        Olist E-Commerce Dataset
                   |
                   v
          Metadata-Driven Pipeline
                   |
                   v
             BRONZE LAYER
          Raw Data Ingestion
                   |
                   v
             SILVER LAYER
       Data Cleaning & Transformation
                   |
                   v
              GOLD LAYER
       Business-Ready Fact & Dimensions
                   |
                   v
             SEMANTIC MODEL
        Relationships & DAX Measures
                   |
                   v
               POWER BI
        Interactive Business Reports
                   |
                   v
           Business Insights
```

### 1. Bronze Layer – Data Ingestion

- Ingested raw Olist datasets into the Fabric Lakehouse.
- Implemented a metadata-driven ingestion pipeline.
- Used configuration-based processing to manage multiple source files.
- Performed ingestion validation and record-count checks.

### 2. Silver Layer – Data Transformation

- Cleaned and standardized raw datasets using PySpark.
- Applied data type conversions and column transformations.
- Handled missing values and data quality issues.
- Derived delivery-related analytical attributes.
- Performed data validation and auditing.

### 3. Gold Layer – Analytical Modeling

Developed business-ready fact and dimension tables for reporting.

**Dimension Tables**
- `gold_dim_customers`
- `gold_dim_products`
- `gold_dim_sellers`
- `gold_dim_date`

**Fact Tables**
- `gold_fact_orders`
- `gold_fact_order_items`
- `gold_fact_payments`
- `gold_fact_reviews`

All eight Gold tables passed the final data audit checks.

## Semantic Model

Developed a Power BI semantic model with:

- 9 tables, including a calculated helper table.
- 32 DAX measures.
- 11 relationships, including an inactive relationship for review-date analysis.
- Calculated columns for analytical classification and reporting.
- A dimensional structure supporting cross-domain business analysis.

## Power BI Dashboard

The final Power BI report contains four analytical pages.

### 1. Executive Overview
Provides a high-level view of business performance through sales, orders, customers, delivery metrics, and geographic analysis.

### 2. Product & Seller Performance
Analyzes product portfolio distribution, category performance, seller contribution, and seller distribution.

### 3. Customer & Delivery Insights
Evaluates customer satisfaction, review trends, review-score distribution, and delivery outcomes.

### 4. Marketplace Economics & Operations
Analyzes payment methods, order installments, freight costs, customer purchase frequency, and marketplace economics.

## Key Data Processing Results

| Gold Table | Validated Records |
|---|---:|
| Customers | 99,441 |
| Products | 32,951 |
| Sellers | 3,095 |
| Dates | 800 |
| Orders | 99,441 |
| Order Items | 112,650 |
| Payments | 103,886 |
| Reviews | 99,224 |

## Project Screenshots

### 1. Executive Overview
![Executive Overview](screenshots/01_Executive_Overview.png)

### 2. Product & Seller Performance
![Product & Seller Performance](screenshots/02_Product_Seller_Performance.png)

### 3. Customer & Delivery Insights
![Customer & Delivery Insights](screenshots/03_Customer_Delivery_Insights.png)

### 4. Marketplace Economics & Operations
![Marketplace Economics & Operations](screenshots/04_Marketplace_Economics_Operations.png)

### 5. Bronze Ingestion Pipeline
![Bronze Ingestion Pipeline](screenshots/05_Bronze_Ingestion_Pipeline.png)

### 6. Gold Layer Tables
![Gold Layer Tables](screenshots/06_Gold_Layer_Tables.png)

### 7. Semantic Model Relationships
![Semantic Model Relationships](screenshots/07_Semantic_Model_Relationships.png)

**Data quality:** Final Gold-layer audit checks passed for all eight analytical tables.

## Repository Structure

```text
NexusIQ/
│
├── data/
│   └── lakehouse_backup/       # Local backup (not tracked by Git)
│
├── docs/
│   └── NexusIQ_Project_Handover.md
│
├── notebooks/
│   ├── NexusIQ_Metadata_Setup.ipynb
│   ├── NexusIQ_Bronze_Validation.ipynb
│   ├── NexusIQ_Silver_Transformation.ipynb
│   └── NexusIQ_Gold_Transformation.ipynb
│
├── pipelines/
│   ├── pl_nexusiq_bronze_ingestion_dynamic.zip
│   └── archive/
│
├── powerbi/
│   ├── report/
│   └── semantic-model/
│
├── screenshots/
├── sql/
├── src/
│
├── .gitignore
├── LICENSE
└── README.md
```

## Skills Demonstrated

- End-to-end data engineering workflow
- Microsoft Fabric Lakehouse development
- Metadata-driven data ingestion
- PySpark data transformation
- Medallion Architecture implementation
- Data quality validation and auditing
- Dimensional data modeling
- DAX measure development
- Power BI dashboard development
- Git and GitHub version control

## Project Artifacts & Documentation

**GitHub Repository:**  
https://github.com/vaidehiahire/nexusiq-fabric-analytics

The repository contains exported notebooks, pipeline backups, Power BI report files, semantic model definitions, and project documentation.

**Note:** The Lakehouse data backup is maintained separately on local storage and an external pendrive because of its size.

## Project Status

**Completed:** End-to-end data ingestion, transformation, analytical modeling, Power BI report development, and publication as a Power BI App.

---

*NexusIQ – Turning e-commerce data into actionable business insights.*
