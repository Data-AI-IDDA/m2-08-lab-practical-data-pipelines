# Data Pipeline Architecture Design

## Task 1 — Pipeline Architecture

### 1.1 Architecture Diagram

```
                    DATA SOURCES
        ┌─────────────────────────────┐
        │ Historical Batch Dataset    │
        │ (Online Retail.xlsx)        │
        └──────────────┬──────────────┘
                       │
                       │
        ┌──────────────▼──────────────┐
        │        Batch Ingestion       │
        │   Reads Excel → structured   │
        └──────────────┬──────────────┘
                       │
                       │
        ┌──────────────▼──────────────┐
        │         RAW STORAGE          │
        │      Landing Zone            │
        │        (Parquet)             │
        └──────────────┬──────────────┘
                       │
                       ▼
               VALIDATION LAYER
            (schema + business rules)
                       │
              ┌────────┴────────┐
              │                 │
              ▼                 ▼
       TRANSFORMATION       QUARANTINE
            │             (invalid data)
            ▼
        CLEAN LAYER
            │
            ▼
        FEATURE LAYER
            │
            ▼
          CONSUMERS
      BI Dashboard + ML Model

        MONITORING SYSTEM
```

### 1.2 Component Descriptions

#### Data Sources

The pipeline receives data from two primary sources: a historical batch dataset and a live transaction stream. The historical dataset is the Online Retail Excel file containing past transactions and is ingested once during the initial setup. The live stream simulates real-time transactions arriving one row at a time. Both sources contain transactional records with product information, customer identifiers, prices, and quantities.

#### Ingestion Layer

The ingestion layer is responsible for collecting data from both sources and loading it into the pipeline. The batch ingestion process reads the Excel dataset and converts it into structured records. The streaming ingestion receives transactions one event at a time. Both ingestion processes write the data into the raw storage layer without performing transformations.

### Raw Storage (Landing Zone)

Raw storage acts as the landing zone where incoming data is stored exactly as received. The data is stored in a columnar format such as Parquet to support efficient storage and future processing. This layer keeps the original records so that the pipeline can reprocess them if needed. The raw layer acts as the source of truth for all downstream processing.

### Validation Layer

The validation layer ensures that incoming records meet schema requirements and business rules before entering the clean dataset. It checks data types, required fields, acceptable ranges, and logical consistency between fields. Records that pass validation move to the transformation stage. Records that fail validation are redirected to the quarantine layer for investigation.

### Quarantine / Dead Letter Storage

The quarantine area stores records that fail validation checks. These records are separated from the main pipeline to prevent corrupt or inconsistent data from entering the clean dataset. Engineers or operators can inspect these records to identify issues such as schema mismatches or invalid values. After fixing the issue, the records can be reprocessed through the pipeline.

### Transformation Layer

The transformation layer converts validated data into analysis-ready form. This stage includes cleaning operations, derived column creation, and aggregations. Examples include computing line totals, identifying cancellations, and extracting time features. The transformation stage prepares the data for analytical queries and machine learning use cases.

### Clean Layer

The clean layer contains validated and transformed transaction records. All records in this layer follow the expected schema and business rules. The data is stored in Parquet format to support efficient analytical queries. This layer is used by downstream analytics processes and serves as the foundation for feature generation.

### Feature Layer

The feature layer contains aggregated customer-level metrics derived from transaction history. These features include metrics such as total spending, purchase frequency, and product diversity. This dataset is optimized for machine learning and predictive modeling. Features are refreshed regularly so that models always use up-to-date customer behavior data.

### Consumer Interfaces

The pipeline serves two main consumers: a business intelligence dashboard and a machine learning model. The BI dashboard reads aggregated data from the clean layer to generate daily reports such as sales totals and top products. The ML model consumes customer features from the feature layer to train and update predictive models.

### Monitoring System

Monitoring ensures that the pipeline operates reliably and maintains data quality. It tracks metrics such as data freshness, record volume, schema consistency, and validation failure rates. Alerts are triggered if anomalies are detected, such as sudden drops in incoming data or schema mismatches. Monitoring helps operators detect and resolve issues quickly.

## Task 2 — Validation and Error Handling Design

### Schema Validations

| Field       | Type     | Required |
| ----------- | -------- | -------- |
| InvoiceNo   | String   | Yes      |
| StockCode   | String   | Yes      |
| Description | String   | No       |
| Quantity    | Integer  | Yes      |
| InvoiceDate | Datetime | Yes      |
| UnitPrice   | Float    | Yes      |
| CustomerID  | Integer  | No       |
| Country     | String   | Yes      |

Rules:

- InvoiceNo must be a non-empty string
- Quantity must be an integer
- InvoiceDate must be a valid datetime
- UnitPrice must be numeric

### Value Range Validations### Value Range Validations

- Quantity must not be 0
- UnitPrice must be greater than 0
- InvoiceDate cannot be in the future
- Quantity should not exceed 10,000

### Business Rule Validations

- If InvoiceNo starts with "C", it represents a cancellation
- Cancellation records must have negative quantity
- Non-cancellation transactions must have positive quantity
- LineTotal must be positive for normal purchases

### Error Handling Flow

When a record fails validation, the pipeline handles the error depending on the type of failure.
Records failing schema validation are rejected immediately and sent to a dead letter queue because their structure does not match the expected format.
Records failing value range or business rules are stored in a quarantine table where they can be inspected by operators. These records are not included in downstream processing.
The monitoring system tracks validation failure rates. If the number of failures exceeds a predefined threshold, alerts are sent to pipeline operators.
After the root cause of the issue is fixed (for example a schema mismatch or incorrect data source), quarantined records can be corrected and reprocessed through the validation stage.

## Task 3 — Transformation and Storage Design

### Transformations

Cleaning Operations
Input: validated transaction records
Output: cleaned transaction records with consistent formatting
Operations include:
removing duplicate records
trimming whitespace in string fields
standardizing country names
ensuring correct data types
These operations are idempotent and safe to run multiple times.

Derived Columns
Input: cleaned transaction records
Output: enriched records with additional calculated fields
Derived columns include:
LineTotal = Quantity × UnitPrice
IsCancellation flag
InvoiceYear
InvoiceMonth
InvoiceDay
These columns support analytics and downstream feature generation.

Customer-Level Aggregations
Input: clean transaction dataset
Output: aggregated customer metrics
Examples include:
total revenue per customer
total order count
number of unique products purchased
most recent purchase date (recency)
These aggregations help identify customer behavior patterns.

Machine Learning Features

Input: aggregated customer transaction history
Output: feature dataset for ML models
Example features:
total spending in last 90 days
purchase frequency
average order value
product diversity score
recency of last purchase
These features help train models that predict high-value customers.

### Storage Layers

| Layer   | Contents                               | Format  | Update Frequency | Retention |
| ------- | -------------------------------------- | ------- | ---------------- | --------- |
| Raw     | Original ingested transactions         | Parquet | Continuous       | Long-term |
| Clean   | Validated and transformed transactions | Parquet | Daily            | Long-term |
| Feature | Aggregated customer features           | Parquet | Daily            | 1–2 years |

### Incremental Update Strategy

The pipeline processes new data incrementally using a high-water mark approach based on the InvoiceDate field. Each pipeline run processes only records with timestamps greater than the last successfully processed record.
Late-arriving data is handled by allowing updates to recent partitions in the clean layer. If a late transaction appears for a previously processed date, the pipeline updates the relevant partition.
Customer-level features are recomputed daily using the latest clean transaction data. This ensures that the BI dashboard and ML model always operate on up-to-date information.
