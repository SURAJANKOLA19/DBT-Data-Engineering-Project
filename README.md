# 🎬 Netflix Data Pipeline Project

End-to-end **data engineering & analytics pipeline** built with **AWS S3**, **Snowflake**, and **dbt** — transforming raw streaming data into actionable insights.

## 🚀 Overview

This project demonstrates how to design and build a **modern data pipeline** using cloud and analytics tools.  
It covers every step — **data ingestion → transformation → analysis** — for a Netflix-like dataset.

**Architecture:**
1. **AWS S3** – stores raw data  
2. **Snowflake** – cloud data warehouse  
3. **dbt** – manages SQL transformations (Bronze → Silver → Gold)

---

## 🧠 Key Features

- Automated data ingestion from S3 to Snowflake  
- Modular transformations using **dbt**  
- **Staging, intermediate, and analytical** model layers  
- Data quality tests & documentation with **dbt tests/docs**  
- Analytical models: top genres, ratings trends, user engagement, and more  

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-------------|
| Storage | **AWS S3** |
| Warehouse | **Snowflake** |
| Transformation | **dbt (Data Build Tool)** |
| Testing & Docs | **dbt test / docs** |

---

## ⚙️ Quick Start

```bash
# Clone repo
git clone https://github.com/your-username/netflix-data-pipeline.git
cd netflix-data-pipeline

# Install dependencies
pip install dbt-snowflake

# Run models & tests
dbt run
dbt test
