# Hi, I'm Ali Ahmadi 👋

## Senior Data Engineer — Toronto, Canada

I build reliable, governed data pipelines at production scale: **100 TB pipelines from AWS into Snowflake**, with **storage costs cut 45%** and **real-time data availability up 25%**.

- 💼 ETL Developer at **Evaluative Excellence LLC** (Feb 2023 – present)
- 🇨🇦 Permanent resident of Canada — authorized to work in Canada, no sponsorship needed
- 🗣️ Fluent in **English, Persian (Farsi) and Dari**
- 📜 **Databricks Certified Data Engineer Associate** · **AWS Certified Data Engineer Associate**
- 🎯 Currently: **building one new data project every day, in public, until I'm hired** (see the Daily Build Series below)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366?style=flat)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat)

## How I build

```mermaid
flowchart LR
    A[Sources<br/>APIs · files · streams] --> B[Bronze<br/>raw, as-is]
    B --> C[Silver<br/>cleaned · deduplicated · CDC/SCD2]
    C --> D[Gold<br/>modelled · aggregated]
    D --> E[Dashboards & consumers]
    F[Data quality checks<br/>fail the build on bad data] -.-> B
    F -.-> C
    F -.-> D
    G[Unity Catalog governance<br/>lineage · access control] -.-> D
```

Every project below follows the same discipline: medallion architecture, data-quality gates, and honest documentation.

## 📚 Project Catalogue

All projects are **personal portfolio builds on synthetic data** that demonstrate the patterns I run in production — they are not employer or client systems.

| Project | What it does | Stack | What it demonstrates |
|---|---|---|---|
| [healthcare-claims-lakehouse](https://github.com/alidataengineer1/healthcare-claims-lakehouse) | Healthcare claims lakehouse: 3-load medallion pipeline, SCD2 members + providers, DQ gates, trained denial-prediction model | PySpark · Delta Lake · Airflow · Snowflake | Watermark incremental loads, SCD Type 2 on two dimensions, 13-check DQ gate, leakage-safe ML features, time-split model validation (ROC-AUC 0.671) — **Daily Build Series, Day 3** |
| [smart-grid-consumption-lakehouse](https://github.com/alidataengineer1/smart-grid-consumption-lakehouse) | Smart-meter consumption lakehouse: incremental loads, SCD2 meters, ML load-forecast features | PySpark · Delta Lake · Airflow · Snowflake | Watermark incremental loads, SCD Type 2, date partitioning, streaming simulation, ML feature pipeline — **Daily Build Series, Day 2** |
| [toronto-transit-delay-lakehouse](https://github.com/alidataengineer1/toronto-transit-delay-lakehouse) | Toronto transit delay analytics: synthetic delay events through Bronze → Silver → Gold | PySpark · Delta Lake | Medallion pipeline, data-quality checks, peak-hour aggregation — **Daily Build Series, Day 1** |
| [sentinelpay-real-time-fraud-lakehouse](https://github.com/alidataengineer1/sentinelpay-real-time-fraud-lakehouse) | Real-time payment fraud lakehouse with streaming ingestion and fraud signals | Databricks · Structured Streaming · Delta Lake · Unity Catalog | Streaming pipelines, Auto Loader, CI/CD across DEV/PROD |
| [aegispay-financial-crime-platform](https://github.com/alidataengineer1/aegispay-financial-crime-platform) | Governed financial-crime intelligence platform with graph analytics and ML scoring | Databricks · Delta Lake · MLflow · Unity Catalog | Explainable ML in a governed lakehouse, CI/CD |
| [aegispay-financial-crime-intelligence](https://github.com/alidataengineer1/aegispay-financial-crime-intelligence) | Pointer/overview repo for the AegisPay platform | Databricks | Project documentation and navigation |
| [BladePulse](https://github.com/alidataengineer1/BladePulse) | Causal manufacturing-disruption digital twin on a secure AWS data lake | AWS S3 · Athena · Python | Causal analysis, serverless analytics on AWS |
| [bookmyshow-databricks-lakehouse](https://github.com/alidataengineer1/bookmyshow-databricks-lakehouse) | End-to-end cinema booking analytics lakehouse | Databricks · Delta Lake | Bronze/Silver/Gold design, booking-funnel analytics |
| [bookmyshow-lakehouse-analytics](https://github.com/alidataengineer1/bookmyshow-lakehouse-analytics) | Earlier version of the BookMyShow lakehouse — **superseded by [bookmyshow-databricks-lakehouse](https://github.com/alidataengineer1/bookmyshow-databricks-lakehouse)** | Databricks · Delta Lake | Kept for history; use the canonical repo above |
| [northstar-retail-databricks-etl-migration](https://github.com/alidataengineer1/northstar-retail-databricks-etl-migration) | Retail ETL migration onto Databricks | PySpark · Delta Lake | Legacy-to-lakehouse migration patterns |
| [northstar-retail-cdc-scd2](https://github.com/alidataengineer1/northstar-retail-cdc-scd2) | Retail CRM change-data-capture pipeline with full history | Databricks · Delta Lake | CDC snapshot diffing, SCD Type 2, Gold current-state modelling |
| [scholarpath-databricks-metadata-governance](https://github.com/alidataengineer1/scholarpath-databricks-metadata-governance) | Metadata-as-code framework for Unity Catalog | Databricks · Unity Catalog · Python | Validation, dry-run deployment, audit logging, lineage, schema-drift detection |
| [Initial-NYC-Taxi-Trip-Analysis-dashboard](https://github.com/alidataengineer1/Initial-NYC-Taxi-Trip-Analysis-dashboard) | Interactive dashboard over NYC taxi trips, fares and demand patterns | Databricks Lakeview | Analytical dashboards hiring managers can actually open |

## 🔥 Daily Build Series

One new project **every day**, published here and on LinkedIn, until I'm hired. Each one is small, working, tested, and documented — proof over claims.

| Day | Project | Focus |
|---|---|---|
| 1 | [toronto-transit-delay-lakehouse](https://github.com/alidataengineer1/toronto-transit-delay-lakehouse) | PySpark + Delta Lake medallion pipeline with data-quality gates |
| 2 | [smart-grid-consumption-lakehouse](https://github.com/alidataengineer1/smart-grid-consumption-lakehouse) | Incremental loads (watermark) + SCD Type 2 + partitioning + ML feature pipeline |
| 3 | [healthcare-claims-lakehouse](https://github.com/alidataengineer1/healthcare-claims-lakehouse) | Three loads + SCD Type 2 on two dimensions + trained denial-prediction model (ROC-AUC 0.671) |

## 🤝 Work with me

I'm looking for a **fully remote Senior Data Engineer** role in Canada. If you're hiring on Databricks, PySpark, Delta Lake, Snowflake, AWS or Airflow — my inbox is open.

- LinkedIn: [linkedin.com/in/alidataeng](https://www.linkedin.com/in/alidataeng)
- Email: ali@dataengineer.ca
