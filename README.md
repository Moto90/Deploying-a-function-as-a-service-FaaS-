# Deploying-a-function-as-a-service-FaaS-
setting up a cloud environment and deploying a serverless function (AWS Lambda) to collect COVID-19 data and store it in S3
# ☁️ Cloud Automation Lab – Serverless COVID-19 Data Scraper

This lab demonstrates the use of **serverless cloud computing** to automate the retrieval, processing, and storage of online data using **AWS Lambda** and **Amazon S3**.

The lab sets up a local development environment to prepare a Python-based function that scrapes COVID-19 statistics from an external source, formats the data into a JSON report, and periodically uploads it to an S3 bucket using a scheduled trigger.

---

## 🧰 Technologies Used

- **AWS Lambda** – for serverless function execution
- **Amazon S3** – to store the generated JSON reports
- **AWS IAM** – for role and permission management
- **CloudWatch Events** – to schedule Lambda function invocations
- **Python 3.x** – for scripting the data scraper
- **Requests** and **JSON** – Python libraries used to fetch and structure data

---

## 🔄 Workflow Summary

1. **Set up a local Python environment**
   - Installed required libraries (`requests`, `json`, etc.)
   - Packaged the function and its dependencies for deployment

2. **Created and configured an AWS Lambda function**
   - Defined the handler script to scrape COVID-19 data from an online source
   - Used layers to manage Python dependencies efficiently

3. **Configured an S3 bucket**
   - Named appropriately (e.g., `covid-data-scraper-reports`)
   - Assigned correct IAM roles to allow Lambda access

4. **Deployed the Lambda function**
   - Uploaded the zipped deployment package (code + dependencies)
   - Tested function execution manually

5. **Set up CloudWatch Events trigger**
   - Scheduled automatic execution (e.g., every 24 hours)
   - Verified that new JSON reports were generated and uploaded to S3 on each run

---

## 📁 Repository Structure

