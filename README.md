# 🍽️ Zomato AI Data Engineering Pipeline

An end-to-end AI-powered Data Engineering project that demonstrates how to build a modern data platform using **AWS, Snowflake, dbt, Apache Airflow, and OpenAI**.

Starting from a Zomato-style food delivery dataset, this project implements a complete batch data pipeline following the **Medallion Architecture (Bronze → Silver → Gold)** and extends it with AI-powered analytics using Large Language Models (LLMs).

The pipeline ingests millions of records into Amazon S3, loads them into Snowflake through a secure Storage Integration, transforms the data with dbt, orchestrates workflows using Apache Airflow, and enriches customer reviews using OpenAI. The project also includes Retrieval-Augmented Generation (RAG) and Text-to-SQL capabilities, enabling users to interact with the data warehouse using natural language.

---

## 🚀 What You'll Build

This project demonstrates how to:

- ✅ Build an end-to-end batch data pipeline from scratch
- ✅ Load **10+ Million Orders** from Amazon S3 into Snowflake
- ✅ Design a scalable **Bronze → Silver → Gold** Medallion Architecture
- ✅ Develop modular dbt models with automated data quality tests
- ✅ Create incremental fact tables using MERGE strategies
- ✅ Automate the complete workflow using Apache Airflow
- ✅ Enrich customer reviews using OpenAI LLMs
- ✅ Build a Retrieval-Augmented Generation (RAG) application to chat with customer reviews
- ✅ Implement Text-to-SQL to query the data warehouse using natural language
- ✅ Visualize insights through interactive Streamlit dashboards

---

## 🏗️ Data Pipeline

```text
Zomato Dataset
      │
      ▼
 Amazon S3 (Raw Data Lake)
      │
      ▼
Snowflake RAW (Bronze)
      │
      ▼
dbt STAGING (Silver)
      │
      ▼
dbt MARTS (Gold)
      │
      ▼
Apache Airflow
      │
      ▼
OpenAI (LLM + RAG + Text-to-SQL)
      │
      ▼
Streamlit Dashboard
```

---

## 🎯 Project Goals

By completing this project, you will gain hands-on experience with:

- Modern Data Engineering
- Cloud Data Warehousing
- ETL & ELT Pipelines
- Analytics Engineering
- Apache Airflow Orchestration
- Data Modeling with dbt
- Snowflake Performance Optimization
- AWS S3 Storage Integration
- AI-powered Data Analytics
- Retrieval-Augmented Generation (RAG)
- Prompt Engineering
- Text-to-SQL using Large Language Models
