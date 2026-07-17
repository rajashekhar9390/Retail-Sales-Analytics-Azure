# 🛒 Retail Sales Analytics - Azure Data Engineering Project

## 📌 Project Overview
This project demonstrates an end-to-end Azure Data Engineering pipeline that ingests retail data from multiple sources, processes it using Azure Databricks with the Medallion Architecture (Bronze, Silver, Gold), and visualizes business insights in Power BI.

## 🏗️ Solution Architecture
Azure SQL Database + Customer API → Azure Data Factory → ADLS Gen2 (Bronze) → Azure Databricks (Silver/Gold) → Power BI

## 🚀 Technologies Used
- Azure Data Factory
- Azure Data Lake Storage Gen2
- Azure Databricks
- PySpark
- Delta Lake
- Azure SQL Database
- Power BI
- SQL
- GitHub

## 📂 Project Folder Structure
Retail-Sales-Analytics/
- ADF/
- Databricks/
- SQL/
- PowerBI/
- Images/
- README.md

## 📊 Data Sources
- Transaction – Azure SQL Database
- Product – Azure SQL Database
- Store – Azure SQL Database
- Customer – REST API (JSON)

## ⚙️ ETL Workflow
1. Extract data from Azure SQL Database and REST API.
2. Load data to Bronze using ADF.
3. Process in Azure Databricks.
4. Clean & transform into Silver.
5. Aggregate into Gold.
6. Visualize in Power BI.

## 📈 Dashboard
- Total Sales
- Total Quantity Sold
- Total Transactions
- Average Order Value
- Monthly Sales Trend
- Sales by Store
- Sales by Category
- Top Selling Products

---

# 👨‍💻 About the Author

## Rajashekhar Kappa

**Azure Data Engineer**

Specializing in:

- ☁️ Azure Data Factory (ADF)
- 🔥 Azure Databricks
- ⚡ PySpark
- 💾 Azure Data Lake Storage Gen2
- 📊 Power BI
- 🗄️ Azure SQL Database
- 🧱 Delta Lake
- 🔄 ETL Pipeline Development

---

### 📬 Contact Information

📧 **Email**  
krajashekhar36@gmail.com

💼 **LinkedIn**  
https://www.linkedin.com/in/rajashekhar-ks

🐙 **GitHub**  
https://github.com/rajashekhar9390

📍 **Location**  
Hyderabad, Telangana, India

---

> *"Turning raw data into meaningful business insights through modern Azure Data Engineering solutions."*

⭐ **If you found this repository helpful, please consider giving it a star!**
