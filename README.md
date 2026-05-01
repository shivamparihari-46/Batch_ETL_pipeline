# 🏗️ Multi-Stage ETL Pipeline using PySpark for Retail Sales Analytics

## 📌 Overview
This project implements a production-style, multi-stage ETL pipeline built with Apache Spark on Databricks, designed to process raw retail sales data and generate actionable business insights at scale.

The pipeline follows the Medallion Architecture (Bronze–Silver–Gold) — ingesting raw data into the Bronze layer via Databricks Unity Catalog Volumes, applying data cleaning, feature engineering, and enrichment in the Silver layer, and producing aggregated business intelligence outputs stored in Parquet format in the Gold layer — transforming raw, unstructured data into analytics-ready datasets.

For browser-based accessibility on GitHub, datasets are provided in CSV format, while the production pipeline utilizes Parquet for optimized performance and schema preservation.

All output datasets are generated dynamically through the ETL pipeline and are not stored in the repository.

---

## 🎯 Objective
To design an end-to-end data pipeline that:
- Ingests raw data
- Cleans and enriches it
- Generates business-level insights for decision-making

---

## 🏛️ Architecture

### Medallion Architecture

---

## 🥉 Bronze Layer (Data Ingestion)

- Loaded raw sales data from CSV files
- Applied schema inference for initial structure
- Data stored in its original format without modification

![Bronze_Layer](bronze.png)

---

## 🥈 Silver Layer (Data Transformation & Enrichment)

The silver layer prepares data for analysis by applying cleaning and transformations.

### Key Operations:
- Removed fully null records
- Handled missing values in critical columns
- Performed data type corrections
- Extracted date-based features (month, week)
- Joined sales data with store metadata (region, size, type)

### Advanced Transformations:
- Sales segmentation (High, Medium, Low)
- Temperature bucketing (Cold, Moderate, Hot)
- Sales normalization for comparative analysis
- Derived features and conditional flags

![Silver_Layer](silver.png)
  

---

## 🥇 Gold Layer (Business Insights)

The gold layer focuses on generating actionable insights.

### Key Aggregations:
- Region-wise total sales
- Store-wise performance
- Monthly sales trends
- Holiday vs non-holiday sales impact
- Sales category distribution
- Temperature-based sales analysis
- Store type performance (Urban, Suburban, Rural)
- Sales volatility using standard deviation

### Advanced Insights:
- Top and bottom performing stores
- Region + month seasonal trends
- Sales variability across stores

![Gold_Layer](gold.png)

---
### ⚙️ Pipeline Orchestration & Scheduling:
The pipeline is automated using Databricks Jobs with a weekly cron trigger aligned to the data's update frequency.

Scheduler: Databricks Jobs (Workflows)
Cron Expression: 0 0 0 ? * 2 (Every Monday at 12:00 AM IST)
Timezone: UTC+05:30 Asia/Calcutta
Trigger Type: Time-based scheduled trigger
Notebook Source: Linked via private GitHub repository (Git integration)
Compute: Databricks Serverless

The pipeline is idempotent — all Parquet writes use overwrite mode, ensuring re-runs due to failures or retries never produce duplicate or corrupted data.

![Successful Pipeline Run](pipeline_run.png)
---

## 📊 Key Business Insights

- Certain regions consistently outperform others in total sales
- Sales show strong seasonal patterns across months
- Holidays have a measurable impact on sales performance
- Urban stores tend to outperform rural stores
- Some stores exhibit high volatility, indicating fluctuating or seasonal demand
- External factors like temperature influence sales behavior

---

## 💾 Data Storage

- Final outputs are stored in **Parquet format** for efficient querying and analytics
- Structured directory layout reflecting Bronze, Silver, and Gold layers

---

## 🛠️ Tech Stack

- PySpark
- Python
- Databricks
- Parquet (storage format)

---

## 🚀 How to Run

1. Load dataset into Databricks / local environment
2. Execute Bronze layer (data ingestion)
3. Run Silver layer transformations
4. Execute Gold layer aggregations
5. Access final outputs from structured storage folders

---

## 📈 Conclusion

The project successfully demonstrates an end-to-end ETL pipeline that transforms raw data into structured, business-ready insights.

It highlights:
- Scalable data processing using PySpark
- Structured pipeline design using Medallion Architecture
- Integration of technical processing with business understanding

---

## 💡 Future Enhancements

- Integration with cloud storage (AWS S3 / Data Lake)
- Workflow automation using Airflow
- Real-time data processing using streaming pipelines
- Dashboard integration using Power BI / Tableau

---

## 👤 Shivam Parihari

Built with a focus on data engineering fundamentals and business-driven analytics.<br>
Thank You for visiting❤️
