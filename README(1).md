# 🛒 Retail Sales Analytics | Azure Data Engineering Project

## 📌 Project Overview

This project demonstrates an end-to-end Azure Data Engineering solution for retail sales analytics. It is designed to ingest data from multiple sources, process and transform the data using Azure Data Factory and Azure Databricks, organize data using the Medallion Architecture, and support business reporting through Power BI.

The project focuses on data ingestion, transformation, data quality, and preparing analytical datasets for business intelligence.

## 🏗️ Solution Architecture

**Data Sources → Azure Data Factory → ADLS Gen2 → Azure Databricks → Power BI**

- **Data Sources:** Azure SQL Database and Customer REST API
- **Orchestration:** Azure Data Factory (ADF)
- **Storage:** Azure Data Lake Storage Gen2
- **Processing:** Azure Databricks and PySpark
- **Data Format and Lakehouse:** Delta Lake
- **Visualization:** Power BI

> Add your actual architecture diagram here when available.

## 🛠️ Technologies Used

- Microsoft Azure
- Azure Data Factory (ADF)
- Azure Data Lake Storage Gen2 (ADLS Gen2)
- Azure Databricks
- Apache Spark and PySpark
- Delta Lake
- Azure SQL Database
- REST API and JSON
- SQL
- Power BI
- Git and GitHub

## 📂 Project Structure

```text
Retail-Sales-Analytics-Azure/
├── ADF/
├── Databricks/
├── SQL/
├── PowerBI/
├── Images/
└── README.md
```

## 📥 Data Sources

The project is designed around the following retail datasets:

| Dataset | Source |
|---|---|
| Transaction | Azure SQL Database |
| Product | Azure SQL Database |
| Store | Azure SQL Database |
| Customer | REST API (JSON) |

## ⚙️ Data Engineering Workflow

1. **Data Ingestion:** Extract retail datasets from the configured data sources.
2. **Pipeline Orchestration:** Use Azure Data Factory to coordinate ingestion activities.
3. **Bronze Layer:** Store raw ingested data in ADLS Gen2.
4. **Silver Layer:** Clean, validate, and transform data using Azure Databricks and PySpark.
5. **Gold Layer:** Prepare business-ready datasets and aggregations for reporting.
6. **Data Storage:** Use Delta Lake where configured for reliable analytical data processing.
7. **Business Intelligence:** Use Power BI to visualize retail sales performance.

## 🥉🥈🥇 Medallion Architecture

### Bronze — Raw Data

Stores ingested source data for downstream processing.

### Silver — Cleaned and Transformed Data

Supports data cleansing, validation, and transformation using PySpark.

### Gold — Business-Ready Data

Contains analytical datasets designed to support reporting and business insights.

*Document the specific transformations and storage paths used in your implementation.*

## 📊 Power BI Dashboard

The planned dashboard metrics include:

- Total Sales
- Total Quantity Sold
- Total Transactions
- Average Order Value
- Monthly Sales Trend
- Sales by Store
- Sales by Category
- Top-Selling Products

> Add screenshots of your actual Power BI dashboard in the `Images/` folder.

## 🎯 Key Learning Areas

Through this project, the focus is on:

- Building and understanding data ingestion workflows
- Orchestrating ETL pipelines
- Working with Azure cloud storage
- Transforming data with SQL and PySpark
- Understanding Bronze, Silver, and Gold data layers
- Preparing datasets for business intelligence
- Organizing and documenting a data engineering project using GitHub

## ▶️ How to Explore This Repository

1. Browse the `ADF/` folder for available pipeline artifacts.
2. Explore `Databricks/` for notebooks and transformation logic.
3. Review `SQL/` for available SQL scripts.
4. Check `PowerBI/` for dashboard files.
5. Review `Images/` for architecture and output screenshots.

*Execution requires the appropriate Azure resources, configuration, permissions, and credentials. Never commit passwords, access keys, tokens, or connection secrets to GitHub.*

## 👨‍💻 About the Author

**Rajashekhar Kappa**

Aspiring Azure Data Engineer with a GIS engineering background and hands-on project work focused on Azure data engineering technologies.

**Technical Skills**
- Azure Data Factory
- Azure Databricks
- PySpark
- SQL and Python
- Azure Data Lake Storage Gen2
- Delta Lake
- ETL Pipeline Development
- Power BI

## 📬 Contact

- **LinkedIn:** https://www.linkedin.com/in/rajashekhar-ks
- **GitHub:** https://github.com/rajashekhar9390
- **Location:** Hyderabad, Telangana, India

---

⭐ If you find this project useful, feel free to star the repository.
