# 🍽️ Zomato Data Pipeline | End-to-End Data Engineering Project

An end-to-end modern Data Engineering project that builds a scalable data pipeline using AWS, Snowflake, dbt, Airflow, and Python. The pipeline ingests Zomato-style food delivery data, stores it in a data lake, transforms it into analytics-ready models, and orchestrates the entire workflow automatically.

---

## 📌 Project Overview

This project demonstrates how a real-world food delivery company can build a modern data platform.

The pipeline performs the following tasks:

- Extracts raw Zomato dataset
- Stores raw files in Amazon S3
- Loads data into Snowflake
- Cleans and transforms data using dbt
- Automates workflows using Apache Airflow
- Generates analytics-ready tables
- Creates dashboards for business insights

---

## 🏗️ Architecture

```
                Zomato Dataset (CSV)
                        │
                        ▼
                 Python ETL Scripts
                        │
                        ▼
                 Amazon S3 (Raw)
                        │
                        ▼
              Snowflake Stage & Tables
                        │
                        ▼
                dbt Transformations
                        │
                        ▼
              Analytics Data Warehouse
                        │
                        ▼
               Apache Airflow Scheduler
                        │
                        ▼
            Power BI / Tableau Dashboard
```

---

# 🛠 Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python |
| Cloud | AWS |
| Storage | Amazon S3 |
| Warehouse | Snowflake |
| Transformation | dbt |
| Orchestration | Apache Airflow |
| Database | Snowflake |
| Visualization | Power BI / Tableau |
| Version Control | Git & GitHub |

---

# 📂 Project Structure

```
zemoto-data-pipline-repo/

│
├── data/
│   ├── raw/
│   ├── processed/
│
├── airflow/
│   └── dags/
│
├── dbt/
│   ├── models/
│   ├── seeds/
│   └── snapshots/
│
├── python/
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│
├── sql/
│
├── dashboards/
│
├── images/
│
├── requirements.txt
│
└── README.md
```

---

# ⚙️ Workflow

### Step 1

Extract Zomato dataset

↓

### Step 2

Upload dataset to Amazon S3

↓

### Step 3

Create Snowflake Stage

↓

### Step 4

Load raw data into Snowflake

↓

### Step 5

Transform data using dbt

↓

### Step 6

Run Airflow DAG

↓

### Step 7

Generate reporting tables

↓

### Step 8

Visualize business KPIs

---

# 📊 Business KPIs

The project can answer questions such as:

- Total Orders
- Total Revenue
- Average Order Value
- Top Restaurants
- Most Popular Cuisines
- City-wise Revenue
- Delivery Success Rate
- Customer Ratings Analysis
- Monthly Growth
- Peak Ordering Hours

---

# 🚀 Features

- End-to-End Data Pipeline
- Cloud Data Lake
- Automated ETL
- Incremental Loading
- Data Validation
- Modular Python Code
- Scalable Architecture
- Analytics-ready Models
- Workflow Automation
- Dashboard Integration

---

# 📦 Installation

Clone the repository

```bash
git clone https://github.com/shourya845/zemoto-data-pipline-repo.git
```

Move into project

```bash
cd zemoto-data-pipline-repo
```

Create virtual environment

```bash
python -m venv venv
```

Activate

Windows

```bash
venv\Scripts\activate
```

Linux/Mac

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ☁️ AWS Services Used

- Amazon S3
- IAM
- EC2 (Optional)
- CloudWatch

---

# ❄ Snowflake Components

- Database
- Schema
- Warehouse
- Stage
- File Format
- Tables
- Views
- Tasks (Optional)

---

# 🔄 Airflow DAG

The Airflow pipeline performs:

- Extract Data
- Upload to S3
- Load into Snowflake
- Run dbt Models
- Perform Data Validation
- Notify Completion

---

# 📈 Future Improvements

- Docker Containerization
- CI/CD using GitHub Actions
- Great Expectations Data Quality
- Apache Spark Integration
- Kafka Streaming Pipeline
- AI-powered Analytics
- Data Lineage
- Monitoring & Alerting

---

# 🎯 Learning Outcomes

This project demonstrates practical knowledge of:

- Data Engineering
- ETL Pipelines
- Cloud Computing
- Data Warehousing
- Workflow Orchestration
- Data Modeling
- SQL
- Python Automation
- Analytics Engineering
- Modern Data Stack

---

# 👨‍💻 Author

**Shourya Negi**

GitHub: https://github.com/shourya845

LinkedIn: https://www.linkedin.com/in/shourya-negi-2587b7291/

---

## ⭐ If you found this project useful, consider giving it a Star!
