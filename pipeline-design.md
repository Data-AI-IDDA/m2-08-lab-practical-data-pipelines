# Data Pipeline Architecture Design
## Task 1 — Pipeline Architecture
### Architecture Diagram

[SOURCES]              [INGESTION]           [PROCESSING]            [CONSUMERS]

Batch File (Online Retail.xlsx)
        │
        ▼
 ┌─────────────┐
 │ Batch Loader│
 └──────┬──────┘
        │
        ▼
 ┌─────────────┐
 │ Raw Storage │  (Bronze Layer - Avro)
 └──────┬──────┘
        │
        ▼
 ┌─────────────┐
 │ Validation  │
 └───┬─────┬───┘
     │     │
     ▼     ▼
 Clean   Quarantine
(Silver)  (Errors)

        │
        ▼
 ┌─────────────┐
 │Transformations│
 └──────┬──────┘
        │
        ▼
 ┌─────────────┐
 │ Clean Layer │ (Silver - Parquet)
 └──────┬──────┘
        │
        ▼
 ┌─────────────┐
 │Feature Layer│ (Gold - Delta)
 └───┬─────┬───┘
     ▼     ▼
 BI Dashboard   ML Model



## Component Descriptions

### Data Sources
The pipeline receives information from two different inputs. The first source is the historical dataset (Online Retail.xlsx) containing past transactions. The second source is a live stream of new transactions that represent real-time customer purchases in the store.

### Ingestion Layer
The ingestion layer is responsible for collecting the data and bringing it into the pipeline. Batch data is loaded from files, while new transactions are captured continuously from the stream. At this stage the data is not modified.

### Raw Storage (Bronze Layer)
All incoming data is first stored in the raw layer exactly as it was received. This layer acts as a backup and allows the system to reprocess the pipeline if needed. Data is stored in Avro format because it supports schemas and efficient storage.

### Validation Stage
During this stage, every record is checked against several rules. These rules verify the schema structure, acceptable value ranges, and logical business conditions. Records that pass validation continue through the pipeline.

### Quarantine Area
Records that do not meet validation requirements are redirected to a quarantine area. Instead of deleting them, they are stored separately so engineers can investigate the problem and fix the source data.

### Transformation Stage
In this stage the validated data is cleaned and enriched. Fields are standardized, additional columns are calculated, and the data is prepared for analytics and machine learning tasks.

### Clean Storage Layer (Silver)
The clean layer contains validated and well-structured transaction records. Data is stored using the Parquet format because it is optimized for analytical queries and efficient storage.

### Feature Layer (Gold)
The feature layer stores aggregated information and engineered features that are used by analytical systems and machine learning models. Delta Lake is used here to provide version control and consistency.

### Consumers
Two main systems consume the processed data. Business intelligence dashboards use aggregated data for reporting and visualization, while machine learning models use the feature tables to generate predictions.

### Monitoring
Monitoring tools supervise the entire pipeline and track important metrics such as ingestion volume, validation errors, schema changes, and data freshness. Alerts are generated if abnormal behavior is detected.

## Task 2 — Validation and Error Handling
### 2.1 Validation Rules
### Schema Validations

InvoiceNo must be a non-empty string

StockCode must be provided as a string

Description should be stored as a string (empty values are allowed)

Quantity must be an integer value

InvoiceDate must contain a valid timestamp

CustomerID must be numeric when present

### Value Range Validations

UnitPrice must be greater than or equal to zero

Quantity must be positive for normal transactions

Country must match one of the expected country values from the dataset

### Business Rule Validations

If InvoiceNo begins with "C", the Quantity must be negative (indicating a cancellation)

If InvoiceNo does not begin with "C", the Quantity must be positive

When UnitPrice equals zero, the Description should indicate a discount, manual entry, or gift item

## 2.2 Error Handling Flow

### Schema Failures
Records that fail schema validation cannot be processed properly. These records are rejected and moved to a Dead Letter Queue. Alerts are generated so engineers can investigate potential structural issues in the source data.

### Value Range Failures
If a record contains unrealistic values, such as a negative price, it is sent to a quarantine table. This prevents incorrect data from affecting the rest of the pipeline while allowing it to be reviewed later.

### Business Rule Failures
Records that violate business logic are not completely rejected. Instead, they are flagged using a data_quality_flag. This allows analysts to decide whether to include or exclude those records during analysis.

### Recovery Strategy
Corrections are applied through transformation rules rather than editing raw data directly. After the issue is fixed, quarantined records are reprocessed through the validation stage and added to the clean layer.

## Task 3 — Transformation and Storage Design
### 3.1 Transformations
### Data Cleaning

Input: validated transaction records
Output: standardized fields such as trimmed text values, normalized country names, and properly formatted numeric fields

This step is idempotent and can safely be executed multiple times.

### Derived Columns

Input: individual transaction rows

Output:

LineTotal = Quantity × UnitPrice

IsCancellation flag derived from InvoiceNo

additional date attributes such as Month and DayOfWeek

These calculations are deterministic and can be safely recomputed.

### Customer-Level Aggregations

Input: transaction history grouped by CustomerID

Output:

TotalRevenue

TotalOrderCount

DaysSinceLastPurchase

UniqueProductCount

To prevent duplicate calculations, the pipeline overwrites previous aggregated results.

### Feature Engineering for ML

Input: transactions within a defined observation period

Output:

AverageBasketValue

PurchaseFrequency

ProductDiversity

ReturnRate

Feature sets are versioned to ensure reproducibility during model training.

### 3.2 Storage Layer Design
| Layer          | Contents                                | Format     | Update Frequency | Retention |
| -------------- | --------------------------------------- | ---------- | ---------------- | --------- |
| Raw (Bronze)   | Original source data                    | Avro       | Continuous       | Permanent |
| Clean (Silver) | Validated and standardized transactions | Parquet    | Hourly           | 5 years   |
| Feature (Gold) | Aggregated features and ML datasets     | Delta Lake | Daily            | 2 years   |

### Justification

Avro is efficient for raw ingestion and supports schema storage.
Parquet provides fast analytical performance through column-based storage.
Delta Lake ensures consistency, versioning, and safe updates for ML feature tables.

### 3.3 Incremental Update Strategy

###High-Water Mark Tracking

The pipeline keeps track of the latest processed InvoiceDate. During each run, only records newer than this timestamp are processed.

Late Arriving Records

Late transactions are handled using an upsert approach. If a record with the same InvoiceNo already exists, the existing entry is updated instead of creating a duplicate.

Feature Refresh

Customer-level features are recalculated once per day. This provides relatively fresh analytical data while avoiding unnecessary processing overhead.