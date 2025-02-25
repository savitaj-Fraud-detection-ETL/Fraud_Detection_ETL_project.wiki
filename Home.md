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
```
## 📂 Repository Structure

### 1️⃣ **Terraform Repository**

This repository contains Terraform scripts responsible for provisioning AWS infrastructure.

**Files Included:**

- **`provisioning.tf`**: Core Terraform configuration responsible for:
  - AWS S3 Bucket creation
  - AWS RDS PostgreSQL Database setup (Free tier compatible)
  - AWS Lambda function deployment
  - IAM Roles and Policies management
  - AWS CloudWatch Log Group configuration

- **`variables.tf`**: Defines and organizes all variables used in Terraform scripts.

- **`terraform.tfvars`**: Contains sensitive information such as AWS access keys and database credentials.  
  🚨 **Important:** This file should **NOT** be committed to version control.

**Example Terraform Snippet:**
```terraform
provider "aws" {
  region     = var.region
  access_key = var.access_key
  secret_key = var.secret_key
}

resource "aws_s3_bucket" "fraud_data" {
  bucket = var.s3_bucket_name
}
```

### 2️⃣ **Lambda Function Repository**

This repository contains the Python script executed by AWS Lambda, automatically triggered when a new CSV file is uploaded to the S3 bucket.

**Lambda Function Responsibilities:**
- **Extract:** Retrieves the CSV file from S3.
- **Transform:** Filters and identifies fraudulent transactions.
- **Load:** Inserts the processed data into the AWS RDS PostgreSQL database.

📌 **Important Notes on Dependencies:**
- Lambda functions require external Python libraries (`pandas`, `psycopg2-binary`, etc.).
- These dependencies must be packaged either directly within the Lambda deployment ZIP or managed using **AWS Lambda Layers**.
- **Recommended Approach:** Utilize AWS Lambda Layers for cleaner dependency management and better scalability.

**Directory Structure:**
```bash
lambda_function/
├── lambda_function.py
├── requirements.txt
└── lambda_layers/ (optional for layers)
```
