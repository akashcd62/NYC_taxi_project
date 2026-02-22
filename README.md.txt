# NYC Taxi Data Engineering Project (2025 Green Taxi Records)

## 📌 Project Overview
This project demonstrates a **modern data engineering pipeline** using API's, Azure Data Factory (ADF), Azure Data Lake Storage (ADLS), Databricks, and Power BI.  
The pipeline ingests **NYC Green Taxi trip records for 2025 (11 months)**, processes them through the **Bronze–Silver–Gold layers**, and makes curated data available for analytics and reporting.

---

## ⚙️ Architecture Workflow

1. **Data Ingestion (Bronze Layer)**
   - Source: NYC Taxi Green Trip Records (2025).
   - ADF pipeline dynamically fetches monthly datasets using a **ForEach loop**.
   - Data is copied into **ADLS Bronze layer** in raw format (CSV/Parquet).

2. **Data Transformation (Silver Layer)**
   - Databricks cluster reads data from ADLS Bronze using **Service Principal authentication**.
   - Apache Spark transformations applied:
     - Schema enforcement
     - Data cleaning (null handling, type casting)
     - Deduplication
   - Processed data written into **ADLS Silver layer** in optimized Parquet format.

3. **Data Curation (Gold Layer)**
   - Silver data converted into **Delta Tables** in Databricks.
   - Business-level aggregations and curated tables stored in **ADLS Gold layer**.
   - Gold layer tables exposed to **Power BI** for reporting and visualization.

---

## 🛠️ Tech Stack
- **Azure Data Factory (ADF)** → Orchestration & ingestion
- **Azure Data Lake Storage (ADLS)** → Bronze, Silver, Gold layers
- **Databricks + Apache Spark** → Transformations & Delta tables
- **Service Principal Authentication** → Secure access between ADF, ADLS, and Databricks
- **Power BI** → Visualization & reporting

---

## 📂 Project Structure
NYC_Taxi_Data_Engineering/ 
 ├── adf_pipelines/          # JSON definitions of ADF pipelines (ForEach loop for dynamic ingestion)
 ├── notebooks/              # Databricks notebooks for transformations (Bronze → Silver → Gold) 
 ├── bronze/                 # Raw ingested data from NYC Taxi (2025 Green Taxi records) 
 ├── silver/                 # Cleaned & structured data stored in ADLS 
 ├── gold/                   # Delta tables curated for analytics & Power BI 
 ├── docs/                   # Architecture diagrams, screenshots, and documentation 
 ├── requirements.txt        # Python/Databricks dependencies └── README.md               # Project documentation






---

## 🚀 Key Highlights
- Automated ingestion of **11 monthly datasets** using ADF ForEach loop.
- Secure integration between ADLS and Databricks via **Service Principal**.
- End-to-end **Bronze → Silver → Gold** pipeline implementation.
- Delta Lake adoption for **ACID transactions and time travel**.
- Power BI connectivity for **interactive dashboards**.

---

## 📊 Next Steps
- Extend pipeline to handle **real-time streaming data**.
- Implement **CI/CD with GitHub Actions** for pipeline deployment.
- Add **unit tests and data quality checks** (Great Expectations / Deequ).