# Pipeline Design Architecture
## Online Retail Data Pipeline — Complete Design Document

---

# Task 1: Pipeline Architecture Diagram

## 1.1 — End-to-End Architecture

The diagram below shows the complete data pipeline from raw sources to end consumers. It is designed using a **Medallion Architecture** (Raw → Clean → Feature) combined with parallel batch and streaming ingestion paths, a validation gate with a dead letter queue, and a monitoring overlay across all stages.

```
┌───────────────────────────────────────────────────────────────────────────┐
│                           DATA SOURCES                                    │
│                                                                           │
│  ┌─────────────────────────┐        ┌─────────────────────────────────┐  │
│  │   Batch File            │        │   Live Transaction Stream       │  │
│  │   Online Retail.xlsx    │        │   (row-by-row event feed)       │  │
│  │   (one-time load)       │        │   (simulates real-time orders)  │  │
│  └────────────┬────────────┘        └──────────────┬──────────────────┘  │
└───────────────┼──────────────────────────────────────┼────────────────────┘
                │                                      │
                ▼                                      ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                        INGESTION LAYER                                    │
│                                                                           │
│  ┌─────────────────────────┐        ┌─────────────────────────────────┐  │
│  │   Batch Ingestor        │        │   Stream Ingestor               │  │
│  │   (pandas / openpyxl)   │        │   (Kafka consumer / file watcher│  │
│  │   - reads .xlsx         │        │   - reads one row at a time     │  │
│  │   - chunks into batches │        │   - appends to landing zone)    │  │
│  └────────────┬────────────┘        └──────────────┬──────────────────┘  │
└───────────────┼──────────────────────────────────────┼────────────────────┘
                │                                      │
                └──────────────────┬───────────────────┘
                                   ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                     LANDING ZONE — RAW LAYER                              │
│                                                                           │
│   storage/raw/                                                            │
│   └── year=YYYY/month=MM/day=DD/                                         │
│       └── batch_<timestamp>.parquet   OR   stream_<timestamp>.parquet    │
│                                                                           │
│   Format: Parquet (snappy compression), partitioned by InvoiceDate        │
│   Immutable — never modified after write                                  │
└──────────────────────────────┬────────────────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                       VALIDATION STAGE                                    │
│                                                                           │
│   ┌────────────────────────────────────────────────────────────────┐     │
│   │  Schema Checks       Value Range Checks    Business Rules       │     │
│   │  - field presence    - Quantity > 0         - C-prefix ↔ neg   │     │
│   │  - type correctness  - UnitPrice > 0          Quantity         │     │
│   │  - non-null required - valid InvoiceDate    - CustomerID format │     │
│   │  - string length     - known Country        - cross-field logic │     │
│   └──────────────────────────────┬─────────────────────────────────┘     │
│                                  │                                        │
│              ┌───────────────────┼────────────────────────┐              │
│              │ PASSED            │           FAILED        │              │
└──────────────┼───────────────────┼─────────────────────────┼─────────────┘
               │                  │                          │
               ▼                  │                          ▼
┌──────────────────────────┐      │    ┌────────────────────────────────────┐
│  TRANSFORMATION STAGE    │      │    │  QUARANTINE / DEAD LETTER AREA     │
│                          │      │    │                                    │
│  - Type casting          │      │    │  storage/quarantine/               │
│  - String normalisation  │      │    │  └── error_type=<rule_id>/         │
│  - UTC datetime convert  │      │    │      └── <timestamp>.parquet       │
│  - Deduplication         │      │    │                                    │
│  - LineTotal calculation │      │    │  Each record tagged with:          │
│  - Cancellation flag     │      │    │  - error_type                      │
│  - Outlier capping       │      │    │  - failed_rule_id                  │
│  - NULL imputation       │      │    │  - source_file                     │
│  - StockCode filtering   │      │    │  - ingestion_timestamp             │
│  - Country grouping      │      │    │                                    │
│  - Customer aggregation  │      │    │  Reprocessed after manual fix      │
│  - RFM feature calc      │      │    └────────────────────────────────────┘
└────────────┬─────────────┘      │
             │                    │
             ▼                    │
┌───────────────────────────────────────────────────────────────────────────┐
│                   CLEAN LAYER (Validated Transactions)                    │
│                                                                           │
│   storage/clean/                                                          │
│   └── year=YYYY/month=MM/day=DD/                                         │
│       └── clean_<timestamp>.parquet                                       │
│                                                                           │
│   Format: Parquet (snappy), partitioned by InvoiceDate                   │
│   Row-level data, all fields validated and typed                         │
└──────────────────────────────┬────────────────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                  FEATURE LAYER (Aggregated & Engineered)                  │
│                                                                           │
│   storage/feature/                                                        │
│   ├── customer_features_<date>.parquet   (RFM + revenue aggregates)      │
│   ├── daily_sales_<date>.parquet         (BI dashboard feed)             │
│   └── product_features_<date>.parquet   (product-level stats)            │
│                                                                           │
│   Format: Parquet (snappy), refreshed daily                              │
└──────────────┬──────────────────────────────────────┬─────────────────────┘
               │                                      │
               ▼                                      ▼
┌─────────────────────────┐             ┌─────────────────────────────────┐
│   BI DASHBOARD          │             │   ML MODEL                      │
│   (Power BI / Tableau)  │             │   (Customer Value Classifier)   │
│                         │             │                                 │
│   Reads: Feature Layer  │             │   Reads: Feature Layer          │
│   + Clean Layer         │             │   (customer_features)           │
│   Schedule: nightly     │             │   Retrain: weekly               │
│   batch refresh         │             │   Feature refresh: daily        │
└─────────────────────────┘             └─────────────────────────────────┘

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
                        MONITORING OVERLAY (cross-cutting)
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

   Monitors all stages above:
   - Row counts at each stage (source vs. raw vs. clean vs. feature)
   - Quarantine rate per batch (alert if > 5%)
   - Data freshness: time since last successful write per layer
   - Schema drift detection: column presence and type checks on new files
   - Volume anomalies: +/- 30% deviation from 7-day rolling average
   - Latency: end-to-end pipeline duration per run
   - Alerts via: Slack / Email / PagerDuty
```

---

## 1.2 — Component Descriptions

### Data Sources

The pipeline receives data from two fundamentally different sources that must be handled by separate ingestion paths. The **Batch File** (`Online Retail.xlsx`) is a static Excel snapshot containing ~541,909 rows of historical UK retail transactions from 2010–2011, encompassing fields such as `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, and `Country`. The **Live Stream** simulates a real-time order feed where new transactions arrive one row at a time, emulating an e-commerce checkout system or a point-of-sale terminal sending events as they occur. Both sources produce the same logical schema, but the ingestion mechanics differ significantly — the batch file is loaded once as a full historical seed, while the stream is continuously polled or event-driven. The two paths converge at the Landing Zone, ensuring that all downstream components treat historical and live data identically from that point forward.

---

### Ingestion Layer

The Ingestion Layer is responsible for reading data from both sources and reliably depositing it into the Landing Zone without loss or corruption. For the batch path, the ingestor uses `pandas` with `openpyxl` to read the `.xlsx` file in configurable chunks (e.g., 10,000 rows per chunk) to avoid exhausting memory, then serialises each chunk to Parquet with a timestamp-based filename. For the stream path, the ingestor listens for new row events (via a file watcher, a Kafka consumer, or a simple polling loop), buffers a configurable number of records (e.g., 100 rows or 60 seconds, whichever comes first), and flushes the buffer to a Parquet micro-batch file. The ingestor attaches metadata to every output file: `source_type` (batch or stream), `ingestion_timestamp`, and `source_filename`. It implements a retry mechanism — if writing to the Landing Zone fails, the ingestor retries up to three times with exponential backoff before raising an alert. Importantly, the ingestor is idempotent: if the same source file is ingested twice (due to a retry), the output file is identified by a deterministic hash of the source content and the process skips already-written files.

---

### Landing Zone (Raw Layer)

The Landing Zone is the first and most critical persistence point in the pipeline. Its defining property is **immutability** — once a file is written here, it is never modified or deleted during the normal pipeline lifecycle. This ensures that if a bug is introduced in any downstream stage, engineers can always return to the raw data and reprocess from scratch without data loss. Raw data is stored in **Parquet format** (with snappy compression) organised into a Hive-style directory tree: `storage/raw/year=YYYY/month=MM/day=DD/<filename>.parquet`. Parquet is chosen over CSV or the original Excel format because it compresses 3–5× better, preserves type information in the schema, and supports columnar pushdown so that validation queries only read the columns they need. No transformation of any kind is applied at this stage — not even type casting. The raw layer is the source of truth for reprocessing and data auditing.

---

### Validation Stage

The Validation Stage is the quality gate that separates trustworthy data from records that must be quarantined. It reads each raw Parquet file and applies three tiers of checks: schema validations (field presence, data types, string non-emptiness), value range validations (acceptable numeric ranges), and business rule validations (cross-field logic). Each record is evaluated against all rules independently, and a record is failed if it violates any one rule. Passed records are forwarded to the Transformation Stage; failed records are enriched with error metadata and written to the Quarantine Area. The validation logic is implemented as a configurable rule engine (a list of Python functions or a Great Expectations suite) so that rules can be added, modified, or disabled without rewriting the core pipeline. The stage is designed to be stateless and idempotent: running it twice on the same input produces the same output.

---

### Quarantine / Dead Letter Area

The Quarantine Area is a persistent holding zone for records that fail validation. Rather than discarding invalid records — which would make root-cause analysis impossible — the pipeline routes them here with full provenance metadata. Each quarantined record is stored in Parquet format under `storage/quarantine/error_type=<rule_id>/<timestamp>.parquet`, meaning that all records failing the same rule are grouped together for efficient analysis. Every quarantined record carries four extra fields: `error_type` (e.g., `"schema.missing_required_field"`), `failed_rule_id` (e.g., `"RULE_03_NEGATIVE_UNIT_PRICE"`), `source_file` (the raw Parquet file it came from), and `quarantine_timestamp`. Operators can query the quarantine area to understand the most common failure modes. Once the root cause is resolved — either by fixing the source system or correcting the validation rule — the affected records can be re-fed into the pipeline by copying the quarantine file back into the Landing Zone and triggering a reprocessing run.

---

### Transformation Stage

The Transformation Stage is the computational core of the pipeline, converting validated raw records into analysis-ready data. It receives a stream of validated records and applies a sequence of deterministic, idempotent transformations: type casting, string normalisation, UTC timestamp conversion, deduplication, derived column computation (`LineTotal`, `IsCancellation`), outlier capping, missing value imputation, non-product StockCode filtering, and country grouping. These row-level transformations produce the Clean Layer output. A second pass over the Clean Layer computes customer-level aggregations (total revenue, order count, product diversity, recency) and RFM features for the ML model, which are written to the Feature Layer. The transformation logic is implemented as pure functions with no side effects, making each step independently testable and re-runnable. All transformations use vectorised Pandas/NumPy operations for performance.

---

### Clean Layer

The Clean Layer stores every validated, transformed transaction at row level — one row per line item, exactly as it appeared in the source, but with corrected types, enriched fields, and anomalies handled. This is the single source of truth for historical analysis. Data analysts connect to this layer via SQL-on-Parquet tools (e.g., DuckDB, Athena, or Spark) to investigate individual transactions, perform ad hoc queries, or feed BI tools that need granular data. The layer is partitioned by `InvoiceDate` (year/month/day), which drastically reduces the data scanned when querying a specific time range. Format is Parquet with snappy compression. The Clean Layer supports **time-travel** in the sense that each daily partition is never overwritten — late-arriving records for a past date are appended as a new file within that partition rather than rewriting existing files.

---

### Feature Layer

The Feature Layer contains pre-aggregated, pre-engineered datasets that are optimised for the specific consumption patterns of the BI dashboard and the ML model. It does not store individual transactions; instead, it stores summaries such as customer-level RFM scores, daily sales totals by country, and product-level popularity metrics. Because the Feature Layer is derived entirely from the Clean Layer, it can always be regenerated. It is refreshed on a daily schedule: each night, the pipeline reads the new clean data and recomputes the feature tables, writing them as versioned Parquet files (`customer_features_YYYYMMDD.parquet`). This design means the ML model can always access a consistent snapshot of features from any past date, which is essential for reproducible model training. Format is Parquet; retention is 90 days of daily snapshots (older versions are archived to cold storage).

---

### Consumer Interfaces

The pipeline serves two consumers with different access patterns. The **BI Dashboard** (Power BI or Tableau) connects to the Feature Layer for aggregated metrics (daily sales by country, top products, revenue trends) and to the Clean Layer for drill-down analysis. It is refreshed nightly by a scheduled batch job that writes the latest feature tables; the dashboard then reads these static files, so it never issues expensive ad hoc queries against the raw Clean Layer. The **ML Model** reads the `customer_features_YYYYMMDD.parquet` table from the Feature Layer to obtain RFM and spending features for each customer. It is retrained weekly using the full historical feature table, and the features themselves are updated daily so the model serving layer always has fresh input. Both consumers access data through read-only service accounts and never write back to any pipeline layer.

---

### Monitoring

Monitoring is a cross-cutting concern that observes every stage of the pipeline and surfaces anomalies before they propagate to consumers. It tracks four dimensions. **Pipeline reliability**: each stage emits a completion event with row counts and duration; if a stage fails or does not emit within its expected window, an alert is triggered via Slack and PagerDuty. **Data quality**: the monitoring system computes the quarantine rate (failed records / total records) for every batch; if this exceeds 5%, an alert is sent and the downstream stages are blocked from consuming the affected batch. **Freshness**: the system checks that each layer was written within its expected SLA (e.g., the Clean Layer must be updated within 2 hours of the source batch arriving); stale layers trigger a warning. **Volume anomalies**: the daily row count in each layer is compared against a 7-day rolling average; deviations beyond ±30% trigger an alert indicating a possible source-system issue or data drop. Monitoring metadata is written to a separate `storage/monitoring/` path and surfaced through a lightweight operations dashboard.

---

---

# Task 2: Validation and Error Handling Design

## 2.1 — Validation Rules

The validation rules below are derived directly from the Online Retail Dataset's observed properties: ~541,909 rows, 8 columns, ~25% missing `CustomerID`, a mix of regular and cancellation invoices (prefix 'C'), non-product StockCodes (e.g., 'POST', 'DOT', 'M'), zero and negative prices, and a strong UK-dominated country distribution.

---

### Category A — Schema Validations (Structural Correctness)

| # | Field | Expected Type | Required? | Rule |
|---|-------|--------------|-----------|------|
| S1 | `InvoiceNo` | String | **Yes** | Must be a non-empty string. Must match pattern `^\d{6}$` (standard) or `^C\d{6}$` (cancellation). No other prefixes are permitted. |
| S2 | `StockCode` | String | **Yes** | Must be a non-empty string. Standard product codes match `^\d{5}[A-Z]?$`. Non-product codes (e.g., `POST`, `DOT`, `M`, `BANK CHARGES`) are valid for ingestion but will be filtered out during transformation. |
| S3 | `Description` | String | No | If present, must be a non-empty string with at least one non-whitespace character. Allowed to be `NULL` (handled by imputation in transformation). |
| S4 | `Quantity` | Integer | **Yes** | Must be a non-null integer (positive or negative — direction is validated by business rules below). Cannot be `NULL` or a float with a non-zero decimal component. |
| S5 | `InvoiceDate` | DateTime | **Yes** | Must be a non-null, parseable datetime. Must be in ISO 8601 format or the Excel serial number format. Must fall within a plausible date range: 2000-01-01 to the current processing date + 1 day (to allow for timezone edge cases). |
| S6 | `UnitPrice` | Decimal (float) | **Yes** | Must be a non-null numeric value. Must not be `NaN` or `Inf`. Type must be castable to `float64`. |
| S7 | `CustomerID` | Integer (nullable) | No | If present, must be a 5-digit integer in the range 10000–99999. Fractional values (e.g., `12345.0`) are accepted and will be cast to integer. If absent (`NULL`), the record is valid but flagged — downstream imputation assigns the placeholder `"UNKNOWN"`. |
| S8 | `Country` | String | **Yes** | Must be a non-empty string. Must appear in the known country list derived from the dataset (38 distinct values). Entries like `"Unspecified"` and `"European Community"` are accepted as valid non-standard values. |

---

### Category B — Value Range Validations (Sensible Values)

| # | Field | Rule | Rationale |
|---|-------|------|-----------|
| V1 | `Quantity` | For standard invoices (no 'C' prefix): `Quantity` must be `> 0`. | A sale cannot involve zero or negative items. Zero or negative quantities on non-cancellation invoices are data-entry errors or inventory adjustments, not retail transactions. |
| V2 | `Quantity` | For cancellation invoices ('C' prefix): `Quantity` must be `< 0`. | Returns must reduce inventory; a positive quantity on a cancellation is logically contradictory. |
| V3 | `UnitPrice` | For standard invoices: `UnitPrice` must be `> 0`. | Revenue computations require a positive price. Zero prices distort average order value calculations. |
| V4 | `UnitPrice` | `UnitPrice` must be `< 15,000`. | The highest legitimate unit price observed in the dataset is approximately £13,541. Any value above £15,000 is a likely data entry error (e.g., price entered in cents instead of pounds, or an extra digit typed). Such records are quarantined for review. |
| V5 | `Quantity` | `Quantity` must be in the range `(-15,000, +15,000)`. | The 99th percentile of quantity in the dataset is approximately 200 units. Quantities beyond ±15,000 represent extreme outliers that likely indicate bulk-order import errors or system faults, and are quarantined for review before being capped during transformation. |
| V6 | `InvoiceDate` | `InvoiceDate` must be `≥ 2009-01-01` and `≤ current_date + 1 day`. | The dataset covers 2010–2011. Dates before 2009 or in the far future are almost certainly data corruption. |
| V7 | `CustomerID` | When non-null: must be in range `[10000, 99999]`. | The dataset uses 5-digit integer customer identifiers. Any value outside this range is invalid. |

---

### Category C — Business Rule Validations (Domain Logic)

| # | Rule | Fields Involved | Rationale |
|---|------|----------------|-----------|
| B1 | **Cancellation–Quantity Consistency:** If `InvoiceNo` starts with `'C'`, then `Quantity` must be `< 0`. | `InvoiceNo`, `Quantity` | In the Online Retail Dataset, 'C'-prefixed invoices are credit notes / cancellations. A positive quantity on a cancellation is a logical contradiction that must be quarantined. |
| B2 | **Standard Invoice–Quantity Consistency:** If `InvoiceNo` does not start with `'C'`, then `Quantity` must be `> 0`. | `InvoiceNo`, `Quantity` | Normal sales transactions represent items dispatched; zero or negative quantities on a non-cancellation invoice indicate a data error. |
| B3 | **Zero-Price Exception:** If `UnitPrice == 0`, the record is quarantined unless `StockCode` is in the approved zero-price list (e.g., samples, donations, or known promotional codes identified during profiling). | `UnitPrice`, `StockCode` | Zero-price records are valid only for specific stock codes. Unrecognised zero-price entries corrupt revenue aggregations and must be reviewed. |
| B4 | **Cancellation–Price Consistency:** If `InvoiceNo` starts with `'C'`, `UnitPrice` should still be `> 0` (cancellations reverse quantity, not price). | `InvoiceNo`, `UnitPrice` | A cancellation with `UnitPrice = 0` produces a `LineTotal` of 0, which incorrectly implies no revenue was returned to the customer. Such records are flagged for review. |
| B5 | **Customer–Country Stability:** A single `CustomerID` should not be associated with more than 3 distinct countries across all historical records. | `CustomerID`, `Country` | Occasional country changes (e.g., a customer moves) are acceptable, but a customer appearing in 10+ countries indicates a `CustomerID` collision or data corruption. These records are flagged (not rejected) for review. |
| B6 | **LineTotal Sign Consistency:** The computed `LineTotal = Quantity × UnitPrice` must be negative for cancellations and positive for standard transactions. If this derived check fails after passing B1–B2, the record is quarantined as a cross-field anomaly. | `InvoiceNo`, `Quantity`, `UnitPrice` | This is a derived sanity check that catches edge cases where individual field values are technically valid but produce an illogical combined result. |
| B7 | **Invoice–Date Recurrence:** A single `InvoiceNo` must have only one distinct `InvoiceDate`. If the same `InvoiceNo` appears with two different dates, it indicates a data duplication or identifier reuse error. | `InvoiceNo`, `InvoiceDate` | `InvoiceNo` is a unique transaction identifier; if the same invoice appears on two different dates, one of the records is a duplicate or a corrupted copy. |

---

## 2.2 — Error Handling Flow

### 2.2.1 — Flagging and Isolation

When a record fails any validation rule, it is immediately separated from the main data stream. The pipeline tags the failed record with four metadata fields appended as additional columns:

- `error_type`: broad category (`"schema"`, `"value_range"`, or `"business_rule"`)
- `failed_rule_id`: the specific rule identifier (e.g., `"B1_CANCELLATION_QUANTITY"`)
- `error_detail`: human-readable description (e.g., `"InvoiceNo=C536379 has Quantity=5, expected < 0"`)
- `quarantine_timestamp`: ISO 8601 UTC timestamp of when the record was quarantined

The original record fields are preserved unchanged so that operators can inspect the exact values that caused the failure. A single record can fail multiple rules; in that case, multiple error entries are generated — one per violated rule — and all are written to the quarantine area.

### 2.2.2 — Quarantine Storage (Dead Letter Queue)

Quarantined records are written to `storage/quarantine/` in Parquet format, partitioned by error type and date:

```
storage/quarantine/
├── error_type=schema/
│   └── year=YYYY/month=MM/day=DD/<batch_id>.parquet
├── error_type=value_range/
│   └── year=YYYY/month=MM/day=DD/<batch_id>.parquet
└── error_type=business_rule/
    └── year=YYYY/month=MM/day=DD/<batch_id>.parquet
```

This structure allows operators to query a specific error type quickly (e.g., "show me all business rule violations from this week") without scanning all quarantine data. Quarantine files are retained indefinitely until manually reviewed and resolved.

### 2.2.3 — Automated Alerting

The monitoring system computes the **quarantine rate** for every batch: `quarantined_rows / total_rows_processed`. Three alert tiers are defined:

| Threshold | Action |
|-----------|--------|
| `> 1%` | Warning logged to the monitoring dashboard. No pipeline interruption. |
| `> 5%` | Slack + Email alert sent to the data engineering team. The batch is marked as "degraded" — downstream stages still run but the BI dashboard displays a data quality warning to users. |
| `> 20%` | The pipeline halts downstream processing for that batch. A PagerDuty incident is created. No data from the affected batch flows to the Clean or Feature layers until an engineer approves the batch or resolves the issue. |

The alert message includes: the batch ID, the total row count, the quarantine count and percentage, the top 3 violated rules by record count, and a direct link to the quarantine data in the storage system.

### 2.2.4 — Recovery and Reprocessing

After an operator identifies and resolves the root cause, quarantined records can be recovered through two mechanisms:

**Option 1 — Source correction and re-ingest:** If the error was caused by a bad source file (e.g., a price entered as `0` due to an upstream data entry error), the corrected source file is placed in the Landing Zone. The pipeline re-ingests it and processes the corrected records through validation again. The old quarantine file is archived with a `resolved=true` flag.

**Option 2 — Rule correction and quarantine replay:** If the error was caused by an overly strict validation rule (e.g., the pipeline rejected zero-price promotional items that were actually valid), the engineer updates the rule configuration, then triggers a **quarantine replay** job. This job reads the affected quarantine Parquet files, re-runs validation with the updated rules, and routes newly-passing records directly into the Transformation Stage. Records that still fail under the updated rules remain quarantined. The replay job is idempotent and can be run multiple times safely.

---

---

# Task 3: Transformation and Storage Design

## 3.1 — Transformation Definitions

All transformations are applied in the order listed below. Each transformation is tagged with its idempotency status.

---

### T1 — Type Casting and Schema Enforcement

**Input:** Raw Parquet record (all fields may be `object` / `str` dtype due to Parquet round-tripping from Excel).  
**Output:** Record with enforced types: `InvoiceNo` → `str`, `StockCode` → `str`, `Description` → `str`, `Quantity` → `int64`, `InvoiceDate` → `datetime64[ns, UTC]`, `UnitPrice` → `float64`, `CustomerID` → `Int64` (nullable integer), `Country` → `str`.  
**Idempotency:** Yes — casting to the same target type is a pure function. Running twice on already-cast data produces the same result.

---

### T2 — String Normalisation

**Input:** `Description`, `Country`, `StockCode` as raw strings.  
**Output:** Values trimmed of leading/trailing whitespace and converted to uppercase. For example, `"  white hanging heart t-light holder  "` becomes `"WHITE HANGING HEART T-LIGHT HOLDER"`.  
**Idempotency:** Yes — `.strip().upper()` applied to an already-normalised string returns the same string.

---

### T3 — UTC Datetime Standardisation

**Input:** `InvoiceDate` as a timezone-naive datetime (the source data reflects UK local time, which is UTC or UTC+1 depending on BST).  
**Output:** `InvoiceDate` as a UTC-aware datetime. For the historical batch dataset, the source is assumed to be UK time and converted using `tz_localize('Europe/London').tz_convert('UTC')`. Date components are also extracted: `InvoiceYear`, `InvoiceMonth`, `InvoiceDayOfWeek`, `InvoiceHour`.  
**Idempotency:** Yes — converting a UTC timestamp to UTC again is a no-op.

---

### T4 — Deduplication

**Input:** Validated records from the current batch, combined with a deduplication key register (a persistent set of previously seen composite keys).  
**Output:** Records with duplicate composite keys removed. The composite key is `(InvoiceNo, StockCode, CustomerID, InvoiceDate)`. For the stream path, this is especially important because the "at-least-once" delivery guarantee can produce duplicate events.  
**Idempotency:** Yes — removing records with keys already in the register is safe to run multiple times. The register is updated atomically after each successful batch write.

---

### T5 — Non-Product StockCode Filtering

**Input:** All records after type casting.  
**Output:** Records where `StockCode` matches the standard product code pattern `^\d{5}[A-Z]?$` are forwarded to the Clean Layer. Records with non-product codes (e.g., `POST`, `DOT`, `M`, `BANK CHARGES`, `AMAZONFEE`, `CRUK`) are written to a separate `storage/clean/non_product/` partition rather than discarded, preserving them for operational analysis while keeping the main clean dataset focused on retail transactions.  
**Idempotency:** Yes — the filter condition is deterministic.

---

### T6 — Missing Value Imputation

**Input:** Records where `CustomerID` is `NULL` (after validation allowed them through) or `Description` is `NULL`.  
**Output:** `CustomerID` nulls are filled with the sentinel integer `0` and a new boolean column `CustomerID_is_imputed` is set to `True`. `Description` nulls are filled by looking up the most common description for the same `StockCode` in the current batch and in the historical description map. If no match is found, the value `"UNKNOWN"` is used.  
**Idempotency:** Yes — imputing with a fixed sentinel or a lookup table produces the same result on re-run, as long as the lookup table itself is not updated between runs.

---

### T7 — LineTotal Derived Column

**Input:** `Quantity` (int) and `UnitPrice` (float) for each record.  
**Output:** New column `LineTotal = Quantity × UnitPrice` (float, rounded to 2 decimal places). For standard transactions this is positive; for cancellations it is negative.  
**Idempotency:** Yes — arithmetic on fixed inputs always produces the same output.

---

### T8 — Cancellation Flag

**Input:** `InvoiceNo` string.  
**Output:** New boolean column `IsCancellation = InvoiceNo.str.startswith("C")`. Value is `True` for credit notes and `False` for standard sales.  
**Idempotency:** Yes.

---

### T9 — Outlier Capping (Winsorisation)

**Input:** `Quantity` and `UnitPrice` columns.  
**Output:** Values clipped to the 99th percentile of the **training/historical dataset** (not the current batch). The 99th-percentile thresholds are computed once from the full historical dataset and stored as pipeline configuration constants: `QTY_CAP = 200` (approximately the 99th percentile observed during profiling), `PRICE_CAP = 263.0` (approximately the 99th percentile). These caps are applied using `.clip(upper=cap)`. A new column `Quantity_was_capped` and `UnitPrice_was_capped` (boolean) records which values were clipped.  
**Idempotency:** Yes — clipping to a fixed constant is a pure function. Running it twice on already-capped data is a no-op.

---

### T10 — Country Grouping

**Input:** `Country` string column.  
**Output:** New column `Country_Group` where countries with fewer than 50 transactions in the full historical dataset are collapsed into `"Other"`. The rare-country list is a fixed configuration constant (not recomputed per batch) to ensure consistency across runs: countries identified as rare during the initial profiling of the Online Retail Dataset are always mapped to `"Other"` regardless of how many transactions they have in a given daily batch.  
**Idempotency:** Yes — mapping against a fixed lookup table is deterministic.

---

### T11 — Customer-Level Aggregation (Feature Engineering)

**Input:** The complete Clean Layer for the observation window (all transactions up to and including the current processing date).  
**Output:** One row per `CustomerID` with the following columns:

| Feature | Description | Formula |
|---------|-------------|---------|
| `total_revenue` | Lifetime gross revenue | `sum(LineTotal)` where `IsCancellation = False` |
| `order_count` | Number of distinct invoices | `nunique(InvoiceNo)` where `IsCancellation = False` |
| `total_items` | Total units purchased | `sum(Quantity)` where `IsCancellation = False` |
| `product_diversity` | Unique products purchased | `nunique(StockCode)` |
| `avg_order_value` | Mean revenue per order | `total_revenue / order_count` |
| `cancellation_count` | Number of cancellation invoices | `nunique(InvoiceNo)` where `IsCancellation = True` |
| `cancellation_rate` | Proportion of orders cancelled | `cancellation_count / (order_count + cancellation_count)` |
| `last_purchase_date` | Most recent invoice date | `max(InvoiceDate)` |
| `first_purchase_date` | Earliest invoice date | `min(InvoiceDate)` |
| `recency_days` | Days since last purchase | `(reference_date - last_purchase_date).days` |
| `frequency` | Order count (RFM F) | Same as `order_count` |
| `monetary` | Total revenue (RFM M) | Same as `total_revenue` |
| `customer_tenure_days` | Active lifetime | `(last_purchase_date - first_purchase_date).days` |
| `country` | Most common country | `mode(Country)` |
| `is_bundle_buyer` | Buys bundle/set products | `1 if any Description contains bundle keywords else 0` |
| `feature_date` | Date of feature snapshot | `reference_date` |

**Idempotency:** Yes — given the same Clean Layer input and the same `reference_date`, the output is always identical.

---

### T12 — Daily Sales Aggregation (BI Feed)

**Input:** Clean Layer records for the current processing date.  
**Output:** One row per `(InvoiceDate_trunc_day, Country_Group)` with `daily_revenue`, `daily_orders`, `daily_items_sold`, `unique_customers`, `top_product_by_revenue`. This is written as a new partition to `storage/feature/daily_sales/`.  
**Idempotency:** Yes — the daily partition is written once and identified by date; reprocessing the same date overwrites the existing partition file atomically.

---

## 3.2 — Storage Layer Design

| Layer | Contents | Format | Update Frequency | Retention |
|-------|----------|--------|-----------------|-----------|
| **Raw** | Exact copy of source data (batch chunks and stream micro-batches), no transformations applied | Parquet, snappy compression, partitioned by `InvoiceDate` (year/month/day) | On each ingestion event — continuous for stream, once for batch | Permanent (never deleted); older partitions moved to cold/archival storage after 2 years |
| **Clean** | Validated, transformed, row-level transaction records. Includes all derived columns (LineTotal, IsCancellation, etc.) and imputed fields | Parquet, snappy, partitioned by `InvoiceDate` (year/month/day) | Daily batch (nightly run) + near-real-time for stream (micro-batch every 5 minutes) | 3 years hot, then archived |
| **Feature** | Pre-aggregated tables: customer RFM features, daily sales summaries, product-level stats. One versioned snapshot per day | Parquet, snappy, one file per table per day (e.g., `customer_features_20241015.parquet`) | Daily (nightly refresh after Clean Layer is fully updated) | 90 days of daily snapshots hot; weekly snapshots kept for 2 years |

### Format Justification

**Raw Layer — Parquet over Excel/CSV:**  
The source file is `.xlsx` which is neither splittable nor queryable without fully loading it. Converting to Parquet immediately on ingestion reduces file size by approximately 4× (from ~23 MB Excel to ~5–6 MB Parquet for this dataset), preserves column types in the schema footer, and allows validation queries to read only the specific columns they need via columnar pushdown. CSV is rejected because it loses type information and requires full-file reads.

**Clean Layer — Parquet with date partitioning:**  
The primary consumers of the Clean Layer — data analysts and BI tools — almost always filter by date range. Date-based partitioning means a query for "March 2011 sales" reads only the files in `year=2011/month=03/` rather than scanning the entire dataset. Parquet's columnar format means that a query for `sum(LineTotal) by Country` reads only two columns from disk, not all eight. Snappy compression is chosen over gzip because it offers a better compression/decompression speed tradeoff for interactive queries.

**Feature Layer — Parquet snapshots:**  
The ML model requires a point-in-time snapshot of customer features for reproducible training: "these were the features as of October 15, 2024." Daily Parquet files satisfy this requirement naturally because each file is immutable after creation. The BI dashboard reads the latest snapshot file by date-sorting the directory listing, which is a simple and reliable pattern. Parquet is again preferred over CSV for type safety (the feature layer contains many numeric columns that must be read as floats/ints, not strings).

---

## 3.3 — Incremental Update Strategy

### Tracking Processed Data — High-Water Mark

The pipeline maintains a **high-water mark** — a persistent metadata record stored in `storage/metadata/high_water_mark.json` — with the following structure:

```json
{
  "raw_last_processed_timestamp": "2024-10-14T23:59:59Z",
  "clean_last_processed_date": "2024-10-14",
  "feature_last_refreshed_date": "2024-10-14",
  "last_batch_id": "batch_20241014_235900",
  "stream_offset": 54321
}
```

On each pipeline run, the ingestion layer reads `raw_last_processed_timestamp` and processes only raw Parquet files with a file creation timestamp newer than the mark. After a successful run, the mark is updated atomically. For the stream path, the `stream_offset` stores the last consumed Kafka offset (or file position for a file-based simulation), ensuring exactly-once processing semantics.

### Handling Late-Arriving Records

Late records — transactions that arrive after their `InvoiceDate` partition has already been processed — are handled through **partition append** rather than partition rewrite. Because each partition directory can contain multiple Parquet files (not just one), a late record for `year=2024/month=10/day=13/` is simply written as a new file `late_<timestamp>.parquet` inside that existing partition directory. The next time the Clean Layer is queried, Parquet readers automatically merge all files within a partition directory.

For the Feature Layer, late-arriving records trigger a **selective feature refresh**: only the customers and dates affected by the late records have their features recomputed. The pipeline maintains a `late_arrivals_log` that records which `CustomerID`s had late data, and the nightly feature refresh job processes these first before running the full daily update.

### Customer Feature Refresh Schedule

Customer features are refreshed on the following schedule:

- **Nightly full refresh (02:00 UTC):** The feature pipeline reads all Clean Layer records and recomputes the full `customer_features` table for the current reference date. This is the primary refresh that feeds the ML model and the BI dashboard.
- **Intraday micro-refresh (every 60 minutes):** For customers who have new stream transactions since the last nightly refresh, only those customers' feature rows are recomputed and written to a `customer_features_intraday_<timestamp>.parquet` file. The ML serving layer merges this with the nightly snapshot to provide features that are at most 1 hour stale.
- **Weekly full historical recompute (Sunday 03:00 UTC):** Once per week, all customer features are recomputed from scratch using the full Clean Layer history. This corrects any accumulated drift from the incremental updates and ensures that the ML model's weekly retraining uses a fully consistent feature set.

The nightly and intraday refreshes are both idempotent: if a refresh job fails and is restarted, it reads from the same Clean Layer snapshot and produces the same output, with no risk of double-counting.

---
