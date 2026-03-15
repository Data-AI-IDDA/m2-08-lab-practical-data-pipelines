# 1.1 — Draw the end-to-end architecture

```text
┌────────────────────────────── DATA SOURCES ──────────────────────────────┐
│                                                                          │
│   ┌──────────────────────────┐            ┌───────────────────────────┐  │
│   │ Historical Batch File    │            │ Live Transaction Stream   │  │
│   │ Online Retail.xlsx       │            │ New transactions          │  │
│   │ Historical sales data    │            │ Row-by-row events         │  │
│   └─────────────┬────────────┘            └─────────────┬─────────────┘  │
└─────────────────┼───────────────────────────────────────┼────────────────┘
                  │                                       │
                  ▼                                       ▼
┌──────────────────────────── INGESTION LAYER ─────────────────────────────┐
│                                                                          │
│   ┌──────────────────────────┐            ┌───────────────────────────┐  │
│   │ Batch Ingestion          │            │ Stream Ingestion          │  │
│   │ Reads historical file    │            │ Receives new events       │  │
│   │ One-time load            │            │ Continuous input          │  │
│   └─────────────┬────────────┘            └─────────────┬─────────────┘  │
└─────────────────┼───────────────────────────────────────┼────────────────┘
                  │                                       │
                  └─────────────────┬─────────────────────┘
                                    ▼
┌──────────────────────────── LANDING ZONE ──────────────┐
│                                                        │
│   ─────────────────────────────────────────────────┐   │
│   │ Raw Layer                                      │   │
│   │ Stores original records                        │   │
│   │ No processing applied                          │   │
│   │ Raw Parquet file                               │   │
│   └────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────┘
                                  ┬
                                  ▼
┌────────────────────────── VALIDATION STAGE ──────────────────────────┐
│                                                                      │
│   ┌──────────────────────────────────────────────────────────────┐   │
│   │ Validation Stage                                             │   │
│   │ Required field checks                                        │   │
│   │ Quantity and price validation                                │   │
│   │ Invoice and CustomerID checks                                │   │
│   └───────────────┬───────────────────────────────┬──────────────┘   │
│                   │                               │                  │
│              valid records                   failed records          │
└───────────────────┼───────────────────────────────┼──────────────────┘
                    │                               │
                    │                               ▼
                    │                 ┌──────────────────────────┐
                    │                 │ Quarantine Area          │
                    │                 │ Failed records           │
                    │                 │ Error logs + raw record  │
                    │                 └──────────────────────────┘
                    │
                    ▼
┌──────────────────────── TRANSFORMATION STAGE ───────────────────────────┐
│                                                                         │
│   ┌───────────────────────────────────────────────────────────────┐     │
│   │ Transformation Stage                                          │     │
│   │ Calculate line total from quantity and unit price             │     │
│   │ Mark cancelled orders using invoice number                    │     │
│   │ Extract date and customer features                            │     │
│   └───────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
                 ▼
┌──────────────────────────── STORAGE LAYERS ─────────────────────────────┐
│                                                                         │
│   ┌────────────────┐   ┌────────────────┐   ┌────────────────────┐     │
│   │ Raw Layer      │   │ Clean Layer    │   │ Feature Layer       │     │
│   │ Original data  │   │ Validated data │   │ Customer summaries  │     │
│   │ Parquet files  │   │ Parquet files  │   │ Parquet files       │     │
│   └──────┬─────────┘   └──────┬─────────┘   └─────────┬──────────┘     │
└──────────┼────────────────────┼───────────────────────┼─────────────────┘
           ▼                    ▼                       ▼
┌────────────────────────── CONSUMER INTERFACES ──────────────────────────┐
│                                                                         │
│   ┌──────────────────────────┐      ┌────────────────────────────┐      │
│   │ BI Dashboard             │      │ ML Model                   │      │
│   │ Reads clean data daily   │      │ Reads feature data daily   │      │
│   │ Sales and country view   │      │ Predicts high-value users  │      │
│   └──────────────────────────┘      └────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────── MONITORING ─────────────────────────────┐
│                                                                     │
│ Freshness checks data arrival time                                  │
│   Volume checks record counts                                       │
│   Schema checks column consistency                                  │
│   Distribution checks unusual value changes                         │
│   Alerts when quality problems appear                               │       
└─────────────────────────────────────────────────────────────────────┘
```


# 1.2 — Describe each component

#### Batch File

- The historical batch file is the main starting source of the pipeline because it contains all past transaction records from the Online Retail.xlsx dataset. Inside this file there are invoice numbers, stock codes, product descriptions, quantities, prices, customer IDs, invoice dates, and country information from previous sales. This file is loaded only once at the beginning to create the historical base of the system. Its input is the Excel dataset itself, and its output is raw transaction rows that are sent to the batch ingestion stage.

#### Live Stream

- The live transaction stream represents new transactions that arrive after the historical dataset has already been loaded. Instead of loading many rows together, here records come one by one, which simulates how real online transactions happen in production systems. Each new event contains the same transaction fields as the historical data, such as invoice number, quantity, and price. The output of this source is continuous raw transaction events that go into stream ingestion.

#### Ingestion Layer

- **Batch ingestion** is responsible for reading the historical Excel file and moving all past transaction rows into the pipeline. At this stage the goal is not to clean or validate anything yet, but simply to transfer all records safely into the raw storage layer. It receives rows from the batch file and outputs raw transaction records ready for storage. Since this happens only once, it works as the initial load of historical data.

- **Stream ingestion** works differently from batch ingestion because it receives one transaction at a time continuously. It accepts each new incoming event and immediately sends it into the raw layer without modifying the content. This allows the pipeline to keep working after the historical data has already been loaded. The output of this stage is raw real-time transaction data stored together with batch data.

#### Landing Zone

- The raw layer stores all incoming records exactly in their original form before any validation or transformation is applied. This means both batch records and stream records are kept unchanged so the pipeline can always go back to the original source if needed. It receives raw transaction records from both ingestion paths and outputs raw stored data for the validation stage. Parquet format is suitable here because it stores large transactional data efficiently and supports later reprocessing.

#### Validation Stage

- The validation stage checks whether each transaction record is correct before it enters the clean part of the pipeline. First, required fields such as InvoiceNo, StockCode, Quantity, and UnitPrice are checked to make sure they exist. Then value checks verify that quantity is not zero, prices are logical, and customer information is usable. Business rules are also applied, for example if an invoice starts with "C" then it should represent a cancellation and quantity should be negative. As a result, records are divided into valid records and failed records.

#### Clean Layer

- The clean layer stores records that have successfully passed validation and basic cleaning. At this stage, duplicates can be removed, formats can be standardized, and fields can be normalized for reliable downstream use. Its input is the valid data coming from the validation stage, and its output is a clean and consistent transaction dataset. I would store this layer in Parquet format because it is efficient for analytics and easy to partition by date.

#### Quarantine

- The quarantine area stores all records that fail validation instead of deleting them immediately. This is useful because later we may want to inspect why they failed or fix source problems. Each failed record is stored together with its validation error and original raw content. For example, records with missing required values, invalid quantity, or wrong business logic can be found here. This helps make the pipeline more reliable.

#### Transformation Stage

- The transformation stage takes valid transaction records and converts them into a form that is easier to analyse. A new column called line_total is calculated by multiplying quantity and unit price so each row shows transaction value directly. Cancelled orders are marked by checking whether the invoice number starts with "C". Invoice dates are also split into useful parts such as day, month, and hour, and customer-related features are prepared for later aggregation. The output is transformed data ready to be stored in structured layers.

#### Raw Layer 

- Even after validation and transformation start, the raw storage layer still remains important because it keeps original source data permanently. This means if business logic changes later, the pipeline can start again from raw records without returning to the original Excel file. It stores raw Parquet files and receives unchanged transaction records from ingestion. This layer mainly supports recovery and lineage.

#### Clean Layer

- The clean layer stores records that already passed validation and transformation. At this point data is trusted and ready for analytical use because incorrect records have already been removed. It receives transformed transaction rows and stores them in Parquet format for efficient reading. This layer is mainly used by reporting systems and later feature generation.

#### Feature layer 

- The feature layer stores customer-level summaries built from clean transactional data. Here information such as total revenue, number of orders, product diversity, and recency is calculated for each customer. These features are especially important for machine learning because the model does not train directly on raw transactions. The output is a feature dataset stored in Parquet format.

#### BI Dashboard

- The BI dashboard uses processed transactional data to create business reports. It reads clean data daily and produces summaries such as total daily sales, top-selling products, and country-level sales comparisons. Since dashboard users need quick analytical queries, clean structured data is more suitable than raw records. This consumer mainly depends on clean storage.

#### ML Model

- The ML model uses feature data to predict whether a customer is high-value or not. It receives customer-level features from the feature layer and uses them during model training or prediction. This means the model works with aggregated behavior instead of individual transaction rows. Feature data is updated regularly so the model can stay current.

#### Monitoring

- Monitoring checks whether the whole pipeline is running correctly and whether data quality stays stable. It tracks whether new data arrives on time, whether record counts are normal, and whether schema changes unexpectedly. It also helps detect unusual changes in transaction distribution, such as abnormal average revenue. If a problem appears, alerts make it easier to find which stage caused it.

# 2.1 — Define validation rules



### Schema validations (structural correctness):

| Field       | Expected Type                | Required |
| ----------- | ---------------------------- | -------: |
| InvoiceNo   | string                       |      Yes |
| StockCode   | string                       |      Yes |
| Description | string                       |       No |
| Quantity    | numeric                      |      Yes |
| InvoiceDate | datetime or parseable string |      Yes |
| UnitPrice   | numeric                      |      Yes |
| CustomerID  | customer identifier          |       No |
| Country     | string                       |      Yes |


**InvoiceNo must exist and must be a non-empty string.**
This field is necessary because every transaction needs an invoice reference.

**StockCode must exist and must be a non-empty string.**
Each transaction row should refer to a product code.

**Quantity must exist and must be numeric.**
If quantity is missing or stored as text that cannot be converted, the record should fail validation.

**InvoiceDate must exist and must be parseable as a valid date and time.**
Since time-based analysis is important in this dataset, invalid dates should not enter the clean layer.

**UnitPrice must exist and must be numeric.**
This field is needed to calculate transaction value.

**Country must exist and must be a non-empty string.**
Country-level analysis is one of the downstream use cases, so this field should not be missing.

**Description is optional, but if it exists it must be a string.**
Some rows in the dataset may have missing descriptions, but invalid data types should still be rejected.

**CustomerID is optional at the raw stage, but if present it must be a valid identifier.**
In the original dataset some customer IDs are missing, so this field should not always cause rejection at the raw stage, but wrong types should still be flagged.

### Value range validations (sensible values):

- Quantity should not be zero. Positive values mean purchases, and negative values mean cancellations or returns, so zero is not meaningful.

- UnitPrice should be greater than zero for normal sales records. Negative prices are invalid and should not enter the clean layer.

- CustomerID should be positive when present. Negative values do not represent valid customers.

- InvoiceDate should not be in the future. Future dates may show that the record is incorrect.

- Very large Quantity values should be checked as possible outliers. They may be valid, but they can also show data entry mistakes.

- Very large UnitPrice values should also be checked as possible outliers. Unusual prices can affect revenue calculations.

### Business rule validations (domain logic):

- If InvoiceNo starts with "C", the transaction should be treated as a cancellation.

- Cancelled transactions should have negative Quantity.

- If InvoiceNo does not start with "C", Quantity should normally be positive.

- Description and StockCode should match, so the same StockCode should usually have the same description.

- If Description is missing but StockCode exists, the description can be filled using other rows with the same StockCode.

- Special StockCode values such as postage or manual adjustments should be handled separately from normal product records.

# 2.2 — Design the error handling flow

#### Schema validation failures
- If a record fails schema validation, it should be rejected entirely because the basic structure of the record is not correct. For example, if required fields like InvoiceNo, StockCode, Quantity, or UnitPrice are missing, the record cannot be trusted for further processing. These failed records should go to the quarantine area together with an error log explaining which field is missing or invalid. The operator can be alerted through a pipeline monitoring message or warning showing that schema failures increased. After the source issue is fixed, the quarantined records can be revalidated and then sent back into the pipeline.


#### Value range validation failures
- if a record fails value range validation, it is usually rejected from the clean layer, but some extreme values can also be flagged for review instead of being fully removed. For example, a negative UnitPrice or zero Quantity should be rejected, while very large Quantity values may be quarantined for manual review as possible outliers. These records should also go to the quarantine area with the reason for failure written in the error log. The operator should be alerted if the number of these errors becomes unusually high, because that may show a source data problem. Once the incorrect values are corrected, the records can be taken from quarantine and reprocessed.


#### Business rule validation failures
- If a record fails a business rule check, it should usually be flagged for review or rejected depending on how serious the inconsistency is. For example, if InvoiceNo starts with "C" but Quantity is positive, the record is logically inconsistent and should not continue into the clean layer. These records should be stored in the quarantine area together with the original raw record and a clear business rule error message. The operator can be alerted through monitoring alerts that show rule violations, especially if the same issue happens many times. After the source logic is corrected, the quarantined records can be fixed and then re-run through validation and transformation.


#### Alerting Strategy
- The operator should be alerted through the monitoring layer, not for every single failed record, because too many alerts would create unnecessary noise. Instead, the pipeline should monitor metrics such as validation failure rate, quarantine volume, schema changes, and data freshness. If the number of failed records suddenly increases or schema drift is detected, an alert should appear in the monitoring dashboard or be sent by email. This helps the operator understand that there is a bigger pipeline issue instead of reacting to individual records.

#### Recovery of Quarantined Records
- Quarantined records should be kept together with the original raw record, the validation error, and the ingestion timestamp. After the source problem is fixed, these records can be sent back through the validation stage again. If they pass validation after correction, they can continue normally into transformation and then move to the clean layer. This is possible because the raw layer and quarantine area preserve the original data for reprocessing

 
# 3.1 — Define transformations
### Cleaning operations
Input:
This transformation receives validated records after schema, value range, and business rule checks are completed.

Output:
The output is a cleaner dataset where duplicate rows are removed, text fields are standardized, and some missing optional values are handled.

Idempotency:
This transformation is safe to re-run because applying the same cleaning rules again gives the same result.

At this stage duplicate rows should be removed because the same transaction may appear more than once. Text fields like Description and Country can be cleaned by removing extra spaces and keeping one consistent format. If Description is missing but the same StockCode exists in other rows, the missing description can be filled using those rows.

### Derived columns
Input:
This transformation receives cleaned transaction records.

Output:
The output is the same dataset with new calculated columns added.

Idempotency:
This transformation is safe to re-run because the new columns are always calculated from the same original columns.

A new column called line_total should be created by multiplying Quantity and UnitPrice. Another column called is_cancellation should be created by checking whether InvoiceNo starts with "C". InvoiceDate should also be split into separate parts such as year, month, day, and hour so that later analysis becomes easier.

### Customer-level aggregations
Input:
This transformation receives transaction-level data after derived columns are created.

Output:
The output is one row per customer with summary values.

Idempotency:
This transformation is safe to re-run if the same customer records are used each time.

For each customer, total revenue should be calculated from line_total. Order count should show how many invoices belong to that customer. Product diversity should count how many different StockCode values the customer bought. Recency should show how long ago the customer made the latest purchase.

### Feature engineering for the ML model
Input:
This transformation receives customer-level aggregated data.

Output:
The output is a feature dataset prepared for the ML model.

Idempotency:
This transformation is safe to re-run if the same observation window is always used.

The features should be created only from past transactions inside the observation window. For example, total spending, average order value, purchase frequency, and cancellation ratio can be used as model features. These features should then be stored in the feature layer for model training.

# 3.2 — Design the storage layers

| Layer | Contents | Format | Update frequency | Retention |
|------|----------|--------|------------------|-----------|
| Raw | Original transaction data exactly as received from source | Parquet | Daily batch | Keep full history |
| Clean | Validated and cleaned transaction data after removing invalid records | Parquet | Daily after cleaning | Keep full history |
| Feature | Customer-level aggregated features for modelling | Parquet | Daily | Keep recent versions and model snapshots |

### Format justification

For the **raw layer**, I would use Parquet because this layer stores the original data exactly as it arrives and may grow continuously over time. It would mostly be read by pipeline jobs or data engineers during debugging, backfills, or reprocessing. Parquet is useful because it stores large volumes of data efficiently and supports compression. This layer should support historical access because old raw data may be needed later if the pipeline has to be re-run after a bug is discovered.

For the **clean layer**, I would use Parquet because this layer is meant for validated and cleaned analytical data. It would be read by analysis tools such as pandas, DuckDB, or Spark, usually for exploration, reporting, or further transformations. This layer will also grow over time, but it is more compact than raw storage because Parquet is compressed and column-oriented. It is useful for this layer to support historical versions, especially if we want to compare outputs before and after a pipeline change or trace where a problem was introduced.

For the **feature layer**, I would also use Parquet because it is efficient for model training and feature-based analysis. This layer would be read by machine learning workflows, notebooks, or training pipelines that usually access only selected columns. It will grow more slowly than raw or clean data, because it stores aggregated customer-level features instead of every transaction. It is helpful for this layer to keep versioned snapshots, because feature values used for one model training run should remain reproducible later.

# 3.3 — Design incremental updates

### How do you track what has already been processed?
The pipeline tracks processed data using a high-water mark. This can be the latest processed InvoiceDate or a stable ingestion timestamp saved after each successful run. When new data arrives, the pipeline only reads records after that saved point instead of processing the full dataset again. This makes the update process faster and more efficient.

### How do you handle late-arriving records?
Late-arriving records should not be ignored, because some transactions may arrive after the pipeline has already passed their timestamp. To handle this, the pipeline can use a small lookback window and re-read the most recent part of the data in each run. After that, duplicate records can be removed using stable fields such as InvoiceNo, StockCode, CustomerID, and InvoiceDate. This helps the pipeline capture late data without creating duplicate outputs.

### When and how do customer-level features get refreshed?
Customer-level features should be refreshed after each successful data update. First, the new transaction data is added to the raw and clean layers. Then customer-level aggregates such as total revenue, order count, product diversity, and recency are updated. Instead of rebuilding all customer features every time, the pipeline can refresh only the customers affected by the new or changed records. This makes the process more scalable and efficient.


