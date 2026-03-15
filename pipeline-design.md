# Pipeline Design: Online Retail Data Pipeline

## Task 1: Pipeline Architecture

### 1.1 — End-to-End Architecture Diagram

```mermaid
graph TD
    subgraph Sources
        A[Historical Batch: Online Retail.xlsx]
        B[Live Stream: Row-by-row transactions]
    end

    subgraph Ingestion_Layer
        C[Batch Ingestion: Python/PySpark]
        D[Stream Ingestion: Python Generator]
    end

    subgraph Raw_Layer
        E[(Raw Storage: Parquet, partitioned by date)]
    end

    subgraph Validation
        F[Schema Validator]
        G[Value Range Checker]
        H[Business Rule Engine]
        I[(Quarantine: Dead Letter Queue)]
    end

    subgraph Transformation
        J[Data Cleaner]
        K[Derived Columns: LineTotal, flags]
        L[Customer Aggregations]
        M[Feature Engineering: ML features]
    end

    subgraph Storage_Layers
        N[(Clean Layer: Delta/Parquet)]
        O[(Feature Layer: SQL Table)]
    end

    subgraph Consumers
        P[BI Dashboard: nightly batch]
        Q[ML Model: weekly retrain]
    end

    subgraph Monitoring
        R[Data Quality Monitor]
        S[Freshness & Volume Checker]
        T[Schema Drift Detector]
        U[Alerting: Email/Slack]
    end

    A --> C
    B --> D
    C --> E
    D --> E
    E --> F
    F --> G
    G --> H
    H -- Invalid --> I
    H -- Valid --> J
    J --> K
    K --> L
    L --> M
    K --> N
    M --> O
    N --> P
    O --> Q
    E --> R
    N --> R
    R --> S
    R --> T
    S --> U
    T --> U
```

---

### 1.2 — Component Descriptions

**Historical Batch Ingestion (Python/PySpark)**
This component reads the `Online Retail.xlsx` file from disk and converts it into a standardized tabular format. It receives the raw Excel file as input and produces a stream of row objects with typed fields. PySpark is used here because the dataset is large enough to benefit from distributed processing, and it provides built-in support for reading Excel files via third-party libraries. The output is written to the Raw Layer in Parquet format, partitioned by `InvoiceDate`.

**Stream Ingestion (Python Generator)**
This component simulates a live transaction feed by emitting one row at a time, mimicking a real-time event source such as a Kafka topic or webhook. It receives individual transaction records as input and produces the same standardized row format as the batch ingestion path. Both ingestion paths converge at the Raw Layer to ensure a single consistent landing zone regardless of source.

**Raw Layer (Landing Zone)**
The Raw Layer stores all ingested data in its original, unmodified form before any validation or transformation. It receives output from both ingestion components and stores data as Parquet files partitioned by `ingestion_date`. Parquet is chosen because of its efficient columnar compression, which minimises storage costs for long-term retention, and because it can be re-read at any time if downstream processing needs to be replayed from scratch.

**Schema Validator**
The Schema Validator checks that every incoming record has the correct field names, data types, and non-null constraints defined in the schema contract. It receives raw records from the Raw Layer and passes either a `valid` or `invalid` signal along with the record. Records that fail schema checks are immediately routed to the Dead Letter Queue with a `failure_reason` tag of `schema_violation`.

**Value Range Checker**
This component enforces numeric and temporal boundaries on validated fields. It receives schema-valid records and checks that values fall within acceptable business ranges (e.g. `UnitPrice > 0`, `InvoiceDate` is not in the future). Records failing these checks are routed to the Dead Letter Queue with `failure_reason = range_violation`.

**Business Rule Engine**
The Business Rule Engine enforces cross-field logical consistency. It receives records that have passed the schema and range checks, and applies domain rules such as the cancellation logic (invoices starting with `C` must have negative quantities). Failures are quarantined with `failure_reason = business_rule_violation`.

**Dead Letter Queue (Quarantine)**
The Dead Letter Queue is a persistent Parquet table that stores all records that failed any validation stage. Each record retains its original field values plus three additional metadata columns: `failure_reason`, `failure_stage`, and `ingestion_timestamp`. This allows operators to inspect, fix, and replay failed records without losing the original data.

**Data Cleaner**
The Data Cleaner handles minor edge cases that slip through validation — for example filling `CustomerID` nulls with the label `"Guest"` to avoid downstream null errors. It receives validated records and produces cleaned records ready for enrichment. All operations are deterministic and idempotent: running the cleaner twice on the same input produces identical output.

**Derived Columns (LineTotal, flags)**
This component computes new columns from existing ones, including `LineTotal = Quantity × UnitPrice`, a boolean `is_cancellation` flag based on the `InvoiceNo` prefix, and date components extracted from `InvoiceDate` (year, month, day of week). These transformations are pure functions of the input columns and are therefore fully idempotent.

**Customer Aggregations**
This component groups cleaned, enriched records by `CustomerID` and computes customer-level metrics such as total revenue, order count, distinct products purchased, and days since last purchase (recency). It uses an overwrite strategy scoped to each processing date partition, which prevents double-counting if the job is re-run. Output feeds both the Clean Layer and the Feature Engineering step.

**Feature Engineering (ML features)**
This component transforms customer aggregations into ML-ready features using only data from a fixed observation window (e.g. the last 90 days). It produces a feature set with columns such as `recency_days`, `frequency`, `monetary_value`, and `product_diversity_score`. The fixed observation window makes the output deterministic and re-runnable: re-running with the same window produces identical features.

**Clean Layer**
The Clean Layer is the authoritative store of validated, enriched records. It stores data in Delta format (built on Parquet) to support time-travel queries, schema enforcement, and efficient upserts for late-arriving records. The BI Dashboard reads directly from this layer for its nightly aggregations.

**Feature Layer**
The Feature Layer stores pre-computed ML features in a SQL table optimised for fast point lookups by `CustomerID`. It receives output from the Feature Engineering step and is refreshed nightly. The ML model reads from this layer during both weekly retraining and daily prediction scoring.

**Data Quality Monitor**
This component continuously checks key health metrics across all layers: record counts per batch, null rates per column, value distribution drift, and schema consistency between ingestion runs. It reads from the Raw and Clean layers and computes statistics that are compared against baseline thresholds. Results are published to a metrics store and evaluated by the alerting component.

**Freshness & Volume Checker**
This component verifies that new data is arriving on schedule and in expected volumes. It checks that the Raw Layer has been updated within the expected window (e.g. at least once per hour for stream data, once per night for batch) and that record counts are within a normal range. Failures indicate a source outage or ingestion breakage.

**Schema Drift Detector**
The Schema Drift Detector compares the schema of the most recent batch against the registered schema contract. If new columns appear, existing columns change type, or columns disappear, it raises an alert before the change propagates to the Clean or Feature layers. This prevents silent data corruption caused by upstream source changes.

**Alerting (Email/Slack)**
The Alerting component receives signals from all three monitoring components and sends notifications to the Data Operations team. Alerts are tiered: INFO for minor anomalies (e.g. 1–2% error rate), WARNING for elevated error rates (>5%), and CRITICAL for freshness failures or schema drift events. All alerts include the affected layer, the rule that fired, and a link to the relevant quarantine records.

---

## Task 2: Validation and Error Handling Design

### 2.1 — Validation Rules

#### Schema Validations (Structural Correctness)

| Field | Expected Type | Required | Rule |
|---|---|---|---|
| `InvoiceNo` | Non-empty string | Yes | Must not be null or empty |
| `StockCode` | Non-empty alphanumeric string | Yes | Must not be null or empty |
| `Description` | String | No | If present, must be non-empty (no blank strings) |
| `Quantity` | Integer | Yes | Must be present and parseable as integer |
| `InvoiceDate` | Datetime | Yes | Must be parseable as a valid datetime |
| `UnitPrice` | Float or Decimal | Yes | Must be present and parseable as a number |
| `CustomerID` | 5-digit integer or null | No | If present, must be exactly 5 numeric digits |
| `Country` | Non-empty string | Yes | Must not be null or empty |

#### Value Range Validations (Sensible Values)

| Rule ID | Field | Rule | Reason |
|---|---|---|---|
| VR-01 | `UnitPrice` | Must be > 0 for non-cancellation records | Free or negative-priced items indicate data errors |
| VR-02 | `Quantity` | Must be between -80,000 and 80,000 | Extreme outliers from the previous lab analysis |
| VR-03 | `InvoiceDate` | Must be ≤ current timestamp | Future-dated records indicate source system clock errors |
| VR-04 | `UnitPrice` | Must be ≥ 0 for cancellation records | Refunds may have zero unit price; negatives are invalid |

#### Business Rule Validations (Domain Logic)

| Rule ID | Rule | Reason |
|---|---|---|
| BR-01 | If `InvoiceNo` starts with `'C'`, then `Quantity` must be negative | All cancellations reverse the original quantity |
| BR-02 | If `InvoiceNo` does not start with `'C'`, then `Quantity` must be positive | Standard transactions add to inventory |
| BR-03 | A single `InvoiceNo` must not be associated with more than one `Country` value | An invoice cannot originate from multiple countries |
| BR-04 | If `CustomerID` is present, `Country` must not be `'Unspecified'` | Identified customers must have a known country |

---

### 2.2 — Error Handling Flow

**Schema Violations**
Records that fail schema validation (missing required fields, wrong data types) are rejected entirely and cannot be partially accepted, because a record with an unparseable `InvoiceDate` or missing `InvoiceNo` cannot be meaningfully used downstream. The failed record is written to the Quarantine Table with `failure_stage = "schema"` and `failure_reason` describing the specific field and violation. An INFO-level alert is sent per batch if schema failures exceed 1% of records, escalating to WARNING above 5%. Recovery: once the ingestion script or source system is fixed, an operator runs the Reprocessing Job, which reads from the Quarantine Table filtered by `failure_stage = "schema"` and re-submits records through the full validation pipeline.

**Value Range Violations**
Records failing range checks are also rejected entirely and quarantined with `failure_stage = "range"`. An operator is alerted via Slack if the range failure rate for a given field exceeds 2% in a single batch — this typically signals a source system bug (e.g. price fed as pence instead of pounds). Recovery: the operator corrects the source values (e.g. divides all `UnitPrice` values by 100), updates the quarantine records, and re-submits them through the Reprocessing Job.

**Business Rule Violations**
Records failing business rule checks are quarantined with `failure_stage = "business_rule"` and the specific rule ID (e.g. `BR-01`). These failures often indicate data quality issues in the source system rather than bugs. The operator reviews a daily summary report of business rule violations, investigates the root cause (e.g. a cancellation invoice missing the `C` prefix), applies a manual correction to the quarantined records, and triggers the Reprocessing Job. If a pattern of violations is found, the source system team is notified to fix the upstream issue.

---

## Task 3: Transformation and Storage Design

### 3.1 — Transformations

| Transformation | Input | Output | Idempotent? |
|---|---|---|---|
| **Null Handling** | Validated raw records with nulls in optional fields | Records with `CustomerID` nulls replaced by `"Guest"`, `Description` nulls replaced by `"Unknown"` | Yes — static fill values produce the same result every run |
| **Derived: LineTotal** | Cleaned records with `Quantity` and `UnitPrice` | New column `LineTotal = Quantity × UnitPrice` | Yes — pure arithmetic on immutable source columns |
| **Derived: Cancellation Flag** | Cleaned records with `InvoiceNo` | Boolean column `is_cancellation = InvoiceNo.startswith('C')` | Yes — deterministic string check |
| **Derived: Date Components** | Cleaned records with `InvoiceDate` | New columns `invoice_year`, `invoice_month`, `invoice_day_of_week`, `invoice_hour` | Yes — deterministic datetime decomposition |
| **Customer Aggregations** | Enriched records grouped by `CustomerID` | Customer profile with `total_revenue`, `order_count`, `distinct_products`, `first_purchase_date`, `last_purchase_date` | Yes — uses overwrite mode scoped to the processing date partition |
| **Feature Engineering** | Customer aggregations within a fixed 90-day observation window | ML feature set: `recency_days`, `frequency`, `monetary_value`, `product_diversity_score`, `avg_order_value` | Yes — fixed observation window makes output deterministic for any given run date |

---

### 3.2 — Storage Layers

| Layer | Contents | Format | Update Frequency | Retention |
|---|---|---|---|---|
| **Raw** | Original source records, unmodified | Parquet, partitioned by `ingestion_date` | Real-time (stream) / nightly (batch) | Permanent |
| **Clean** | Validated, cleaned, enriched records | Delta (Parquet + transaction log), partitioned by `invoice_date` | Daily (nightly batch window) | Permanent |
| **Feature** | Aggregated customer ML features | SQL table (PostgreSQL), indexed by `CustomerID` | Nightly (features), weekly (full rebuild) | 24 months |

**Format Justifications:**

**Raw — Parquet:** The Raw Layer is written once and read infrequently — only when reprocessing is needed. Parquet's columnar compression minimises long-term storage costs. No time-travel is needed here because the raw data itself is the historical record. Query patterns are sequential full scans during reprocessing, which Parquet handles efficiently.

**Clean — Delta:** The Clean Layer is read daily by the BI Dashboard, which runs aggregations over large date ranges (columnar access patterns). Delta format adds a transaction log on top of Parquet, enabling: (1) time-travel queries so analysts can reproduce historical reports, (2) ACID-compliant upserts for merging late-arriving records without duplicates, and (3) schema enforcement to catch accidental upstream changes. As the dataset grows over years, Delta's Z-ordering and compaction features keep query performance stable.

**Feature — SQL Table:** The Feature Layer serves the ML model, which reads features for individual customers by `CustomerID` — a point-lookup access pattern that columnar formats handle poorly. A SQL table with a primary key index on `CustomerID` provides sub-millisecond lookups at inference time. Features are rebuilt regularly, so the 24-month retention covers multiple model retraining cycles without unbounded growth. Older features are archived to Parquet in cold storage.

---

### 3.3 — Incremental Update Strategy

**Tracking Processed Data**
The pipeline uses a High-Water Mark table that records the `ingestion_timestamp` of the last successfully processed record for each source (batch file and stream). On each run, the pipeline queries only records with `ingestion_timestamp > last_high_water_mark`. For the stream path, each event is also tagged with a monotonically increasing `sequence_id` from the source system, providing a secondary consistency check. The high-water mark is only advanced after the batch has been fully committed to the Clean Layer, preventing data loss on failure.

**Handling Late-Arriving Records**
Records that arrive after their `InvoiceDate` partition has already been written (e.g. a transaction from two days ago arriving today) are identified by comparing `InvoiceDate` against `ingestion_timestamp`. These records are merged into the Clean Layer using Delta's `MERGE INTO` (upsert) operation, which inserts new records and updates existing ones by matching on `InvoiceNo + StockCode` as the natural key. This ensures late-arriving records land in the correct historical date partition without creating duplicates. The pipeline accepts late arrivals up to 7 days; records older than that are flagged for manual review.

**Refreshing Customer Features**
Customer-level features are refreshed nightly during a scheduled batch window (02:00–04:00 UTC). The refresh re-aggregates Clean Layer data for all customers who had at least one transaction in the previous 30 days. This rolling window approach ensures the ML model's feature store stays current without reprocessing the entire history each night. A full feature rebuild from all historical data runs weekly (Sunday night) to correct any drift that accumulated during incremental updates. Feature versions are tagged with `computed_at` timestamps so the ML model can verify it is reading features from the correct generation.

---

## Data Lineage Strategy

Every record in the pipeline carries a set of lineage metadata columns that are attached at ingestion and preserved through all downstream layers:

| Column | Set at | Purpose |
|---|---|---|
| `source_type` | Ingestion | `"batch"` or `"stream"` — identifies the ingestion path |
| `source_file` | Ingestion | Filename or stream partition identifier |
| `ingestion_timestamp` | Ingestion | Wall-clock time the record entered the Raw Layer |
| `ingestion_id` | Ingestion | UUID assigned to each record at ingestion, unique across all sources |
| `pipeline_run_id` | Each stage | ID of the pipeline run that processed this record at each stage |
| `validation_status` | Validation | `"passed"` or the specific `failure_reason` |

The `ingestion_id` is the primary lineage key: every record in the Raw, Clean, and Feature layers can be traced back to its original source record using this ID. The Quarantine Table also stores the `ingestion_id`, so a quarantined record can be linked to the source row that produced it.

For customer-level aggregations and ML features, lineage is maintained at the batch level: each feature snapshot records the `pipeline_run_id` and the `observation_window_start` / `observation_window_end` dates, allowing any feature value to be reproduced by re-running the Feature Engineering step with the same inputs.