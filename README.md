# Hi, I'm Xiaoqi 👋

**Data Engineer & Backend Engineer** · Python · SQL · Snowflake · dbt · Airflow · AWS

I build data pipelines that turn raw, messy data into clean, tested, analytics-ready tables, plus the backend services around them. M.S. in Artificial Intelligence (UTSA), with an Education background from UPenn, so I care about systems that real people can understand and use.

🟢 **Open to Data Engineering and Backend Engineering roles** · Remote or relocation
[LinkedIn](https://www.linkedin.com/in/xjiang16) · [Email](mailto:xqjiang@alumni.upenn.edu)

---

## 🚀 Featured Projects

### 📊 [Data Engineering Job Market Tracker](https://github.com/xjiang16/job-market-tracker) · [Live dashboard](https://xjiang16.github.io/job-market-tracker/)
`Python` `Snowflake` `dbt` `Apache Airflow` `GitHub Actions` `Adzuna API`

An end-to-end pipeline that pulls live job postings every day, models them in Snowflake with dbt, and publishes a refreshed dashboard automatically.

- Ingests postings across multiple keywords and locations from the Adzuna API
- Separate **raw** and **analytics** layers in Snowflake
- dbt models for deduplication and skill extraction, with automated data-quality tests
- Airflow DAG for orchestration, plus a GitHub Actions schedule that refreshes the dashboard daily

### 🏙️ [Austin Airbnb Data Pipeline](https://github.com/xjiang16/austin-airbnb-data-pipeline)
`Python` `Pandas` `PostgreSQL` `SQL`

An ETL pipeline that turns raw Airbnb listing data into a clean, queryable PostgreSQL table.

- Processes 10K+ listings from compressed raw files
- Reduces 79 raw columns to 18 high-value features with consistent types and null handling
- Validation checks for empty loads, nulls and duplicate IDs
- Loads into a staging table, then runs conflict-aware upserts into the main table
- Config through environment variables and structured logging at every stage

### 🧱 [LEGO Portfolio Tracker API](https://github.com/xjiang16/lego-portfolio-api)
`Python` `FastAPI` `REST`

A backend API that treats a LEGO collection like an investment portfolio: it tracks set prices over time and calculates ROI and profit/loss automatically.

### 🐾 [Pet Emotion Detector](https://github.com/xjiang16/pet-emotion-detector)
`Python` `TensorFlow/Keras` `Docker` `AWS EC2`

An image classifier that sorts pet photos into 4 emotions (angry, happy, relaxed, sad), trained on 16,000+ images with MobileNetV2 transfer learning.

- Containerized with Docker and deployed to AWS EC2 to serve predictions in the cloud
- Reached 70% validation accuracy across the 4 classes (random guessing would score 25%)

---

## 🛠️ Tech Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | Python · SQL (PostgreSQL) · Java |
| **Data Engineering** | Snowflake · dbt · Apache Airflow · ETL/ELT · Data quality testing |
| **Backend** | FastAPI · Flask · REST APIs |
| **Cloud & DevOps** | AWS (EC2, S3) · Docker · GitHub Actions (CI/CD) |
| **ML / Analytics** | Pandas · TensorFlow/Keras |
| **Practices** | Git · Unit testing · Data validation · System design |

## 📚 Currently Learning

- Studying for the **AWS Certified Data Engineer – Associate (DEA-C01)**
- AWS data services, distributed processing and modern cloud data architecture

## 🏁 Beyond the Code

🏃‍♀️ Training for a sub-30 minute 5K · 🧩 Tracking the resale market for retired LEGO sets · 🐕🐈 Debugging with Tofu and Theo nearby

---

<p align="center">
  <a href="https://www.linkedin.com/in/xjiang16"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  &nbsp;&nbsp;
  <a href="mailto:xqjiang@alumni.upenn.edu"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center"><b>Hiring for data or backend engineering? I'd love to talk.</b></p>
