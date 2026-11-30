# Northwind Data Mart – End-to-End Data Engineering Project

## Project Overview

This project builds an end-to-end analytical Data Mart using the Northwind database. It implements a data engineering workflow to ingest, transform, and organize raw data into structured analytical models.

The project uses **dlt** for data ingestion, **Supabase PostgreSQL** as the data warehouse, and **dbt** for data transformation, dimensional modeling, and data quality testing.

## Architecture

```text
Northwind Database (SQLite)
          |
          v
     dlt Ingestion
          |
          v
  Supabase PostgreSQL
      (Staging Schema)
          |
          v
     dbt Transformations
          |
          v
     Staging Models
          |
          v
       Marts Layer
          |
          v
   Analytical Data Mart
```

## Technologies Used

- **Python** – Data ingestion and pipeline development.
- **dlt** – Data loading and pipeline management.
- **SQLite** – Source database.
- **Supabase PostgreSQL** – Cloud data warehouse.
- **dbt** – Data transformation and dimensional modeling.
- **SQL** – Data cleaning, transformations, joins, and aggregations.
- **Google Colab** – Development and execution environment.
- **Git & GitHub** – Version control and project documentation.

## Data Sources

The project uses seven Northwind tables:

| Table | Description |
|---|---|
| Customers | Customer information |
| Orders | Order transactions |
| Order Details | Individual order line items |
| Products | Product information |
| Categories | Product categories |
| Suppliers | Supplier information |
| Employees | Employee information |

## Project Workflow

### 1. Data Ingestion with dlt

- Connected to the Northwind SQLite database.
- Extracted data from seven source tables.
- Loaded the data into Supabase PostgreSQL.
- Organized raw data in the `staging` schema.
- Verified the ingestion through row counts.

### 2. dbt Project Setup

- Configured the dbt project.
- Connected dbt to Supabase PostgreSQL.
- Configured the dbt profile.
- Installed dbt packages and verified the connection.

### 3. Staging Layer

Created seven staging models to prepare source data for analytical transformations:

- `stg_customers`
- `stg_orders`
- `stg_order_details`
- `stg_products`
- `stg_categories`
- `stg_suppliers`
- `stg_employees`

Applied surrogate keys and standardized selected fields.

### 4. Marts Layer

Developed dimension and fact models to build the analytical Data Mart.

**Dimension Models:**
- `dim_customers`
- `dim_employees`
- `dim_products`
- `dim_suppliers`
- `dim_categories`

**Fact Models:**
- `fct_orders`
- `fct_order_details`

The `fct_order_details` model contains order-level line item information, including:

- Order and product identifiers.
- Dimension surrogate keys.
- Unit price.
- Quantity.
- Discount.
- Extended price.

Additional derived attributes include employee full names and product category names.

### 5. Data Quality Testing

Implemented dbt data tests to validate:

- Primary key uniqueness.
- Non-null constraints.
- Referential integrity between fact and dimension models.

Final Marts test results:

| Metric | Result |
|---|---:|
| Total Tests | 20 |
| Passed | 20 |
| Failed | 0 |
| Warnings | 0 |
| Errors | 0 |

## Data Volume

The `order_details` source table contains **609,283 records**, successfully transformed into the analytical fact model.

## Project Outcome

Successfully implemented an end-to-end data engineering workflow, from SQLite data ingestion to a structured analytical Data Mart in Supabase PostgreSQL.

The project demonstrates practical experience with data pipelines, cloud databases, SQL transformations, dimensional modeling, surrogate keys, and data quality testing.

---

**Author:** Houda Touahria  
**Field:** Artificial Intelligence and Data Science  
**Project:** TP6 – Northwind Data Mart with dlt and dbt
