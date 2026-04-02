Lab: Designing a Data Pipeline Architecture
Author: Jabrail Atakishiyev

Task 1 — Pipeline Architecture Diagram
1.1 End to End Architecture Diagram

┌──────────────────────────────┐         ┌──────────────────────────────┐
Source 1: Historical Batch                                    Source 2: Live Transaction
Online Retail.xlsx                                                 Stream (row by row events)
└───────────────┬──────────────┘         └───────────────┬──────────────┘
                ▼                                        ▼
┌──────────────────────────────┐         ┌──────────────────────────────┐
Batch Ingestion Service                                    Stream Ingestion Service
one time file load                                             continuous event intake
checksum verification                                           event parsing
metadata capture                                            timestamp capture
└───────────────┬──────────────┘         └───────────────┬──────────────┘
                └────────────────────┬───────────────────┘
                                     ▼
                ┌────────────────────────────────────┐
                    Landing Zone / Raw Storage
                            Raw Layer
                Format: original file + Parquet
                    Partition: ingestion_date
                └─────────────────┬──────────────────┘
                                                                                   ▼
                ┌────────────────────────────────────┐
                            Validation Layer
                             schema checks
                              type checks
                              null checks
                            range checks
                         business rule checks
                └─────────────────┬──────────────────┘
                  ┌───────────────┴───────────────┐
                  ▼                               ▼
┌────────────────────────────────────┐   ┌────────────────────────────────────┐
    Quarantine / Dead Letter Area                  Validated Records
           failed records                     records that passed validation
            error reason                         ready for transformation

                               source reference
└────────────────────────────────────┘   └───────────────┬────────────────────┘
                                       ▼                                       
                    ┌────────────────────────────────────────────┐
                         Transformation / Enrichment Layer
                                 clean edge cases
                                 derive line_total
                              create cancellation flag
                                   add date parts
                              customer level aggregates
                                    anomaly flags
                    └─────────────────────┬──────────────────────┘
                                          ▼
                    ┌────────────────────────────────────────────┐
                                 Clean Storage Layer
                                  Format: Parquet
                             validated transaction data
                             partitioned by event date
                    └────────────────────┬───────────────────────┘
                                          ▼
                    ┌────────────────────────────────────────────┐
                              Feature Layer / Feature Store
                              Format: Parquet feature tables
                                 customer level features
                                    ML ready datasets
                    └───────────────┬───────────────┬────────────┘
                                    ▼               ▼
                    ┌──────────────────────────────┐   ┌──────────────────────────────┐
                              BI Dashboard                          ML Model
                         daily sales summaries              high value customer model
                             top products                       weekly retraining
                          Sales quantity breakdown            daily feature refresh
                    └──────────────────────────────┘   └──────────────────────────────┘

            ┌────────────────────────────────────────────────────────────────────────────────────┐
                                            Monitoring and Alerting
                                             ingestion freshness
                                                record volume
                                           validation rejection rate
                                             schema drift detection
                                             clean layer row counts
                                             feature refresh status
                                            alerts via email / Slack
            └────────────────────────────────────────────────────────────────────────────────────┘




1.2 Component  Descriptions
1. Data Sources
The pipeline has two input sources: a historical batch file and a live transaction stream. The historical file is the full Online Retail.xlsx dataset and is loaded once to initialize the system. The live stream simulates new transactions arriving one row at a time. These two sources allow the pipeline to support both backfill processing and ongoing incremental updates.
2. Batch Ingestion Service
The batch ingestion service is responsible for loading the historical Excel file into the pipeline. It checks that the file can be read, verifies basic metadata such as file name and load timestamp, and records the source for lineage purposes. Its output is a raw copy of the batch data stored in the raw layer. This component is mainly used for one-time or scheduled bulk loads.
3. Stream Ingestion Service
The stream ingestion service receives new transaction events one at a time. It parses each incoming event, attaches an ingestion timestamp, and forwards the unmodified event into raw storage. This component supports near-real-time processing and allows the pipeline to handle new retail activity continuously. It is the entry point for operational data that arrives after the historical load.
4. Landing Zone / Raw Storage
The raw layer stores data exactly as it arrived from the source, before any cleaning or validation is applied. This layer keeps the original batch file and raw streamed records so the pipeline can always be replayed or reprocessed later. I would store the raw transactional records in Parquet format partitioned by ingestion date, while also preserving the original Excel file as an archive. This design makes the layer efficient for storage and useful for auditing.
5. Validation Layer
The validation layer checks whether incoming records meet schema, type, and business requirements before they enter the clean layer. It verifies rules such as required columns, valid numeric ranges, and cross field logic like cancellations having negative quantities. The input is raw transaction data and the output is either a validated record or a failed record with an error reason. This stage protects downstream analytics and ML from bad data.
6. Quarantine / Dead Letter Area
The quarantine area stores records that fail validation. Each failed record is saved together with metadata such as the reason for failure, ingestion timestamp, and source reference. This allows operators to inspect issues without losing the original data. After fixing the source problem or the rule logic, quarantined data can be replayed into the pipeline.
7. Transformation / Enrichment Layer
The transformation layer receives validated records and converts them into analysis-ready form. It applies cleaning steps, derives useful columns like line_total and cancellation flags, adds date based features, and computes customer level aggregates. It may also create anomaly flags for unusual quantities or prices. The output is structured data suitable for analytics and machine learning.
8. Clean Storage Layer
The clean layer stores validated and transformed transaction level data. This layer is intended for reliable downstream use by analysts and feature building jobs. I would store it in Parquet format partitioned by event date because Parquet is efficient for analytical reads and supports scalable growth over time. It also allows reprocessing into later layers without returning to raw data unless necessary.
9. Feature Layer / Feature Store
The feature layer stores customer-level aggregated features used by the ML model. Examples include total revenue, order count, product diversity, recency, and other engineered variables. These features are refreshed daily and are built only from the appropriate observation window to avoid leakage. I would store them as Parquet feature tables because this format is efficient for batch ML training and easy to version.
10. BI Dashboard Consumer
The BI dashboard reads from the clean layer to display business metrics such as daily sales, top-selling products, and sales quantity performance. This consumer needs reliable, validated transactional data and does not require raw failed records. The dashboard is updated nightly after the clean layer is refreshed. This makes it suitable for operational reporting and management insights.
11. ML Model Consumer
The ML model reads from the feature layer rather than directly from raw transactions. It uses customer level features to predict whether a customer is high value based on past behavior. The model is retrained weekly, while features are refreshed daily so scoring stays current. This separation between clean transactions and feature tables keeps the ML workflow organized and reproducible.
12. Monitoring and Alerting
The monitoring layer watches the whole pipeline for operational and data quality problems. It tracks freshness, record counts, validation rejection rates, schema changes, and whether BI and ML deadlines are met. When a metric moves outside its expected range, the system sends alerts through channels such as email or Slack. This component helps operators detect failures quickly and maintain trust in the pipeline.















Task 2 – Validation and Error Handling Design
Task 2.1 — Define Validation Rules
Schema validations (structural correctness)
Field	Expected type	Required	Validation rule
InvoiceNo	string	Yes	Must be a non empty string
StockCode	string	Yes	Must be a non empty string
 Description	string	No	May be null, but if present must be a string
Quantity	integer	Yes	Must be an integer value
InvoiceDate	datetime	Yes	Must be a valid date time value
UnitPrice	float	Yes	Must be a numeric value
CustomerID	string/integer	No	May be null, but if present must be a valid customer identifier
Country	string	Yes	Must be a non empty string

Value range validations (sensible values)
1  Quantity must be greater than 0 for non-cancellation transactions.
2  Quantity must be less than 0 only for cancellation transactions.
3  UnitPrice must be greater than 0 for non-cancellation transactions.
4  UnitPrice must not be negative.
5  InvoiceDate must fall within the expected business date range and cannot be null.
6  CustomerID, if present, must be positive and not equal to zero.
7  Description length, if present, must be greater than 0 after trimming spaces.
8  Country must belong to a valid allowed set of country names used by the retailer.
9  Extreme outliers in Quantity or UnitPrice should be flagged for review even if they are not automatically rejected.
10  StockCode must have a reasonable length and format and cannot be blank.

Business rule validations (domain logic)
1  If InvoiceNo starts with "C", the record is a cancellation and Quantity must be negative.
2  If InvoiceNo does not start with "C", Quantity must be positive.
3  Cancellation records should not be treated as purchases in downstream product and revenue analysis.
4  If StockCode is a non-product code such as postage, bank charges, or manual adjustments, the record must be flagged separately from normal product sales.
5  If CustomerID is missing, the transaction can still be accepted, but it should be flagged as missing-customer data.
6  If the same InvoiceNo appears across multiple rows, those rows must belong to the same transaction event and should share a consistent InvoiceDate, CustomerID, and Country unless explicitly justified.
7  If StockCode is present and Description is missing, the record should be flagged for enrichment or recovery from known product mappings.
8 Duplicate records should be detected and flagged so the same transaction line is not counted twice.



















2.2 — Design the Error Handling Flow

Validation Category	Action When Rule Fails	Where the Record Goes	Operator Alert	Recovery Process
Schema validation failures	Record is rejected entirely because required fields, structure, or data types are invalid.	Quarantine table / Dead Letter Queue with raw record, ingestion timestamp, and error message.	Alert sent via email or Slack if schema failure rate exceeds a defined threshold.

	After fixing the upstream schema or ingestion issue, quarantined records are reprocessed through the validation stage.
Value range validation failures	Clearly invalid values (e.g., negative UnitPrice or invalid Quantity) are rejected and quarantined. Suspicious but possible values (extreme outliers) are accepted but flagged for review.	Invalid records → Quarantine table. Flagged records → Clean layer with anomaly flag.	Alerts triggered if the rate of range violations or outliers increases significantly.	Either correct the source data and replay quarantined records or adjust validation thresholds if rules were too strict.
Business rule validation failures	Most violations are rejected or quarantined (e.g., cancellation invoice with positive quantity). Some lower-severity issues (e.g., missing CustomerID) may be accepted but flagged.	Quarantine table with rule name, source reference, and record identifier.	Alert operators when business rule violations spike, especially for cancellations, duplicates, or inconsistent invoices.	After correcting source logic or rule configuration, the quarantined records are reprocessed through the pipeline.


________________________________________
Deliverable for Task 2
This task includes a complete validation rule set covering schema, value range, and business logic checks, along with an error handling design for each category. The design explains whether failed records are rejected, flagged, or partially accepted, where they are stored, how alerts are triggered, and how recovery is performed. Together, these rules and flows ensure that invalid data does not silently enter the clean and feature layers.

















Task 3 – Transformation and Storage Design
Task 3.1 — Define Transformations
1. Cleaning remaining edge cases
Input: validated transaction-level records containing InvoiceNo, StockCode, Description, Quantity, UnitPrice, CustomerID, Country, and InvoiceDate.
Output: cleaned transaction data with standardized text fields, trimmed spaces, resolved null handling, removed duplicate rows, and flagged unusual but still usable records.
Idempotency: this transformation is idempotent because it applies deterministic cleaning rules such as trimming spaces, standardizing text case, and removing duplicates based on a stable transaction key.
2. Create line total
Input: cleaned records containing Quantity and UnitPrice.
Output: a new derived column called LineTotal, calculated as:
LineTotal = Quantity × UnitPrice
Idempotency: this transformation is idempotent because the same input values always produce the same result. Re-running the transformation simply overwrites the existing column.
3. Create cancellation flag
Input: cleaned records containing InvoiceNo.
Output: a boolean column called IsCancellation, where invoices starting with "C" are marked as cancellations.
Idempotency: this transformation is deterministic because it derives the flag directly from the invoice number, so re-running it always produces the same result.
4. Extract date components
Input: cleaned records containing InvoiceDate.
Output: additional date features such as:
•	year
•	month
•	day
•	weekday
•	hour
These derived columns allow better time-based analysis and feature engineering.
Idempotency: this transformation is idempotent because the same timestamp always produces the same date components.
5. Standardize categorical fields
Input: cleaned records containing StockCode, Description, and Country.
Output: standardized categorical values, such as grouping rare countries into an "Other" category and flagging non-product stock codes (for example postage or adjustments).
Idempotency: this transformation is idempotent if the same mapping rules and grouping thresholds are applied consistently across pipeline runs.
6. Aggregate customer-level revenue
Input: clean transaction-level data containing CustomerID and LineTotal.
Output: a customer-level feature representing total revenue generated by each customer during the observation window.
Idempotency: this transformation is idempotent because it recomputes the aggregation from the clean transaction data rather than incrementally adding to previous totals.
7. Aggregate customer order count	
Input: clean transaction-level data containing CustomerID and InvoiceNo.
Output: a customer-level feature representing the number of unique orders placed by each customer.
Idempotency: this transformation is idempotent because it counts distinct invoice numbers instead of summing previously aggregated values.
8. Aggregate product diversity
Input: clean transaction-level data containing CustomerID and StockCode.
Output: a feature representing the number of distinct products purchased by each customer.
Idempotency: this transformation is idempotent because it is based on distinct counts from the same validated source records.
9. Compute recency features
Input: clean transaction-level data containing CustomerID and InvoiceDate.
Output: customer behavior features such as:
•	first purchase date
•	last purchase date
•	customer lifetime (days between first and last purchase)
•	recency (days since last purchase relative to feature generation date)
Idempotency: this transformation is idempotent when computed using a fixed feature 
10. Create ML observation window features
Input: transactions from the defined observation window (for example December 2010 through September 2011).
Output: ML-ready customer features such as:
•	total spending
•	average order value
•	order frequency
•	product diversity
•	cancellation rate
Idempotency: this transformation is idempotent because it uses a fixed observation window and deterministic aggregation rules.
11. Create ML target variable
Input: transactions from the prediction window (for example October 2011 through December 2011).
Output: a binary target variable indicating whether the customer made at least one purchase in the prediction window.
Idempotency: this transformation is idempotent because the prediction window and target definition remain fixed.
12. Flag anomalies for review
Input: clean transaction-level data containing Quantity, UnitPrice, and customer behavioral aggregates.
Output: anomaly flags for unusual quantities, extreme prices, or abnormal customer purchase patterns.
Idempotency: this transformation can be idempotent if anomaly thresholds are rule-based and deterministic.

















3.2 — Design the Storage Layers
Layer	Contents	Format	Update frequency	Retention
Raw	Original batch file, raw streamed transaction records, ingestion metadata, source references	Parquet + original source archive	Batch load once, stream continuously	Long term retention
Clean	Validated and transformed transaction level data, derived columns, standardized fields, quality flags	Parquet	Updated continuously for stream data, rebuilt nightly for batch outputs	Long term retention with versioned partitions
Feature	Customer level aggregated features, ML ready datasets, observation window features, target labels	Parquet feature tables	Refreshed daily, ML retrained weekly	Retain historical feature versions for model reproducibility









3.3 — Design Incremental Updates
The pipeline handles new data over time using a high-water mark strategy. For batch and stream ingestion, the system stores the latest successfully processed InvoiceDate or ingestion timestamp together with a batch ID or stream offset.
Late arriving records are handled by allowing the pipeline to re open recent partitions for correction. If a record arrives with an older event date but a newer ingestion timestamp, it is still accepted into the raw layer and then merged into the appropriate clean partition during the next processing cycle. The system should keep a configurable lateness window, such as the last 7 or 14 days, so older partitions can still be updated safely. This ensures delayed transactions are not lost while limiting the cost of reprocessing large historical ranges.
Customer level features are refreshed on a scheduled basis from the clean layer. Daily jobs recompute or incrementally update customer aggregates such as revenue, order count, product diversity, and recency using the most recent clean transactions. For machine learning, feature tables are generated using a fixed observation window so that leakage is avoided and training remains reproducible. Weekly retraining jobs then use the latest completed feature snapshot, while daily refreshes keep the scoring data current.
Deliverable for Task 3
This task includes a transformation list, a storage layer design with format choices and retention rules, and an incremental update strategy. Together, these ensure that the pipeline can process both historical and newly arriving data reliably over time.


