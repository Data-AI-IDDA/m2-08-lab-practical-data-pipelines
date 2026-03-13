## Task 1: Pipeline Architecture Diagram (~25 minutes)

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



## ANSWER


                    DATA SOURCES
           ┌──────────────────────────┐
           │ Historical Batch File    │
           │ Online Retail.xlsx       │
           └─────────────┬────────────┘
                         │
                         │
           ┌─────────────▼────────────┐
           │ Batch Ingestion Process  │
           └─────────────┬────────────┘
                         │

           ┌──────────────────────────┐
           │ Live Transaction Stream  │
           │ (row-by-row events)      │
           └─────────────┬────────────┘
                         │
                         ▼

                ┌──────────────────┐
                │ Ingestion Layer  │
                │ (Batch + Stream) │
                └────────┬─────────┘
                         │
                         ▼

                 RAW / LANDING ZONE
                ┌──────────────────┐
                │ Raw Storage      │
                │ Format: Parquet  │
                │ (unaltered data) │
                └────────┬─────────┘
                         │
                         ▼

                VALIDATION STAGE
                ┌─────────────────────────┐
                │ Schema Validation       │
                │ - required columns      │
                │ - correct data types    │
                │                         │
                │ Business Rule Checks    │
                │ - Quantity > 0          │
                │ - UnitPrice > 0         │
                │ - CustomerID not null   │
                └────────┬───────────────┘
                         │
         ┌───────────────┴───────────────┐
         │                               │
         ▼                               ▼

   CLEAN PIPELINE                  QUARANTINE AREA
┌──────────────────┐        ┌─────────────────────────┐
│ Clean Layer      │        │ Dead Letter Queue       │
│ Validated Data   │        │ Invalid Records         │
│ Format: Parquet  │        │ Stored for inspection   │
└────────┬─────────┘        └─────────────────────────┘
         │
         ▼

             TRANSFORMATION STAGE
     ┌──────────────────────────────────┐
     │ Data Cleaning                    │
     │ Derived Columns                  │
     │ Revenue = Quantity * UnitPrice   │
     │                                  │
     │ Customer Aggregations            │
     │ - total_spent                    │
     │ - number_of_orders               │
     │ - average_order_value            │
     └──────────────┬───────────────────┘
                    │
                    ▼

              FEATURE LAYER
        ┌────────────────────────┐
        │ Feature Storage        │
        │ Customer-level         │
        │ analytical features    │
        │ Format: Parquet/Table  │
        └──────────┬─────────────┘
                   │
                   ▼

                CONSUMERS
      ┌──────────────────────────────┐
      │ BI Dashboard                 │
      │ - Daily sales summaries      │
      │ - Top products               │
      │ - Country sales breakdown    │
      └─────────────┬────────────────┘
                    │
                    ▼
      ┌──────────────────────────────┐
      │ Machine Learning Model       │
      │ High-value customer model    │
      │ Feature updates daily        │
      │ Model retraining weekly      │
      └──────────────────────────────┘


                    MONITORING
      ┌────────────────────────────────┐
      │ Pipeline Monitoring            │
      │ - Data freshness checks        │
      │ - Volume anomaly detection     │
      │ - Schema drift detection       │
      │ - Data quality metrics         │
      │ - Alerting and logging         │
      └────────────────────────────────┘



 ### 1.2 — Describe each component

For every box in your diagram, write a short paragraph (3-5 sentences) explaining:
- What the component does
- What it receives as input and produces as output
- What technology or format you would use (e.g., "raw storage uses Parquet files organized by date")




Data Sources

The pipeline ingests data from two primary sources: a historical batch dataset and a live stream of transaction events. The historical dataset is stored in the Online Retail.xlsx file and is loaded once during initial pipeline execution. The live stream simulates real-time retail transactions arriving one record at a time. These sources provide the raw input data that enters the ingestion layer.

Ingestion Layer

The ingestion layer is responsible for collecting data from both the batch dataset and the live transaction stream and bringing it into the pipeline. It standardizes incoming records and ensures they are transferred reliably into the storage system. The input consists of batch files and streaming events, while the output is structured raw records written to the raw storage layer. Technologies such as batch loaders and streaming ingestion frameworks can be used here.

Raw Storage (Landing Zone)

The raw storage layer acts as the landing zone for all incoming data before any processing or validation occurs. Data is stored exactly as received so that the pipeline can be reprocessed if needed. The input to this component is unprocessed transaction records from the ingestion layer, and the output is raw datasets available for downstream validation. The raw layer typically stores files in Parquet format, partitioned by date for efficient storage and retrieval.

Validation Stage

The validation stage checks incoming records for schema correctness and business rule compliance. It ensures that required columns exist and that data types and values meet defined constraints such as Quantity > 0 and UnitPrice > 0. The input consists of raw records from the raw storage layer, and the output is either validated records or rejected records. Records that fail validation are redirected to a quarantine area for further inspection.

Quarantine / Dead Letter Queue

The quarantine or dead letter queue stores records that fail validation checks. This prevents invalid data from entering the clean layer while preserving problematic records for debugging and auditing. The input consists of failed validation records, and the output is a stored dataset of rejected transactions that can be reviewed later. This area typically stores data in a separate storage location with logging and metadata about the validation failure.

Clean Layer

The clean layer stores validated and standardized records that have passed all validation checks. At this stage, duplicates may be removed, missing values handled, and data formats normalized. The input consists of validated records from the validation stage, and the output is a cleaned dataset ready for transformation and feature engineering. Data in this layer is often stored in Parquet format to support efficient analytics processing.

Transformation Stage

The transformation stage enriches the cleaned data by computing derived metrics and aggregations. Examples include calculating transaction revenue (Revenue = Quantity × UnitPrice) and building customer-level metrics such as total spending and number of purchases. The input is clean transactional data, and the output is enriched analytical datasets. This stage prepares the data for downstream analytics and machine learning.

Feature Layer

The feature layer stores aggregated and engineered features used by analytical systems and machine learning models. This layer contains customer-level or product-level features that are optimized for query performance and modeling. The input is transformed data from the transformation stage, and the output is structured feature datasets. These datasets are typically stored in Parquet tables or analytical warehouse tables.

Consumer Interfaces

Two primary consumers access the processed data. The BI dashboard queries the data to produce daily sales reports, top product rankings, and geographic sales breakdowns. The machine learning pipeline uses the feature layer to train and update a model that predicts high-value customers. These consumers read from the clean and feature layers depending on their analytical requirements.

Monitoring and Observability

Monitoring ensures the pipeline operates reliably and detects issues early. It tracks metrics such as data freshness, volume anomalies, schema changes, and data quality indicators. The monitoring system receives input from multiple stages of the pipeline and produces alerts and logs when anomalies are detected. This allows engineers to quickly diagnose and resolve pipeline failures.





## Task 2: Validation and Error Handling Design (~20 minutes)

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



Below is the validation design for the Online Retail data pipeline.
The rules are organized into schema validations, value range validations, and business rule validations to ensure that only valid and trustworthy records enter the clean layer.

A. Schema Validations

Schema validations ensure that each incoming record has the correct structure, expected fields, and valid data types.

Field	Expected Type	Required	Validation Rule
InvoiceNo	String	Yes	Must be a non-empty string
StockCode	String	Yes	Must be a non-empty string
Description	String	No	May be null, but if present must be a string
Quantity	Integer	Yes	Must be an integer value
InvoiceDate	Datetime	Yes	Must be a valid date/time value
UnitPrice	Float / Decimal	Yes	Must be a numeric value
CustomerID	Integer / String	No	If present, must be a valid customer identifier
Country	String	Yes	Must be a non-empty string
Schema Validation Notes

All required columns must be present in both batch and streaming records.

Extra unexpected columns should be logged as schema drift events.

Records with missing required fields should fail validation and be sent to quarantine.

InvoiceDate must be parseable into a standard datetime format.

B. Value Range Validations

Value range validations ensure that numeric and date values are sensible and usable for downstream analytics.

Field	Rule
Quantity	Must not be 0
Quantity	Must be positive for standard sales records
Quantity	May be negative only for cancellation records
UnitPrice	Must be greater than 0 for valid sales records
UnitPrice	Must not be negative
CustomerID	If present, must be greater than 0
InvoiceDate	Must not be null
InvoiceDate	Must fall within a reasonable business time range
Country	Must not be blank
StockCode	Must not be blank
Value Range Notes

Quantity = 0 is not meaningful for a completed or cancelled transaction and should be rejected.

UnitPrice <= 0 should be treated as invalid unless there is a clearly documented business exception.

Future dates far beyond the ingestion date should be flagged as suspicious.

Blank text fields should be treated as invalid for required columns.

C. Business Rule Validations

Business rule validations enforce domain-specific logic and cross-field consistency.

Rule ID	Business Rule
BR1	If InvoiceNo starts with 'C', the record is treated as a cancellation
BR2	If InvoiceNo starts with 'C', then Quantity must be negative
BR3	If InvoiceNo does not start with 'C', then Quantity must be positive
BR4	Non-cancellation records must have UnitPrice > 0
BR5	Revenue = Quantity × UnitPrice should produce a logically consistent value
BR6	A valid transactional record should have both StockCode and InvoiceNo present
BR7	Customer-level features should only be created for records with a valid CustomerID
BR8	Records with missing CustomerID may remain in transactional analytics, but should be excluded from customer-level ML features
BR9	Duplicate records with the same key transaction fields should be flagged for deduplication
BR10	A cancellation record should correspond to a return or reversal scenario and must not be treated as a normal sale
Business Rule Notes

Cancellation logic is one of the most important domain checks in this dataset.

Not every transaction has a CustomerID, so the pipeline should distinguish between records valid for reporting and records valid for customer-level modeling.

Duplicate detection is important because duplicates can distort both BI summaries and ML features.

Business rule failures should be routed to quarantine with the specific rule violation attached.

Validation Outcome Handling

Each record should go through all three validation categories before entering the clean layer.

Passes all checks → written to the clean layer

Fails schema validation → sent to quarantine / dead letter area

Fails value or business rule validation → sent to quarantine with failure reason

Triggers suspicious but not fatal conditions → optionally accepted with a warning flag for monitoring

This design ensures that the clean layer contains only trustworthy records while preserving failed records for debugging, reprocessing, and audit purposes.


### 2.2 — Design the error handling flow

For each validation category, specify what happens when a record fails:
- Is the record rejected entirely, partially accepted, or flagged for review?
- Where does the failed record go? (dead letter queue, quarantine table, error log)
- How would an operator be alerted?
- How would you recover quarantined records after fixing the source issue?

#### ANSWER  



The pipeline handles validation failures differently depending on the type and severity of the error.
Critical failures are rejected and moved to quarantine, while less severe issues may be flagged for review and allowed to continue with warnings. This approach keeps the pipeline resilient while preserving problematic records for investigation and reprocessing.

Error Handling by Validation Category
1. Schema Validation Failures

Schema validation failures are treated as critical errors because they indicate that the record does not match the expected structure. Examples include missing required fields, invalid data types, or malformed timestamps. These records are rejected entirely and are not allowed into the clean layer.

Failed schema records are written to a quarantine table / dead letter queue (DLQ) together with metadata such as:

ingestion timestamp

source type (batch or stream)

validation rule that failed

raw record payload

error message

Operators are alerted through the monitoring system, which can trigger alerts when schema failure counts exceed a threshold or when schema drift is detected.
After the source issue is fixed, quarantined records can be recovered by running a reprocessing job that reads the quarantined data, applies the corrected schema, and resubmits valid records into the pipeline.

2. Value Range Validation Failures

Value range failures are handled based on severity. Clearly invalid values such as negative UnitPrice, zero Quantity, or impossible dates are treated as hard failures and are rejected. Suspicious but still possible values, such as unusually large order quantities, may be accepted with an anomaly flag for downstream review.

Hard-failure records are stored in the quarantine table / DLQ, while soft-failure records continue to the clean layer with a quality warning flag. All failures are also written to an error log for auditing and trend analysis.

Operators are alerted when the number of out-of-range values exceeds normal levels, since this may indicate a source-system bug or upstream data quality degradation.
Recovery happens by correcting the source logic or cleansing the quarantined data, then rerunning a targeted replay process for the affected records.

3. Business Rule Validation Failures

Business rule failures occur when a record is structurally valid but logically inconsistent. Examples include a cancellation invoice with a positive quantity or a normal invoice with a negative quantity. These records are usually rejected from the clean layer because they violate domain logic, although some may be retained in a review queue if manual inspection is useful.

Failed business-rule records are written to a quarantine table with the rule name, failure reason, and original record contents. If the record is not fully invalid but only suspicious, it may be routed to the clean layer with a review flag, depending on business policy.

Operators are alerted through dashboards and anomaly alerts when business rule failures spike unexpectedly.
After the issue is understood and corrected, quarantined records can be fixed either at the source or through a controlled remediation script, then replayed into validation and transformation stages.

Failure Routing Policy

The pipeline uses a severity-based routing policy:

Validation Type	Typical Action	Destination	Operator Alert
Schema failure	Reject entirely	Quarantine / DLQ	Immediate alert if threshold exceeded
Severe value range failure	Reject entirely	Quarantine / DLQ	Alert on abnormal spike
Mild value anomaly	Accept with warning flag	Clean layer + error log	Dashboard warning
Business rule failure	Usually reject; sometimes flag for review	Quarantine or review table	Alert on rule failure spike
Quarantine / Dead Letter Queue Design

The quarantine area stores all failed records in a structured form so they can be audited and replayed later. Each quarantined record should include:

original raw record

source system (batch or stream)

ingestion timestamp

validation category

failed rule name

detailed error message

processing status (new, reviewed, fixed, replayed)

replay timestamp if reprocessed

This makes the quarantine area both an operational recovery tool and a data quality audit trail.

Operator Alerting Strategy

Operators should be alerted through centralized monitoring and observability tools. Alerts should be triggered for:

sudden spikes in failed records

repeated schema mismatches

increasing anomaly rate

large quarantine backlog

replay failures

Alert channels may include:

monitoring dashboards

email notifications

Slack / Teams alerts

incident management systems

Low-volume isolated failures may only be logged, while high-severity or repeated failures should generate immediate alerts.

Recovery and Reprocessing Flow

After the root cause is fixed, quarantined records should not be edited manually one by one unless the volume is very small. Instead, the preferred recovery process is:

Identify the source issue from logs and quarantine metadata

Fix the upstream source or validation/transformation logic

Mark affected quarantined records as eligible for replay

Run a reprocessing job from the quarantine table

Re-validate the records using the updated rules

Send successful records to the clean layer and keep remaining failures in quarantine

This design supports controlled recovery without losing data or polluting downstream layers.

Example Error Handling Scenarios
Example 1: Missing InvoiceDate

A record missing InvoiceDate fails schema validation. The record is rejected, written to quarantine, and counted in schema failure metrics. If many such failures appear, an operator alert is triggered. Once the upstream issue is fixed, the quarantined records are replayed.

Example 2: UnitPrice = -5

This fails value range validation. The record is rejected and stored in quarantine with the failed rule name. Operators are alerted if negative prices exceed a configured threshold. After correcting the source bug, affected records are reprocessed.

Example 3: Cancellation invoice with positive quantity

This fails a business rule. The record is rejected from the clean layer and sent to quarantine for investigation. The operator sees the spike in business-rule failures on the monitoring dashboard and can trigger replay after correction.



## Task 3: Transformation and Storage Design (~20 minutes)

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


### ANSWER

the transformation stage processes validated transactional data and prepares it for analytics and machine learning. These transformations clean remaining edge cases, derive additional columns, and generate aggregated customer-level features used by downstream systems.

1. Remove Duplicate Transactions

Input:
Validated transaction records.

Output:
A dataset where duplicate rows are removed using unique identifiers such as InvoiceNo, StockCode, and InvoiceDate.

Idempotency:
Yes. Removing duplicates is idempotent because repeating the operation will not change the result once duplicates have been removed.

2. Normalize Text Fields

Input:
Text fields such as Description and Country.

Output:
Standardized text values where extra spaces are trimmed and formatting is consistent (for example normalized casing).

Idempotency:
Yes. Running normalization multiple times produces the same standardized result.

3. Compute Transaction Revenue

Input:
Quantity and UnitPrice.

Output:
A derived column called Revenue calculated as:

Revenue = Quantity × UnitPrice

Idempotency:
Yes. This is a deterministic calculation, so rerunning it produces the same result.

4. Create Cancellation Flag

Input:
InvoiceNo.

Output:
A boolean column is_cancellation indicating whether the transaction is a cancellation.
Invoices starting with "C" are marked as cancellations.

Idempotency:
Yes. The flag is derived directly from the invoice identifier.

5. Extract Date Components

Input:
InvoiceDate.

Output:
Additional date features such as:

invoice_year

invoice_month

invoice_day

These fields support time-based analytics and aggregation.

Idempotency:
Yes. Date components are deterministically derived from the original timestamp.

6. Filter Remaining Edge Cases

Input:
Clean validated transaction dataset.

Output:
A filtered dataset where incomplete or inconsistent records that passed validation but still appear suspicious are removed or flagged.

Idempotency:
Yes. Filtering rules always produce the same filtered dataset.

7. Customer Total Revenue

Input:
Transaction dataset grouped by CustomerID.

Output:
A customer-level feature called total_revenue, representing the total spending of each customer.

Idempotency:
Yes. The aggregation is recomputed from the full transaction history.

8. Customer Order Count

Input:
Transactions grouped by CustomerID.

Output:
A feature order_count representing the number of transactions per customer.

Idempotency:
Yes. The count is recomputed from the dataset and produces the same result when rerun.

9. Product Diversity per Customer

Input:
Customer transaction history.

Output:
A feature unique_products representing the number of distinct products purchased by each customer.

Idempotency:
Yes. The value is calculated using unique product identifiers.

10. Customer Recency Feature

Input:
Customer transaction timestamps (InvoiceDate).

Output:
A feature called recency_days, representing the number of days since the customer's most recent purchase.

Idempotency:
Yes. The calculation is based on the most recent transaction date.

11. Average Order Value

Input:
Customer-level revenue and order counts.

Output:
A feature avg_order_value calculated from total revenue divided by the number of orders.

Idempotency:
Yes. It is derived deterministically from aggregated values.

12. Purchase Frequency

Input:
Customer transaction history within the observation window.

Output:
A feature purchase_frequency representing how frequently a customer makes purchases.

Idempotency:
Yes. The feature is recomputed from historical transactions.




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




## ANSWER

The pipeline stores data in a layered architecture consisting of raw, clean, and feature layers. Each layer serves a specific purpose in the data processing lifecycle and allows the pipeline to support reprocessing, analytics, and machine learning workloads efficiently.

Storage Layer Overview

Layer: Raw
Contents:
Original transactional data ingested from the historical batch file and the live transaction stream. Data is stored exactly as received without transformations.

Format:
Parquet files.

Update frequency:
Updated continuously as new batch or streaming data arrives.

Retention:
Long-term retention to allow reprocessing, debugging, and auditing of historical raw data.

Layer: Clean
Contents:
Validated and standardized transaction data after passing schema validation and business rule checks. Minor cleaning and normalization operations have been applied.

Format:
Parquet files partitioned by date.

Update frequency:
Updated each time the pipeline processes new validated data.

Retention:
Medium to long-term retention to support analytics queries and historical reporting.

Layer: Feature
Contents:
Aggregated and engineered features derived from the clean transaction data. This includes customer-level metrics such as total revenue, order count, product diversity, recency, and other features used by the machine learning model.

Format:
Parquet tables or analytical warehouse tables optimized for fast querying.

Update frequency:
Updated daily or according to the ML feature refresh schedule.

Retention:
Shorter retention compared to raw data because features can be recomputed from the clean layer if necessary.

Format Justification

Parquet is chosen as the storage format for all layers because it is a columnar storage format that provides efficient compression and fast analytical queries. This is especially important for large datasets such as retail transaction logs.

The raw layer may grow significantly over time because it stores all ingested records, so an efficient format like Parquet helps reduce storage cost. The clean layer is frequently read by analytics systems, so columnar storage improves query performance.

The feature layer is optimized for downstream consumers such as BI dashboards and machine learning pipelines. Storing feature datasets in Parquet or analytical tables ensures efficient aggregation queries and fast model training.



### 3.3 — Design incremental updates

Explain how your pipeline handles new data arriving over time:
- How do you track what has already been processed? (high-water mark, change data capture, etc.)
- How do you handle late-arriving records?
- When and how do customer-level features get refreshed?




### ANSWER



The pipeline is designed to process new data incrementally rather than reprocessing the entire dataset each time. Incremental processing improves efficiency, reduces compute costs, and allows the system to scale as transaction volumes grow.

Tracking Processed Data

To track which records have already been processed, the pipeline uses a high-water mark strategy based on the transaction timestamp (InvoiceDate). After each pipeline run, the system stores the latest processed timestamp in a metadata table.

During the next pipeline execution, only records with a timestamp greater than the stored high-water mark are processed. This ensures that the pipeline processes only new transactions while avoiding duplicate processing of previously handled data.

Handling Late-Arriving Records

Retail transaction systems may occasionally produce late-arriving records due to delays in upstream systems. To account for this, the pipeline uses a lookback window strategy.

Instead of processing only records strictly newer than the high-water mark, the pipeline reprocesses a small time window before the last processed timestamp. For example, the system may reprocess transactions from the previous two days.

This approach ensures that delayed records are captured while maintaining incremental processing efficiency.

Refreshing Customer-Level Features

Customer-level features are derived from transaction history and must be updated as new transactions arrive. The pipeline refreshes these features on a daily batch schedule.

During each refresh cycle, new transactions are incorporated into the clean dataset, and customer-level aggregates such as total revenue, order count, product diversity, and recency are recalculated. These updated features are written to the feature layer for use by downstream systems.

The machine learning model uses these refreshed features for training and prediction, ensuring that the model always operates on the most recent available customer data.