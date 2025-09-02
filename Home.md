<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📊 Data Warehouse Project Wiki</h1>
<p>Welcome to the official wiki for the <strong>Data Warehouse Project</strong>. This documentation provides a detailed guide for contributors, data engineers, and analysts to understand, set up, and extend the project.</p>
<hr>
<h2>📖 Home Page (Overview)</h2>
<h3> Introduction</h3>
<p>This project demonstrates a modern <strong>Data Warehouse solution</strong> following the <strong>Medallion Architecture</strong> (Bronze → Silver → Gold) in SQL Server. It highlights best practices in <strong>ETL pipeline development, data modeling, and analytics reporting</strong>.</p>
<h3>Purpose of the Project</h3>
<ul>
<li>
<p>Consolidate <strong>ERP and CRM</strong> data sources.</p>
</li>
<li>
<p>Ensure <strong>data quality, standardization, and integration</strong>.</p>
</li>
<li>
<p>Provide a <strong>business-ready star schema</strong> for analytics and BI.</p>
</li>
<li>
<p>Demonstrate end-to-end <strong>data engineering lifecycle</strong>.</p>
</li>
</ul>
<h3>Key Technologies &amp; Tools</h3>
<ul>
<li>
<p><strong>SQL Server Express</strong> – Data warehouse engine</p>
</li>
<li>
<p><strong>SQL Server Management Studio (SSMS)</strong> – Database management</p>
</li>
<li>
<p><strong>GitHub</strong> – Version control &amp; collaboration</p>
</li>
<li>
<p><strong>DrawIO</strong> – Data architecture diagrams</p>
</li>
<li>
<p><strong>Notion</strong> – Task organization</p>
</li>
<li>
<p><strong>CSV datasets</strong> – Source system data</p>
</li>
</ul>
<h3>Repository Navigation</h3>
<ul>
<li>
<p><code inline="">README.docx</code> – High-level overview and requirements</p>
</li>
<li>
<p><code inline="">ddl_bronze.sql</code>, <code inline="">ddl_silver.sql</code>, <code inline="">ddl_gold.sql</code> – Schema definitions</p>
</li>
<li>
<p><code inline="">proc_load_bronze.sql</code>, <code inline="">proc_load_silver.sql</code> – ETL stored procedures</p>
</li>
<li>
<p><code inline="">Data Dictionary - DWH.pdf</code> – Gold layer metadata</p>
</li>
<li>
<p><code inline="">data_architecture.png</code> – Architecture diagram</p>
</li>
</ul>
<p>➡️ Next: <a href="https://chatgpt.com/c/Architecture.md">Architecture</a></p>
<hr>
<h2>🏗️ Architecture</h2>
<h3>Medallion Architecture</h3>
<p>The project adopts the <strong>three-layer Medallion Architecture</strong>:</p>
<ul>
<li>
<p><strong>Bronze Layer</strong> – Raw ingestion from source CSV files.</p>
</li>
<li>
<p><strong>Silver Layer</strong> – Cleaned, standardized, and transformed data.</p>
</li>
<li>
<p><strong>Gold Layer</strong> – Business-ready star schema for analytics.</p>
</li>
</ul>
<h3>Data Flow</h3>
<ol>
<li>
<p><strong>Source Systems</strong> → CSV files from ERP &amp; CRM.</p>
</li>
<li>
<p><strong>Bronze</strong> → Ingest raw data using bulk insert.</p>
</li>
<li>
<p><strong>Silver</strong> → Apply cleansing, normalization, and transformations.</p>
</li>
<li>
<p><strong>Gold</strong> → Build star schema with fact and dimension views.</p>
</li>
</ol>
<h3>Diagram</h3>
<p><img src="https://chatgpt.com/data_architecture.png" alt="Data Architecture"></p>
<p>➡️ Next: <a href="https://chatgpt.com/c/Database-Schemas.md">Database Schemas</a></p>
<hr>
<h2>🗂️ Database Schemas</h2>
<h3>Bronze Layer (Raw Ingestion)</h3>
<p>Defined in <code inline="">ddl_bronze.sql</code>:</p>
<pre><code class="language-sql">CREATE TABLE bronze.crm_cust_info (
    cst_id INT,
    cst_key NVARCHAR(50),
    cst_firstname NVARCHAR(50),
    cst_lastname NVARCHAR(50),
    cst_marital_status NVARCHAR(50),
    cst_gndr NVARCHAR(50),
    cst_create_date DATE
);
</code></pre>
<ul>
<li>
<p>Direct mapping from CRM/ERP CSVs.</p>
</li>
<li>
<p>No transformations applied.</p>
</li>
</ul>
<h3>Silver Layer (Cleansed Data)</h3>
<p>Defined in <code inline="">ddl_silver.sql</code>:</p>
<pre><code class="language-sql">CREATE TABLE silver.crm_cust_info (
    cst_id INT,
    cst_key NVARCHAR(50),
    cst_firstname NVARCHAR(50),
    cst_lastname NVARCHAR(50),
    cst_marital_status NVARCHAR(50),
    cst_gndr NVARCHAR(50),
    cst_create_date DATE,
    dwh_create_date DATETIME2 DEFAULT GETDATE()
);
</code></pre>
<ul>
<li>
<p>Standardized <strong>gender</strong> and <strong>marital status</strong> values.</p>
</li>
<li>
<p>Deduplicated to latest record per customer.</p>
</li>
</ul>
<h3>Gold Layer (Star Schema)</h3>
<p>Defined in <code inline="">ddl_gold.sql</code>:</p>
<ul>
<li>
<p><strong>Dimensions</strong>: <code inline="">gold.dim_customers</code>, <code inline="">gold.dim_products</code></p>
</li>
<li>
<p><strong>Fact</strong>: <code inline="">gold.fact_sales</code></p>
</li>
</ul>
<pre><code class="language-sql">CREATE VIEW gold.fact_sales AS
SELECT
    sd.sls_ord_num  AS order_number,
    pr.product_key  AS product_key,
    cu.customer_key AS customer_key,
    sd.sls_order_dt AS order_date,
    sd.sls_ship_dt  AS shipping_date,
    sd.sls_due_dt   AS due_date,
    sd.sls_sales    AS sales_amount,
    sd.sls_quantity AS quantity,
    sd.sls_price    AS price
FROM silver.crm_sales_details sd
LEFT JOIN gold.dim_products pr ON sd.sls_prd_key = pr.product_number
LEFT JOIN gold.dim_customers cu ON sd.sls_cust_id = cu.customer_id;
</code></pre>
<p>➡️ Next: <a href="https://chatgpt.com/c/ETL-Processes.md">ETL Processes</a></p>
<hr>
<h2>⚙️ ETL Processes</h2>
<h3>Bronze Load (<code inline="">proc_load_bronze.sql</code>)</h3>
<ul>
<li>
<p>Uses <strong><code inline="">BULK INSERT</code></strong> to load raw CSV data.</p>
</li>
<li>
<p>Steps:</p>
<ol>
<li>
<p>Truncate Bronze tables.</p>
</li>
<li>
<p>Load CRM datasets (<code inline="">cust_info.csv</code>, <code inline="">prd_info.csv</code>, <code inline="">sales_details.csv</code>).</p>
</li>
<li>
<p>Load ERP datasets (<code inline="">loc_a101.csv</code>, <code inline="">cust_az12.csv</code>, <code inline="">px_cat_g1v2.csv</code>).</p>
</li>
</ol>
</li>
</ul>
<pre><code class="language-sql">BULK INSERT bronze.crm_cust_info
FROM 'C:\sql\dwh_project\datasets\source_crm\cust_info.csv'
WITH (FIRSTROW = 2, FIELDTERMINATOR = ',', TABLOCK);
</code></pre>
<h3>Silver Load (<code inline="">proc_load_silver.sql</code>)</h3>
<ul>
<li>
<p>Transforms Bronze → Silver.</p>
</li>
<li>
<p>Key transformations:</p>
<ul>
<li>
<p><strong>Customer data</strong>: Deduplication &amp; normalization of gender/marital status.</p>
</li>
<li>
<p><strong>Products</strong>: Derive <code inline="">cat_id</code> from product key; map product line codes.</p>
</li>
<li>
<p><strong>Sales</strong>: Recalculate sales if inconsistent.</p>
</li>
<li>
<p><strong>ERP data</strong>: Standardize country codes; fix birthdates.</p>
</li>
</ul>
</li>
</ul>
<p>➡️ Next: <a href="https://chatgpt.com/c/Data-Dictionary.md">Data Dictionary</a></p>
<hr>
<h2>📚 Data Dictionary (Gold Layer)</h2>
<h3><code inline="">gold.dim_customers</code></h3>

Column | Data Type | Description
-- | -- | --
customer_key | INT | Surrogate key
customer_id | INT | Unique ID
customer_number | NVARCHAR(50) | Business customer number
first_name | NVARCHAR(50) | Customer first name
last_name | NVARCHAR(50) | Customer last name
country | NVARCHAR(50) | Country of residence
marital_status | NVARCHAR(50) | Marital status
gender | NVARCHAR(50) | Gender
birthdate | DATE | Date of birth
create_date | DATE | Record creation date


<p>➡️ Next: <a href="https://chatgpt.com/c/Usage-Guide.md">Usage Guide</a></p>
<hr>
<h2>🚀 Usage Guide</h2>
<h3>Setup Requirements</h3>
<ul>
<li>
<p><strong>SQL Server Express</strong> installed</p>
</li>
<li>
<p><strong>SSMS</strong> for execution</p>
</li>
<li>
<p>Dataset files in <code inline="">C:\sql\dwh_project\datasets\</code></p>
</li>
</ul>
<h3>Execution Order</h3>
<ol>
<li>
<p>Run <code inline="">ddl_bronze.sql</code></p>
</li>
<li>
<p>Run <code inline="">proc_load_bronze.sql</code></p>
</li>
<li>
<p>Run <code inline="">ddl_silver.sql</code></p>
</li>
<li>
<p>Run <code inline="">proc_load_silver.sql</code></p>
</li>
<li>
<p>Run <code inline="">ddl_gold.sql</code></p>
</li>
</ol>
<h3>Example Queries</h3>
<pre><code class="language-sql">-- Top 5 customers by sales
SELECT c.first_name, c.last_name, SUM(f.sales_amount) AS total_sales
FROM gold.fact_sales f
JOIN gold.dim_customers c ON f.customer_key = c.customer_key
GROUP BY c.first_name, c.last_name
ORDER BY total_sales DESC
OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY;
</code></pre>
<p>➡️ Next: <a href="https://chatgpt.com/c/Analytics-Reporting.md">Analytics &amp; Reporting</a></p>
<hr>
<h2>📈 Analytics &amp; Reporting</h2>
<ul>
<li>
<p><strong>Customer Behavior</strong>: Identify top buyers, demographics.</p>
</li>
<li>
<p><strong>Product Performance</strong>: Analyze sales by category, product line.</p>
</li>
<li>
<p><strong>Sales Trends</strong>: Time-series analysis of sales.</p>
</li>
</ul>
<h3>Example Query: Sales by Category</h3>
<pre><code class="language-sql">SELECT p.category, SUM(f.sales_amount) AS revenue
FROM gold.fact_sales f
JOIN gold.dim_products p ON f.product_key = p.product_key
GROUP BY p.category
ORDER BY revenue DESC;
</code></pre>
<p>➡️ Next: <a href="https://chatgpt.com/c/Contributing-License.md">Contributing &amp; License</a></p>
<hr>
<h2>🤝 Contributing &amp; License</h2>
<h3>Contributing Guidelines</h3>
<ul>
<li>
<p>Fork the repo</p>
</li>
<li>
<p>Create feature branches</p>
</li>
<li>
<p>Submit pull requests with clear commit messages</p>
</li>
</ul>
<h3>License</h3>
<p>This project is licensed under the <strong>MIT License</strong>. You’re free to use, modify, and distribute with attribution.</p>
<hr></body></html><!--EndFragment-->
</body>
</html># 📊 Data Warehouse and Analytics Project Wiki

Welcome to the official wiki for the **Data Warehouse and Analytics Project**. This documentation provides a detailed guide for contributors, data engineers, and analysts to understand, set up, and extend the project.

---

## 📖 Home Page (Overview)

### High-Level Introduction

This project demonstrates a modern **Data Warehouse solution** following the **Medallion Architecture** (Bronze → Silver → Gold) in SQL Server. It highlights best practices in **ETL pipeline development, data modeling, and analytics reporting**.

### Purpose of the Project

* Consolidate **ERP and CRM** data sources.
* Ensure **data quality, standardization, and integration**.
* Provide a **business-ready star schema** for analytics and BI.
* Demonstrate end-to-end **data engineering lifecycle**.

### Key Technologies & Tools

* **SQL Server Express** – Data warehouse engine
* **SQL Server Management Studio (SSMS)** – Database management
* **GitHub** – Version control & collaboration
* **DrawIO** – Data architecture diagrams
* **Notion** – Task organization
* **CSV datasets** – Source system data

### Repository Navigation

* `README.docx` – High-level overview and requirements
* `ddl_bronze.sql`, `ddl_silver.sql`, `ddl_gold.sql` – Schema definitions
* `proc_load_bronze.sql`, `proc_load_silver.sql` – ETL stored procedures
* `Data Dictionary - DWH.pdf` – Gold layer metadata
* `data_architecture.png` – [Architecture](https://chatgpt.com/c/Architecture.md) diagram

➡️ Next: [Architecture](Architecture.md)

---

## 🏗️ Architecture

### Medallion Architecture

The project adopts the **three-layer Medallion Architecture**:

* **Bronze Layer** – Raw ingestion from source CSV files.
* **Silver Layer** – Cleaned, standardized, and transformed data.
* **Gold Layer** – Business-ready star schema for analytics.

### Data Flow

1. **Source Systems** → CSV files from ERP & CRM.
2. **Bronze** → Ingest raw data using bulk insert.
3. **Silver** → Apply cleansing, normalization, and transformations.
4. **Gold** → Build star schema with fact and dimension views.

### Diagram

![Data Architecture](../data_architecture.png)

➡️ Next: [[Database Schemas](https://chatgpt.com/c/Database-Schemas.md)](Database-Schemas.md)

---

## 🗂️ Database Schemas

### Bronze Layer (Raw Ingestion)

Defined in `ddl_bronze.sql`:

```sql
CREATE TABLE bronze.crm_cust_info (
    cst_id INT,
    cst_key NVARCHAR(50),
    cst_firstname NVARCHAR(50),
    cst_lastname NVARCHAR(50),
    cst_marital_status NVARCHAR(50),
    cst_gndr NVARCHAR(50),
    cst_create_date DATE
);
```

* Direct mapping from CRM/ERP CSVs.
* No transformations applied.

### Silver Layer (Cleansed Data)

Defined in `ddl_silver.sql`:

```sql
CREATE TABLE silver.crm_cust_info (
    cst_id INT,
    cst_key NVARCHAR(50),
    cst_firstname NVARCHAR(50),
    cst_lastname NVARCHAR(50),
    cst_marital_status NVARCHAR(50),
    cst_gndr NVARCHAR(50),
    cst_create_date DATE,
    dwh_create_date DATETIME2 DEFAULT GETDATE()
);
```

* Standardized **gender** and **marital status** values.
* Deduplicated to latest record per customer.

### Gold Layer (Star Schema)

Defined in `ddl_gold.sql`:

* **Dimensions**: `gold.dim_customers`, `gold.dim_products`
* **Fact**: `gold.fact_sales`

```sql
CREATE VIEW gold.fact_sales AS
SELECT
    sd.sls_ord_num  AS order_number,
    pr.product_key  AS product_key,
    cu.customer_key AS customer_key,
    sd.sls_order_dt AS order_date,
    sd.sls_ship_dt  AS shipping_date,
    sd.sls_due_dt   AS due_date,
    sd.sls_sales    AS sales_amount,
    sd.sls_quantity AS quantity,
    sd.sls_price    AS price
FROM silver.crm_sales_details sd
LEFT JOIN gold.dim_products pr ON sd.sls_prd_key = pr.product_number
LEFT JOIN gold.dim_customers cu ON sd.sls_cust_id = cu.customer_id;
```

➡️ Next: [[ETL Processes](https://chatgpt.com/c/ETL-Processes.md)](ETL-Processes.md)

---

## ⚙️ ETL Processes

### Bronze Load (`proc_load_bronze.sql`)

* Uses **`BULK INSERT`** to load raw CSV data.
* Steps:

  1. Truncate Bronze tables.
  2. Load CRM datasets (`cust_info.csv`, `prd_info.csv`, `sales_details.csv`).
  3. Load ERP datasets (`loc_a101.csv`, `cust_az12.csv`, `px_cat_g1v2.csv`).

```sql
BULK INSERT bronze.crm_cust_info
FROM 'C:\sql\dwh_project\datasets\source_crm\cust_info.csv'
WITH (FIRSTROW = 2, FIELDTERMINATOR = ',', TABLOCK);
```

### Silver Load (`proc_load_silver.sql`)

* Transforms Bronze → Silver.
* Key transformations:

  * **Customer data**: Deduplication & normalization of gender/marital status.
  * **Products**: Derive `cat_id` from product key; map product line codes.
  * **Sales**: Recalculate sales if inconsistent.
  * **ERP data**: Standardize country codes; fix birthdates.

➡️ Next: [[Data Dictionary](https://chatgpt.com/c/Data-Dictionary.md)](Data-Dictionary.md)

---

## 📚 Data Dictionary (Gold Layer)

### `gold.dim_customers`

| Column           | Data Type    | Description              |
| ---------------- | ------------ | ------------------------ |
| customer\_key    | INT          | Surrogate key            |
| customer\_id     | INT          | Unique ID                |
| customer\_number | NVARCHAR(50) | Business customer number |
| first\_name      | NVARCHAR(50) | Customer first name      |
| last\_name       | NVARCHAR(50) | Customer last name       |
| country          | NVARCHAR(50) | Country of residence     |
| marital\_status  | NVARCHAR(50) | Marital status           |
| gender           | NVARCHAR(50) | Gender                   |
| birthdate        | DATE         | Date of birth            |
| create\_date     | DATE         | Record creation date     |

### `gold.dim_products`

| Column                | Data Type    | Description                     |
| --------------------- | ------------ | ------------------------------- |
| product\_key          | INT          | Surrogate key                   |
| product\_id           | INT          | Unique product ID               |
| product\_number       | NVARCHAR(50) | Product code                    |
| product\_name         | NVARCHAR(50) | Product description             |
| category\_id          | NVARCHAR(50) | Product category ID             |
| category              | NVARCHAR(50) | Product category                |
| subcategory           | NVARCHAR(50) | Product subcategory             |
| maintenance\_required | NVARCHAR(50) | Maintenance flag                |
| cost                  | INT          | Product cost                    |
| product\_line         | NVARCHAR(50) | Product line                    |
| start\_date           | DATE         | Product availability start date |

### `gold.fact_sales`

| Column         | Data Type    | Description             |
| -------------- | ------------ | ----------------------- |
| order\_number  | NVARCHAR(50) | Sales order number      |
| product\_key   | INT          | Links to dim\_products  |
| customer\_key  | INT          | Links to dim\_customers |
| order\_date    | DATE         | Order date              |
| shipping\_date | DATE         | Shipping date           |
| due\_date      | DATE         | Payment due date        |
| sales\_amount  | INT          | Total sale amount       |
| quantity       | INT          | Quantity ordered        |
| price          | INT          | Unit price              |

➡️ Next: [[Usage Guide](https://chatgpt.com/c/Usage-Guide.md)](Usage-Guide.md)

---

## 🚀 Usage Guide

### Setup Requirements

* **SQL Server Express** installed
* **SSMS** for execution
* Dataset files in `C:\sql\dwh_project\datasets\`

### Execution Order

1. Run `ddl_bronze.sql`
2. Run `proc_load_bronze.sql`
3. Run `ddl_silver.sql`
4. Run `proc_load_silver.sql`
5. Run `ddl_gold.sql`

### Example Queries

```sql
-- Top 5 customers by sales
SELECT c.first_name, c.last_name, SUM(f.sales_amount) AS total_sales
FROM gold.fact_sales f
JOIN gold.dim_customers c ON f.customer_key = c.customer_key
GROUP BY c.first_name, c.last_name
ORDER BY total_sales DESC
OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY;
```

➡️ Next: [[Analytics & Reporting](https://chatgpt.com/c/Analytics-Reporting.md)](Analytics-Reporting.md)

---

## 📈 Analytics & Reporting

* **Customer Behavior**: Identify top buyers, demographics.
* **Product Performance**: Analyze sales by category, product line.
* **Sales Trends**: Time-series analysis of sales.

### Example Query: Sales by Category

```sql
SELECT p.category, SUM(f.sales_amount) AS revenue
FROM gold.fact_sales f
JOIN gold.dim_products p ON f.product_key = p.product_key
GROUP BY p.category
ORDER BY revenue DESC;
```

➡️ Next: [[Contributing & License](https://chatgpt.com/c/Contributing-License.md)](Contributing-License.md)

---

## 🤝 Contributing & License

### Contributing Guidelines

* Fork the repo
* Create feature branches
* Submit pull requests with clear commit messages

### License

This project is licensed under the **MIT License**. You’re free to use, modify, and distribute with attribution.

---