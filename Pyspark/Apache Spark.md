# Apache Spark Introduction

> **Summary:** Apache Spark is a fast, distributed Big Data processing framework that supports **batch** and **real-time stream processing**. It integrates with the Hadoop ecosystem instead of replacing it.

---

## 1. What is Apache Spark?

Apache Spark is a **distributed data processing framework** that processes large datasets using **parallel computing**.

**Processing Types**
- **Batch Processing:** Processes stored data.
- **Stream Processing:** Processes live data in real time.

---

## 2. Prerequisites

Before learning Spark, you should know:

- **Big Data Fundamentals**
- **Hadoop Basics**
  - HDFS
  - MapReduce
  - Hive
- **Programming**
  - Java / Python / Scala
- Basic **SQL**

---

## 3. Spark Components

| Module | Purpose |
|--------|---------|
| **Spark Core** | Main processing engine |
| **Spark SQL** | Structured & SQL-based processing |
| **Spark Streaming** | Real-time stream processing |
| **MLlib** | Machine Learning |
| **GraphX** | Graph processing |

### Important for Data Engineers

- Spark Core
- Spark SQL
- Spark Streaming

---

## 4. Batch vs Stream Processing

| Batch Processing | Stream Processing |
|-----------------|-------------------|
| Processes stored data | Processes data immediately |
| Runs later | Runs continuously |
| Example: Daily reports | Example: ATM & Credit Card Transactions |

> Spark supports **both** batch and stream processing, unlike Hadoop MapReduce, which primarily supports batch processing.

---

## 5. Spark and Hadoop

Spark **does not replace Hadoop**.

Instead, it mainly replaces **MapReduce**, Hadoop's processing engine.

Spark commonly works with:

- HDFS
- Hive
- HBase
- Sqoop
- Oozie
- Flume

> Most production Spark applications run alongside Hadoop.

---

## 6. Spark Integrations

**Storage**
- HDFS
- Amazon S3

**Databases**
- HBase
- Cassandra
- MongoDB
- Oracle
- MySQL
- JDBC-compatible databases

**Analytics & ETL**
- Tableau
- MicroStrategy
- Informatica

---

## 7. Supported Languages

- Scala
- Java
- Python (PySpark)
- R

> Java, Scala, and Python are the most commonly used in industry.

---

## 8. Deployment Modes

- Standalone
- Hadoop YARN
- Apache Mesos

---

## 9. Spark Shells

| Shell | Language |
|-------|----------|
| `spark-shell` | Scala |
| `pyspark` | Python |

Used for interactive development and testing.

---

## 10. Spark APIs

| API | Description |
|-----|-------------|
| **RDD** | Low-level distributed collection |
| **DataFrame** | Structured, optimized API |
| **Dataset** | Type-safe API (Scala/Java) |

---

## 11. Transformations & Actions

### Transformations *(Lazy)*

Create new datasets.

Examples:
- `map()`
- `filter()`
- `groupBy()`
- `sort()`

### Actions *(Execute)*

Trigger execution and return results.

Examples:
- `count()`
- `show()`
- `collect()`
- `save()`

---

## 12. Lazy Evaluation

Spark delays execution until an **Action** is called.

**Execution Flow**

```
Transformations
      ↓
 Build DAG
      ↓
Action Called
      ↓
Execute Job
```

This optimization improves performance by reducing unnecessary computations.

---

# Key Takeaways

- Fast distributed Big Data processing engine.
- Supports **Batch** and **Streaming** workloads.
- Faster than Hadoop MapReduce for many workloads.
- Complements the Hadoop ecosystem.
- Major modules:
  - Spark Core
  - Spark SQL
  - Spark Streaming
- Core APIs:
  - RDD
  - DataFrame
  - Dataset
- Must understand:
  - Transformations
  - Actions
  - Lazy Evaluation

---

# Beginner Roadmap

- Apache Spark Overview
- Spark Architecture
- Spark Core
- Spark SQL
- Spark Streaming
- RDD
- DataFrame
- Dataset
- Transformations
- Actions
- Lazy Evaluation
- Hadoop Integration
- Deployment Modes
- PySpark / Scala


This version is 30–40% shorter, uses compact tables and lists, and is easier to read while saving vertical space in GitHub or Markdown viewers.