## Overview

PySpark provides **two ways** to write DataFrame operations:

1. **Column API (DataFrame API)**
2. **SQL Expression API**

Both perform the same task and, in most cases, Spark generates the **same execution plan** after optimization. The difference lies in **how you express the filtering logic**.

---

# Sample DataFrame

```python
df_pyspark.show()
```

```
+------+---+---+------+
|  Name|Age|Exp|Salary|
+------+---+---+------+
|Suresh| 28|  5|  5000|
|   Ram| 31|  2|  2500|
|  Ravi| 25|  0|     0|
|  Siva| 20|  0|     0|
| Gokul| 27|  2|  3200|
+------+---+---+------+
```

---

# 1. Column API

## Definition

The **Column API** is a Python interface where every column is represented as a **Column object**.

Instead of writing SQL statements, you build expressions using Python objects.

Example:

```python
df_pyspark.filter(df_pyspark.Exp.isin([0, 2]))
```

Notice that we never write SQL.

Instead, we work directly with Python objects.

---

## Step-by-Step Execution

### Step 1

Access the column.

```python
df_pyspark.Exp
```

Output (internally)

```
Column<'Exp'>
```

This is **not** the actual values.

It is simply an object pointing to the **Exp** column.

Think of it as:

```
Column Object
      │
      ▼
Represents "Exp"
```

---

### Step 2

Call `isin()`.

```python
df_pyspark.Exp.isin([0, 2])
```

Spark builds another Column object.

Internally it becomes something similar to

```
Column<'Exp IN (0,2)'>
```

No data has been read yet.

Spark is only building a logical expression.

---

### Step 3

The expression is passed to `filter()`.

```python
df_pyspark.filter(
    df_pyspark.Exp.isin([0,2])
)
```

Now Spark knows

```
Keep rows where

Exp == 0

OR

Exp == 2
```

---

### Step 4

Spark evaluates every row.

| Name | Exp | Result |
|------|----:|:------:|
| Suresh | 5 | False |
| Ram | 2 | True |
| Ravi | 0 | True |
| Siva | 0 | True |
| Gokul | 2 | True |

Only rows marked **True** are returned.

---

## Visualization

```
Python Code
      │
      ▼
Column Object
      │
      ▼
Boolean Expression
      │
      ▼
Logical Plan
      │
      ▼
Catalyst Optimizer
      │
      ▼
Physical Plan
      │
      ▼
Execution
```

---

## Why is it called the Column API?

Because every operation begins with a **Column object**.

Examples

```python
df_pyspark.Age
```

```python
df_pyspark.Salary
```

```python
df_pyspark.Name
```

Every one of these returns

```
Column<'Age'>

Column<'Salary'>

Column<'Name'>
```

You then apply methods to those objects.

Examples

```python
df_pyspark.Age > 25
```

```python
df_pyspark.Name.contains("a")
```

```python
df_pyspark.Exp.isin([0,2])
```

Every one returns another **Column** object.

---

# Common Column API Methods

```python
df_pyspark.Name.like("S%")
```

```python
df_pyspark.Name.startswith("S")
```

```python
df_pyspark.Name.endswith("h")
```

```python
df_pyspark.Name.contains("a")
```

```python
df_pyspark.Age.between(25,30)
```

```python
df_pyspark.Salary.isNull()
```

```python
df_pyspark.Salary.isNotNull()
```

```python
df_pyspark.Exp.isin([0,2])
```

---

# Combining Conditions

Use

```python
&
```

for AND

```python
|
```

for OR

```python
~
```

for NOT

Example

```python
df_pyspark.filter(
    (df_pyspark.Age > 25) &
    (df_pyspark.Exp == 2)
)
```

---

# SQL Expression API

## Definition

Instead of building Column objects manually, you write a SQL condition as a string.

Example

```python
df_pyspark.filter(
    "Exp IN (0,2)"
)
```

Spark parses the SQL string and converts it into a logical plan.

---

## Step-by-Step Execution

### Step 1

Python sends the string

```python
"Exp IN (0,2)"
```

to Spark.

---

### Step 2

Spark SQL Parser reads the string.

```
Exp IN (0,2)
```

and converts it into an internal expression.

Conceptually

```
Exp == 0

OR

Exp == 2
```

---

### Step 3

Spark creates a logical plan.

```
Logical Plan

Filter

Exp IN (0,2)
```

---

### Step 4

Catalyst Optimizer optimizes the plan.

---

### Step 5

The optimized plan is executed.

---

## Visualization

```
SQL String
      │
      ▼
SQL Parser
      │
      ▼
Logical Plan
      │
      ▼
Catalyst Optimizer
      │
      ▼
Physical Plan
      │
      ▼
Execution
```

---

# Example Comparison

## Column API

```python
df_pyspark.filter(
    df_pyspark.Exp.isin([0,2])
)
```

---

## SQL Expression API

```python
df_pyspark.filter(
    "Exp IN (0,2)"
)
```

Both return

```
Ram
Ravi
Siva
Gokul
```

---

# How Spark Processes Both

## Column API

```
Python Code
      │
      ▼
Column Objects
      │
      ▼
Logical Plan
      │
      ▼
Catalyst Optimizer
      │
      ▼
Physical Plan
      │
      ▼
Executor
```

---

## SQL Expression API

```
SQL String
      │
      ▼
SQL Parser
      │
      ▼
Logical Plan
      │
      ▼
Catalyst Optimizer
      │
      ▼
Physical Plan
      │
      ▼
Executor
```

Notice something important:

Both paths meet at the **Logical Plan**.

After that, Spark treats them the same.

---

# Performance

Many beginners think

```
Column API is faster
```

or

```
SQL API is faster
```

This is generally **not true**.

Both produce nearly identical logical plans.

Spark's **Catalyst Optimizer** optimizes both before execution.

Therefore, in most cases:

```
Column API Performance
            =
SQL Expression Performance
```

---

# Advantages of Column API

✔ Type-safe

✔ IDE auto-completion

✔ Easier to build dynamic queries

✔ Python syntax

✔ Better integration with DataFrame transformations

Example

```python
cols = [0,2,5]

df_pyspark.filter(
    df_pyspark.Exp.isin(cols)
)
```

---

# Advantages of SQL Expression API

✔ Easy for SQL developers

✔ Shorter syntax

✔ Familiar SQL operators

Example

```python
df_pyspark.filter(
    "Age > 25 AND Exp IN (0,2)"
)
```

---

# Operator Comparison

| Column API | SQL Expression API |
|------------|--------------------|
| `==` | `=` |
| `!=` | `!=` or `<>` |
| `&` | `AND` |
| `\|` | `OR` |
| `~` | `NOT` |
| `.isin()` | `IN` |
| `.between()` | `BETWEEN` |
| `.like()` | `LIKE` |
| `.contains()` | `LIKE '%value%'` |
| `.isNull()` | `IS NULL` |
| `.isNotNull()` | `IS NOT NULL` |

---

# Which One Should You Use?

Use the **Column API** when:

- Writing PySpark applications
- Building dynamic conditions
- Using Python variables
- Chaining DataFrame operations

Example

```python
values = [0,2]

df_pyspark.filter(
    df_pyspark.Exp.isin(values)
)
```

Use the **SQL Expression API** when:

- You already know SQL
- Conditions are simple
- You're translating SQL queries into PySpark

Example

```python
df_pyspark.filter(
    "Age > 25 AND Salary > 3000"
)
```

---

# Summary

| Feature | Column API | SQL Expression API |
|---------|------------|--------------------|
| Input | Column objects | SQL string |
| Syntax | Python | SQL |
| Uses SQL parser | ❌ No | ✅ Yes |
| IDE auto-completion | ✅ Yes | ❌ No |
| Easy for SQL users | ❌ | ✅ |
| Dynamic query building | ✅ Excellent | Limited |
| Optimized by Catalyst | ✅ Yes | ✅ Yes |
| Performance | Same | Same |

---

# Key Takeaway

Although the syntax is different, both APIs ultimately generate a logical plan that is optimized by Spark's Catalyst Optimizer. In most scenarios, they execute with the same performance. Choose the API that best fits your application's style and readability requirements.

---
# Create DataFrame
df_pyspark = spark.createDataFrame([
    ("Suresh", 28, 5, 5000),
    ("Ram", 31, 2, 2500),
    ("Ravi", 25, 0, 0),
    ("Siva", 20, 0, 0),
    ("Gokul", 27, 2, 3200)],
    ["Name", "Age", "Exp", "Salary"]
)

# Column API                              # SQL Expression API

# Age > 25
df_pyspark.filter(df_pyspark.Age > 25).show()
df_pyspark.filter("Age > 25").show()

# Age = 20
df_pyspark.where(df_pyspark.Age == 20).show()
df_pyspark.where("Age = 20").show()

# Age > 25 AND Exp = 2
df_pyspark.filter((df_pyspark.Age > 25) & (df_pyspark.Exp == 2)).show()
df_pyspark.filter("Age > 25 AND Exp = 2").show()

# Age = 20 OR Salary = 5000
df_pyspark.filter((df_pyspark.Age == 20) | (df_pyspark.Salary == 5000)).show()
df_pyspark.filter("Age = 20 OR Salary = 5000").show()

# Name IN values
df_pyspark.filter(df_pyspark.Name.isin("Suresh", "Ram")).show()
df_pyspark.filter("Name IN ('Suresh', 'Ram')").show()

# Exp IN list
df_pyspark.filter(df_pyspark.Exp.isin([0, 2])).show()
df_pyspark.filter("Exp IN (0, 2)").show()

# NOT IN values
df_pyspark.filter(~df_pyspark.Name.isin(["Ravi", "Siva"])).show()
df_pyspark.filter("Name NOT IN ('Ravi', 'Siva')").show()

# IS NOT NULL
df_pyspark.filter(df_pyspark.Name.isNotNull()).show()
df_pyspark.filter("Name IS NOT NULL").show()

# LIKE pattern
df_pyspark.filter(df_pyspark.Name.like("S%")).show()
df_pyspark.filter("Name LIKE 'S%'").show()

# Contains string
df_pyspark.filter(df_pyspark.Name.contains("a")).show()
df_pyspark.filter("Name LIKE '%a%'").show()

# BETWEEN range
df_pyspark.filter(df_pyspark.Age.between(25, 30)).show()
df_pyspark.filter("Age BETWEEN 25 AND 30").show()

---

| Column API | SQL API |
|---|---|
| `df.col > x` | `"col > x"` |
| `df.col == x` | `"col = x"` |
| `&` | `AND` |
| `|` | `OR` |
| `.isin()` | `IN` |
| `~.isin()` | `NOT IN` |
| `.isNotNull()` | `IS NOT NULL` |
| `.like()` | `LIKE` |
| `.contains()` | `LIKE '%x%'` |
| `.between()` | `BETWEEN x AND y` |