# To create PDB —>

Step 1: Connect to Root as SYSDBA

Login as a SYS user (in my case “sqlplus SYS/VSK#admin123@localhost:1521 as SYSDBA”) to create a PDB
SHOW CON_NAME;   -- should return “CDB$ROOT”
SHOW USER;  -- should return “USER is "SYS””

Step 2: Create a New PDB

CREATE PLUGGABLE DATABASE **vskpdb** ⇒ Creates a new Pluggable Database (PDB) named **`vskpdb`,** This must be executed while connected to the Container Database (CDB) as a privileged user.(point 1)
ADMIN USER **pdbadmin** IDENTIFIED BY **Admin123vsk** ⇒ Creates an administrative user named `pdbadmin` inside the new PDB (`vskpdb`) with password as `Admin123vsk` because  it need at least one admin user in a PDB to manage it. This user will have full privileges within **`vskpdb`**
FILE_NAME_CONVERT = ('C:\oracleapp\product\23ai\oradata\FREE\pdbseed\', 
'C:\oracleapp\product\23ai\oradata\FREE\vskpdb\');   ⇒ Copies and renames datafiles from an existing seed PDB (`pdbseed`) to a new directory for **`vskpdb**` .
To check the available PDB -- “SELECT name, open_mode FROM v$pdbs;”

Step 3: Open the PDB

By default, a new PDB is created in **MOUNTED** state. Open it ⇒ ALTER PLUGGABLE DATABASE **vskpdb** OPEN;
Make it auto-open on startup ⇒ ALTER PLUGGABLE DATABASE **vskpdb** SAVE STATE; (This line make sure Oracle to **remember the current state** of the PDB (typically **OPEN**). So the **next time the (CDB) is restarted**, Oracle will **automatically reopen `vskpdb`**if it was open at the time of the `SAVE STATE`.)

Step 4: Switch to the New PDB

ALTER SESSION SET CONTAINER = **vskpdb** ; 
SHOW CON_NAME;   -- should return “vskpdb”
SHOW USER;  -- should return “USER is "SYS””

Step 5: Create a User in the PDB

CREATE USER  vsklearn IDENTIFIED BY **Admin123vsk**
DEFAULT TABLESPACE users ⇒ Here I facing error because this users tablespace is not available in this newly created PDBs so I need to create a new one(as per the Step 5.1)
QUOTA UNLIMITED ON users;
GRANT CREATE SESSION, CONNECT, RESOURCE TO vsklearn ; ⇒ this will give access to create session in Oracle SQL Developer 
To check the available User  ⇒ SELECT * FROM dba_users where account_status = 'OPEN' ORDER BY username;

Step 5.1 : Create a Tablespace (”Users”) in the PDB

CREATE TABLESPACE users 
DATAFILE 'C:\oracleapp\product\23ai\oradata\FREE\vskpdb\users01.dbf'
SIZE 100M AUTOEXTEND ON NEXT 10M MAXSIZE UNLIMITED;
ALTER DATABASE DEFAULT TABLESPACE users; ⇒ make this tablespace as default for future user creation at the PDB level and also we need to logged in as SYS then alter session to vskpdb

[Things I learn while creating a PDB](Pluggable%20Database%20Concept/Things%20I%20learn%20while%20creating%20a%20PDB%20283635a48f6780dfa429eb5c0d1117c3.md)

[The words **user** and **schema** are related in Oracle, but not exactly the same.](Pluggable%20Database%20Concept/The%20words%20user%20and%20schema%20are%20related%20in%20Oracle,%20b%20283635a48f67804fa1d8ccef5b4d306b.md)

# To create a All user from db-sample-schemas-23.3:

Step 1: Connect to Root as SYSDBA

Login as a SYS user (in my case “sqlplus SYS/VSK#admin123@localhost:1521 as SYSDBA”) to create a PDB
SHOW CON_NAME;   -- should return “CDB$ROOT”
SHOW USER;  -- should return “USER is "SYS””

Step 2: Change the Container to PDB(VSKPDB)

ALTER SESSION SET CONTAINER = **vskpdb** ; 
SHOW CON_NAME;   -- should return “vskpdb”
SHOW USER;  -- should return “USER is "SYS””
Then, Run the hr_install.sql script to create the HR (human resources) schema —> @C:\Users\VSKpy\Downloads\db-sample-schemas-23.3\db-sample-schemas-23.3\human_resources\hr_install.sql 
You are prompted for:
a. password - enter an Oracle Database compliant password —> Admin123vsk
b. tablespace - if you do not enter a tablespace, the default database tablespace is used —> User

By this method I installed → customer_orders(CO), sales_history(SH)

# Oracle Connection Profiles / Saved Connections

These are called:

- **Database Connections**
- **Connection Profiles**
- **Saved Oracle Connections**

Usually created in tools like:

- [Oracle SQL Developer](https://www.oracle.com/database/sqldeveloper/?utm_source=chatgpt.com)
- SQLcl
- DBeaver
- IntelliJ Database Tool
- VS Code Oracle extensions

---

# General Connection Format

```sql
username@//host:port/service_name
```

Example:

```sql
SYSTEM@//localhost:1521/FREEPDB1
```

| Part | Meaning |
| --- | --- |
| `SYSTEM` | Oracle user/schema |
| `localhost` | Database server |
| `1521` | Oracle listener port |
| `FREEPDB1` | Oracle service name (PDB) |

# Your Connection Profiles

## CDB (Container Database) Connection

```sql
CDB_ADMIN    SYS@//localhost:1521/FREE
```

### Meaning

- Connects to the **Container Database (CDB)**
- Service name = `FREE`
- Usually used for:
    - Instance administration
    - Creating/managing PDBs
    - SYSDBA tasks

### Important

When connected here:

```sql
SHOW CON_NAME;
```

Result:

```sql
CDB$ROOT
```

---

# FREEPDB1 Connections

## SYS User

```sql
Freepdb1_SYS    SYS@//localhost:1521/FREEPDB1
```

### Purpose

- Full DBA/admin access inside `FREEPDB1`
- Usually connected using `AS SYSDBA`

---

## SYSTEM User

```sql
FREEPDB1_SYSTEM    SYSTEM@//localhost:1521/FREEPDB1
```

### Purpose

- Administrative tasks
- User creation
- Schema management

---

## pdbadmin User

```sql
pdbadmin_FREEPDB1    pdbadmin@//localhost:1521/FREEPDB1
```

### Purpose

- PDB-level administrator
- Less powerful than SYS
- Common for PDB administration

---

## Application User

```sql
vskplay    vskplay@//localhost:1521/FREEPDB1
```

### Purpose

- Normal application/schema user
- Used for tables, procedures, data, apps

---

# VSKPDB Connections

`VSKPDB` is another Pluggable Database (PDB).

---

## HR Schema

```sql
HR_VSKPDB    HR@//localhost:1521/VSKPDB
```

### Purpose

- Sample Oracle HR schema
- Used for learning SQL and joins

---

## SH Schema

```sql
SH_VSKPDB    SH@//localhost:1521/VSKPDB
```

### Purpose

- Sales History sample schema
- Used for analytics/data warehouse examples

---

## pdbadmin User

```sql
pdbadmin_VSKPDB    pdbadmin@//localhost:1521/VSKPDB
```

### Purpose

- Administrator for `VSKPDB`

---

## Custom Application User

```sql
VSKLEARN_vskpdb    VSKLEARN@//localhost:1521/VSKPDB
```

### Purpose

- Custom schema/application user
- Used for your own learning/project work

---

# Oracle Architecture (Your Setup)

```markdown
Oracle Instance (FREE)
│
├── CDB$ROOT  (service: FREE)
│   └── SYS
│
├── FREEPDB1
│   ├── SYS
│   ├── SYSTEM
│   ├── pdbadmin
│   └── vskplay
│
└── **VSKPDB**
    ├── HR
    ├── SH
    ├── pdbadmin
    └── VSKLEARN
```

---

# Important Oracle Terms

| Term | Meaning |
| --- | --- |
| CDB | Container Database |
| PDB | Pluggable Database |
| Service Name | Database endpoint name |
| Listener | Oracle network service |
| Schema | User-owned database objects |
| SYS | Highest privileged Oracle account |
| SYSTEM | Administrative Oracle account |
| pdbadmin | PDB administrator account |

---

# Quick Summary

| Connection Type | Example |
| --- | --- |
| CDB Connection | `SYS@//localhost:1521/FREE` |
| PDB Connection | `SYSTEM@//localhost:1521/FREEPDB1` |
| Schema/User Connection | `HR@//localhost:1521/VSKPDB` |
| Admin Connection | `SYS`, `SYSTEM`, `pdbadmin` |
| App/User Connection | `VSKLEARN`, `vskplay` |

# 🏛️ Oracle Database Environment Overview

---

# 📦 Oracle Architecture

```
Oracle Instance
│
├── CDB (Container Database)
│    └── Root Container
│
├── FREEPDB1 (Pluggable Database)
│
└── VSKPDB (Pluggable Database)
```

---

# 🔴 Administrative Accounts

## 1️⃣ CDB_ADMIN

```
SYS@//localhost:1521/FREE
```

### Purpose

- Root Container Administration
- Entire Oracle instance management

### Privileges

- SYSDBA
- Highest level access

### Used For

- Startup / Shutdown DB
- Create PDBs
- System-wide DBA operations
- Data dictionary access

### Avoid Using For

- Application development
- Learning SQL
- ETL testing

---

## 2️⃣ Freepdb1_SYS

```
SYS@//localhost:1521/freepdb1
```

### Purpose

- PDB-level SYS administration

### Privileges

- Full control over FREEPDB1

### Used For

- PDB maintenance
- Internal administration
- Advanced DBA tasks

---

## 3️⃣ FREEPDB1_SYSTEM

```
SYSTEM@//localhost:1521/freepdb1
```

### Purpose

- Administrative user for FREEPDB1

### Privileges

- High DBA privileges
- Safer than SYS

### Used For

- Creating users
- Granting roles
- Monitoring
- Managing schemas

### Recommended For

✅ DBA learning

---

# 🟡 PDB Admin Accounts

## 4️⃣ pdbadmin_FREEPDB1

```
pdbadmin@//localhost:1521/FREEPDB1
```

### Purpose

- Local administrator for FREEPDB1

### Scope

- Only FREEPDB1

### Used For

- PDB-specific administration
- User management
- Schema management

---

## 5️⃣ pdbadmin_VSKPDB

```
pdbadmin@//localhost:1521/VSKPDB
```

### Purpose

- Local administrator for VSKPDB

### Scope

- Only VSKPDB

### Used For

- Managing VSKPDB
- DBA operations within VSKPDB

---

# 🟢 Application / Learning Schemas

---

# 6️⃣ HR_VSKPDB

```
HR@//localhost:1521/vskpdb
```

## Purpose

Oracle Sample HR Schema

## Common Tables

```
EMPLOYEES
DEPARTMENTS
JOBS
LOCATIONS
COUNTRIES
REGIONS
```

## Best For

✅ SQL Learning

✅ Joins

✅ Window Functions

✅ Aggregations

✅ Interview Practice

---

# 7️⃣ SH_VSKPDB

```
SH@//localhost:1521/vskpdb
```

## Purpose

Sales History Data Warehouse Schema

## Common Tables

```
SALES
CUSTOMERS
PRODUCTS
TIMES
CHANNELS
```

## Best For

✅ Data Warehousing

✅ ETL Practice

✅ Analytics Queries

✅ Star Schema Learning

✅ BI Reporting

---

# 8️⃣ VSKLEARN_vskpdb

```
VSKLEARN@//localhost:1521/vskpdb
```

## Purpose

Custom Personal Learning Schema

## Best For

✅ Practice Tables

✅ PL/SQL

✅ ETL Validation

✅ Index Testing

✅ Query Optimization

✅ Stored Procedures

### Recommended Usage

⭐ Main sandbox for learning

---

# 9️⃣ vskplay

```
vskplay@//localhost:1521/freepdb1
```

## Purpose

Experimental Sandbox Schema

## Best For

✅ Temporary testing

✅ Experimental queries

✅ Drop/Create testing

✅ Risky operations

---

# 🧠 SYS vs SYSTEM

| Feature | SYS | SYSTEM |
| --- | --- | --- |
| Internal Oracle Owner | ✅ | ❌ |
| SYSDBA Access | ✅ | ❌ |
| Owns Data Dictionary | ✅ | ❌ |
| Safer for Admin Tasks | ❌ | ✅ |
| Recommended for Learning | ❌ | ⚠️ Limited |

---

# 🛡️ Recommended Usage Matrix

| Activity | Recommended Account |
| --- | --- |
| SQL Learning | `HR_VSKPDB` |
| Data Engineering Practice | `SH_VSKPDB` |
| Personal Projects | `VSKLEARN_vskpdb` |
| DBA Learning | `SYSTEM` |
| Advanced DBA Tasks | `SYS` |
| Testing Experiments | `vskplay` |

---

# 🚫 Avoid Using SYS For

```
❌ Application Development
❌ SQL Practice
❌ ETL Development
❌ Learning Queries
❌ Test Tables
```

---

# 📚 Important Oracle Concepts

| Concept | Description |
| --- | --- |
| CDB | Container Database |
| PDB | Pluggable Database |
| Schema | User-owned objects |
| SYSDBA | Highest Oracle privilege |
| Service Name | FREEPDB1 / VSKPDB |

---