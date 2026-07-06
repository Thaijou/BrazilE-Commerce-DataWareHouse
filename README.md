# Brazilian E-Commerce Data Warehouse

A complete Data Warehouse project built using the **Brazilian E-Commerce Public Dataset by Olist**. This project demonstrates how to design and implement a modern data warehouse using a multi-layer architecture (Bronze, Silver, and Gold), transforming raw CSV files into analytics-ready data.

---

## Project Overview

The goal of this project is to build an end-to-end data warehouse that follows industry best practices for data engineering and analytics.

The project includes:

* Data ingestion from multiple CSV files
* Data cleaning and validation
* ETL pipeline development
* Bronze, Silver, and Gold architecture
* Data quality checks
* Dimensional modeling (Star Schema)
* SQL transformations
* Analytics-ready datasets

---

## Dataset

This project uses the **Brazilian E-Commerce Public Dataset by Olist**, which contains real-world e-commerce data including:

* Customers
* Orders
* Order Items
* Payments
* Products
* Sellers
* Reviews
* Geolocation
* Product Categories

---

## Architecture

```text
CSV Files
    │
    ▼
Bronze Layer
(Raw Data)
    │
    ▼
Silver Layer
(Cleaned & Standardized Data)
    │
    ▼
Gold Layer
(Business-Ready Data Warehouse)
```

---

## Technologies Used

* SQL Server
* T-SQL
* Git & GitHub

---

## Project Structure

```text
Brazilian-ECommerce-DataWarehouse/
│
├── datasets/
├── scripts/
│   ├── bronze/
│   ├── silver/
│   └── gold/
├── documentation/
└── README.md
```

---

## ETL Workflow

1. Import raw CSV files
2. Load data into the Bronze layer
3. Clean and validate data in the Silver layer
4. Build dimensional models in the Gold layer
5. Prepare data for reporting and analytics

---

## Data Quality Tasks

* Handle missing values
* Remove duplicates
* Standardize data formats
* Validate relationships
* Verify business rules
* Improve data consistency

---

## Learning Objectives

This project demonstrates practical skills in:

* Data Warehousing
* ETL Development
* SQL Programming
* Data Cleaning
* Data Modeling
* Database Design
* Business Intelligence Preparation

---

## Future Improvements

* Add automated ETL pipelines
* Create Power BI dashboards
* Optimize query performance
* Implement incremental loading
* Add data quality reports

---

## License

This project is intended for educational and portfolio purposes using the publicly available Brazilian E-Commerce Public Dataset by Olist.
