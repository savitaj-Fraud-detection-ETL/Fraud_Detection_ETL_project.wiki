# ETL Fraud Detection Project 🚀📊

This project showcases an end-to-end implementation of an ETL (Extract, Transform, Load) pipeline designed to detect fraudulent transactions using AWS Cloud infrastructure, Terraform for infrastructure provisioning, and Python for data processing.

---

## 🛠️ Technologies Used

- **Infrastructure as Code:** Terraform
- **Cloud Platform:** Amazon Web Services (AWS)
- **Storage Service:** AWS S3 Bucket
- **Compute Service:** AWS Lambda (Python 3.8 runtime)
- **Database Service:** AWS RDS PostgreSQL
- **Monitoring and Logging:** AWS CloudWatch
- **Data Processing Libraries:** Pandas, psycopg2

---

## 📌 Project Architecture

The following diagram shows a clear visual representation of the project's architecture:

```mermaid
graph TD
  A[CSV File Uploaded] -->|Triggers| B(Amazon S3 Bucket)
  B -->|Triggers Event| C[AWS Lambda Function]
  C --> D[Processes & Filters Fraudulent Transactions]
  D -->|Stores Results| E[AWS RDS PostgreSQL]
  C -->|Logs & Monitoring| F[AWS CloudWatch]
