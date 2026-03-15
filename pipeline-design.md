# Data Pipeline Architecture for Online Retail Dataset

## 1.1 End-to-End Architecture

```
┌──────────────────────────────┐      ┌──────────────────────────────┐
│   Historical Batch Source    │      │   Live Transaction Stream    │
│      Online Retail.xlsx      │      │   (row-by-row transactions)  │
└───────────────┬──────────────┘      └───────────────┬──────────────┘
                │                                     │
                └──────────────┬──────────────────────┘
                               ▼
                    ┌─────────────────────────┐
                    │     Ingestion Layer     │
                    │                         │
                    │  Batch Loader           │
                    │  Stream Listener        │
                    └─────────────┬───────────┘
                                  ▼
                       ┌─────────────────────┐
                       │   Raw / Landing     │
                       │       Layer         │
                       │ (Original Records)  │
                       └──────────┬──────────┘
                                  ▼
                        ┌───────────────────┐
                        │   Validation      │
                        │       Stage       │
                        │                   │
                        │ Schema checks     │
                        │ Business rules    │
                        └───────┬───────┬───┘
                                │       │
                          Valid │       │ Invalid
                                ▼       ▼
                    ┌────────────────┐  ┌────────────────────┐
                    │   Clean Layer  │  │   Quarantine /     │
                    │ (Validated     │  │   Dead Letter      │
                    │  Records)      │  │   Storage          │
                    └────────┬───────┘  └────────────────────┘
                             ▼
                   ┌─────────────────────┐
                   │  Transformation     │
                   │        Stage        │
                   │                     │
                   │ Derived columns     │
                   │ Aggregations        │
                   │ Feature generation  │
                   └──────────┬──────────┘
                              ▼
                     ┌───────────────────┐
                     │   Feature Layer   │
                     │ (Analytics + ML)  │
                     └─────────┬─────────┘
                               ▼
                ┌──────────────┴──────────────┐
                ▼                             ▼
        ┌───────────────────┐        ┌───────────────────┐
        │    BI Dashboard   │        │      ML Model     │
        │  Daily analytics  │        │ High-value        │
        │                   │        │ customer model    │
        └───────────────────┘        └───────────────────┘
```

### Monitoring

```
┌──────────────────────────────────────────────────────┐
│              Pipeline Monitoring System              │
│                                                      │
│ • Data freshness monitoring                          │
│ • Data volume checks                                 │
│ • Schema change detection                            │
│ • Data quality metrics                               │
│ • Alerting and failure notifications                 │
└──────────────────────────────────────────────────────┘
```

## 1.2 Component Descriptions

### Historical Batch Source

This component is the full `Online Retail.xlsx` dataset containing past transactions. It serves as the input for the initial pipeline load. The batch loader reads this file and outputs raw records to the landing zone. Technology: Excel/CSV reader or ETL tool capable of reading batch files.

### Live Transaction Stream

This component represents new orders arriving one at a time. Each incoming transaction is sent to the ingestion layer. The output is a stream of raw transaction records. Technology: Kafka, AWS Kinesis, or any message queue; records can be in JSON format.

### Ingestion Layer

The ingestion layer brings data from both batch and stream sources into the pipeline. It outputs raw data to the landing zone. For batch, it uses scheduled ETL jobs; for streaming, it uses event listeners or stream consumers. Technology: Apache Airflow for batch, Kafka Consumer for streams.

### Raw / Landing Layer

This layer stores incoming data in its original format before any processing. Input: raw records from ingestion. Output: raw records for validation. Technology: Object storage like AWS S3, GCS, or HDFS, ideally stored as Parquet files organized by ingestion date.

### Validation Stage

The validation stage checks each record against schema rules and business constraints. Input: raw records; Output: valid records to the clean layer, invalid records to the quarantine area. Technology: Data validation framework like Great Expectations or custom Python scripts.

### Quarantine / Dead Letter Storage

This component stores invalid or failed records that could not pass validation. Input: invalid records from validation; Output: records available for inspection or reprocessing. Technology: Same storage as raw layer (e.g., S3/GCS) in a separate folder, preferably Parquet or CSV.

### Clean Layer

The clean layer contains validated records that are reliable and ready for transformation. Input: valid records from validation; Output: clean data for transformation stage. Technology: Columnar storage like Parquet or Delta Lake for efficient query and update.

### Transformation Stage

This stage enriches data and prepares it for analytics and ML. Input: clean records; Output: feature-level datasets. Transformations include derived columns, aggregations, anomaly detection, and feature computation. Technology: Spark, dbt, or Pandas for batch transformations; PySpark Streaming for stream data.

### Feature Layer

The feature layer stores processed datasets optimized for analytics and ML. Input: transformed data; Output: feature tables for consumption. Technology: Analytical database (e.g., Redshift, BigQuery) or feature store; stored as Parquet or Delta tables.

### BI Dashboard

This consumer visualizes processed data to provide daily insights such as sales summaries, top products, and country-level breakdowns. Input: feature or aggregated data; Output: visual reports and dashboards. Technology: Tableau, Power BI, or Looker connecting to feature layer tables.

### ML Model

This consumer uses customer-level features to predict high-value customers. Input: feature layer datasets; Output: predictions for marketing or retention strategies. Technology: Python ML frameworks (scikit-learn, XGBoost) using data pulled from feature tables.

### Monitoring & Observability

This component tracks pipeline health and data quality. Input: metrics from all stages; Output: alerts and dashboards for anomalies, schema changes, or volume issues. Technology: Prometheus + Grafana, or cloud-native tools like AWS CloudWatch; monitors freshness, volume, schema, and quality.

## 2.1 Validation Rules

### Schema Validations (Structural Correctness)

These rules ensure that each field exists, has the correct type, and contains required values.

| Field       | Expected Type | Required | Validation Rule                                                            |
| ----------- | ------------- | -------- | -------------------------------------------------------------------------- |
| InvoiceNo   | String        | Yes      | Must be a non-empty string. May start with "C" to indicate a cancellation. |
| StockCode   | String        | Yes      | Must be a non-empty string representing a valid product code.              |
| Description | String        | No       | Product name text; may be empty but must be a string if present.           |
| Quantity    | Integer       | Yes      | Must be an integer value representing the number of items purchased.       |
| InvoiceDate | Datetime      | Yes      | Must be a valid timestamp in datetime format.                              |
| UnitPrice   | Float         | Yes      | Must be a numeric value representing price per unit in GBP.                |
| CustomerID  | Integer       | No       | Must be a numeric customer identifier if present.                          |
| Country     | String        | Yes      | Must be a non-empty string representing the customer's country.            |

---

### Value Range Validations (Sensible Values)

These checks ensure that numeric fields fall within reasonable and realistic ranges.

- **Quantity**
  - Must be non-zero.
  - Typically positive for purchases.
  - May be negative for cancellation transactions.

- **UnitPrice**
  - Must be greater than or equal to 0.
  - Extremely large values should be flagged for review.

- **InvoiceDate**
  - Must fall within the valid dataset time range.
  - Cannot be in the future relative to pipeline processing time.

- **CustomerID**
  - If present, must be a positive integer.

---

### Business Rule Validations (Domain Logic)

These rules enforce logical relationships between fields.

- **Cancellation logic**
  - If `InvoiceNo` starts with `"C"`, the transaction represents a cancellation.
  - Cancellation records should typically have a negative `Quantity`.

- **Price and quantity consistency**
  - If `Quantity` is positive, `UnitPrice` must be greater than zero.

- **Product information consistency**
  - If `StockCode` is present, `Description` should normally also be present.

- **Country consistency**
  - `Country` should belong to a predefined list of supported countries in the retailer dataset.

- **Duplicate transaction detection**
  - Duplicate records with the same `InvoiceNo`, `StockCode`, `CustomerID`, and `InvoiceDate` should be flagged and removed or reviewed.

## 2.2 Error Handling Flow

### Schema Validation Failures

Schema validation errors occur when the structure of the record is incorrect, such as missing required fields or invalid data types.

**Action:**  
These records are **rejected entirely** because they cannot be safely processed by downstream stages.

**Storage location:**  
Rejected records are written to a **dead letter queue (DLQ)** or a **schema_error table** in quarantine storage. The stored record should include the original data and an error message describing the validation failure.

**Operator alerting:**  
The monitoring system generates an alert if the rate of schema failures exceeds a predefined threshold. Alerts can be sent through monitoring tools such as pipeline dashboards or email notifications.

**Recovery process:**  
After the schema issue is fixed at the data source, operators can reprocess the quarantined records by sending them back to the ingestion layer for validation again.

---

### Value Range Validation Failures

Value range errors occur when numeric values fall outside acceptable limits, such as negative prices or unrealistic quantities.

**Action:**  
These records are **flagged for review rather than immediately rejected**, since some unusual values may still represent legitimate edge cases.

**Storage location:**  
The record is written to a **value_validation_quarantine table** along with metadata describing the failed rule.

**Operator alerting:**  
Monitoring systems track abnormal spikes in invalid values and trigger alerts if the number of flagged records exceeds normal levels.

**Recovery process:**  
Once the underlying issue is identified (for example, a faulty upstream system), corrected records can be updated and reinserted into the clean data pipeline for processing.

---

### Business Rule Validation Failures

Business rule errors occur when logical relationships between fields are inconsistent, such as cancellation invoices not matching the expected quantity behavior.

**Action:**  
These records are **flagged for manual inspection** because they may represent legitimate but unusual transactions.

**Storage location:**  
They are stored in a **business_rule_quarantine table** with details about the specific rule violation.

**Operator alerting:**  
An alert is generated if the number of business rule violations increases significantly, indicating a potential upstream data issue.

**Recovery process:**  
After investigation, operators can either correct the data or mark the record as valid. Corrected records can then be reprocessed through the validation and transformation stages.

---

### Logging and Monitoring

All validation failures are recorded in a centralized **error log** containing the record identifier, the validation rule that failed, and a timestamp. This allows operators to trace issues quickly and monitor long-term data quality trends.

The monitoring system tracks validation metrics such as failure rates, error categories, and processing delays. Alerts are triggered when these metrics exceed predefined thresholds.

## 3.1 Transformations

### Cleaning Operations

**Transformation:** Remove records with missing CustomerID

- **Input:** Validated transaction records.
- **Output:** Dataset where all records without a `CustomerID` are removed.
- **Idempotency:** Yes. Re-running this transformation will produce the same dataset since records without `CustomerID` are consistently filtered out.

**Transformation:** Remove duplicate transactions

- **Input:** Validated transaction records.
- **Output:** Deduplicated dataset using a unique key composed of `InvoiceNo`, `StockCode`, `CustomerID`, and `InvoiceDate`.
- **Idempotency:** Yes. Applying the same deduplication rule repeatedly results in the same dataset.

---

### Derived Columns

**Transformation:** Price outlier flag

- **Input:** `UnitPrice` values from transaction records.
- **Output:** A new boolean column `PriceOutlier` indicating whether the price falls outside the acceptable statistical range (for example using IQR or another outlier detection method).
- **Idempotency:** Yes. The same outlier detection rule will consistently flag the same records.

**Transformation:** Quantity outlier flag

- **Input:** `Quantity` values from transaction records.
- **Output:** A new boolean column `QuantityOutlier` identifying transactions with unusually large or small quantities.
- **Idempotency:** Yes. The same detection rule produces identical results each time it runs.

**Transformation:** Country normalization (`CountriesCleaned`)

- **Input:** `Country` column from transaction records.
- **Output:** A new column `CountriesCleaned` where frequently occurring countries retain their original names, while countries with a very small number of transactions are grouped into the category `"Other"`.
- **Idempotency:** Yes, provided that the threshold defining "insignificant" countries remains fixed.

---

### Customer-Level Aggregations

**Transformation:** Total revenue per customer

- **Input:** Transaction records grouped by `CustomerID`.
- **Output:** Total customer revenue calculated as the sum of `Quantity × UnitPrice` across all transactions.
- **Idempotency:** Yes. Aggregations computed from the same dataset always produce the same results.

**Transformation:** Customer order count

- **Input:** Transaction records grouped by `CustomerID`.
- **Output:** Number of unique orders placed by each customer based on `InvoiceNo`.
- **Idempotency:** Yes. Counting unique invoices produces consistent results.

**Transformation:** Product diversity per customer

- **Input:** Transaction records grouped by `CustomerID`.
- **Output:** Number of distinct products (`StockCode`) purchased by each customer.
- **Idempotency:** Yes. Distinct counts are deterministic.

**Transformation:** Customer recency

- **Input:** Transaction timestamps grouped by `CustomerID`.
- **Output:** Number of days since the customer's most recent purchase.
- **Idempotency:** Yes, as long as the reference date used for the calculation remains fixed during the pipeline run.

---

### Feature Engineering for Machine Learning

**Transformation:** Average order value

- **Input:** Customer-level revenue and order count features.
- **Output:** `AverageOrderValue = TotalRevenue / OrderCount`.
- **Idempotency:** Yes. This deterministic calculation always produces the same result for the same inputs.

**Transformation:** Purchase frequency

- **Input:** Customer order history within a defined observation window.
- **Output:** Number of purchases made by a customer during that observation period.
- **Idempotency:** Yes, provided that the observation window remains fixed.

**Transformation:** Customer spending within observation window

- **Input:** Transactions occurring within the defined observation window.
- **Output:** Total spending by each customer within that period, used as an ML feature.
- **Idempotency:** Yes. The same time window and data produce identical results.

## 3.2 Storage Layer Design

| Layer   | Contents                                                                                                                                                | Format                                                             | Update Frequency                                                             | Retention                                                                                   |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Raw     | Original transaction records from batch dataset and live stream, stored exactly as received                                                             | Parquet files partitioned by ingestion date                        | Batch load once for historical dataset, then append continuously from stream | Long-term retention (indefinite) to allow full pipeline reprocessing                        |
| Clean   | Validated and cleaned transactions with duplicates removed, missing CustomerIDs removed, and derived columns such as outlier flags and CountriesCleaned | Parquet tables stored in a structured data lake                    | Updated continuously as new validated records arrive                         | Medium-to-long term retention (several years) for analytics and auditing                    |
| Feature | Aggregated customer-level features used for BI dashboards and machine learning models (customer revenue, order count, product diversity, recency, etc.) | Analytical tables in columnar format (Parquet or warehouse tables) | Updated daily for analytics and feature refresh                              | Short-to-medium retention (1–2 years) since features can be recomputed from the clean layer |

---

### Raw Layer Justification

The raw layer stores the original data exactly as it is received from ingestion. This ensures the pipeline can always be reprocessed if transformations or validation logic change. Parquet is chosen because it is efficient for large datasets and supports compression while preserving schema information. Since raw data is rarely queried directly but may be needed for reprocessing, long-term retention is appropriate.

### Clean Layer Justification

The clean layer contains validated and standardized transaction data that downstream systems can safely use. This layer is frequently read by transformation jobs and analytics processes, so a columnar format such as Parquet improves query performance and storage efficiency. The dataset will grow over time as new transactions are appended, but partitioning by date keeps queries manageable.

### Feature Layer Justification

The feature layer stores aggregated datasets optimized for analytics and machine learning. BI dashboards and ML pipelines read from this layer rather than directly querying transactional records. Storing these features in a columnar format allows fast analytical queries and efficient storage of large aggregated tables. Since features can always be recomputed from the clean layer, retention requirements are shorter.

## 3.3 Incremental Update Strategy

The pipeline processes new data incrementally so that only newly arriving transactions are processed instead of reprocessing the entire dataset. This approach improves efficiency and allows the system to scale as the dataset grows.

### Tracking Processed Data

To track what has already been processed, the pipeline uses a **high-water mark strategy** based on the `InvoiceDate` timestamp. Each processing job records the latest processed timestamp after successfully completing a batch. When the pipeline runs again, it only processes records with an `InvoiceDate` greater than the stored high-water mark. This ensures that previously processed transactions are not duplicated while allowing the pipeline to continue processing new data.

For streaming ingestion, each incoming transaction is assigned an ingestion timestamp, and records are appended to the raw layer. Stream processing systems maintain offsets to ensure that events are consumed exactly once.

### Handling Late-Arriving Records

Late-arriving records can occur if transactions are delayed in the upstream system. To handle this, the pipeline allows a **time buffer window** when processing incremental data. For example, each processing run may reprocess the most recent time window (such as the last 24 hours) to capture delayed records. Deduplication rules ensure that reprocessing this window does not create duplicate entries.

If a record arrives outside the allowed window, it is still written to the raw layer and flagged for reprocessing during periodic full or partial backfill jobs.

### Refreshing Customer-Level Features

Customer-level features are refreshed through scheduled batch jobs. Each day, the pipeline recomputes customer aggregates such as total revenue, order count, product diversity, and recency using the latest clean transaction data. These updates ensure that the feature layer always reflects the most recent transaction history.

The machine learning training dataset is refreshed weekly by recomputing features within a defined observation window. This ensures that the model is trained using up-to-date customer behavior while maintaining consistent feature definitions.
