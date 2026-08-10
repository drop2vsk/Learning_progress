# Modern SQL Data Warehouse Project

## Table of Contents

1. [Chapter 1: Introduction](https://chatgpt.com/#chapter-1-introduction)
    
2. [Chapter 2: Types of SQL Projects](https://chatgpt.com/#chapter-2-types-of-sql-projects)
    
3. [Chapter 3: What Is a Data Warehouse?](https://chatgpt.com/#chapter-3-what-is-a-data-warehouse)
    
4. [Chapter 4: What Is ETL?](https://chatgpt.com/#chapter-4-what-is-etl)
    
5. [Chapter 5: Project Materials](https://chatgpt.com/#chapter-5-project-materials)
    
6. [Chapter 6: Project Plan Using Notion](https://chatgpt.com/#chapter-6-project-plan-using-notion)
    
7. [Chapter 7: Analyzing Requirements](https://chatgpt.com/#chapter-7-analyzing-requirements)
    
8. [Chapter 8: Design the Data Architecture](https://chatgpt.com/#chapter-8-design-the-data-architecture)
    
9. [Chapter 9: Choose the Right Approach](https://chatgpt.com/#chapter-9-choose-the-right-approach)
    
10. [Chapter 10: Design the Layers of the Data Warehouse](https://chatgpt.com/#chapter-10-design-the-layers-of-the-data-warehouse)
    

---

# Chapter 1: Introduction

Hey friends! Today, we are diving into something very exciting: **building a modern SQL data warehouse project**.

But this is not just any project. This is a special one.

Not only will you learn how to build a modern data warehouse from scratch, but you will also learn how these kinds of projects are implemented in real-world companies.

I'm Bar Zini, and I have built more than five successful data warehouse projects in different companies. Right now, I'm leading Big Data and AI projects at Mercedes-Benz.

I'm sharing real skills and real knowledge from complex projects.

## What You Will Learn

As a **data architect**, we will design a modern data architecture following best practices.

As a **data engineer**, you will write code to:

- Clean data
    
- Transform data
    
- Load data
    
- Prepare data for analysis
    

As a **data modeler**, you will learn the basics of data modeling, and we will create a new data model for analysis from scratch.

By the end of this project, you will have a professional portfolio project that you can showcase, for example, on LinkedIn.

Feel free to take the project, modify it, and share it with others.

And guess what? Everything is free. There are no hidden costs.

## Technologies

In this project, we will be using **SQL Server**.

However, if you prefer other databases such as **MySQL** or **PostgreSQL**, don't worry. You can still follow along.

---

# Chapter 2: Types of SQL Projects

If you want to do data analytics projects using SQL, there are three different types of projects you can work on.

## 1. Data Warehousing

Data warehousing is all about how to organize, structure, and prepare your data for data analysis.

It is the foundation of any data analytics project.

In a data warehousing project, you can learn how to:

- Organize data
    
- Integrate multiple data sources
    
- Clean and transform data
    
- Build data models
    
- Prepare data for reporting
    

## 2. Exploratory Data Analysis

The second type of project is **Exploratory Data Analysis (EDA)**.

Here, the goal is to understand the data and discover insights from datasets.

You learn how to:

- Ask the right questions
    
- Explore datasets
    
- Identify patterns
    
- Find answers using SQL
    

You can accomplish a lot using basic SQL skills.

## 3. Advanced Analytics

The final type is **Advanced Analytics**.

Here, you use advanced SQL techniques to answer business questions such as:

- Finding trends over time
    
- Comparing performance
    
- Segmenting data into different groups
    
- Generating reports for stakeholders
    

In this type of project, you are solving real business questions using advanced SQL techniques.

## What We Will Build

We are going to start with the first type of project: **SQL data warehousing**.

You will gain the following skills:

- ETL/ELT processing using SQL
    
- Data architecture
    
- Data integration
    
- Combining multiple data sources
    
- Data loading
    
- Data modeling
    

So, grab your coffee and let's jump into the project!

---

# Chapter 3: What Is a Data Warehouse?

Before we dive into the tools and the practical work, we first need to understand what exactly a **data warehouse** is and why companies build this type of data management system.

## Definition of a Data Warehouse

According to Bill Inmon, often referred to as the father of the data warehouse:

> A data warehouse is a subject-oriented, integrated, time-variant, and nonvolatile collection of data designed to support management's decision-making process.

This definition can initially be confusing, so let's break it down.

### Subject-Oriented

A data warehouse is focused on a specific business area, such as:

- Sales
    
- Customers
    
- Finance
    
- Products
    

### Integrated

A data warehouse integrates data from multiple source systems.

Usually, you do not build a warehouse for only one source. Instead, you bring data from multiple sources together.

### Time-Variant

A data warehouse can maintain historical data.

This means you can analyze how the data changed over time.

### Nonvolatile

Once data enters the data warehouse, it is generally not deleted or modified in the same way as transactional source data.

These are the fundamental characteristics of a data warehouse.

---

## What Happens Without a Data Warehouse?

Let's imagine a company that does not have a proper data management system.

Suppose the company has one source system.

A data analyst has to:

1. Access the source system.
    
2. Collect and extract the data.
    
3. Spend days or sometimes weeks transforming the raw data.
    
4. Create a report.
    
5. Share the report with stakeholders.
    

The analyst might share the report using Excel.

Now imagine another source system with another analyst.

That analyst repeats the same process and perhaps shares the results using PowerPoint.

Then there is a third system and another analyst who performs the same steps and shares the results using Power BI.

This creates many problems.

### Problem 1: Slow Processes

The process can take weeks or even months when employees manually generate reports.

### Problem 2: Inconsistent Data

Users may consume multiple reports containing different versions of the data.

For example:

- One report may be 40 days old.
    
- Another may be 10 days old.
    
- Another may be only 5 days old.
    

It becomes difficult to make reliable decisions.

### Problem 3: Human Errors

Manual processes are slow and stressful.

The more people involved in the process, the more opportunities there are for human errors.

Errors in reports can lead to bad business decisions.

### Problem 4: Big Data

If one of the source systems generates a massive amount of data, analysts may struggle to collect and process it.

In some scenarios, it may become impossible to manually retrieve the required data.

### Problem 5: Data Integration

If a stakeholder asks for an integrated report from multiple sources, manually combining all of the data becomes:

- Chaotic
    
- Time-consuming
    
- Error-prone
    
- Difficult to maintain
    

This is what can happen when a company does not have proper data management.

---

## What Happens With a Data Warehouse?

With a data warehouse, the process becomes much more organized.

Instead of having analysts manually collect the data, we introduce an important component called **ETL**.

ETL stands for:

- **Extract**
    
- **Transform**
    
- **Load**
    

ETL extracts data from source systems, applies transformations, and loads the prepared data into the data warehouse.

The data warehouse becomes a **single point of truth** for analysis and reporting.

All reports can then consume this centralized data.

This allows you to:

- Build multiple reports
    
- Integrate multiple sources
    
- Maintain historical data
    
- Reduce manual work
    
- Reduce human errors
    
- Refresh reports faster
    
- Handle large amounts of data
    

Instead of waiting weeks or months for reports, data can often be processed in hours or even minutes, depending on the architecture and technology.

---

## Data Warehouse and Different Roles

Building a data warehouse usually involves different types of professionals.

### Data Engineer

The data engineer is responsible for:

- Accessing source systems
    
- Building ETL processes
    
- Writing data pipelines
    
- Building databases
    
- Loading data into the warehouse
    

### Data Analyst

The data analyst consumes the data warehouse and is responsible for:

- Understanding business requirements
    
- Building data models
    
- Creating reports
    
- Analyzing data
    
- Sharing insights with stakeholders
    

With a data warehouse, the data team becomes more organized and can focus on delivering reliable and fresh reports.

---

## Data Warehouse Analogy

Think about a data warehouse as a **busy restaurant**.

Every day, different suppliers bring fresh ingredients:

- Vegetables
    
- Spices
    
- Meat
    
- And many other ingredients
    

The restaurant doesn't immediately throw everything into one pot.

Instead, the ingredients are:

1. Cleaned
    
2. Sorted
    
3. Organized
    
4. Stored in the appropriate place
    

Some ingredients go into the refrigerator, while others go into the freezer.

This is the preparation phase.

When an order comes in, the restaurant quickly takes the prepared ingredients, creates the dish, and serves it to the customer.

A data warehouse works in a similar way.

The raw ingredients represent the **raw data**.

The kitchen represents the **data warehouse**.

The cleaning, sorting, and storage represent the **data preparation process**.

When a report or analysis is needed, the prepared data is ready to be served.

---

# Chapter 4: What Is ETL?

Now let's zoom in and focus on **ETL**.

If you are building a data warehouse project, you may spend a significant amount of your effort building the ETL component.

ETL is one of the core elements of a data warehouse.

## What Is ETL?

Imagine that your data exists in a source system.

You want to move that data from the source to a target.

The target could be a database table or a data warehouse.

The ETL process consists of three main steps:

1. Extract
    
2. Transform
    
3. Load
    

---

## 1. Extract

The first step is **Extract**.

We identify which data we need from the source system.

For example, we might want to perform an incremental load, so we only extract a subset of the data.

During extraction, we identify the required data and pull it from the source.

The important principle is that the extracted data should remain unchanged.

The extraction process is therefore responsible for identifying and retrieving the required data.

---

## 2. Transform

The second step is **Transform**.

We take the extracted data and manipulate it to create the format required for analysis and reporting.

Transformations can include:

- Data cleansing
    
- Data integration
    
- Formatting
    
- Data normalization
    
- Data enrichment
    
- Business rules
    
- Data aggregation
    

This is usually where much of the data preparation work happens.

---

## 3. Load

The final step is **Load**.

We take the prepared data and insert it into its final destination.

For example:

```text
Source
   ↓
Extract
   ↓
Transform
   ↓
Load
   ↓
Data Warehouse
```

That is ETL in a nutshell:

> Extract the raw data, transform it into something meaningful, and finally load it into a target where it can be used.

---

## ETL in Real Projects

Real-world architectures usually contain more than just a source and a target.

Depending on the architecture, you may have multiple layers.

For example:

```text
Source
   ↓
Layer 1
   ↓
Layer 2
   ↓
Layer 3
   ↓
Layer 4
```

You do not always have to use the complete ETL process between every layer.

For example:

- Source → Layer 1: Extract and load without transformations
    
- Layer 1 → Layer 2: Extract, transform, and load
    
- Layer 2 → Layer 3: Transform and load
    
- Layer 3 → Layer 4: Load and transform
    

The exact approach depends on your data architecture.

---

## Extraction Techniques

There are different methods of extracting data.

### Pull Extraction

The target system connects to the source and pulls the required data.

### Push Extraction

The source system pushes the data to the target.

---

## Full Extraction

A **full extraction** retrieves all records from the source.

For example:

```text
Source Table
    ↓
All Records
    ↓
Data Warehouse
```

Every time the process runs, the complete dataset is extracted.

## Incremental Extraction

An **incremental extraction** identifies only new or changed data.

Instead of processing everything, we extract only what has changed.

This is generally more efficient for large datasets.

---

## Data Extraction Techniques

Some common extraction techniques include:

### Manual Extraction

A person manually accesses the source system and extracts the data.

### Database Queries

We connect directly to a database and use SQL queries to extract the required data.

### Files

Data can be delivered through files such as CSV files.

### APIs

We can connect to an API and write code to extract data.

### Streaming

If data is available through streaming technologies such as Kafka, we can use event-based streaming.

### Change Data Capture

**Change Data Capture (CDC)** can be used to identify changes in source data.

### Web Scraping

Code can be used to retrieve information from websites.

---

## Data Transformation Techniques

There are many types of transformations we can apply.

### Data Enrichment

We add additional information to the dataset.

### Data Integration

We combine multiple sources into a common data model.

### Derived Columns

We create new columns based on existing columns.

### Data Normalization

We transform codes and values into more understandable and standardized representations.

### Business Rules

We apply business-specific criteria and logic to create new values or classifications.

### Data Aggregation

We aggregate data to a different level of granularity.

### Data Cleansing

Data cleansing can include:

- Removing duplicates
    
- Filtering data
    
- Handling missing values
    
- Handling invalid values
    
- Removing unwanted spaces
    
- Casting data types
    
- Detecting outliers
    

And many other techniques.

---

## Load Processing Types

There are two major processing types.

### Batch Processing

Batch processing loads data in batches.

For example, the data warehouse might be refreshed:

- Once per day
    
- Twice per day
    
- At another scheduled interval
    

### Stream Processing

Stream processing processes changes as soon as possible.

When a change occurs in the source system, the change can flow through the data architecture.

This can support near-real-time or real-time data warehouses, although building such systems can be challenging.

---

## Full Load Methods

A full load can be implemented in several ways.

### Truncate and Insert

The target table is emptied and then all data is inserted again.

### Upsert

An upsert performs:

- Update existing records
    
- Insert new records
    

### Drop, Create, and Insert

The existing table is dropped, recreated, and then populated with data.

---

## Incremental Load Methods

Incremental loads can also use different techniques.

### Upsert

Update existing records and insert new records.

### Append

If the source is something like a log, we can simply append new records to the target table.

### Merge

A merge operation can handle:

- Updates
    
- Inserts
    
- Deletes
    

---

## Slowly Changing Dimensions

In data warehousing, we also have a concept called **Slowly Changing Dimensions (SCD)**.

SCD defines how changes to dimension data should be handled.

### SCD Type 0

No historization is performed.

The data should not change.

### SCD Type 1

The existing value is overwritten with the new value.

This means history is not preserved.

### SCD Type 2

Historical changes are preserved.

When a change arrives:

1. The old record is made inactive.
    
2. A new record is inserted.
    
3. The new record becomes active.
    

This allows us to maintain historical versions of dimension data.

---

## ETL Approach for This Project

For this project, we will use the following approach.

### Extraction

- Pull extraction
    
- Full extraction
    
- Files as the source
    

### Transformation

We will cover many different types of transformations, including:

- Data cleansing
    
- Data integration
    
- Data standardization
    
- Data normalization
    
- Data enrichment
    
- Business transformations
    
- Aggregations
    
- Derived columns
    

### Load

- Batch processing
    
- Full load
    
- Truncate and insert
    

### Historization

We will use **SCD Type 1**, meaning existing values will be overwritten rather than historically preserved.

---

# Chapter 5: Project Materials

We now have a clear understanding of what a data warehouse is, and we have finished the theory section.

The next step is to prepare our development environment.

## Project Files

The first thing you need to do is download the project materials.

The project files contain the resources required to build the SQL data warehouse.

After downloading and extracting the ZIP file, you will find a repository structure and the important **data assets**.

## Data Sources

The project contains two source systems:

- **CRM**
    
- **ERP**
    

Each source contains three CSV files.

These CSV files are the datasets we will use throughout the project.

Make sure you store the downloaded project files somewhere on your computer where you will not accidentally lose them.

---

## Git Repository

There is also a Git repository associated with the project.

You can use the repository as a reference, but during the project you will create your own repository and structure.

This allows you to:

- Track your work
    
- Commit changes
    
- Maintain project history
    
- Build a portfolio project
    

---

## Notion

We will also use **Notion** for project management.

Notion will contain:

- Main project phases
    
- Project tasks
    
- Project steps
    
- Planning information
    

---

## Project Tools

The main tools required for the project include:

### SQL Server Express

SQL Server Express allows us to run a SQL Server database locally on our computer.

### SQL Server Management Studio

SQL Server Management Studio, or SSMS, is the client application we will use to interact with SQL Server and execute SQL queries.

### GitHub

We will use GitHub to manage and store our project repository.

### Draw.io

Draw.io is a free diagramming tool that we will use to create:

- Data models
    
- Data architecture diagrams
    
- Data lineage diagrams
    
- Other project diagrams
    

### Notion

Notion will be used for project planning and task management.

Once you have downloaded the tools and created the required accounts, you are ready to continue with the project.

---

# Chapter 6: Project Plan Using Notion

Now that you have downloaded the tools and created the required accounts, it is time to move to a very important step that many people skip:

**Creating the project plan.**

For this project, we will use **Notion**.

Notion can help organize:

- Ideas
    
- Plans
    
- Resources
    
- Tasks
    
- Project progress
    

Creating a project plan is one of the keys to successfully completing a complex project.

Data warehouse projects can be complex, so having a clear plan is extremely important.

At this stage, we do not yet have a complete understanding of the final data architecture, so we will start with a rough project plan.

---

## Creating the Main Project Page

Create a new Notion page and call it:

**Data Warehouse Project**

The first thing we need to do is create the main phases or stages of the project.

Create a database table and call it something like:

**Project Epics**

An epic represents a large task or phase that requires multiple smaller tasks to complete.

For example, the initial project epics could be:

1. Requirements Analysis
    
2. Data Architecture Design
    
3. Project Initialization
    

---

## Creating Project Tasks

Next, create another table for the smaller tasks.

Call it:

**Project Tasks**

These tasks represent the smaller pieces of work that belong to each epic.

For example, under **Data Architecture Design**, we could have:

- Choose data management approach
    
- Brainstorm and design the layers
    
- Draw the data architecture
    

Under **Project Initialization**, we could have:

- Create Git repository
    
- Prepare repository structure
    
- Create database
    
- Create schemas
    

---

## Linking Epics and Tasks

Create a **relation** between the Project Epics and Project Tasks tables.

This allows each task to be associated with a specific epic.

For example:

```text
Data Architecture Design
    ├── Choose data management approach
    ├── Brainstorm and design layers
    └── Draw data architecture

Project Initialization
    ├── Create Git repository
    ├── Prepare repository structure
    └── Create database and schemas
```

---

## Task Checkboxes

Add a checkbox property to the Project Tasks table.

Whenever a task is completed, check the checkbox.

This provides a simple way to track project progress.

---

## Progress Bar

We can also create a rollup in the Project Epics table.

The rollup can calculate the percentage of completed tasks.

For example:

```text
Requirements Analysis       ████████████████████ 100%
Data Architecture Design   ████████████░░░░░░░░  60%
Project Initialization     ██████░░░░░░░░░░░░░░  30%
```

This provides a visual representation of project progress.

---

## Organizing Tasks

You can also:

- Rename properties
    
- Add icons
    
- Group tasks by epic
    
- Sort epics manually
    
- Expand or collapse task groups
    

Grouping tasks by epic makes it much easier to understand the overall project.

---

## Why Project Planning Matters

In professional companies, specialized project management tools such as Jira may be used.

For personal projects, however, a tool like Notion can be very effective.

Planning helps you:

- See the entire project
    
- Understand the big picture
    
- Break large problems into smaller tasks
    
- Track progress
    
- Stay motivated
    
- Clearly understand what needs to be done next
    

---

## Initial Project Plan

At the beginning of the project, our plan contains several major phases.

### Requirements Analysis

First, we analyze and understand the requirements.

### Data Architecture

After understanding the requirements, we:

1. Choose the data management approach.
    
2. Brainstorm and design the data warehouse layers.
    
3. Draw the data architecture.
    

### Project Initialization

Once the architecture is understood, we:

1. Create detailed project tasks.
    
2. Define naming conventions.
    
3. Create the Git repository.
    
4. Prepare the repository structure.
    
5. Create the database and schemas.
    

This is our initial project plan.

As we learn more about the project, we can add additional epics and tasks.

The next step is to start with the first epic: **Requirements Analysis**.

---

# Chapter 7: Analyzing Requirements

Analyzing the requirements is extremely important.

You need to understand what type of data warehouse you are going to build.

There is no single standard architecture that works for every project.

If you start implementing a data warehouse without understanding the requirements, you may spend a lot of time building things that are unnecessary.

Therefore, you need to understand exactly what the business requires.

---

## Project Scope

This project is divided into two main sections.

### Section 1: Data Warehouse

The first part is a **data engineering** task.

We will:

- Build the data warehouse
    
- Develop ETL processes
    
- Integrate source systems
    
- Prepare the data
    

### Section 2: Analytics and Reporting

Once the data warehouse is complete, we can move toward:

- Data analysis
    
- Business intelligence
    
- Analytics
    
- Reporting
    

For now, we will focus on the first part: building the data warehouse.

---

## Main Requirement

The main requirement is:

> Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

From this statement, we can identify several important requirements.

---

## Data Sources

We need to import data from two source systems:

- **ERP**
    
- **CRM**
    

The source data is provided as CSV files.

---

## Data Quality

We need to clean and fix data quality issues before performing analysis.

Real-world data is rarely perfect.

We may encounter:

- Missing values
    
- Invalid values
    
- Duplicate records
    
- Incorrect formats
    
- Other data quality problems
    

---

## Data Integration

We need to combine both source systems into a single user-friendly data model designed for analytics and reporting.

This means integrating the CRM and ERP data into one analytical model.

---

## Historization

The requirement says that we should focus on the latest datasets.

There is no requirement to maintain historical versions.

Therefore, we do not need to implement historization in this project.

---

## Documentation

We also need to provide clear documentation of the data model.

The documentation should support:

- Business users
    
- Analytical teams
    
- Data consumers
    

The goal is to make the data easier to understand and use.

---

## Requirements Summary

The requirements tell us that:

- We will use **SQL Server**.
    
- We have two source systems: **ERP and CRM**.
    
- The sources are provided as CSV files.
    
- The source data has data quality issues.
    
- We need to integrate the sources.
    
- We need to build a new data model for reporting.
    
- We do not need historization.
    
- We need to provide documentation.
    

With the requirements analyzed, we can close the first project epic.

The next step is to design the **data architecture**.

---

# Chapter 8: Design the Data Architecture

Designing a data architecture is similar to building a house.

Before construction starts, an architect creates a blueprint.

The blueprint defines:

- How rooms connect
    
- How the house should function
    
- How to make the structure safe
    
- How to make the house maintainable
    

Without a proper blueprint, builders may create something unstable, inefficient, or difficult to use.

The same concept applies to data projects.

A **data architect** designs how data will:

- Flow
    
- Integrate
    
- Be stored
    
- Be accessed
    
- Be consumed
    

The goal is to make sure the data warehouse is:

- Functional
    
- Scalable
    
- Maintainable
    
- Easy to understand
    

In this project, we will take the role of the data architect and design the architecture of our data warehouse.

---

## Architecture Design

The first step is to brainstorm the different approaches that could be used.

As a data architect, an important part of the job is discussing different architectural options and selecting the best design based on the project requirements.

The requirements we analyzed in the previous chapter will guide our decisions.

The next step is therefore to choose the appropriate data management approach.

---

# Chapter 9: Choose the Right Approach

When designing a data architecture, there are several major approaches to consider.

## 1. Data Warehouse

A traditional **data warehouse** is suitable when:

- The data is primarily structured.
    
- The business needs strong foundations for reporting.
    
- The main focus is business intelligence and analytics.
    

---

## 2. Data Lake

A **data lake** is more flexible.

It can store:

- Structured data
    
- Semi-structured data
    
- Unstructured data
    

For example:

- Database tables
    
- Logs
    
- Images
    
- Videos
    

A data lake is useful when the business needs to support advanced analytics or machine learning.

However, if a data lake is poorly organized, it can become a **data swamp**.

---

## 3. Data Lakehouse

A **data lakehouse** combines ideas from the data lake and data warehouse.

It provides:

- The flexibility of a data lake
    
- The organization and structure of a data warehouse
    

This has become a popular modern approach to data architecture.

---

## 4. Data Mesh

A **data mesh** takes a different approach.

Instead of having one centralized data management system, data ownership is decentralized across different domains or departments.

Each domain can build and manage its own data products and share them with others.

---

## Choosing an Approach for This Project

For this project, we will focus on building a **data warehouse**.

After choosing a data warehouse, we still need to decide how the internal layers of the warehouse should be designed.

There are several approaches we can use.

---

## Data Warehouse Architecture Approaches

### 1. Inmon Approach

The Inmon approach typically contains:

```text
Source Systems
      ↓
Staging
      ↓
Enterprise Data Warehouse
      ↓
Data Marts
      ↓
BI / Reporting
```

The staging layer contains the raw data.

The Enterprise Data Warehouse integrates the data and typically uses a normalized data model.

The final layer contains data marts designed for specific business areas, such as:

- Customers
    
- Sales
    
- Products
    

BI tools can then consume the data marts.

---

## 2. Kimball Approach

The Kimball approach aims to move more directly from staging to data marts.

```text
Source Systems
      ↓
Staging
      ↓
Data Marts
      ↓
BI / Reporting
```

This can be faster because it avoids building a separate Enterprise Data Warehouse layer.

However, there can be trade-offs.

For example, different data marts may repeat similar:

- Transformations
    
- Integrations
    
- Business logic
    

This can create inconsistencies and duplication.

---

## 3. Data Vault

Data Vault introduces a structured central data warehouse layer.

It commonly separates the warehouse into:

- Raw Vault
    
- Business Vault
    

The Raw Vault stores the original integrated data.

The Business Vault contains business rules and transformations.

The resulting data can then be prepared for data marts.

---

## 4. Medallion Architecture

The **Medallion Architecture** is a simple and modern approach.

It consists of three main layers:

```text
Bronze
  ↓
Silver
  ↓
Gold
```

### Bronze

The Bronze layer contains the original raw data.

Keeping the original data is useful for:

- Traceability
    
- Debugging
    
- Investigating source issues
    

### Silver

The Silver layer contains cleaned and standardized data.

This is where we perform data transformations and cleansing.

### Gold

The Gold layer contains business-ready data.

It can be used for:

- Reporting
    
- Business intelligence
    
- Machine learning
    
- AI
    
- Other analytical use cases
    

The Gold layer contains business-ready objects that can be shared as data products.

---

## Approach Selected for This Project

For this project, we will use:

**Data Warehouse + Medallion Architecture**

Therefore:

```text
Source Systems
      ↓
Bronze
      ↓
Silver
      ↓
Gold
      ↓
Analytics / Reporting
```

With the architectural approach selected, we can move on to designing the individual layers.

---

# Chapter 10: Design the Layers of the Data Warehouse

There is no single 100% standard set of rules for what every layer must contain.

As a data architect, you need to clearly define the purpose of each layer.

For this project, we will define the Bronze, Silver, and Gold layers.

---

## Bronze Layer

The Bronze layer stores **raw and unprocessed data** exactly as it comes from the source systems.

### Main Purpose

The main objectives are:

- Traceability
    
- Debugging
    
- Root-cause analysis
    
- Preserving the original source data
    

If something goes wrong later in the pipeline, we can return to the Bronze layer and investigate the original source data.

The Bronze layer should therefore contain **raw, untouched data**.

---

## Silver Layer

The Silver layer stores **cleaned and standardized data**.

This is where we perform basic transformations to prepare the data for the final layer.

Typical transformations include:

- Data cleansing
    
- Data standardization
    
- Data normalization
    
- Derived columns
    
- Data enrichment
    

The goal is to make the data clean and consistent.

---

## Gold Layer

The Gold layer contains **business-ready data**.

The primary goal is to provide data that can be consumed by:

- Business users
    
- Data analysts
    
- Reporting tools
    
- Analytics applications
    

Business transformations and business rules are applied in this layer.

---

# Object Types

Since we are working with a database, we generally have different types of database objects.

For this project:

|Layer|Object Type|
|---|---|
|Bronze|Tables|
|Silver|Tables|
|Gold|Views|

The Bronze and Silver layers will use tables.

The Gold layer will use views.

Using views in the final layer makes it possible to create virtual business-ready objects without requiring a separate physical load process for every Gold object.

---

# Load Methods

For this project, we will use a **full load**.

The load method will use:

**Truncate and Insert**

This means:

1. Remove the existing data from the target table.
    
2. Insert the complete dataset again.
    

### Bronze

- Full load
    
- Truncate and insert
    

### Silver

- Full load
    
- Truncate and insert
    

### Gold

The Gold layer uses views, so there is no separate load process.

---

# Data Transformations by Layer

One of the most important architectural decisions is defining which transformations belong to which layer.

## Bronze

The Bronze layer should have:

**No transformations.**

The data should not be manipulated.

If the source data is bad, the raw version should still remain available in Bronze.

---

## Silver

The Silver layer performs the main data preparation work.

We will perform:

- Data cleansing
    
- Data standardization
    
- Data normalization
    
- Derived columns
    
- Data enrichment
    

The goal is to make the data clean and standardized.

We should avoid applying business-specific transformations here whenever possible.

---

## Gold

The Gold layer is where we perform business transformations.

This can include:

- Data integration
    
- Data aggregation
    
- Business rules
    
- Business logic
    
- Analytical data modeling
    

The goal is to create data that is ready for business consumption.

---

# Data Modeling by Layer

For the Bronze and Silver layers, we will generally preserve the structure coming from the source systems.

For example, if a source system provides five tables, we will maintain those tables in the Bronze and Silver layers rather than immediately creating a completely new analytical model.

The main data model will be created in the Gold layer.

In the Gold layer, we need to decide which modeling approach to use.

Possible approaches include:

- Star schema
    
- Snowflake schema
    
- Aggregated objects
    

The appropriate approach depends on the analytical requirements.

---

# Target Audience

Another important consideration is deciding who should have access to each layer.

## Bronze

The Bronze layer should generally be accessible only to **data engineers**.

Business users and analysts should not normally work directly with raw source data.

## Silver

The Silver layer can be accessed by:

- Data engineers
    
- Data analysts
    
- Data scientists
    

However, it is still not designed for general business users.

## Gold

The Gold layer is designed for:

- Data analysts
    
- Business users
    
- Reporting tools
    
- Analytical consumers
    

Business users generally need a business-friendly representation of the data rather than the raw technical structure from the source systems.

---

# Separation of Concerns

Before continuing with the architecture design, there is an important principle every data architect should understand:

**Separation of concerns.**

The idea is to break a complex system into smaller independent components.

Each component should have a specific responsibility.

Most importantly, responsibilities should not be unnecessarily duplicated.

You should not have multiple components performing the same task.

---

## Separation of Concerns in Our Architecture

We have already applied this principle to our architecture.

Each layer has a unique responsibility.

### Bronze

Responsible for:

> Raw data storage and traceability.

### Silver

Responsible for:

> Data cleansing and standardization.

### Gold

Responsible for:

> Business transformations and business-ready data.

For example, we should not perform business transformations in Silver if we have already decided that business logic belongs in Gold.

Similarly, we should not perform data cleansing in Gold if that responsibility belongs to Silver.

---

## Avoiding Layer Skipping

The same principle applies to data loading.

If Bronze is our defined landing layer, we should not allow some source systems to load directly into Silver while others go through Bronze.

Otherwise, we would have different processing paths and duplicated responsibilities.

Instead, the architecture should consistently follow:

```text
Source Systems
      ↓
   Bronze
      ↓
   Silver
      ↓
    Gold
```

Each layer should have a clear purpose.

---

# Final Layer Design

Our final architecture decisions are:

|Aspect|Bronze|Silver|Gold|
|---|---|---|---|
|Purpose|Raw data|Clean data|Business-ready data|
|Object|Table|Table|View|
|Load|Full|Full|No load|
|Load Method|Truncate + Insert|Truncate + Insert|N/A|
|Transformations|None|Cleansing & Standardization|Business Transformations|
|Data Model|Source structure|Source structure|Analytical model|
|Main Users|Data Engineers|Engineers, Analysts, Data Scientists|Analysts & Business Users|

With these decisions, we have designed the layers of our data warehouse.

The next step is to draw the **data architecture**.

# Data Warehouse Project — Chapters 11–21

> Study notes covering **Data Architecture, Project Initialization, Naming Conventions, Git, SQL Server setup, Source Analysis, Bronze Layer, DDL, Bulk Loading, and Stored Procedures**.

---

## Table of Contents

1. [Chapter 11 — Draw the Data Architecture](https://chatgpt.com/#chapter-11--draw-the-data-architecture)
    
2. [Chapter 12 — Project Initialization](https://chatgpt.com/#chapter-12--project-initialization)
    
3. [Chapter 13 — Define Naming Conventions](https://chatgpt.com/#chapter-13--define-naming-conventions)
    
4. [Chapter 14 — Prepare the Git Repository](https://chatgpt.com/#chapter-14--prepare-the-git-repository)
    
5. [Chapter 15 — Create Database & Schemas](https://chatgpt.com/#chapter-15--create-database--schemas)
    
6. [Chapter 16 — Commit Code to Git](https://chatgpt.com/#chapter-16--commit-code-to-git)
    
7. [Chapter 17 — Build the Bronze Layer](https://chatgpt.com/#chapter-17--build-the-bronze-layer)
    
8. [Chapter 18 — Analyze Source Systems](https://chatgpt.com/#chapter-18--analyze-source-systems)
    
9. [Chapter 19 — Create DDL for Bronze Tables](https://chatgpt.com/#chapter-19--create-ddl-for-bronze-tables)
    
10. [Chapter 20 — Develop SQL Load Scripts](https://chatgpt.com/#chapter-20--develop-sql-load-scripts)
    
11. [Chapter 21 — Create Stored Procedure](https://chatgpt.com/#chapter-21--create-stored-procedure)
    
12. [Key Concepts](https://chatgpt.com/#key-concepts)
    
13. [Overall Project Flow](https://chatgpt.com/#overall-project-flow)
    

---

# Chapter 11 — Draw the Data Architecture

## Overview

A data architecture diagram explains:

- Where data comes from
    
- Where data is stored
    
- How data moves through the system
    
- How data is transformed
    
- Who consumes the data
    

There is no single standard architecture. The design should clearly communicate the project's components and data flow.

---

## Architecture Layers

The project uses three major layers:

```text
Source Systems
      ↓
Data Warehouse
      ↓
Consumers
```

### 1. Source Layer

This represents the systems where the data originates.

Common source types include:

- Databases
    
- APIs
    
- CSV files
    
- Excel files
    
- Applications
    
- CRM systems
    
- ERP systems
    

For this project, the source data consists of:

```text
CSV files
   ↓
Stored inside folders
```

Example:

```text
datasets/
├── source_crm/
│   ├── customer_info.csv
│   ├── product_info.csv
│   └── sales_details.csv
│
└── source_erp/
    ├── customer.csv
    ├── product.csv
    └── category.csv
```

---

## 2. Data Warehouse Layer

The warehouse follows the **Medallion Architecture**:

```text
Bronze → Silver → Gold
```

### Bronze Layer

Contains raw data copied from the source system.

**Purpose:**

> Store source data with minimal or no transformation.

Characteristics:

- Raw data
    
- Source-aligned structure
    
- Full load
    
- No transformations
    
- No business data model
    

---

### Silver Layer

Contains cleaned and standardized data.

**Purpose:**

> Clean, standardize, and prepare data for business modeling.

Characteristics:

- Cleaned data
    
- Standardized data
    
- Data quality improvements
    
- Transformations
    

---

### Gold Layer

Contains business-ready data.

**Purpose:**

> Provide data optimized for reporting, analytics, and business use.

Characteristics:

- Business-ready data
    
- Business-oriented names
    
- Fact tables
    
- Dimension tables
    
- Aggregations
    
- Reporting structures
    

---

## 3. Consumer Layer

Consumers access the Gold layer.

Examples:

- Business Intelligence
    
- Reporting
    
- Ad-hoc SQL analysis
    
- Machine Learning
    
- Data Analytics
    

Typical tools:

- Power BI
    
- Tableau
    
- SQL
    

---

## Overall Architecture

```text
                    SOURCE SYSTEMS
                 ┌───────────────────┐
                 │       CRM         │
                 │       ERP         │
                 └─────────┬─────────┘
                           │
                           │ CSV Files
                           ▼
                 ┌───────────────────┐
                 │      BRONZE       │
                 │                   │
                 │    Raw Data       │
                 └─────────┬─────────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │      SILVER       │
                 │                   │
                 │  Cleaned Data     │
                 └─────────┬─────────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │       GOLD        │
                 │                   │
                 │ Business-Ready    │
                 │   Fact / Dim      │
                 └─────────┬─────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
           Power BI       SQL       ML / Analytics
```

---

# Chapter 12 — Project Initialization

After defining the architecture, the project is divided into major development epics.

The three main warehouse-building epics are:

```text
Build Bronze Layer
Build Silver Layer
Build Gold Layer
```

Each layer follows a similar development process.

```text
Analysis
   ↓
Coding
   ↓
Testing
   ↓
Documentation
   ↓
Git Commit
```

This provides a consistent development workflow.

---

# Chapter 13 — Define Naming Conventions

A naming convention is a set of rules that defines how objects should be named throughout the project.

Without naming conventions, different developers may create inconsistent names.

For example:

```text
customer_info
CustomerInfo
Customer_Info
customerInfo
```

All of these could refer to the same concept.

A consistent naming convention prevents this problem.

---

## 1. Naming Style

The project uses **snake_case**.

### Rules

- Use lowercase letters
    
- Separate words using underscores
    

### Good

```text
customer_info
sales_details
product_category
```

### Avoid

```text
CustomerInfo
Customer_Info
customerInfo
```

---

## 2. Language

Choose one language for the entire project.

For this project:

```text
English
```

Avoid mixing languages between database objects.

---

## 3. Avoid Reserved Words

Do not use SQL reserved keywords as object names.

Avoid names such as:

```text
table
select
user
order
```

Use more descriptive alternatives.

---

# Table Naming Conventions

## Bronze Layer

Pattern:

```text
<source_system>_<entity>
```

Examples:

```text
crm_customer_info
crm_product_info
crm_sales_details

erp_customer
erp_product
erp_category
```

The source system is included because Bronze contains source-aligned data.

---

## Silver Layer

The Silver layer follows the same naming convention as Bronze for this project.

Examples:

```text
crm_customer_info
crm_product_info
erp_customer
erp_product
```

---

## Gold Layer

Gold contains a business-oriented data model and may combine data from multiple source systems.

Pattern:

```text
<category>_<entity>
```

Common categories include:

```text
dim
fact
agg
```

Examples:

```text
dim_customers
dim_products

fact_sales

agg_customer_sales
agg_monthly_sales
```

### Why remove the source system name?

A Gold table may combine data from multiple sources.

Example:

```text
CRM ──┐
      ├──→ dim_customers
ERP ──┘
```

Therefore, a name such as:

```text
crm_customers
```

would not accurately describe the table.

---

# Column Naming Convention

Surrogate keys should follow a consistent pattern.

Examples:

```text
customer_key
product_key
category_key
```

Technical or metadata columns can use a `dw_` prefix.

Examples:

```text
dw_load_date
dw_created_date
dw_updated_date
```

This makes it clear that these columns are created by the data warehouse process.

---

# Stored Procedure Naming

ETL stored procedures use:

```text
load_<layer>
```

Examples:

```text
load_bronze
load_silver
load_gold
```

---

# Chapter 14 — Prepare the Git Repository

Git provides:

- Version control
    
- Collaboration
    
- Change tracking
    
- Rollback capability
    
- Project history
    
- Portfolio visibility
    

A typical repository structure is:

```text
sql-data-warehouse/
│
├── datasets/
│
├── docs/
│
├── scripts/
│
├── tests/
│
└── README.md
```

---

## Folder Responsibilities

|Folder|Purpose|
|---|---|
|`datasets/`|Source data/files|
|`docs/`|Documentation|
|`scripts/`|SQL scripts|
|`tests/`|Testing scripts|
|`README.md`|Project overview|

---

# README.md

The README is the homepage of the repository.

It should contain information such as:

- Project purpose
    
- Architecture
    
- Requirements
    
- Technologies
    
- Setup instructions
    
- Usage instructions
    
- License
    
- Project/author information
    

Markdown files use the `.md` extension.

---

# Chapter 15 — Create Database & Schemas

The project uses **SQL Server**.

First, switch to the `master` database:

```sql
USE master;
```

Create the data warehouse:

```sql
CREATE DATABASE DataWarehouse;
```

Switch to the new database:

```sql
USE DataWarehouse;
```

---

# Create Schemas

The project uses three schemas:

```text
bronze
silver
gold
```

Create them:

```sql
CREATE SCHEMA bronze;
GO

CREATE SCHEMA silver;
GO

CREATE SCHEMA gold;
GO
```

---

## What Is a Schema?

A schema can be thought of as a logical container for database objects.

Instead of:

```text
DataWarehouse
├── table1
├── table2
└── table3
```

we organize tables by layer:

```text
DataWarehouse
├── bronze
│   └── tables
│
├── silver
│   └── tables
│
└── gold
    └── tables
```

---

## What Is `GO`?

`GO` is a batch separator used by SQL Server tools such as SQL Server Management Studio.

It tells the client tool to execute the preceding batch before processing the next one.

Example:

```sql
CREATE SCHEMA bronze;
GO

CREATE SCHEMA silver;
GO
```

---

# Chapter 16 — Commit Code to Git

Database initialization code should be stored in the Git repository.

Example:

```text
scripts/
└── init_database.sql
```

A good SQL script should contain:

1. Header comments
    
2. Safety checks
    
3. Database creation
    
4. Schema creation
    

---

## Header Comments

Every important SQL script should explain:

- What the script does
    
- Why it exists
    
- Important warnings
    
- Potential side effects
    

Example:

```sql
/*
=============================================================
Script: init_database.sql

Purpose:
    Creates the DataWarehouse database and its schemas.

Warning:
    This script may drop and recreate the database.
    Running it can result in data loss.
=============================================================
*/
```

### Why are warnings important?

A script that drops a database can be dangerous.

Someone may accidentally execute it against the wrong environment.

Therefore, destructive scripts should clearly communicate the risk.

---

# Chapter 17 — Build the Bronze Layer

The Bronze layer development process is:

```text
Analyze Source
      ↓
Create Tables
      ↓
Develop Load Scripts
      ↓
Validate Data
      ↓
Document
      ↓
Commit to Git
```

The main responsibility of Bronze is **data ingestion**.

It acts as a bridge:

```text
Source → Bronze
```

---

## Bronze Layer Specifications

|Property|Bronze|
|---|---|
|Purpose|Raw data|
|Object|Tables|
|Load Method|Full Load|
|Transformation|None|
|Data Model|None / Source-Aligned|

---

# Chapter 18 — Analyze Source Systems

Before writing code, understand the source system.

A good approach is to interview the source-system experts.

---

## Business Questions

Understand:

- Who owns the data?
    
- Which department owns the system?
    
- What business process does it support?
    
- What is the business purpose?
    
- Is documentation available?
    
- Is a data catalog available?
    
- What does the source data model look like?
    

---

## Technical Questions

### Where is the data stored?

Examples:

```text
SQL Server
Oracle
Azure
AWS
Files
APIs
```

---

### How Can Data Be Extracted?

Possible methods:

```text
API
CSV
Database connection
File transfer
```

---

### Full or Incremental Load?

Ask:

> Can the source support incremental extraction?

For this project:

```text
Full Load
```

---

## Data Scope

Determine:

- How much historical data is required?
    
- Is historical data already available?
    
- How many years should be loaded?
    
- Is historization required?
    

---

## Data Volume

Understand whether the source contains:

```text
MB
GB
TB
```

Large extractions can affect source-system performance.

---

## Performance Limitations

Ask:

- Are there extraction limits?
    
- Can extraction affect production performance?
    
- Are there extraction windows?
    
- Are there performance restrictions?
    

---

## Authentication and Authorization

Understand how the warehouse will access the source.

Examples:

```text
Username / Password
API Key
Token
Service Account
Connection Credentials
```

The key principle is:

> **Understand the source before designing the ingestion process.**

---

# Chapter 19 — Create DDL for Bronze Tables

DDL stands for:

> **Data Definition Language**

DDL is used to define database objects such as tables.

Before creating Bronze tables, determine:

- Column names
    
- Data types
    
- Number of columns
    
- File structure
    
- Expected data
    
- Source metadata
    

---

# Bronze Naming Example

Suppose the source is CRM and the source file is:

```text
customer_info.csv
```

The Bronze table becomes:

```text
bronze.crm_customer_info
```

Example:

```sql
CREATE TABLE bronze.crm_customer_info
(
    id          INT,
    key         VARCHAR(50),
    create_date DATE
);
```

Bronze columns remain aligned with the source system.

---

# Source Tables

Suppose we have:

```text
CRM
├── customer_info
├── product_info
└── sales_details

ERP
├── customer
├── product
└── category
```

The Bronze tables become:

```text
bronze.crm_customer_info
bronze.crm_product_info
bronze.crm_sales_details

bronze.erp_customer
bronze.erp_product
bronze.erp_category
```

Total:

```text
6 Bronze tables
```

---

# Drop-and-Recreate Pattern

SQL Server does not use the same `CREATE OR REPLACE TABLE` syntax available in some other database systems.

We can check whether a table exists before recreating it.

Example:

```sql
IF OBJECT_ID('bronze.crm_customer_info', 'U') IS NOT NULL
    DROP TABLE bronze.crm_customer_info;
GO

CREATE TABLE bronze.crm_customer_info
(
    id          INT,
    key         VARCHAR(50),
    create_date DATE
);
```

---

## `OBJECT_ID`

`OBJECT_ID()` can be used to check whether a database object exists.

The `'U'` parameter represents a user-defined table.

The logic is:

```text
Does the table exist?
        │
        ├── No ──→ Create table
        │
        └── Yes
             ↓
         Drop table
             ↓
         Create table
```

---

# Chapter 20 — Develop SQL Load Scripts

The project loads CSV files using SQL Server's:

```sql
BULK INSERT
```

`BULK INSERT` is designed to load large amounts of data from files into SQL Server efficiently.

---

# Basic `BULK INSERT`

Example:

```sql
BULK INSERT bronze.crm_customer_info
FROM 'C:\sql-data-warehouse\datasets\source_crm\customer_info.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',
    TABLOCK
);
```

---

## `FIRSTROW = 2`

The first row contains column headers.

```text
Row 1 → Column names
Row 2 → First data record
```

Therefore:

```sql
FIRSTROW = 2
```

tells SQL Server to skip the header.

---

## `FIELDTERMINATOR`

`FIELDTERMINATOR` defines the separator between fields.

For a standard CSV:

```sql
FIELDTERMINATOR = ','
```

Example:

```text
John,Doe,123
```

The delimiter is:

```text
,
```

Other files may use:

```text
;
|
#
```

Always inspect the source file before selecting the delimiter.

---

## `TABLOCK`

`TABLOCK` requests a table-level lock during the bulk operation and can improve loading performance in suitable scenarios.

---

# Full Load

The project uses a **full-load strategy**.

First, empty the Bronze table:

```sql
TRUNCATE TABLE bronze.crm_customer_info;
```

Then load the file:

```sql
BULK INSERT bronze.crm_customer_info
FROM 'C:\sql-data-warehouse\datasets\source_crm\customer_info.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',
    TABLOCK
);
```

The process is:

```text
Existing Bronze Data
        ↓
     TRUNCATE
        ↓
   Empty Table
        ↓
   BULK INSERT
        ↓
   Fresh Data
```

---

# Why Use `TRUNCATE`?

Without truncating first:

```text
Run 1 → 18,490 rows
Run 2 → 36,980 rows
Run 3 → 55,470 rows
```

The same records would be repeatedly appended.

With `TRUNCATE`:

```text
Run 1 → 18,490 rows
Run 2 → 18,490 rows
Run 3 → 18,490 rows
```

assuming the source file has not changed.

---

# Bronze Data Validation

After loading data, always validate the result.

---

## 1. Check the Data

```sql
SELECT *
FROM bronze.crm_customer_info;
```

Look for:

- Missing values
    
- Incorrect columns
    
- Unexpected values
    
- Shifted columns
    
- Incorrect data types
    

---

## 2. Count the Rows

```sql
SELECT COUNT(*)
FROM bronze.crm_customer_info;
```

Compare the database count with the source file.

For example:

```text
CSV file
├── 1 header row
└── 18,490 data rows

Database
└── 18,490 rows
```

The header is not loaded.

---

# CSV Column-Shifting Problem

One common problem when loading CSV files is incorrect column alignment.

Expected:

```text
ID | Key | First Name | Last Name
```

But incorrect delimiter handling might result in:

```text
ID | Key/First Name | Last Name
```

Possible causes include:

- Incorrect delimiter
    
- Bad CSV formatting
    
- Commas inside values
    
- Incorrect table definition
    
- Incorrect file configuration
    

Therefore, always validate the loaded data.

---

# Chapter 21 — Create Stored Procedure

The next step is to create stored procedures for the Bronze loading process.

Instead of manually executing multiple commands:

```text
TRUNCATE
BULK INSERT

TRUNCATE
BULK INSERT

TRUNCATE
BULK INSERT
```

the process can be encapsulated inside a reusable stored procedure.

Example naming:

```text
load_bronze
```

Conceptually:

```text
load_bronze
    │
    ├── CRM customer
    ├── CRM product
    ├── CRM sales
    ├── ERP customer
    ├── ERP product
    └── ERP category
```

This makes the ingestion process:

- Easier to execute
    
- Easier to maintain
    
- Easier to test
    
- Easier to automate
    
- More reusable
    

---

# Key Concepts

|Concept|Meaning|
|---|---|
|Data Architecture|Overall design of data flow and components|
|Medallion Architecture|Bronze → Silver → Gold|
|Bronze|Raw/source-aligned data|
|Silver|Cleaned and standardized data|
|Gold|Business-ready data|
|Schema|Logical container for database objects|
|DDL|Defines database structures|
|Git|Version control system|
|Naming Convention|Standard rules for object names|
|Full Load|Replace/reload all source data|
|`BULK INSERT`|Efficient file-to-SQL Server loading|
|`TRUNCATE`|Removes all rows from a table|
|`OBJECT_ID`|Checks whether a database object exists|
|`FIRSTROW`|Specifies the first row to load|
|`FIELDTERMINATOR`|Specifies the field delimiter|
|`TABLOCK`|Table-level locking during bulk loading|
|Stored Procedure|Reusable SQL program containing a process|

---

# Overall Project Flow

The concepts from Chapters 11–21 fit together as follows:

```text
┌─────────────────────────┐
│   Understand Business   │
│      Requirements       │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Design Architecture   │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│ Define Naming Standards │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Create Git Repository │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│ Create Database         │
│ + Bronze/Silver/Gold    │
│   Schemas               │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Analyze Source        │
│      Systems            │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│    Create Bronze DDL    │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│    Load Source Data     │
│      BULK INSERT        │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│    Validate Bronze      │
│         Data            │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│ Create Stored Procedure │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│       Git Commit        │
└─────────────────────────┘
```

---

# Quick Revision

### Architecture

```text
Sources → Bronze → Silver → Gold → Consumers
```

### Bronze

```text
Raw
↓
Full Load
↓
No Transformation
↓
Source-Aligned
```

### Naming

```text
snake_case
```

Bronze:

```text
source_entity
```

Gold:

```text
category_entity
```

Examples:

```text
crm_customer_info
dim_customers
fact_sales
agg_monthly_sales
```

### SQL Server Setup

```sql
USE master;

CREATE DATABASE DataWarehouse;

USE DataWarehouse;

CREATE SCHEMA bronze;
GO

CREATE SCHEMA silver;
GO

CREATE SCHEMA gold;
GO
```

### Bronze Loading

```sql
TRUNCATE TABLE bronze.crm_customer_info;

BULK INSERT bronze.crm_customer_info
FROM 'C:\path\customer_info.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',
    TABLOCK
);
```

### Validation

```sql
SELECT *
FROM bronze.crm_customer_info;

SELECT COUNT(*)
FROM bronze.crm_customer_info;
```

---

# Important Takeaways

1. **Design before coding.**
    
2. **Understand source systems before building ingestion.**
    
3. **Use consistent naming conventions from day one.**
    
4. **Use Git to track all project code and documentation.**
    
5. **Separate the warehouse into Bronze, Silver, and Gold schemas.**
    
6. **Bronze should preserve source data with minimal transformation.**
    
7. **Use full loading when the project requires a complete refresh.**
    
8. **Validate both data content and row counts after ingestion.**
    
9. **Document potentially destructive SQL scripts.**
    
10. **Use stored procedures to make repeated ETL processes reusable.**