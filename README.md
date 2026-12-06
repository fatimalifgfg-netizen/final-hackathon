# SAHULAT – Real-Time Bookings Platform

## Project Overview

SAHULAT is a cloud-based booking data processing platform designed to ingest booking records, store events, process messages, and analyze booking data using AWS and Snowflake.

The project demonstrates a serverless data pipeline using AWS services and a cloud data warehouse.

## Architecture & Technologies

The project uses the following technologies:

- **AWS Lambda:** Generates booking data and handles event processing.
- **Amazon S3:** Stores booking JSON files.
- **Amazon EventBridge:** Triggers scheduled and event-based workflows.
- **Amazon SNS:** Publishes booking event notifications.
- **Amazon SQS:** Provides message queuing.
- **Snowflake:** Stores and analyzes booking records.
- **Power BI:** Dashboard design mockup for booking analytics.

## Project Workflow

1. AWS Lambda generates booking data in JSON format.
2. Booking files are uploaded to the Amazon S3 bucket.
3. EventBridge detects relevant S3 events.
4. SNS publishes notifications to the SQS FIFO queue.
5. A consumer Lambda reference implementation demonstrates the intended processing and Snowflake integration.
6. Snowflake stores booking records and supports SQL-based analysis.

## Snowflake Implementation

Database: `SAHULAT_DB`

Warehouse: `SAHULAT_WH`

Schema: `PUBLIC`

Tables:
- `RAW_BOOKINGS_JSON`
- `BOOKINGS`
- `BOOKINGS_STAGING`

The project includes SQL scripts for table setup and booking data analysis.

**Data validation:** Booking data was generated in JSON format using AWS Lambda and stored in Amazon S3. The AWS event-driven messaging components were configured, and 20 booking records were loaded into Snowflake for SQL-based analysis., and SQL analysis queries were executed successfully.

## Dashboard & Data Visualization

A Power BI dashboard design was prepared to present booking analytics and key business insights through visual representations of the booking data. The dashboard focuses on making booking trends and performance metrics easier to understand.

## Project Files

- `PROJECT_REPORT.pdf` – Project documentation.
- `evidence/architecture.png` – Architecture diagram.
- `evidence/dashboard_visual_mockup.png` – Dashboard visual mockup.
- `data/sample_bookings.json` – Illustrative sample booking data.
- `sql/snowflake_setup_and_analysis.sql` – Snowflake SQL scripts.
- `src/lambda_s3_producer_reference.py` – Producer reference code.
- `src/lambda_sqs_consumer_reference.py` – Consumer reference code.

## Implementation Notes

The AWS producer and S3 upload workflow was tested. The SNS/SQS messaging components were configured.

The complete automated SQS-to-Snowflake consumer workflow was verified end-to-end. The Lambda source files included in this submission are reference implementations.

Power BI live connectivity was completed.

## Project Objective

The objective is to demonstrate a cloud-based booking data pipeline, event-driven architecture, structured data storage, and analytical capabilities using AWS and Snowflake.

---

**Project:** SAHULAT – Real-Time Bookings Platform
