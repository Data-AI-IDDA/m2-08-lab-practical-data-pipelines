## Task 1: Pipeline Architecture Diagram

### 1.1 — Draw the end-to-end architecture

Create an architecture diagram (text-based is fine — use ASCII art, Mermaid syntax, or describe it in structured text) showing every component of your pipeline. Your diagram must include:

- **Data sources**: the historical batch file and the live transaction stream
- **Ingestion layer**: how each source enters the pipeline
- **Landing zone (raw storage)**: where raw data is stored before any processing
- **Validation stage**: where and how records are checked
- **Quarantine / dead letter area**: where failed records go
- **Transformation stage**: where validated data is cleaned and enriched
- **Storage layers**: raw, clean, and feature layers with format choices
- **Consumer interfaces**: how the BI dashboard and the ML model access the data
- **Monitoring**: where quality checks and alerts happen

Example format (you should expand this significantly):

```
┌─────────────────┐    ┌─────────────────┐
│  Batch File     │    │  Live Stream    │
│ (Online Retail  │    │ (row-by-row     │
│  .xlsx)         │    │  transactions)  │
└────────┬────────┘    └────────┬────────┘
         │                      │
         └──────────┬───────────┘
                    ▼
         ┌──────────────────┐
         │   Ingestion      │
         │   Layer          │
         └────────┬─────────┘
                  ▼
              ... etc ...
```


┌────────────────────────────── DATA SOURCES ──────────────────────────────┐
│                                                                          │
│   ┌──────────────────────────┐            ┌───────────────────────────┐   │
│   │ Historical Batch File    │            │ Live Transaction Stream   │   │
│   │ Online Retail .xlsx      │            │ Row-by-row transactions   │   │
│   │ Historical sales data    │            │ Real-time order events    │   │
│   └─────────────┬────────────┘            └─────────────┬─────────────┘   │
└─────────────────┼───────────────────────────────────────┼──────────────────┘
                  │                                       │
                  ▼                                       ▼
┌──────────────────────────── INGESTION LAYER ─────────────────────────────┐
│                                                                          │
│   ┌──────────────────────────┐            ┌───────────────────────────┐   │
│   │ Batch Ingestion Job      │            │ Stream Ingestion Service  │   │
│   │ Scheduled file reader    │            │ Continuous event consumer │   │
│   │ Reads Excel / CSV files  │            │ Accepts streaming events  │   │
│   └─────────────┬────────────┘            └─────────────┬─────────────┘   │
└─────────────────┼───────────────────────────────────────┼──────────────────┘
                  │                                       │
                  └───────────────────┬───────────────────┘
                                      ▼
┌────────────────────── LANDING ZONE / RAW STORAGE ────────────────────────┐
│                                                                          │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ Raw Layer                                                        │   │
│   │ - Stores original batch files unchanged                          │   │
│   │ - Stores raw stream events before processing                     │   │
│   │ - Formats: .xlsx / CSV / JSON / raw Parquet                      │   │
│   │ - Purpose: auditability, replay, lineage                         │   │
│   └──────────────────────────────┬───────────────────────────────────┘   │
└──────────────────────────────────┼───────────────────────────────────────┘
                                   ▼
┌──────────────────────────── VALIDATION STAGE ────────────────────────────┐
│                                                                          │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ Validation Checks                                                │   │
│   │ - Required fields present                                        │   │
│   │ - Correct data types                                             │   │
│   │ - Valid timestamps / dates                                       │   │
│   │ - No impossible numeric values                                   │   │
│   │ - Duplicate detection                                            │   │
│   │ - Schema conformity                                              │   │
│   │ - Business rule validation                                       │   │
│   └────────────────┬─────────────────────────────────┬───────────────┘   │
└────────────────────┼─────────────────────────────────┼───────────────────┘
                     │                                 │
                Valid records                     Invalid records
                     │                                 │
                     ▼                                 ▼
┌────────────────────────── TRANSFORMATION STAGE ─────────────────────┐   ┌─────────────────────────────┐
│                                                                     │   │ QUARANTINE / DEAD LETTER   │
│   ┌──────────────────────────────────────────────────────────────┐  │   │ AREA                        │
│   │ Cleaning and Enrichment                                      │  │   │                             │
│   │ - Remove duplicates                                          │  │   │ Stores failed records with │
│   │ - Standardize column names                                   │  │   │ error messages, timestamps │
│   │ - Parse and normalize dates                                  │  │   │ and original raw payloads  │
│   │ - Fix categorical inconsistencies                            │  │   │                             │
│   │ - Derive revenue = quantity × unit_price                     │  │   │ Examples: missing values,  │
│   │ - Create time features                                       │  │   │ bad schema, invalid dates, │
│   │ - Build aggregates and ML features                           │  │   │ negative prices, duplicates│
│   └──────────────────────────────┬───────────────────────────────┘  │   └─────────────────────────────┘
└──────────────────────────────────┼──────────────────────────────────┘
                                   ▼
┌────────────────────────────── STORAGE LAYERS ────────────────────────────┐
│                                                                          │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ 1. Raw Layer                                                     │   │
│   │    - Original source data                                        │   │
│   │    - Formats: .xlsx / CSV / JSON / raw Parquet                   │   │
│   └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ 2. Clean / Curated Layer                                         │   │
│   │    - Validated and transformed transactional data                │   │
│   │    - Format: Parquet                                             │   │
│   │    - Optimized for analytics and downstream querying             │   │
│   └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ 3. Feature Layer                                                 │   │
│   │    - Aggregated customer / product / time-based features         │   │
│   │    - Format: Parquet / feature tables                            │   │
│   │    - Used for ML training and inference                          │   │
│   └──────────────────────────────────────────────────────────────────┘   │
└───────────────────────────────┬───────────────────────────────┬──────────┘
                                │                               │
                                ▼                               ▼
┌──────────────────────── CONSUMER INTERFACES ─────────────────────────────┐
│                                                                          │
│   ┌──────────────────────────┐            ┌───────────────────────────┐   │
│   │ BI Dashboard             │            │ ML Model / Feature Usage  │   │
│   │ Reads clean curated data │            │ Reads feature layer       │   │
│   │ for KPIs, trends,        │            │ for training/inference    │   │
│   │ revenue, top products    │            │ such as churn, demand,    │   │
│   │ and business reporting   │            │ forecasting, segmentation │   │
│   └──────────────────────────┘            └───────────────────────────┘   │
└───────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────── MONITORING & ALERTING ───────────────────────┐
│                                                                          │
│   Monitoring runs across the whole pipeline:                             │
│   - Ingestion success/failure                                            │
│   - Validation pass/fail counts                                          │
│   - Null rates and duplicate rates                                       │
│   - Schema drift detection                                               │
│   - Data freshness / latency                                             │
│   - Transformation job failures                                          │
│   - Feature generation quality checks                                    │
│                                                                          │
│   Alerts are sent to logs, dashboard, email, or messaging systems.       │
└──────────────────────────────────────────────────────────────────────────┘

### 1.2 — Describe each component

For every box in your diagram, write a short paragraph (3-5 sentences) explaining:
- What the component does
- What it receives as input and produces as output
- What technology or format you would use (e.g., "raw storage uses Parquet files organized by date")

Aşağıda diagramdakı **hər komponent üçün 3–5 cümləlik izah** verilir. Bunu birbaşa tapşırığa əlavə edə bilərsən.

---

## 1.2 — Description of Pipeline Components

## 1. Data Sources

**What it does:**
This component represents the origin of the data entering the pipeline. In this system, data comes from two sources: a historical batch dataset and a live transaction stream. The batch file contains historical records of transactions, while the live stream contains real-time transaction events generated by the application.

**Input / Output:**
The batch source provides structured historical sales records stored in a spreadsheet file. The streaming source continuously produces individual transaction events. Both sources output raw transaction data that will be ingested by the pipeline.

**Technology / Format:**
The batch source uses files such as **Excel (.xlsx) or CSV**. The live stream may use **JSON event messages** transmitted through a streaming system such as **Kafka or a message queue**.

---

## 2. Ingestion Layer

**What it does:**
The ingestion layer is responsible for collecting data from external sources and moving it into the pipeline. It ensures that both batch and streaming data enter the system in a controlled and reliable way. Batch ingestion runs periodically, while stream ingestion operates continuously.

**Input / Output:**
It receives raw files from the batch source and event messages from the live stream. The output of this stage is the same data written into the raw storage layer without modification.

**Technology / Format:**
Batch ingestion may use **Python scripts, Airflow jobs, or scheduled ETL tasks**. Streaming ingestion may use **Kafka consumers or event-processing services**. Data is typically written as **JSON or Parquet files**.

---

## 3. Landing Zone (Raw Storage)

**What it does:**
The landing zone stores all incoming data exactly as it arrives before any processing occurs. This layer ensures data lineage, traceability, and the ability to replay data if something fails later in the pipeline. It acts as the source of truth for the original data.

**Input / Output:**
It receives raw batch files and raw streaming events from the ingestion layer. It outputs the same raw data to the validation stage for further processing.

**Technology / Format:**
Raw storage commonly uses a **data lake architecture**. Files may be stored in **Parquet, JSON, or original Excel/CSV formats**, typically organized by **date-based partitions** such as `year/month/day`.

---

## 4. Validation Stage

**What it does:**
The validation stage checks the quality and correctness of incoming records before they are processed further. It ensures that records follow the expected schema and business rules. This stage prevents corrupted or invalid data from entering the clean data layer.

**Input / Output:**
It receives raw records from the landing zone. Valid records are passed to the transformation stage, while invalid records are redirected to the quarantine area.

**Technology / Format:**
Validation may be implemented using **Python validation scripts, Great Expectations, or data quality frameworks**. Records are processed as **structured tables or JSON objects**.

---

## 5. Quarantine / Dead Letter Area

**What it does:**
This component stores records that fail validation checks. Instead of deleting bad data, the system isolates it so engineers can inspect and fix the issue later. This improves reliability and prevents silent data loss.

**Input / Output:**
It receives invalid records along with metadata describing the validation error. The output is a stored dataset of failed records for debugging or reprocessing.

**Technology / Format:**
Failed records may be stored in **Parquet or JSON files** with additional fields such as `error_type` and `timestamp`. Storage is typically separated from the main pipeline data.

---

## 6. Transformation Stage

**What it does:**
The transformation stage converts validated raw data into a clean and enriched dataset suitable for analytics and machine learning. This stage standardizes fields, removes duplicates, and calculates derived metrics. It also generates new features needed for downstream analysis.

**Input / Output:**
It receives validated records from the validation stage. The output is a cleaned and enriched dataset stored in the clean data layer.

**Technology / Format:**
Transformations may be implemented using **Python, Pandas, Spark, or SQL transformations**. The resulting dataset is typically written in **Parquet format** for efficient analytical queries.

---

## 7. Storage Layers

### Raw Layer

**What it does:**
The raw layer preserves the original source data exactly as received. This ensures that the original dataset can always be recovered or reprocessed.

**Input / Output:**
It receives unprocessed data from ingestion. The output is raw data that can later be used for validation or debugging.

**Technology / Format:**
Data is typically stored as **JSON, CSV, Excel, or raw Parquet files** organized by ingestion date.

---

### Clean / Curated Layer

**What it does:**
The clean layer stores validated and transformed data that is ready for analytics and reporting. It contains structured, standardized transaction records.

**Input / Output:**
It receives processed data from the transformation stage. The output is clean transactional data used by dashboards, queries, and further feature engineering.

**Technology / Format:**
This layer commonly uses **Parquet files** stored in a **data lake or analytical warehouse** such as DuckDB, BigQuery, or Snowflake.

---

### Feature Layer

**What it does:**
The feature layer contains aggregated and derived features used for machine learning models. It organizes data into feature tables suitable for training and prediction tasks.

**Input / Output:**
It receives cleaned transactional data from the clean layer. The output is feature tables used by ML models for training or inference.

**Technology / Format:**
Feature tables are often stored as **Parquet datasets** or in a **feature store system**.

---

## 8. Consumer Interfaces

**What it does:**
Consumer interfaces allow downstream applications to access processed data. In this pipeline, the main consumers are BI dashboards and machine learning models.

**Input / Output:**
The BI dashboard reads curated transaction data to generate reports and business insights. The ML model reads feature tables to train models or generate predictions.

**Technology / Format:**
BI tools may include **Tableau, Power BI, or SQL dashboards**. Machine learning systems may use **Python, scikit-learn, or model serving systems**.

---

## 9. Monitoring and Alerting

**What it does:**
Monitoring ensures that the pipeline runs reliably and detects data quality problems. It tracks system health, data freshness, and validation error rates.

**Input / Output:**
Monitoring systems collect logs and metrics from all pipeline stages. The output is alerts or dashboards that notify engineers when issues occur.

**Technology / Format:**
Monitoring may use **logging systems, metrics dashboards, and alerting tools** such as Grafana or alerting services. Alerts may be sent through **email, messaging systems, or monitoring dashboards**.


---

## Task 2: Validation and Error Handling Design

### 2.1 — Define validation rules

Based on your experience with the Online Retail Dataset, define a complete set of validation rules. Organize them into three categories:

**Schema validations** (structural correctness):
- List every field, its expected type, and whether it is required
- Example: "`InvoiceNo` must be a non-empty string"

**Value range validations** (sensible values):
- Define acceptable ranges for numeric fields
- Example: "`UnitPrice` must be > 0 for non-cancellation records"

**Business rule validations** (domain logic):
- Define cross-field consistency checks
- Example: "If `InvoiceNo` starts with 'C', then `Quantity` must be negative"



The validation layer ensures that incoming records are structurally correct, contain sensible values, and follow the logical rules of retail transactions. The validation rules are divided into three categories: schema validations, value range validations, and business rule validations.

---

## 1. Schema Validations (Structural Correctness)

Schema validations ensure that each field exists and has the correct data type.

* **InvoiceNo** must be a non-empty string. It uniquely identifies a transaction and may include prefixes such as `"C"` for cancellations.
* **StockCode** must be a non-empty string representing the product identifier.
* **Description** is optional, but if present it must be a string.
* **Quantity** must be an integer value representing the number of items purchased or returned.
* **InvoiceDate** must be a valid datetime value that can be parsed correctly.
* **UnitPrice** must be a numeric value (float or integer).
* **CustomerID** is optional, but if present it must be a valid identifier (numeric or string-like).
* **Country** must be a non-empty string representing the customer's country.

These checks ensure the dataset follows a consistent structure before further processing.

---

## 2. Value Range Validations (Sensible Values)

Value range validations ensure numeric and time values are reasonable.

* **Quantity** should not be zero. It should normally be positive for purchases and negative for returns.
* **UnitPrice** must be greater than or equal to zero, and usually greater than zero for normal sales.
* **InvoiceDate** must fall within the expected time range of the dataset.
* **CustomerID**, when present, should be a positive identifier and not corrupted.
* **Text fields** such as `InvoiceNo`, `StockCode`, and `Country` must not contain empty or whitespace-only values.

These checks help prevent corrupted or unrealistic data from entering the pipeline.

---

## 3. Business Rule Validations (Domain Logic)

Business rule validations check logical consistency across fields.

* If **InvoiceNo starts with `"C"`**, the transaction represents a cancellation.
* For cancellation records, **Quantity must be negative**.
* If **InvoiceNo does not start with `"C"`**, the quantity should be positive.
* **Revenue consistency:** revenue calculated as `Quantity × UnitPrice` should follow the expected sign (negative for returns, positive for sales).
* **Duplicate detection:** identical transaction rows (same invoice, product, quantity, price, and date) should be flagged as duplicates.
* **CustomerID may be missing**, but valid transactions without it should be labeled as anonymous customers.

These rules ensure that the transaction data makes sense according to retail business logic.

---


### 2.2 — Design the error handling flow

For each validation category, specify what happens when a record fails:
- Is the record rejected entirely, partially accepted, or flagged for review?
- Where does the failed record go? (dead letter queue, quarantine table, error log)
- How would an operator be alerted?
- How would you recover quarantined records after fixing the source issue?



The error handling flow should depend on the type of validation failure. Some errors make the record unusable and require full rejection, while others allow the record to be kept but flagged for review. In all cases, failed records should not disappear silently. They should be stored with the original payload, the validation error, and a timestamp so they can be traced and recovered later.

## 1. Schema Validation Failures

When a record fails a schema validation, it should usually be **rejected entirely** because the pipeline cannot safely interpret it. For example, if `InvoiceDate` cannot be parsed or `Quantity` is not numeric, downstream transformations may produce incorrect results. These records should be written to a **quarantine table or dead letter queue** together with the raw record, the failed field name, and the error reason.

The operator should be alerted through the monitoring system when schema failures exceed a threshold, such as a sudden rise in invalid records. Alerts can appear in pipeline logs, dashboards, or be sent by email or Slack. Recovery happens after the source issue is fixed, for example after correcting the upstream file format or parser logic. The quarantined records can then be reprocessed by replaying them from the quarantine storage back into the validation stage.

## 2. Value Range Validation Failures

When a record fails a value range check, the action depends on severity. Clearly impossible values, such as negative `UnitPrice` or zero `Quantity`, should usually be **rejected and quarantined**. Less severe cases, such as unusually high but still possible quantities, may be **accepted but flagged for review** so the business does not lose potentially valid transactions.

These failed or suspicious records should go to a **quarantine table** if rejected, or to the **clean layer with a quality flag** if only suspicious. Operators should be alerted when the volume of range errors increases or when outlier values exceed normal historical patterns. After fixing the source issue, quarantined records can be corrected and replayed, while flagged records can be reviewed manually or reclassified by updated validation rules.

## 3. Business Rule Validation Failures

Business rule failures often indicate that the record is structurally valid but logically inconsistent. For example, if `InvoiceNo` starts with `"C"` but `Quantity` is positive, the record should usually be **flagged for review or quarantined**, not immediately discarded forever. This is because the data may still be readable, but its business meaning is unclear.

These records should go to a **business-rule quarantine table** or a dead letter area with detailed error codes explaining the inconsistency. Operators should be alerted through dashboards and periodic exception reports, especially if the same rule starts failing repeatedly. Recovery happens after the business logic or source data is corrected. Once fixed, the records can be resubmitted into the pipeline and validated again.

## Alerting Strategy

Operators should be alerted through a monitoring layer that tracks validation failures by type, count, and source. Small numbers of isolated failures may only be logged, but spikes in failures should trigger automatic alerts through email, Slack, or a monitoring dashboard. Alerts should include the pipeline stage, the validation rule that failed, and a sample of the affected records. This makes it easier to diagnose whether the problem is caused by bad source data, schema drift, or transformation logic.

## Recovery of Quarantined Records

Quarantined records should be stored in a way that preserves the original raw payload, error reason, and ingestion timestamp. After the source problem is fixed, an operator or automated recovery job can correct the records and replay them through the pipeline. This replay should send them back to the validation stage, not directly to the clean layer, so all checks run again. Keeping quarantined records in a structured storage format such as Parquet or a database table makes recovery and reprocessing much easier.


---

## Task 3: Transformation and Storage Design

### 3.1 — Define transformations

List every transformation you would apply to validated data. For each transformation, specify:
- **Input**: what the transformation receives
- **Output**: what it produces
- **Idempotency**: is this transformation safe to re-run? If not, how would you make it idempotent?

Your transformations should include at minimum:
- Cleaning operations (handling remaining edge cases after validation)
- Derived columns (line totals, cancellation flags, date components)
- Customer-level aggregations (total revenue, order count, product diversity, recency)
- Feature engineering for the ML model (using only data from the observation window)

---

## 1. Standardize column names

**Input:**
Validated transaction records with original dataset column names.

**Output:**
Columns renamed into a consistent format such as `invoice_no`, `stock_code`, `description`, `quantity`, `invoice_date`, `unit_price`, `customer_id`, and `country`.

**Idempotency:**
Yes. Renaming columns to the same standardized names produces the same result each time.

---

## 2. Clean text fields

**Input:**
String columns such as invoice number, product code, description, and country.

**Output:**
Whitespace is removed and text formatting is normalized (for example consistent capitalization). Missing optional text fields may be replaced with a placeholder such as `"UNKNOWN"`.

**Idempotency:**
Yes. Applying the same trimming and formatting repeatedly does not change the result.

---

## 3. Remove duplicate transaction rows

**Input:**
Validated transaction records that may contain repeated rows.

**Output:**
A deduplicated transaction dataset where identical rows appear only once.

**Idempotency:**
Yes. Duplicate removal is stable because the same rows will always be removed on each run.

---

## 4. Standardize date format

**Input:**
Records containing the `invoice_date` field.

**Output:**
`invoice_date` converted to a consistent datetime format suitable for filtering and aggregation.

**Idempotency:**
Yes. Once the date is parsed into a standard datetime format, repeating the transformation produces the same result.

---

## 5. Create line total

**Input:**
Transaction records containing `quantity` and `unit_price`.

**Output:**
A derived column `line_total` calculated as:

```
line_total = quantity × unit_price
```

This represents the revenue contribution of each transaction line.

**Idempotency:**
Yes. Because the value is always recomputed from the original columns, it is safe to run repeatedly.

---

## 6. Create cancellation flag

**Input:**
`invoice_no` field.

**Output:**
A Boolean column `is_cancellation` indicating whether the transaction represents a cancellation. If the invoice number starts with `"C"`, the flag is set to `True`.

**Idempotency:**
Yes. The value is deterministically derived from the invoice number.

---

## 7. Create date component columns

**Input:**
Standardized `invoice_date`.

**Output:**
Additional columns derived from the date, such as:

* `invoice_year`
* `invoice_month`
* `day_of_week`
* `hour_of_day`

These fields make time-based analysis easier.

**Idempotency:**
Yes. They are deterministic functions of the timestamp.

---

## 8. Filter data to the observation window

**Input:**
Clean transaction dataset containing invoice dates.

**Output:**
A subset of transactions that fall within the defined observation window used for feature generation.

**Idempotency:**
Yes. Filtering by a fixed date boundary always produces the same subset.

---

## 9. Customer-level total revenue

**Input:**
Observation-window transactions grouped by `customer_id`.

**Output:**
A feature representing the total revenue generated by each customer:

```
total_revenue = sum(line_total)
```

**Idempotency:**
Yes. The value is recomputed from the transaction data each time.

---

## 10. Customer-level order count

**Input:**
Observation-window transactions.

**Output:**
`order_count`, calculated as the number of distinct invoices per customer.

**Idempotency:**
Yes. Distinct counting produces the same result on each run.

---

## 11. Customer-level product diversity

**Input:**
Observation-window transactions with `stock_code`.

**Output:**
A feature `product_diversity`, defined as the number of unique products purchased by each customer.

**Idempotency:**
Yes. It is calculated directly from the underlying transaction records.

---

## 12. Customer recency feature

**Input:**
Observation-window transactions and the observation window end date.

**Output:**
`recency_days`, defined as the number of days between the customer’s most recent purchase and the end of the observation window.

**Idempotency:**
Yes, as long as the cutoff date remains fixed.

---

## 13. Customer average order value

**Input:**
Customer-level revenue and order count.

**Output:**

```
avg_order_value = total_revenue / order_count
```

This feature describes the typical purchase size of a customer.

**Idempotency:**
Yes. It is a deterministic calculation based on existing aggregates.

---

## 14. Build the ML feature table

**Input:**
All customer-level aggregates created from the observation window.

**Output:**
A single feature table containing one row per customer with fields such as:

* total revenue
* order count
* product diversity
* recency
* average order value

This table becomes the input for the machine learning model.

**Idempotency:**
Yes. The table can be rebuilt from the underlying clean transaction data at any time.

---



### 3.2 — Design the storage layers

Define three storage layers:

| Layer | Contents | Format | Update frequency | Retention |
|---|---|---|---|---|
| Raw | | | | |
| Clean | | | | |
| Feature | | | | |

For each layer, justify your format choice. Consider:
- Who reads from this layer and how?
- How large will it grow over time?
- Does it need to support time-travel (reading historical versions)?


The pipeline uses three storage layers: **raw**, **clean**, and **feature**. Each layer stores data at a different stage of processing and serves different consumers. Separating these layers improves reliability, makes debugging easier, and allows the pipeline to scale as data volume increases.

## Storage Layer Table

| Layer       | Contents                                                                        | Format                                                 | Update Frequency                                         | Retention                                    |
| ----------- | ------------------------------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------- | -------------------------------------------- |
| **Raw**     | Original batch files and raw streaming events exactly as received               | `.xlsx` / `.csv` for batch, JSON or Parquet for stream | Batch on file arrival, stream continuously               | Long-term historical archive                 |
| **Clean**   | Validated, deduplicated, and standardized transaction data with derived columns | Parquet                                                | Updated after each processing run (daily or micro-batch) | Medium to long retention                     |
| **Feature** | Customer-level ML features built from the observation window                    | Parquet                                                | Daily, weekly, or per model training run                 | Keep recent versions and important snapshots |

---

## Raw Layer

The raw layer stores data exactly as it arrives from the sources before any transformations occur. This includes the historical batch file and the raw transaction stream. Its main purpose is **traceability and replay**, allowing engineers to reprocess data if problems occur later in the pipeline.

The raw layer keeps the **original file formats** for batch data and stores streaming records as JSON or Parquet partitions. Over time this layer may become very large, so it should be partitioned by ingestion date. It is mainly accessed by **data engineers and recovery processes**, not by BI tools or ML models. This layer benefits the most from **time-travel capabilities**, since historical raw data may need to be reprocessed.

---

## Clean Layer

The clean layer contains data that has passed validation and transformation steps. At this stage the data is standardized, duplicates are removed, and derived fields such as `line_total`, cancellation flags, and date components are added. This becomes the **trusted transaction dataset** used for analytics and reporting.

The clean layer uses **Parquet format** because it is columnar and efficient for analytical queries and aggregations. BI dashboards, analysts, and feature-generation jobs read data from this layer frequently. The dataset will grow steadily over time as new transactions are added, so efficient storage and partitioning (for example by date) are important.

---

## Feature Layer

The feature layer stores **aggregated features used by machine learning models**, typically with one row per customer. These features include metrics such as total revenue, order count, product diversity, recency, and average order value. They are built only from the defined observation window to avoid data leakage.

The feature layer also uses **Parquet**, since it integrates well with ML workflows and analytical tools. It is usually updated less frequently than the clean layer, such as once per training cycle. Keeping **historical snapshots** is important so models can be reproduced using the same features that were used during training.

---



### 3.3 — Design incremental updates

Explain how your pipeline handles new data arriving over time:
- How do you track what has already been processed? (high-water mark, change data capture, etc.)
- How do you handle late-arriving records?
- When and how do customer-level features get refreshed?


The pipeline should process new data incrementally instead of rebuilding everything from scratch every time. This makes the system faster, cheaper, and easier to operate as data volume grows. Incremental processing requires a reliable way to track which records have already been ingested, how to deal with delayed records, and how to refresh downstream customer features.

## Tracking what has already been processed

The pipeline should use a **high-water mark** strategy to track progress. For batch ingestion, the system can store the most recent processed file name, file timestamp, or maximum `invoice_date` seen in the previous successful run. For the live transaction stream, the pipeline can store the latest processed event timestamp, event ID, or message offset if a streaming platform such as Kafka is used. This metadata should be saved in a small **pipeline state table** so that each new run knows where to resume.

When a new batch or stream event arrives, the ingestion job compares it to the saved high-water mark. Records older than or equal to the last successfully processed boundary are skipped unless they are part of a replay or correction job. This prevents the same records from being processed twice. To make this safe, the pipeline should also use **idempotent writes** or deduplication keys, because timestamps alone may not fully prevent duplicates.

## Handling late-arriving records

Late-arriving records are records whose event date belongs to an earlier business period but which arrive after that period has already been processed. The pipeline should still accept these records into the raw layer, because they are valid source data even though they arrived late. After ingestion, they should pass through validation and transformation normally, but the clean layer must support **upserts or merge logic** so the new records can be inserted without duplicating existing ones.

For reporting and feature generation, the pipeline can use a **lookback window**. For example, each daily run may reprocess the last few days or last week of data in addition to the newest records. This helps capture delayed transactions without requiring a full rebuild. If a late-arriving record affects historical aggregates, the pipeline should recompute the impacted partitions or affected customer features.

## Refreshing customer-level features

Customer-level features should be refreshed on a regular schedule, such as daily or after each successful micro-batch, depending on how current the ML system needs the features to be. The refresh should be based only on transactions inside the defined **observation window**, not on future data. In practice, the pipeline reads the newly updated clean layer, identifies which customers were affected by new or late-arriving transactions, and recomputes features for those customers.

For efficiency, the feature pipeline does not need to rebuild all customers every time. It can perform **incremental feature refresh**, where only customers touched by new records are recalculated. However, for model training or important backfills, a full feature rebuild may still be done to guarantee consistency. Historical feature snapshots should also be stored by generation date so the exact feature set used for a model can be reproduced later.

