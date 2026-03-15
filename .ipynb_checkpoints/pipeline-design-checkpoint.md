# Task1


# .1

                    DATA SOURCES
┌───────────────────────────────┐
│ Historical Batch File         │
│ Online Retail.xlsx            │
└──────────────┬────────────────┘
               │
               │
               ▼
        ┌──────────────┐
        │ Batch Loader │
        └──────┬───────┘
               │

┌───────────────────────────────┐
│ Live Transaction Stream       │
│ (row-by-row order events)     │
└──────────────┬────────────────┘
               │
               ▼
        ┌──────────────┐
        │ Stream Input │
        └──────┬───────┘
               │
               ▼
       ┌─────────────────┐
       │ Ingestion Layer │
       └────────┬────────┘
                │
                ▼
        ┌─────────────────┐
        │ Raw Storage     │
        │ (Landing Zone)  │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Validation      │
        │ Engine          │
        └──────┬──────────┘
               │
      ┌────────┴─────────┐
      ▼                  ▼
┌──────────────┐   ┌──────────────┐
│ Clean Data   │   │ Quarantine / │
│ Layer        │   │ Dead Letter  │
└──────┬───────┘   └──────────────┘
       │
       ▼
┌─────────────────┐
│ Transformation  │
│ & Feature Build │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Feature Layer   │
└────────┬────────┘
         │
         ▼
 ┌──────────────┬──────────────┐
 ▼              ▼              ▼
BI Dashboard    ML Training    Monitoring
(Nightly)       (Weekly)       & Alerts


# .2

Data Sources
The pipeline gathers data from two main places: a historical batch dataset and a live stream of transactions. The historical part holds past retail records and is loaded only once when the system starts up. Meanwhile, the streaming source simulates real-time orders arriving one by one. Even though they arrive at different speeds, both sources follow the exact same data structure.

Batch Loader
The batch loader takes the historical Excel data and turns it into a clean, structured format. This component reads the files, fixes column types, and breaks the data into smaller pieces if necessary. By processing the data in chunks, the loader prevents the system from running out of memory during heavy historical uploads.

Stream Input
The stream input component handles new transactions as they happen, one row at a time. These records act like real-time events coming from an order processing system. This setup ensures that new data is added continuously without stopping the rest of the pipeline. To keep things smooth, a message queue is used to buffer these incoming events.

Ingestion Layer
The ingestion layer serves as the single entry point for both batch and streaming data. It organizes all records into a standard format and adds helpful metadata, like when the data arrived and where it came from. This makes it easy to track every record back to its origin before it is saved into raw storage.

Raw Storage (Landing Zone)
The raw storage layer keeps the data exactly as it arrived, without making any changes. This is important for debugging, auditing, or re-running the data later if needed. All information here is saved in Parquet format and organized by date. Keeping this "raw" data untouched means we can always recover if something goes wrong later.

Validation Engine
The validation engine acts as a filter, checking every record against specific rules and business logic. It makes sure that data types are correct and that no required information is missing. If a record passes, it moves to the "clean" layer; if it fails, it is sent to a quarantine area so it doesn’t break the system.

Quarantine / Dead Letter Queue
Records that don’t pass the health check are stored in a quarantine area. This allows data engineers to look at the problematic records without slowing down the entire pipeline. Each quarantined record includes a note explaining why it failed, so team members can fix the issues and try processing them again later.

Clean Data Layer
The clean layer is where we store the "vetted" records that met all our rules. In this layer, all formats are consistent and the data is ready for serious work. By keeping this data separate, we don't have to waste time re-validating everything every time we run an analysis.

Transformation & Feature Engineering
At this stage, we turn clean transaction data into useful datasets for analysis. This involves fixing minor edge cases, calculating new values, and grouping data by customer. These steps are designed to be "idempotent," meaning you can run them multiple times without creating duplicate or messy results.

Feature Layer
The feature layer stores the final, aggregated data used by AI models and business reports. For example, it might show how much a customer has spent in total or how often they shop. This data is stored in optimized Parquet files so that queries run quickly. These tables are updated every day as new transactions come in.

Consumer Interfaces
The pipeline feeds two main "customers." First, a BI dashboard uses it to show daily sales and how products are performing. Second, a machine learning pipeline uses the customer data to predict who the most loyal shoppers will be. Both of these tools rely on the feature layer for their information.

Monitoring and Alerts
We use monitoring tools to keep an eye on the pipeline’s health, checking things like data speed and error rates. If something looks wrong, the system automatically alerts the operators. All these performance metrics are saved in a database, which helps the team spot trends or data issues before they become big problems.


# Task2


Schema Validation Failures
Scenario: A record fails if it’s missing "must-have" information, uses the wrong data type, or is formatted incorrectly (for example, an empty InvoiceNo or a text string in the Quantity field).

## Handling Flow:

Immediate Rejection: The record is stopped immediately and does not move further into the pipeline.

Isolation: It is moved to a Dead Letter Queue (DLQ) or a quarantine table (in JSON or Parquet). This saves the original data and adds a timestamp for auditing.

Notification: An alert is sent to the team (via email or Slack) summarizing how many records failed and why.

Recovery: Once the source issue is fixed, these records can be re-ingested from the DLQ. This ensures no data is lost and the system stays consistent.
###
## Value Range Validation Failures
Scenario: Numbers or dates fall outside of logical limits (for example, a UnitPrice below zero or an InvoiceDate set in the future).

## Handling Flow:

Flagging: The record is marked for review. In some cases, simple rules might fix it automatically (like rounding a tiny negative number to zero if allowed).

Quarantine: Records that can’t be fixed automatically go to the quarantine area. We attach a log explaining exactly which field failed and what the "bad" value was.

Threshold Alerts: If the number of these errors hits a certain limit, operators get a real-time alert to check for systematic issues.

Manual Fixes: Operators can manually correct these records or re-run them after verifying the data with the source.
###
## Business Rule Validation Failures
Scenario: The data is formatted correctly, but it doesn't make sense logically (for example, a "Canceled" invoice code with a positive quantity, or a country name that doesn't exist in your database).

## Handling Flow:

Partial Rejection: The specific record is flagged. If it’s safe, some parts of the data might still move forward, but the record is generally kept out of the main "clean" layer.

Detailed Logging: The record is stored in a quarantine table with metadata: which specific rule was broken, the record ID, and when it arrived.

Dashboarding: Operators see these errors on a monitoring dashboard that shows which rules are being broken most often.

Re-injection: After correcting the logic or the source data, these records are re-injected into the pipeline to ensure the historical record is complete.
###
## General Error Handling Principles
Idempotent Design: Every step is built so that if you run a "retry," it won't create double entries or mess up your totals.

Checkpointing: For long tasks, the system saves its progress. If it crashes, it starts back up from the last "save point" rather than from the very beginning.

Actionable Alerts: We don’t just say "there’s an error." Alerts specify the type (schema vs. business rule) and provide IDs so the team knows exactly what to fix.

Full Audit Trail: Every quarantined record keeps its "history"—where it came from, when it arrived, and why it failed. This is essential for compliance and trust.

Recovery Tools: We provide scripts and queries that allow operators to quickly fix and resubmit batches of failed data.


# Task3
# .1 
Once the data passes validation, several key transformations are applied to make it useful for analytics. In the first stage, we calculate the total amount for each row by multiplying the Quantity and UnitPrice columns to create the TotalAmount metric. Since this is a direct mathematical calculation, it is "idempotent," meaning the result remains consistent even if the process is run multiple times on the same data.

Secondly, we extract time-based components such as year, month, day, and hour from the InvoiceDate column, allowing for the analysis of sales trends over time. We also inspect the InvoiceNo column; any document starting with the letter 'C' is automatically flagged as "Cancelled" (is_cancelled). Finally, transaction-level data is grouped at the customer level through aggregation. During this step, metrics such as total spend, order count, and average basket value are calculated for each customer. We use an "overwrite" strategy for these aggregations to ensure that no duplicate records are created when the pipeline is re-run.

# .2 
The pipeline manages data across three primary layers. The first layer, Raw Storage, keeps the original source data along with added ingestion metadata, such as the entry timestamp. This layer follows a "forever retention" policy to support auditing and any future need to re-process the data from scratch.

The second layer is the Clean Data Layer, which houses data that has been validated, correctly typed, and standardized. This data is typically retained for a period of five years. The final layer is the Feature Layer, containing aggregated metrics at the customer and product levels that are ready for immediate analysis. This layer stores both the most recent snapshots and their historical versions. We have selected the Parquet format for all these layers because it highly compresses data and allows BI tools to read only the necessary columns quickly, which minimizes system operational costs.

# .3 
An incremental update strategy is used to keep the pipeline efficient and up to date. Each time the system runs, it uses a "High-Water Mark" method to identify and process only the new records that have arrived since the last successful execution, based on the ingestion_timestamp. This removes the need to reload the entire history every time the pipeline runs.

If any data arrives late, the system identifies the specific date partition where the record belongs and updates only that section. This ensures that historical reports remain accurate. Customer metrics and ML features are refreshed daily. Instead of scanning the entire database, the system only updates the profiles of customers who were active within the last 24 hours, which significantly saves system resources.


