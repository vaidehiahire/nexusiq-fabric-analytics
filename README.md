# NexusIQ

## End-to-End E-Commerce Analytics Platform

NexusIQ is an end-to-end e-commerce analytics platform built with Microsoft Fabric. It integrates sales, customer, product, payment, seller, delivery, and review data into a unified analytical solution.

The project demonstrates a complete modern data analytics workflow, from data ingestion and transformation to analytical modeling and business intelligence.

## Business Problem

E-commerce businesses generate data across multiple operational areas such as orders, customers, products, payments, sellers, and customer reviews. When this data is distributed across separate datasets, obtaining a unified view of business performance becomes difficult.

NexusIQ addresses this by integrating these data sources into a structured analytics platform and providing business-ready insights through Power BI.

## Objectives

- Build an end-to-end data analytics solution using Microsoft Fabric
- Ingest and organize multi-table e-commerce data
- Implement a Bronze, Silver, and Gold data architecture
- Perform data cleaning and transformation
- Develop analytical data models
- Use SQL and Python for data analysis
- Build a semantic model for reporting
- Create interactive Power BI dashboards
- Maintain the project using Git and GitHub

## Technology Stack

- Microsoft Fabric
- OneLake
- Fabric Data Factory / Pipelines
- Fabric Lakehouse
- Notebooks
- PySpark / Python
- SQL
- Power BI
- Git
- GitHub

## Data Source

NexusIQ uses the Brazilian E-Commerce Public Dataset by Olist.

The dataset contains approximately 100,000 e-commerce orders and multiple related datasets covering customers, orders, products, sellers, payments, reviews, and geolocation.

Source: Brazilian E-Commerce Public Dataset by Olist

## High-Level Architecture

```text
Olist E-Commerce Dataset
          |
          v
   Fabric Data Pipeline
          |
          v
    Bronze Lakehouse
          |
          v
   Data Transformation
          |
          v
    Silver Lakehouse
          |
          v
   Business Transformation
          |
          v
      Gold Layer
          |
          v
    Semantic Model
          |
          v
       Power BI
          |
          v
   Business Insights