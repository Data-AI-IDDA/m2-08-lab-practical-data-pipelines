[ SOURCES ]           [ INTAKE ]            [ REFINING ]            [ USAGE ]
      │                     │                     │                      │
      │   ┌───────────┐     │   ┌───────────┐     │   ┌────────────┐     │
      ├──►│ Historical│     ├──►│ Collector │     ├──►│ Validation │     │
      │   │   Files   │     │   │  Process  │     │   │   Check    │     │
      │   └───────────┘     │   └─────┬─────┘     │   └─────┬──────┘     │
      │                     │         │           │         │            │
      │   ┌───────────┐     │         ▼           │         ▼            │
      ├──►│ Live Shop │     │   ┌───────────┐     │   ┌────────────┐     │   ┌───────────┐
      │   │  Stream   │     │   │ Raw Vault │     │   │ Quarantine │     │   │ Analytics │
      │   └───────────┘     │   │ (Storage) │     │   │ (Errors)   │     │   │ Dashboard │
      └─────────────────────┘   └─────┬─────┘     │   └────────────┘     │   └─────▲─────┘
                                      │           │                      │         │
                                      ▼           │         ┌────────────┐         │
                                ┌───────────┐     │         │ Final Gold │         │
                                │ Processor │     ├────────►│   Layer    ├─────────┤
                                │ (Cleanup) │     │         └────────────┘         │
                                └─────┬─────┘     │               ▲                │
                                      │           │               │                │
                                      ▼           │         ┌────────────┐         │
                                ┌───────────┐     │         │ Prediction │         │
                                │ Cleaned   │     ├────────►│   Model    ├─────────┘
                                │ Data Store│     │         └────────────┘
                                └───────────┘     └──────────────────────┘


Data Sources
This is the "Starting Line." It consists of two types of data: the old records (the spreadsheet containing 2010-2011 sales) and the new records (customers clicking "Buy" right now). The goal is to treat them as one single flow so the business can see both the past and the present.

Ingestion Layer (The Collector)
This acts like a funnel. Its only job is to grab data from the sources and move it inside our system. It doesn't change anything; it just makes sure the data arrives safely and is ready to be stored.

Landing Zone (Raw Storage)
this is a digital warehouse where boxes are dropped off exactly as they arrived. We keep a copy of the "messy" data here forever. This is useful because if we make a mistake later in the pipeline, we can always come back here and start over.

Validation Stage (The Quality Filter)
This is the "Bouncer" of the pipeline. It looks at every row and asks: "Does this make sense?" For example, if the Quantity is zero or the Country is blank, the bouncer stops that record. It ensures that only "good" data moves forward to be used by the company.

Quarantine / Dead Letter Area (The Error Bin)
When the Validation Stage finds a "bad" record, it sends it here instead of deleting it. This allows us to look at the errors later to see why they happened. It keeps the main pipeline running smoothly without getting clogged by broken data.

Transformation Stage (The Cleanup)
This is where we actually "fix" the data. We convert dates into a standard format, calculate the total price (Quantity × Price), and handle the "C" codes (cancelled orders). We turn the raw, messy retail entries into a consistent, professional format.

Storage Layers (Clean & Feature Layers)
The Clean Layer holds the perfectly formatted, individual transactions. The Feature Layer (or Gold Layer) is like a summary; instead of seeing 1,000 individual sales, it might show "Total Sales per Country per Day." This makes it much faster for computers to read.

Consumer Interfaces (The End Users)
These are the tools that actually use the data to make decisions. The Dashboard turns the numbers into colorful charts for managers to see. The ML Model uses the data to try and "guess" what will happen next, like which products will be popular next month.

Monitoring (The Alarm System)
This sits on top of everything and watches for trouble. If the data stops flowing or the "Error Bin" gets too full, it sends a message to the engineers. It's the "health check" for the entire system.


task 2

2.1 — My Validation Rules
I have broken my rules down into three levels of "strictness" to ensure the data is clean from the ground up.

Schema Validations (The Essentials)

1.require InvoiceNo to be a non-empty string; without it, we can’t track the transaction.

2.expect StockCode to be a non-empty string because we need to know what was sold.

3.define Description as a string, but we will allow it to be empty since some manual entries in the UCI data lack text.

4.want Quantity to be a whole number (integer) because you can't sell half a ceramic mug.

5.expect InvoiceDate to be a valid date and time; if it’s just a random string of numbers, we’ll reject it.

6.set CustomerID as an optional field because guest checkouts happen, but if a value exists, it must be a 5-digit number.

Value Range Validations (The Reality Checks)

7.check that UnitPrice is always 0 or higher. If it’s negative, that’s a data entry error we need to catch.

8.monitor Quantity based on the transaction type. If it's a regular sale, it must be at least 1.

9.validate the Country field against a master list of 37 countries found in the dataset to prevent typos like "U.K." vs "United Kingdom" from splitting our reports.

Business Rule Validations (The Retail Logic)

10.implement the Cancellation Rule: if the InvoiceNo starts with a 'C', the Quantity must be a negative number to represent a return.

11.implement the Standard Sale Rule: if there is no 'C' prefix, the Quantity must be positive.

12.use Zero-Price Logic: if the price is exactly 0, I check the Description to see if it contains words like "manual," "discount," or "gift" to justify why it was free.

2.2 — My Error Handling Flow
When a record fails one of my rules, I don't just throw it away. I handle the failure based on how "broken" the data is.

For Schema Failures
If a record fails a schema check—like a price being written in letters—I consider this a "Hard Reject." The computer literally cannot process this row. I send these immediately to my Dead Letter Queue, which is just a folder for completely unreadable data. I set up a high-priority alert that pings me immediately because this usually means a source system or an API has changed its format without telling me.

For Value Range Failures
If a price is negative or a country name is misspelled, I "Quarantine" the record. I move the row into a separate Quarantine Table where it sits in "time-out." This allows the rest of the 500,000 rows to keep moving so I don't stop the whole business. I don't get an emergency alert for this; instead, I receive a daily summary email showing me how many "weird" rows appeared that day.

For Business Rule Failures
If a record contradicts retail logic—like a cancellation that has a positive quantity—I actually let it pass through into the clean storage, but I add a Flag. I create a new column called data_quality_score. I label these rows as "Suspicious." This way, the BI dashboard can choose to include or exclude them, and I can audit them later without losing the data.

My Recovery Strategy
To fix these issues, I don't edit the raw data. Instead, I create a "Correction Script." Once I identify why a batch of records ended up in the Quarantine Table, I write a rule to fix them (e.g., "Change 'U.K.' to 'United Kingdom'"). I then trigger a Retry Process that pulls those specific rows out of quarantine, runs them back through the validation checks, and if they pass, they finally merge into the clean storage with the rest of the data



Task 3

 3.1 — Our Transformation Logic

We apply a multi-stage transformation process to ensure our data is ready for analysis. Here is how we handle each step:

1. Data Cleaning & Standardization
Input: We receive validated records from our raw staging area.
Output:We produce standardized strings (like trimming extra spaces from "  Manual " to "Manual"), converting all country names to uppercase, and ensuring numbers are correctly formatted.
Idempotency:This is naturally safe to re-run. If we trim a string twice, it stays trimmed. It is a "zero-risk" operation for our pipeline.

2. Derived Columns (Enrichment)
Input: We take the individual transaction rows.
Output: We create new, calculated fields. Specifically, we calculate `LineTotal` (Quantity × UnitPrice), add a `IsCancellation` flag if the `InvoiceNo` starts with 'C', and extract time components like `Month` and `DayOfWeek` from the `InvoiceDate`.
Idempotency:This is also safe to re-run. Since 2 × 5 will always be 10, re-calculating the revenue doesn't change our results.

3. Customer-Level Aggregations
Input: We look at the entire transaction history for a specific `CustomerID`.
Output: We produce a single summary row per customer containing their `TotalRevenue`, `TotalOrderCount`, and `DaysSinceLastPurchase`.
Idempotency:To make this safe to re-run, we use an "Overwrite" strategy. Instead of adding to an existing total (which could lead to double-counting), we recalculate the whole history and replace the old summary with the fresh one.

4. Feature Engineering for ML
Input:We pull transactions from a specific "observation window" (for example, the first six months of the dataset).
Output: We generate mathematical features for our model, such as the `AverageBasketValue` and `ReturnRate` for each customer.
Idempotency: We tag these with a `Version_ID`. If we run the model training again on the same window, it simply replaces the old feature set, keeping our results consistent.



3.2 — Our Storage Layer Design

We have moved away from basic spreadsheets and organized our data into three specialized layers.

The Raw Layer (Bronze)
This layer contains our original files and live JSON streams. We store these in Avro format because it is compact and carries the data's "DNA" (the schema) inside it. We keep this data forever because it is our ultimate backup. If our logic changes in a year, we can come back here and re-process everything from scratch. This layer grows significantly, so we use cheap object storage.

The Clean Layer (Silver)
This is where our validated, cleaned, and enriched transactions live. We use the Parquet format here. We chose this because it is columnar—meaning if our BI tool only needs to sum up the Revenue column, it doesn't have to read the Description or Country columns, making it incredibly fast. We also get "Time-Travel" capabilities, allowing us to see what the data looked like in the past if we need to audit a change. We update this every hour and keep it for 5 years.

The Feature Layer (Gold)
This layer holds our customer summaries and the data prepared for our ML models. We also use Delta Lake here to ensure that when an analyst is reading a report, they aren't seeing "half-written" data from a pipeline that is still running. Because these are summaries of the Clean Layer, we only need to keep them for 2 years—we can always recreate them from the Silver layer if we need to go further back.

---

3.3 — Our Incremental Update Strategy

We don't want to waste money re-processing all 500,000 rows every time a new sale comes in. Here is how we keep the pipeline efficient:

Tracking Progress with High-Water Marks
We use a "High-Water Mark" strategy. We store the timestamp of the very last record we processed. When our pipeline wakes up, it only asks for data where the `InvoiceDate` is newer than our last mark. This ensures we are only doing the "new work" each time.

Handling Late-Arriving Records
Sometimes a transaction from an hour ago might show up late due to a slow internet connection. To handle this, we don't just "Insert" new data; we "Upsert" (Update or Insert). If a record arrives and we see that its `InvoiceNo` already exists, we update the existing row instead of creating a duplicate.

Refreshing Customer Features
While individual sales are added to our Clean Layer in real-time, we refresh our Customer Aggregations (the Gold Layer) in a batch every night. Calculating a customer's "Average Purchase Frequency" across their entire history is heavy work for a computer. By doing this once every 24 hours, we give our marketing team fresh enough data without slowing down the rest of our systems.



Task 4


4.1 — Our Quality Metrics
We track the health of our data at every major junction to ensure that "garbage" never reaches our final consumers.

Ingestion Stage

Records per Hour: We expect 1,000 to 5,000 records during peak business hours. We alert if we see fewer than 50 records for two consecutive hours, as this suggests a connection issue with the live store.

Byte Volume: We expect the incoming file size to be between 5MB and 50MB per batch. We alert if a file is smaller than 100KB, which might indicate an empty or corrupted upload.

Validation Stage

Rejection Rate: We expect less than 5% of records to fail our schema or range checks. If more than 10% of a batch is rejected, we trigger an alert to investigate if the source system has changed its data entry rules.

Null Rate for CustomerID: We expect this to be under 25% (based on typical guest checkout rates). If it spikes to 60%, we alert because our "Identity Resolution" logic might be failing.

Transformation Stage

Zero-Price Ratio: We monitor how many records have a UnitPrice of 0. We expect this to be under 1%. If it hits 5%, we alert to check if a "Free Item" promotion was set up incorrectly.

Return-to-Sale Ratio: We track the volume of 'C' prefix invoices compared to regular sales. If returns exceed 30% of total transactions in a day, we alert the business team to a possible product quality issue.

Storage & Serving Stage

Feature Freshness: We expect our ML feature table to have a "Last Updated" timestamp within the last 24 hours. If the data is older than 27 hours, we alert.

Table Growth Rate: We monitor the total storage size of our Clean Layer. If it grows by more than 20% in a single day, we alert to check for duplicate data ingestion.

4.2 — Our Freshness Monitoring Plan
To meet our 7 AM and 9 AM deadlines, we don't just hope for the best; we use "Service Level Objectives" (SLOs).

Meeting the Deadlines
We use a SLA Tracker that monitors the "Success" flag of our final Gold Layer jobs. If the BI aggregate table isn't marked "Complete" by 6:30 AM (the buffer period), an automated Warning is issued. For the ML model, since it's a weekly refresh, we check the progress at 8:00 AM every Monday.

Escalation Path
If a deadline is missed:

Level 1 (Automated): An alert goes to the on-call Data Engineer via Slack/PagerDuty.

Level 2 (Business): If not resolved within 30 minutes, a status update is automatically posted to the BI Dashboard "Health" header to inform analysts that "Data is currently stale."

Level 3 (Management): If the 7 AM deadline passes and the pipeline is still failing, the Data Architect is paged to lead a manual recovery.

Slow vs. Broken
We distinguish these by looking at Heartbeats. A "Slow" pipeline is still moving rows (we see the Processed_Count increasing in our logs), likely due to a large batch of sales. A "Broken" pipeline shows 0% CPU usage and no new logs for 10 minutes, indicating a crash or a network timeout.

4.3 — Our Schema Drift Strategy
Source systems are unpredictable, so we build our pipeline to be "Schema Aware."

Detection Method
We use Schema Enforcement at the Ingestion Layer. Before data is written to the Raw Layer, our code compares the incoming "DNA" (the columns and types) against our stored "Master Schema." If a new column appears or a type changes, the system flags the difference immediately.

Detection Actions

For Non-Breaking Changes (New Columns): We use Schema Evolution. The pipeline will automatically add the new column to our tables, fill the historical rows with "Null," and alert us that a new data point is available. We do not stop the pipeline for this.

For Breaking Changes (Renamed or Deleted Columns): The pipeline follows a "Fail-Fast" approach. It will stop the process and move the entire batch to the Quarantine area. We do this because if UnitPrice is renamed to Cost, our revenue calculations would break and produce dangerous financial errors.

Handling Strategy
When a breaking change occurs, we receive an alert with a "Diff" showing exactly what changed. We then update our Transformation Stage code to map the new column name back to our standard format and re-run the quarantined batch. This ensures our "Clean Storage" remains consistent even if the "Live Store" changes its database.



task 5

5.1 — Our Failure Mode Analysis
We have analyzed the most common ways our retail pipeline could break and defined how we handle each situation to minimize business disruption.

1. Scenario: Duplicate Batch Ingestion

Detection: We see a sudden 100% spike in record volume for the same InvoiceDate.

Impact: Our revenue and quantity metrics would be doubled, leading to incorrect financial reports.

Recovery: We use our "Upsert" logic in the Clean Layer to automatically overwrite existing records with the same IDs, effectively removing the duplicates.

2. Scenario: Transformation Logic Error

Detection: An analyst notices that LineTotal is being calculated without the "C" prefix logic, making all returns look like positive sales.

Impact: Highly inaccurate revenue figures (overstating profit).

Recovery: We fix the code, use our "Time-Travel" feature in Delta Lake to roll back the Clean Layer, and re-run the transformation from the Raw Storage.

3. Scenario: API/Stream Timeout

Detection: Our Monitoring Heartbeat shows 0 records arriving for over 30 minutes during store hours.

Impact: Real-time dashboards stop updating; the business "goes blind" to current sales.

Recovery: We restart the Stream Ingestor and check the "High-Water Mark." Since the stream is buffered, the pipeline will automatically "catch up" by reading from where it left off.

4. Scenario: Database Storage Full

Detection: The pipeline fails with a "Disk Space" or "Quota Exceeded" error in the logs.

Impact: All downstream processing stops; data begins to back up in the Ingestion Layer.

Recovery: We trigger our "Archive Policy" to move older Raw data to cheaper, off-site storage and expand the storage volume for the Clean Layer.

5. Scenario: Monitoring System Failure

Detection: We realize we haven't received our "Daily Health Report" email by 8:00 AM.

Impact: The pipeline might be broken, but we wouldn't know it (the "Quiet Failure").

Recovery: We implement a secondary "Watchdog" timer that alerts us if the monitoring system itself hasn't checked in, and then we perform a manual verification of the 7 AM BI deadline.

5.2 — Our Data Lineage Design
We have designed a "Breadcrumb Trail" that allows us to trace data both forward and backward through the system.

Forward and Backward Tracing
Every record in our Clean and Gold layers includes a source_reference_id (the original filename or stream partition) and an ingestion_id.

Backward: If a BI user sees a suspicious $50,000 transaction, we use the ingestion_id to find the exact raw JSON or .xlsx row it came from.

Forward: if we find a corrupted batch of source files, we can search the source_reference_id in our final tables to identify and delete every affected output record.

Bug Impact Analysis
If we find a bug in our "Total Revenue" calculation, we look at the transformation_version metadata. This tells us exactly which rows were processed while the "bad" code was active, allowing us to target only those specific records for a re-run.

Metadata we store at each stage:

ingestion_timestamp: When the data first hit our system.

transformation_version: Which version of our logic was used.

pipeline_run_id: A unique ID for that specific execution of the pipeline.

quality_flag: A pass/fail/warning status from our Validation Stage.

5.3 — Our Operational Health Checklist
Before we sign off on a day's data, we follow this checklist to verify the pipeline is healthy:

SLA Check: Did the 7 AM BI table update successfully?

Volume Check: Is the row count within +/- 10% of the 30-day average?

Error Bin Audit: Are there fewer than 100 new records in the Quarantine Table?

Schema Match: Did any "Schema Drift" alerts occur in the last 24 hours?

Financial Null Check: Are there zero records with a null InvoiceNo or StockCode in the Clean Layer?

Cancellation Balance: Does every 'C' prefix record have a corresponding negative Quantity?

Latency Verify: Is the gap between InvoiceDate and IngestionDate within our expected 15-minute window for live data?

Storage Health: Is our cloud storage usage below 80% of its current quota?