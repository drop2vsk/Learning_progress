# End-to-End AWS Data Engineering Project (Airline Data Pipeline)

## Overview
- Real-world airline data engineering project inspired by a production use case (United Airlines, 2017).
- Demonstrates an end-to-end incremental data pipeline on AWS.
- Focuses on event-driven architecture, ETL, orchestration, and data warehousing.

## Tech Stack
- Amazon S3 (Data Lake)
- EventBridge
- AWS Step Functions
- AWS Glue Crawlers
- AWS Glue ETL Jobs
- Amazon Redshift
- Amazon SNS
- IAM Roles

## Business Problem
- Ingest daily airline flight data.
- Join with airport dimension data.
- Apply business transformations.
- Load denormalized data into Redshift.
- Enable analytics with minimal joins.

## Data Sources

### Dimension Table (Static)
- `airports.csv`
- Airport ID
- Airport Name
- City
- State

### Fact Data (Daily)
- `flights.csv`
- Carrier
- Origin Airport ID
- Destination Airport ID
- Departure Delay
- Arrival Delay

## Data Architecture
```text
S3 (Landing Zone)
│
├── /dim/airports.csv
└── /daily-flights/date=YYYY-MM-DD/flights.csv

        │
        ▼
EventBridge
        │
        ▼
Step Functions
        │
        ├── Run Glue Crawler
        ├── Wait Until Success
        ├── Run Glue ETL Job
        ├── Success → SNS
        └── Failure → SNS
        │
        ▼
Amazon Redshift
```

## Redshift Tables

### Airport Dimension
- Preloaded
- Static reference data

### Flight Fact
- Daily incremental data
- Denormalized
- Optimized for analytics

## Glue Crawlers
Three crawlers:
1. Airport Dimension
2. Flight Fact
3. Daily Flight Files (S3)

Purpose:
- Discover schema
- Update Glue Catalog
- Support incremental partitions

## ETL Logic

### Step 1
Read daily flight data.

### Step 2
Filter:
- Departure Delay >= 60 minutes

### Step 3
Join with Airport Dimension
- Origin Airport

### Step 4
Rename columns
- Departure Airport
- Departure City
- Departure State

### Step 5
Join again
- Destination Airport

### Step 6
Rename columns
- Arrival Airport
- Arrival City
- Arrival State

### Step 7
Load into Redshift Fact Table.

### Step 8
Enable Job Bookmark
- Incremental processing
- Prevent duplicate loads

## Event-Driven Workflow

### Trigger
New CSV uploaded to S3.

### EventBridge
- Detects object creation.
- Filters only `.csv` files.

### Step Functions Flow
1. Start Glue Crawler
2. Poll until crawler completes
3. Execute Glue Job
4. Check Glue Job status
5. Send SNS notification
6. End workflow

## Why Wait for Glue Crawler?
- Metadata must be updated before ETL.
- Prevents empty or failed Glue jobs.
- Essential for partition discovery.

## Data Modeling
- Star Schema
- Dimension + Fact
- Denormalized reporting table
- Faster analytical queries

## AWS Services Used
| Service | Purpose |
|---------|---------|
| S3 | Data Lake |
| EventBridge | Event Trigger |
| Step Functions | Orchestration |
| Glue Crawler | Metadata Discovery |
| Glue ETL | Transformations |
| Redshift | Data Warehouse |
| SNS | Notifications |
| IAM | Permissions |

## IAM Permissions
- Glue → S3
- Glue → Redshift
- EventBridge → Step Functions
- Redshift IAM Role
- SNS Publish

## Redshift Loading
- COPY command
- IAM Role
- CSV format
- Header ignored
- Incremental Fact loads

## Best Practices
- Event-driven pipeline
- Incremental ingestion
- Job Bookmarks
- Hive-style partitioning
- Glue Catalog
- Star Schema
- Denormalized analytics
- Automated orchestration
- Failure notifications
- Modular AWS architecture

## Key Learning Outcomes
- Build production-style AWS Data Pipeline.
- Design incremental ETL workflows.
- Use Glue Crawlers effectively.
- Implement Step Function orchestration.
- Integrate EventBridge with S3.
- Load optimized analytics tables into Redshift.
- Implement monitoring and notifications using SNS.