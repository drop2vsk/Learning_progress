# AWS Services Used in the Airline Data Engineering Project

---

# 1. Amazon S3 (Simple Storage Service)

## What is Amazon S3?

Amazon S3 is AWS's **object storage service** used to store files of any size.

In Data Engineering, S3 is commonly used as a **Data Lake**, where raw, processed, and curated data are stored.

Think of it as a cloud hard drive.

---

## Why is S3 used?

- Highly scalable
- Durable (99.999999999%)
- Low cost
- Easy integration with AWS services
- Supports unlimited storage

---

## Role in this Project

S3 stores both:

### Dimension Data
```
airports.csv
```

Contains static airport information.

Example:

| Airport_ID | Airport_Name | City | State |
|------------|--------------|------|-------|
| ATL | Atlanta Airport | Atlanta | Georgia |

---

### Daily Flight Data

Every day new files arrive.

```
daily-flights/
    date=2024-04-09/
        flights.csv
```

This is called **Hive Style Partitioning**.

---

## S3 Bucket Structure

```
airline-data/

├── dim/
│      airports.csv
│
└── daily-flights/
       date=2024-04-09/
             flights.csv
```

---

## Why Hive Partitioning?

Instead of storing millions of files together,

```
daily-flights/
    flights.csv
```

we organize data by date.

```
daily-flights/

    date=2024-04-08/
    date=2024-04-09/
    date=2024-04-10/
```

Benefits

- Faster queries
- Easier incremental loads
- Better performance

---

# 2. Amazon EventBridge

## What is EventBridge?

Amazon EventBridge is an **event bus**.

It listens for AWS events and triggers other AWS services automatically.

Think of it as:

```
IF something happens
THEN do something.
```

---

## Role in this Project

Whenever a new

```
flights.csv
```

arrives in S3,

EventBridge automatically detects:

```
Object Created
```

and starts the pipeline.

---

## Event Flow

```
Upload File

↓

S3 Object Created Event

↓

EventBridge Rule

↓

Step Function
```

---

## Event Pattern

Only trigger when

```
Suffix = .csv
```

Ignore

```
Folders
Images
Logs
```

Only process CSV files.

---

## Why EventBridge?

Without EventBridge

```
User uploads file

↓

Someone manually starts pipeline
```

With EventBridge

```
Upload

↓

Automatic Trigger

↓

Pipeline Starts
```

---

# 3. AWS Step Functions

## What is Step Functions?

AWS Step Functions is a **workflow orchestration service**.

It controls the execution order of multiple AWS services.

Think of it as a project manager.

---

## Why do we need it?

Suppose the pipeline requires:

1. Run crawler
2. Wait
3. Run Glue Job
4. Check success
5. Send notification

Instead of writing complex code,

Step Functions manages everything.

---

## Workflow

```
Start

↓

Run Glue Crawler

↓

Wait Until Completed

↓

Run Glue Job

↓

Success?

├── Yes → SNS Success

└── No → SNS Failure
```

---

## Why Wait?

Crawler needs time to update metadata.

If Glue Job starts immediately,

```
Metadata doesn't exist

↓

Glue Job fails
```

Therefore Step Functions waits until

```
Crawler Status = READY
```

---

## Choice State

Step Functions supports

```
IF
ELSE
```

Example

```
If Crawler == RUNNING

↓

Wait 5 Seconds

↓

Check Again
```

---

## Benefits

- Workflow orchestration
- Retry mechanism
- Error handling
- Conditional execution
- Monitoring

---

# 4. AWS Glue Crawlers

## What is a Glue Crawler?

A Glue Crawler scans data and automatically discovers:

- Schema
- Columns
- Data Types
- Partitions

It stores metadata inside the Glue Data Catalog.

---

## Think of it as

```
Folder

↓

Crawler Reads Files

↓

Creates Metadata

↓

Glue Catalog
```

---

## In this Project

Three crawlers are created.

### Airport Dimension

Reads

```
airports.csv
```

Creates metadata.

---

### Flight Fact

Reads

```
Flight Fact Table
```

Creates metadata.

---

### Daily Flight Data

Reads

```
date=2024-04-09/flights.csv
```

Creates metadata.

---

## Output

Crawler creates tables like

```
Airport_Dim

Flight_Fact

Raw_Daily_Flights
```

inside Glue Catalog.

---

## Why Crawlers?

Without Crawlers

Developer writes schema manually.

With Crawlers

AWS discovers everything automatically.

---

# 5. AWS Glue ETL Jobs

## What is AWS Glue?

AWS Glue is a **serverless ETL service**.

ETL means

```
Extract

↓

Transform

↓

Load
```

---

## Extract

Read data from

```
S3
```

---

## Transform

Apply business logic.

Example

```
Filter Delay >= 60 Minutes
```

Join

```
Flights

+

Airport Dimension
```

Rename columns.

Drop unnecessary columns.

---

## Load

Store final data into

```
Amazon Redshift
```

---

## ETL Flow

```
Read Flights

↓

Filter

↓

Join Airport

↓

Join Destination Airport

↓

Rename Columns

↓

Load to Redshift
```

---

## Job Bookmark

Glue supports

```
Job Bookmark
```

Purpose

Prevent duplicate processing.

Example

Yesterday

```
date=2024-04-08
```

already processed.

Today

```
date=2024-04-09
```

Only today's data is processed.

---

## Why Glue?

- Serverless
- Spark-based
- Scalable
- Visual ETL Designer
- Incremental processing

---

# 6. Amazon Redshift

## What is Redshift?

Amazon Redshift is AWS's cloud **Data Warehouse**.

Designed for

- Analytics
- BI Reporting
- Dashboards

Not for transactional workloads.

---

## Role in this Project

Stores

```
Airport_Dim
```

and

```
Flight_Fact
```

---

## Why not query S3 directly?

Because Redshift provides

- Faster SQL
- Columnar Storage
- Compression
- Massive Parallel Processing (MPP)

---

## Fact Table Example

| Carrier | Departure City | Arrival City | Delay |
|----------|---------------|--------------|------|
| DL | Atlanta | New York | 75 |

---

## Why Denormalize?

Instead of

```
Flights

JOIN

Airport_Dim
```

every time,

Glue creates

```
Flight_Fact
```

already containing airport details.

Benefits

- Faster dashboards
- Faster SQL
- Less computation

---

# 7. Amazon SNS (Simple Notification Service)

## What is SNS?

SNS is AWS's messaging and notification service.

It sends

- Email
- SMS
- HTTP
- Lambda
- SQS

notifications.

---

## Role in this Project

After Glue Job finishes,

SNS sends

```
Pipeline Completed Successfully
```

or

```
Pipeline Failed
```

---

## Flow

```
Glue Job

↓

Success?

↓

SNS Email
```

---

## Example

```
Subject

Glue Job Completed

Message

Flight data successfully loaded into Redshift.
```

---

## Why SNS?

Developers immediately know

- Success
- Failure
- Errors

without checking AWS Console.

---

# 8. IAM Roles

## What is IAM?

IAM stands for

```
Identity and Access Management
```

It controls

Who can do

What

On which AWS service.

---

## Why do we need IAM?

AWS services cannot access each other automatically.

Permissions are required.

---

## Example

Glue wants to

```
Read S3
```

Need permission.

Glue wants to

```
Write Redshift
```

Need permission.

EventBridge wants to

```
Start Step Function
```

Need permission.

---

## Permissions Used

### Glue Role

- Read S3
- Write Redshift
- Access Glue Catalog
- Create Logs

---

### EventBridge Role

- Start Step Functions

---

### Redshift Role

- Read files from S3
- Execute COPY command

---

### SNS Role

- Publish notifications

---

## Security Principle

Always follow

```
Least Privilege Principle
```

Give only the permissions required.

Never use Administrator access unless absolutely necessary.

---

# Complete Architecture

```text
                   +----------------------+
                   |   Airport_Dim.csv    |
                   +----------+-----------+
                              |
                              |
                              ▼
                        Amazon S3
                              |
                              |
         +--------------------+------------------+
         |                                       |
         | New flights.csv uploaded              |
         ▼                                       |
                  EventBridge                    |
                       |                         |
                       ▼                         |
               Step Functions                   |
                       |                         |
        +--------------+--------------+         |
        |                             |         |
        ▼                             ▼         |
  Glue Crawler                  Wait Until Done |
        |                             |         |
        +-------------+---------------+         |
                      ▼                         |
                Glue ETL Job                    |
                      |                         |
        Filter → Join → Transform              |
                      |                         |
                      ▼                         |
              Amazon Redshift                  |
                      |                         |
                      ▼                         |
             Flight Fact Table                 |
                      |                         |
                      ▼                         |
                 Amazon SNS                    |
                      |                         |
                      ▼                         |
              Email Notification               |
```

## End-to-End Flow

1. Store airport dimension and flight files in Amazon S3.
2. Upload a new `flights.csv` file to the S3 landing zone.
3. EventBridge detects the new object creation event.
4. EventBridge triggers an AWS Step Functions workflow.
5. Step Functions starts the Glue Crawler.
6. The crawler updates metadata in the Glue Data Catalog.
7. Step Functions waits until the crawler completes successfully.
8. Step Functions starts the Glue ETL Job.
9. Glue filters, joins, transforms, and enriches the data.
10. The transformed data is loaded into Amazon Redshift.
11. Step Functions checks the job result.
12. Amazon SNS sends a success or failure notification.
````
