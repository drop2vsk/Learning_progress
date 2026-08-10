# Parquet & Delta Lake — Compact Notes

## Why Parquet?
As data volumes grow, organizations need efficient storage for:
- Structured + unstructured data (images, videos, social media, etc.)
- Fast analytics without heavy ETL pipelines
- Multi-language support (Python, SQL, Spark, etc.)

Parquet (Apache, 2013) became the **de facto columnar storage format**.

---

# Advantages of Parquet

- 📦 **Compression** → Smaller storage footprint
- ⚡ **Fast reads** → Optimized for analytics
- 📊 **Columnar storage** → Reads only required columns
- 🌐 **Language agnostic** → Works with Python, SQL, Spark, Java, etc.
- 🔓 **Open source** → No vendor lock-in
- 🧩 **Supports complex data types**

---

# Row Store vs Column Store

## Row-based Storage
Stores data row by row.

```
Row1
Row2
Row3
...
```

### Query Example
```sql
SELECT *
FROM Sales
WHERE Country='USA'
AND Product='T-Shirt';
```

Engine scans:
- Every row
- Every column

➡️ Slow for analytics.

---

## Column-based Storage

Stores each column separately.

```
Product
Country
Price
Date
Customer
```

Engine reads only:
- Product
- Country

Skips unnecessary columns.

➡️ Faster analytical queries.

---

# What Makes Parquet Special?

Parquet stores columns **inside Row Groups**.

```
Parquet File
│
├── Row Group 1
│   ├── Product
│   ├── Country
│   └── ...
│
├── Row Group 2
│
└── Row Group 3
```

This allows skipping:
- Entire columns
- Entire row groups

---

# Projection & Predicate Pushdown

## Projection
Choosing only required columns.

```sql
SELECT Product, Country
```

Reads only those columns.

---

## Predicate

Filtering rows.

```sql
WHERE Product='T-Shirt'
```

Parquet skips row groups that don't contain matching values.

---

# Performance Comparison

### Row Store
- Scan all columns
- Scan all rows

### Column Store
- Scan required columns
- Scan all rows

### Parquet
- Scan required columns
- Scan only relevant row groups

➡️ Least amount of data read.

---

# Metadata

Each Parquet file stores metadata:

- Schema
- Min/Max values
- Column statistics
- File version

Metadata helps determine which row groups can be skipped.

---

# File Structure

```
Parquet File
│
├── Data
├── Row Groups
├── Column Metadata
└── Footer
```

Footer contains:
- Schema
- Metadata
- Statistics
- Version

---

# Performance Tip

❌ Many small Parquet files
- More metadata reads
- Slower queries

✅ Fewer larger files
- Better performance

Typical recommendation:
- Hundreds of MB per file (varies by platform)

---

# Compression

Parquet achieves high compression using encoding.

## 1. Dictionary Encoding

Repeated strings become integer IDs.

Example:

```
T-Shirt → 1
Shoes   → 2
Socks   → 3
```

Instead of storing:

```
T-Shirt
T-Shirt
T-Shirt
```

Stores:

```
1
1
1
```

Great for repeated values.

---

## 2. Run-Length Encoding (RLE)

Stores repeated values efficiently.

Instead of:

```
A A A A A A
```

Stores:

```
A × 6
```

Reduces storage further.

---

# Delta Lake

Think of:

> **Delta Lake = Parquet + Transaction Log**

Adds features missing from plain Parquet.

## Features

- ACID transactions
- INSERT
- UPDATE
- DELETE
- Version history
- Time Travel (rollback)
- Audit trail
- Concurrent writes
- Better reliability

---

# Parquet vs Delta Lake

| Parquet | Delta Lake |
|----------|------------|
| Columnar storage | Columnar storage |
| Compression | Compression |
| Fast reads | Fast reads |
| Metadata | Metadata + transaction log |
| Read-only style | Supports updates/deletes |
| No versioning | Time travel & versioning |
| No ACID | ACID compliant |

---

# Key Takeaways

- Parquet is optimized for **analytical workloads**.
- Columnar storage minimizes data scanned.
- Row groups + metadata enable **predicate pushdown**.
- Compression reduces storage costs.
- Avoid many tiny Parquet files.
- Delta Lake extends Parquet with transactions, versioning, and reliability.
- **Delta Lake = Parquet on steroids.**
```