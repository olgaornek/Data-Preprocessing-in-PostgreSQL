# TTC Route and Price Optimization — Data Preprocessing (Silver Layer)

## Overview
This repository presents the data preprocessing phase of the **TTC Route and Price Optimization** capstone project. Implemented in **PostgreSQL** within the **Silver layer of a Medallion Architecture**, this pipeline cleans, validates, filters, and structures Toronto Transit Commission (TTC) GTFS transit data—processing **4,450,149 initial rows** across **4 dimension tables and 1 fact table** into an analysis-ready Star Schema.

To ensure full traceability and data integrity, every preprocessing stage is tracked using dedicated **Log and Validation tables**.

---

## Tech Stack
* **Database & Querying:** PostgreSQL (SQL)
* **Architecture & Modeling:** Medallion Architecture (Bronze $\rightarrow$ Silver $\rightarrow$ Gold), Star Schema Dimensional Modeling
* **Manual Data Preparation:** Microsoft Excel, PDF Data Extraction

---

## Data Preprocessing Workflow

### 1. Data Cleaning & Standardization
* **Format Column Names:** Standardized all column names to lowercase `snake_case`, removing spaces and special characters.
* **Trim & Standardize Text Fields:** Removed leading and trailing whitespace and applied consistent text casing (such as title case for names where appropriate).
* **Validate & Fix Data Types:** Verified and enforced appropriate PostgreSQL data types across every column.
  * **GTFS Time Handling:** Raw `arrival_time` and `departure_time` fields contained values exceeding `24:00:00` (standard in GTFS schedules for trips past midnight), which PostgreSQL's native `TIME` type cannot store. These fields were ingested as `VARCHAR` in the Bronze schema, converted in the Silver layer into a numerically stable derived field (`stopping_time_sec`, representing seconds from midnight), and standardized into `DECIMAL` (hours) for final analytical outputs.
* **Out-of-Range & Invalid Value Checks:** Validated numerical ranges, categorical constraints, and ID formats.
  * **Typographical Error Remediation:** Identified and manually corrected ~20 rows in `stop_times` (stop table) containing non-time characters in Excel prior to database ingestion.
* **Primary Key Validation:** Executed SQL duplication and null checks to enforce uniqueness and non-null constraints on `route_id`, `trip_id`, and `trip_stop_sequence_id`.
* **Missing Data Handling:** Identified null values and dropped, imputed, or flagged records based on column criticality.
* **Deduplication:** Removed exact and functionally duplicate records.

### 2. Table-Specific Filtering & Feature Engineering
* **Scope Filtering (Bus Transit Focus):** Isolated relevant bus transit records and removed out-of-scope years or non-bus modes through sequential relational filtering:
  1. Filtered the `trip` table by `service_id`.
  2. Filtered the `route` table for bus routes using `route_type`.
  3. Propagated valid `route_id`s to filter the `trip` table.
  4. Propagated valid `trip_id`s to filter the `stop` table.
  5. Propagated valid `stop_id`s to filter the `stop_description` table.
* **Feature Engineering & Key Construction:**
  * Added `bus_capacity` to the `route` table (manually extracted from official TTC PDF documentation).
  * Created `trip_stop_sequence_id` in the `stop` table by numbering the combination of `trip_id` and `stop_sequence` to establish a unique composite primary key.
  * Populated foreign keys (`route_id`, `trip_stop_sequence_id`, and `trip_id`) into the central `transit` fact table from their respective dimension tables.
* **Schema Pruning:**
  * Dropped columns not required for downstream Star Schema analysis across all tables.
  * Removed descriptive attributes (such as `route_name`) from the central fact table so it contains strictly foreign keys and quantitative KPI metrics, and removed `route_length` from `dim_route`.

---

## Data Quality & Governance
* **Audit & Validation Tables:** Preprocessing transformations are accompanied by explicit **Log** and **Validation** tables to verify row counts, track transformation execution, and confirm referential integrity before loading into the Gold layer.

│   ├── 02_filtering_and_feature_engineering.sql
│   └── 03_logging_and_validation.sql
└── README.md
