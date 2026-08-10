1. # Identify data formats
	1. Data is a collection of facts
	2. Data structures in which this data is organized often represent **_entities_** --> such as **Table names** ( customers, products, sales orders)
	3. Each entity typically has one or more **_attributes_** or characteristics --> such as **Column names** (a customer might have a name, an address, a phone number)
		-  You can classify data as _structured_, _semi-structured_, or _unstructured_.
		1. Structured data
			 - Structured data is data that adheres to a fixed _schema_ which means the all the row in that particular column having same properties.
			 - the schema for structured data entities is _tabular_  in other words, the data is represented in one or more tables that consist of rows to represent each instance of a data entity, and columns to represent attributes of the entity.
			 - two or more table got reference reach other with _keys_ - _relational_ model;
		2. Semi-structured data
			- _Semi-structured_ data is information that has some structure, but which allows for some variation between entity instances. For example, while most customers may have an email address, some might have multiple email addresses, and some might have none at all.
			- One common format for semi-structured data is _JavaScript Object Notation_ (JSON). The example below shows a pair of JSON documents that represent customer information. Each customer document includes address and contact information, but the specific fields vary between customers.
				-  // Customer 1 -- contact files we have 2 entries 
				`{
				  "firstName": "Joe",
				  "lastName": "Jones",
				  "address":
				  {
				    "streetAddress": "1 Main St.",
				    "city": "New York",
				    "state": "NY",
				    "postalCode": "10099"
				  },
				  "contact":
				  [
				    {
				      "type": "home",
				      "number": "555 123-1234"
				    },
				    {
				      "type": "email",
				      "address": "joe@litware.com"
				    }
				  ]
				}`
				- // Customer 2 - -- contact files we have 1 entry 
				`{ "firstName": "Samir", "lastName": "Nadoy", "address": { "streetAddress": "123 Elm Pl.", "unit": "500", "city": "Seattle", "state": "WA", "postalCode": "98999" }, "contact": [ { "type": "email", "address": "samir@northwind.com" } ] }`
		3. Unstructured data
			- documents, images, audio and video data, and binary files might not have a specific structure. This kind of data is referred to as _unstructured_ data. 
			- Organizations are also increasingly working with **vector data** (also called _embeddings_)—the data type that enables AI assistants to answer questions over your own documents and data.
	4. Data stores
	    - Organizations typically store data in structured, semi-structured, or unstructured format to record details of entities (for example, customers and products), specific events (such as sales transactions), or other information in documents, images, and other formats. The stored data can then be retrieved for analysis and reporting later.
		-  There are two broad categories of data store in common use:
			- File stores
			- Databases
2. # Explore file storage
	1. The ability to store data in files is a core element of any computing system.
	2. The Files can be stored in local hard disk, USB drive or stored in Cloud
		1. most of the Organization prefer to store the data in code due to below reasons : 
			- It can be access various parts of the world
			- it is enabling cost-effective, 
			- secure,
			- reliable storage for large volumes of data.
	3. The specific file format used to store data depends on many factors, including:
		-  The type of data being stored (structured, semi-structured, or unstructured).
		-  The applications and services that need to read, write, and process the data.
		- The need for the data files to be readable by humans, or optimized for efficient storage and processing.
		- Here some of the common file format :- 
			-  Delimited text files
				- Data is often stored in plain text format with specific field delimiters and row terminators. The most common format for delimited data is comma-separated values (CSV) in which fields are separated by commas, and rows are terminated by a carriage return / new line. similar to this there is another common one as  tab-separated values (TSV), space-separated values & Fixed width data
				- Delimited text is a good choice for structured data that needs to be accessed by a wide range of applications and services in a human-readable format.
			- JavaScript Object Notation (JSON)
				- JSON is a ubiquitous format in which a hierarchical document schema is used to define data entities (objects) that have multiple attributes. Each attribute might be an object (or a collection of objects); making JSON a flexible format that's good for both structured and semi-structured data.
				- The following example shows a JSON document containing a collection of customers. Each customer has three attributes (_firstName_, _lastName_, and _contact_), and the _contact_ attribute contains a collection of objects that represent one or more contact methods (email or phone). Objects are enclosed in braces (**{..}**) and collections are enclosed in square brackets (**[..]**). Attributes are represented by _name_ **:** _value_ pairs and separated by commas (**,**).
				- `{ "customers": [ { "firstName": "Joe", "lastName": "Jones", "contact": [ { "type": "home", "number": "555 123-1234" }, { "type": "email", "address": "joe@litware.com" } ] }, { "firstName": "Samir", "lastName": "Nadoy", "contact": [ { "type": "email", "address": "samir@northwind.com" } ] } ] }`
			- Extensible Markup Language (XML)
				- XML is a human-readable data format that was popular in the 1990s and 2000s. It's largely been superseded by the less verbose JSON format, but there are still some systems that use XML to represent data. XML uses tags enclosed in angle-brackets (<../>) to define elements and attributes, as shown in this example:
				- `<Customers> <Customer name="Joe" lastName="Jones"> <ContactDetails> <Contact type="home" number="555 123-1234"/> <Contact type="email" address="joe@litware.com"/> </ContactDetails> </Customer> <Customer name="Samir" lastName="Nadoy"> <ContactDetails> <Contact type="email" address="samir@northwind.com"/> </ContactDetails> </Customer>`
			- Binary Large Object (BLOB)
				- Ultimately, all files are stored as binary data (1's and 0's), but in the human-readable formats discussed above, the bytes of binary data are mapped to printable characters (typically through a character encoding scheme such as ASCII or Unicode). Some file formats however, particularly for unstructured data, store the data as raw binary that must be interpreted by applications and rendered. Common types of data stored as binary include images, video, audio, and application-specific documents.
				- When working with data like this, data professionals often refer to the data files as _BLOBs_ (Binary Large Objects).
	4. Optimized file formats
		- While human-readable formats for structured and semi-structured data can be useful, they're typically not optimized for storage space or processing. Over time, some specialized file formats that enable compression, indexing, and efficient storage and processing have been developed. such as **_Parquet_ and _Avro_**
			- _[[Parquet File format]]_
				- Parquet is a columnar data format and the de facto standard for modern data lakehouses. It's an Apache project. A Parquet file contains row groups. Data for each column is stored together in the same row group. Each row group contains one or more chunks of data. A Parquet file includes metadata that describes the set of rows found in each chunk. An application can use this metadata to quickly locate the correct chunk for a given set of rows, and retrieve the data in the specified columns for these rows. Parquet specializes in storing and processing nested data types efficiently and supports efficient compression and encoding schemes.
			- _Avro_
				- _Avro_ is a row-based format. It was created by Apache. Each file contains a header that describes the structure of the data in the file. This header is stored as JSON. The data is stored as binary information in one or more blocks of records. An application uses the information in the header to parse the binary data and extract the fields it contains. Avro is a good format for compressing data and minimizing storage and network bandwidth requirements.
			- _Delta Lake_
				- _Delta Lake_ is an open-source storage format that builds on Parquet by adding a transaction log, which enables ACID transactions, data versioning, and reliable updates on top of files stored in a data lake.
3. # Explore databases
		A database is used to define a central system in which data can be stored and queried. In simple team, anything store the data and able retrieve it base on our requirements such as Excel, text file or dedicated system. In professional way, the dedicated system for managing data records rather than files.
	1. Relational databases
		- Relational databases are commonly used to store and query structured data. The data is stored in tables that represent entities, such as customers, products, or sales orders.
		- Each instance of an entity is assigned a **_primary key_** that uniquely identifies it; and these keys are used to reference the entity instance in other tables. For example, a customer's primary key can be referenced in a sales order record to indicate which customer placed the order.
		- This use of keys to reference data entities enables a relational database to be **_normalized_**; which in part means the elimination of duplicate data values so that, for example, the details of an individual customer are stored only once; not for each sales order the customer places.
		- The tables are managed and queried using **Structured Query Language (SQL)**, which is based on an **ANSI** standard, so it's similar across multiple database systems.
		 ![[Pasted image 20260802174549.png]]
	2.  Nonrelational databases
		- Nonrelational databases are data management systems that don’t apply a relational schema to the data.
		- it also knows as NoSQL DB, some of them even support the SQL languages
		- There are four common types of nonrelational database commonly in use.
			1. **Key-value databases**
			2. **Document databases**
			3. **Column family databases**
			4. **Graph databases**
4. # Explore transactional data processing
	1. A transactional data processing system is what most people consider the primary function of business computing. A transactional system records **_transactions_** that encapsulate specific events that the organization wants to track. A transaction could be financial, such as the movement of money between accounts in a banking system, or it might be part of a retail system, tracking payments for goods and services from customers. Think of a transaction as a small, discrete, unit of work.
	2. **OLTP** stands for **Online Transaction Processing**.
		-  It is a system designed to process **many small transactions quickly and accurately**. OLTP systems support frequent **Create, Read, Update, and Delete (CRUD)** operations while keeping data consistent.
		- ACID Properties - Every OLTP transaction follows the **ACID** principles to ensure data remains correct and reliable.
			
			| Property | Meaning | 
			|----------|---------|
			| **Atomicity** | All operations succeed or none do. |
			| **Consistency** | Database remains valid before and after the transaction. |
			| **Isolation** | Multiple transactions don't interfere with each other. |
			| **Durability** | Once committed, data is permanently saved. |
		- OLTP systems are typically used to support live applications that process business data - often referred to as **_line of business_ (LOB)** applications.
1. # Explore analytical data processing

	Analytical Data Processing is the process of examining **large amounts of historical data** to discover patterns, trends, and useful business insights.
	Unlike transactional systems, analytical systems are designed mainly for **reading and analyzing data**, not updating it.
	### Goal
	Answer business questions such as:
	
	- Which product sells the most?
	- Which region generates the highest revenue?
	- How have sales changed over the last five years?
	- Which customers are most profitable?
	
	---
	
	# Transactional Processing vs Analytical Processing
	
	| Transactional Processing (OLTP) | Analytical Processing (OLAP) |
	|---------------------------------|------------------------------|
	| Handles daily business operations | Handles business analysis |
	| Insert, Update, Delete records | Mostly Read operations |
	| Current data | Historical data |
	| Small transactions | Large complex queries |
	| Fast response for users | Fast reporting and analytics |
	
	### Example
	
	**OLTP**
	
	A customer buys a laptop.
	
	Database stores:
	
	- Customer
	- Product
	- Quantity
	- Payment
	
	Purpose:
	Record the purchase.
	
	---
	
	**OLAP**
	
	Manager wants to know:
	
	- Total laptop sales in 2025
	- Best-selling city
	- Monthly revenue trend
	
	Purpose:
	Analyze business performance.
	
	---
	
	# Analytical Data Architecture
	
	A typical analytics solution has several layers.
	
	```
	Operational Databases
		│
		▼
	  ETL Process
		│
		▼
	Data Warehouse
		│
		▼
	 OLAP Cube
		│
		▼
	Reports & Dashboards
	```
	
	---
	
	# Step 1: Operational Databases
	
	These are the databases used by applications every day.
	
	Examples:
	
	- Banking system
	- Shopping website
	- Hospital management
	- College management system
	
	These databases store live transactional data.
	
	Example:
	
	| OrderID | Customer | Product | Amount |
	|---------|----------|---------|--------|
	|101|John|Laptop|900|
	|102|Alice|Mouse|20|
	
	---
	
	# Step 2: ETL Process
	
	ETL stands for:
	
	- **E**xtract
	- **T**ransform
	- **L**oad
	
	It moves data from operational systems into a data warehouse.
	
	## Extract
	
	Collect data from different sources.
	
	Example:
	
	- SQL Database
	- Excel
	- CSV files
	- APIs
	
	---
	
	## Transform
	
	Clean and prepare the data.
	
	Examples:
	
	- Remove duplicates
	- Fix spelling mistakes
	- Convert currencies
	- Standardize date formats
	
	---
	
	## Load
	
	Store the cleaned data inside the data warehouse.
	
	---
	
	# Step 3: Data Warehouse
	
	A Data Warehouse is a central storage system designed for analytics.
	
	Characteristics:
	
	- Stores historical data
	- Optimized for reading
	- Combines data from multiple sources
	- Supports reporting and business intelligence
	
	Example:
	
	Sales
	
	Customers
	
	Products
	
	Employees
	
	Regions
	
	All stored together for analysis.
	
	---
	
	# Fact Tables and Dimension Tables
	
	A Data Warehouse commonly uses a **Star Schema**.
	
	## Fact Table
	
	Contains measurable values.
	
	Example:
	
	| ProductID | CustomerID | DateID | SalesAmount |
	|-----------|------------|---------|-------------|
	|10|5|100|500|
	
	Contains:
	
	- Sales
	- Profit
	- Quantity
	- Revenue
	
	These numeric values are called **Measures**.
	
	---
	
	## Dimension Table
	
	Contains descriptive information.
	
	Examples:
	
	Customer
	
	| CustomerID | Name | Country |
	|------------|------|---------|
	|5|John|USA|
	
	Product
	
	| ProductID | ProductName | Category |
	|-----------|-------------|----------|
	|10|Laptop|Electronics|
	
	Date
	
	| DateID | Month | Year |
	|--------|-------|------|
	|100|January|2025|
	
	Dimension tables describe the facts.
	
	---
	
	# OLAP (Online Analytical Processing)
	
	OLAP organizes warehouse data into multidimensional structures called **cubes**.
	
	A cube is **not** a physical cube.
	
	It is a logical model that lets users analyze data quickly.
	
	Dimensions may include:
	
	- Time
	- Product
	- Customer
	- Region
	
	Measures include:
	
	- Sales
	- Profit
	- Quantity
	
	Example:
	
	```
	Sales
	
		   Product
			  ▲
			  │
	Region ◄──────┼──────► Time
	```
	
	Users can analyze:
	
	- Sales by Product
	- Sales by Region
	- Sales by Month
	- Sales by Product and Region
	
	---
	
	# Why Use OLAP?
	
	OLAP provides very fast analysis because many calculations are already prepared.
	
	Managers can instantly answer questions like:
	
	- Total sales by country
	- Profit by product category
	- Monthly revenue
	- Year-over-year growth
	
	---
	
	# Reports
	
	Reports present detailed information.
	
	Examples:
	
	- Daily sales report
	- Employee attendance report
	- Customer purchase report
	
	Reports usually answer:
	
	"What happened?"
	
	---
	
	# Dashboards
	
	Dashboards provide a quick overview using visuals.
	
	Common visualizations:
	
	- Charts
	- KPIs
	- Maps
	- Gauges
	- Tables
	
	Example Dashboard
	
	```
	Sales Dashboard
	
	Revenue
	$5.2M
	
	Orders
	12,540
	
	Top Product
	Laptop
	
	Best Region
	North America
	```
	
	Dashboards help managers make quick decisions.
	
	---
	
	# Data Lake
	
	A Data Lake stores large amounts of raw data.
	
	It can contain:
	
	- Images
	- Videos
	- JSON
	- CSV
	- Audio
	- Log files
	
	Characteristics:
	
	- Stores raw data
	- Structured and unstructured data
	- Very large storage capacity
	
	Example:
	
	```
	Customer Photos
	Website Logs
	IoT Sensor Data
	PDF Files
	Videos
	```
	
	---
	
	# Complete Analytics Flow
	
	```
	Applications
	(Websites, Banking, ERP)
	
		│
		▼
	
	Operational Databases
	
		│
	
	ETL Process
	
		│
	
		▼
	
	Data Warehouse
	
		│
	
		▼
	
	OLAP Cube
	
		│
	
		▼
	
	Reports
	Dashboards
	Business Intelligence
	```
	
	---
	
	# Real-World Example
	
	Amazon records millions of purchases every day.
	
	## OLTP
	
	When you place an order:
	
	- Customer information is stored.
	- Payment is processed.
	- Inventory is updated.
	
	This is Transactional Processing.
	
	---
	
	At the end of the month, Amazon wants to know:
	
	- Best-selling products
	- Revenue by country
	- Monthly profit
	- Customer buying trends
	
	Data is moved into a Data Warehouse.
	
	Managers use OLAP and dashboards to analyze the business.
	
	This is Analytical Processing.
	
	---
	
	# Key Terms
	
	| Term | Meaning |
	|------|---------|
	| OLTP | Online Transaction Processing; handles daily operations |
	| OLAP | Online Analytical Processing; supports business analysis |
	| ETL | Extract, Transform, Load |
	| Data Warehouse | Central repository for historical analytical data |
	| Data Lake | Storage for raw structured and unstructured data |
	| Fact Table | Stores measurable business values (sales, profit, quantity) |
	| Dimension Table | Stores descriptive attributes (customer, product, date) |
	| Measure | Numeric value used in analysis |
	| Dashboard | Visual summary of key business metrics |
	| Report | Detailed presentation of business data |
	
	---
	
	# Summary
	
	- Analytical Processing analyzes historical business data.
	- Operational databases collect day-to-day transactions.
	- ETL extracts, cleans, and loads data into a Data Warehouse.
	- A Data Warehouse stores integrated historical data for analysis.
	- Fact tables contain measures, while dimension tables provide descriptive context.
	- OLAP enables fast multidimensional analysis across dimensions like Time, Product, and Region.
	- Reports and dashboards present insights that support business decision-making.