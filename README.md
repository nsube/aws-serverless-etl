# Serverless ETL Pipeline on AWS

An end-to-end serverless ETL pipeline built on AWS over $2.26M of retail sales data.

## Pipeline

- **Ingest**: raw sales files land in Amazon S3.
- **Transform**: AWS Lambda and AWS Glue clean and reshape the data (PySpark), with data-quality checks on the way through.
- **Serve**: partitioned tables in S3, queried with Amazon Athena for analysis.

## Stack

Python, PySpark, AWS S3, AWS Lambda, AWS Glue, Amazon Athena, SQL.

## Status

Code is being prepared for upload to this repo.
