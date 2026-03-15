# **Task 1: Pipeline Architecture Diagram*

The first line of the diagram code, graph LR, is the core command that defines the layout of the entire architecture:

* **graph:** This keyword tells Mermaid that a new diagram is being initialized.

* **LR (Left to Right):** This defines the orientation of the diagram. By using LR, the arrows and data flow will move horizontally from the left (sources) to the right (consumers).

## **1.1 — Draw the end-to-end architecture**

```mermaid

graph LR

    %% 1. Sources
    subgraph Sources
        S1[Batch File: Online Retail .xlsx]
        S2[Live Stream: Row-by-row]
    end

    %% 2. Ingestion & Landing
    S1 & S2 --> Ing[Ingestion Layer]
    Ing --> Raw[(Landing Zone: Raw Parquet)]

    %% 3. Validation & Error Handling
    Raw --> Val{Validation Stage}
    Val -- "Failed" --> Quar[Quarantine Area]
    
    %% 4. Transformation & Refined Storage
    Val -- "Passed" --> Trans[Transformation Stage]
    Trans --> Clean[(Clean Layer: Parquet)]
    Clean --> Feat[(Feature Layer: Parquet)]

    %% 5. Consumers & Monitoring
    Feat --> BI[BI Dashboard]
    Feat --> ML[ML Model]
    
    %% Monitoring Bridge
    Clean & Feat -.-> Mon[Monitoring & Alerts]
```

## **1.2 — Describe each component**

For every box in your diagram, write a short paragraph (3-5 sentences) explaining:

* **What the component does**
* **What it receives as input and produces as output**
* **What technology or format you would use (e.g., "raw storage uses Parquet files organized by date")**


### **Data Sources**

    The pipeline gets data from two distinct streams: 
        
        * historical batch files 
        and 
        * real-time transaction events. 
    
    The batch source consists of large Excel files containing past retail data, while the live stream delivers new orders row-by-row as they occur.     
    These sources provide the raw transactional foundation for the entire analytics ecosystem.

### **Ingestion Layer**

    Ingestion Layer acts as the bridge between external data sources and our internal pipeline. Its primary job is to fetch data from both Excel files (batch) and real-time streams, ensuring that every piece of information is successfully captured and moved into the Landing Zone without any data loss.
    
### **Landing Zone (Raw Storage)**

    The Landing Zone treats as the immutable entry point of the pipeline. It acts as a staging area where data is stored in its raw, native format before any processing occurs. This ensures a persistent backup of the source data, allowing for full traceability and the ability to re-process information if business logic changes in the future. We store this data in Parquet format, partitioned by date to optimize storage costs and retrieval speed.
    
### **Validation Stage**

    The Validation Stage functions as a quality gate that enforces schema integrity and business logic. It receives raw records from the Landing Zone and subjects them to rigorous checks, such as verifying data types, checking for mandatory fields (e.g., CustomerID), and ensuring numeric ranges are logical. The output is a split stream: compliant records move forward to the Transformation Stage, while non-compliant records are diverted to the Quarantine Area for further inspection. We implement this using schema-on-read techniques to ensure high data reliability.
    
### **Quarantine / Dead Letter Area**

    The Quarantine Area is a specialized storage zone designed to capture and isolate records that fail the quality checks in the Validation Stage. Instead of discarding non-compliant data, the pipeline redirects it here, along with error metadata that explains the specific reason for failure (e.g., schema mismatch or business rule violation). This allows for root cause analysis and ensures that no data is permanently lost. Once the issues are identified and corrected, these records can be re-submitted to the pipeline for processing.
    
### **Transformation Stage**

    The Transformation Stage is the core processing engine of the pipeline where raw data is converted into actionable information. It receives validated records and performs various operations, including data cleaning (standardizing formats), enrichment (calculating total transaction values), and schema mapping. We leverage vectorized operations with Pandas and NumPy to ensure high performance. The output is a refined, high-quality dataset that is ready for analytical queries and machine learning models.
    
### **Storage Layers (Clean & Feature)**

    Our pipeline categorizes processed data into two distinct layers to balance detail and performance:
    
    * The Clean Layer (Granular Data): > This is the final destination for row-level records. Every single transaction from the source is stored        here after being validated and formatted. Its primary purpose is to provide a "Single Source of Truth" for historical analysis. Data analysts       use this layer to perform deep dives into specific orders or investigate individual customer behaviors. It is stored in columnar Parquet            format,allowing for lightning-fast filtering across millions of records.

    * The Feature Layer (Aggregated Data): > This layer moves beyond individual transactions and focuses on calculated metrics. We aggregate the          clean data to create high-level summaries, such as "Total Lifetime Value per Customer" or "Average Monthly Sales per Category." These               "features" are specifically engineered to feed Machine Learning models and power Executive Dashboards. By pre-calculating these numbers, we         eliminate the need to scan billions of rows every time a report is opened, significantly reducing compute costs and wait times.
    
### **Consumer Interfaces**

    This final stage represents the value-delivery layer where processed data is turned into business insights. Our architecture supports two primary consumption methods:

    * Business Intelligence (BI) Dashboards: > This interface provides visual analytics for stakeholders and decision-makers. By connecting tools like Power BI or Tableau to the Clean Layer, we enable real-time tracking of sales performance, inventory levels, and regional trends. The focus here is on descriptive analytics—understanding what happened in the past and what is happening now.

    * Machine Learning (ML) Models: > This interface consumes high-quality data from the Feature Layer to perform predictive analytics. These models use historical customer behavior, purchase frequency, and spending patterns to forecast future trends, such as demand prediction or customer churn. This allows the business to transition from simply observing data to making proactive, data-driven decisions.
    
### **Monitoring**

    The Monitoring component acts as the central nervous system of the pipeline, providing real-time visibility into the health and performance of the data flow. It continuously tracks three critical dimensions:

    * Pipeline Reliability: > It monitors the operational status of each stage (Ingestion, Transformation, Storage). If a process fails or a connection is lost, the system triggers automated Alerts (via Slack, Email, or PagerDuty) so data engineers can respond immediately.

    * Data Quality Metrics: > Monitoring goes beyond technical uptime; it tracks the quality of the data itself. It observes the ratio of records entering the Quarantine Area versus the Clean Layer. If the failure rate exceeds a specific threshold (e.g., more than 5% of a batch), it flags the data as "untrustworthy" for the end-users.

    * Latency and Volume: > It tracks how much data is being processed and how long it takes to travel from Source to Consumer. This ensures the business always receives fresh data and allows us to scale resources if the data volume suddenly spikes.



# **Task 2: Validation and Error Handling Design**

    Based on your experience with the Online Retail Dataset, define a complete set of validation rules. Organize them into three categories:

    ** *Schema validations (structural correctness):**

        * List every field, its expected type, and whether it is required
        * Example: "InvoiceNo must be a non-empty string"
        
    ** *Value range validations (sensible values):**

        * Define acceptable ranges for numeric fields
        * Example: "UnitPrice must be > 0 for non-cancellation records"

    ** *Business rule validations (domain logic):**

        * Define cross-field consistency checks
        * Example: "If InvoiceNo starts with 'C', then Quantity must be negative"

### 2.1.1 - Schema Validations

| Field | Data Type | Required? | Constraint |
| :--- | :--- | :--- | :--- |
| **InvoiceNo** | String | **Yes** | 6-character unique identifier. |
| **StockCode** | String | **Yes** | Alphanumeric product code. |
| **Description** | String | No | Textual description. |
| **Quantity** | Integer | **Yes** | Number of units per transaction. |
| **InvoiceDate** | DateTime | **Yes** | ISO 8601 formatted timestamp. |
| **UnitPrice** | Decimal | **Yes** | Price per unit in GBP. |
| **CustomerID** | Integer | No | 5-digit unique identifier. |
| **Country** | String | **Yes** | Valid ISO country name. |

### 2.1.2 - Handling Rejected Records

To maintain the integrity of our Clean Layer, any record that fails the validation rules is handled through a **Quarantine Strategy**:

1. **Tagging:** Each rejected record is enriched with an `error_reason` metadata field, explaining exactly which rule was violated (e.g., "Negative Price" or "Invalid CustomerID").
2. **Isolation:** Failed records are diverted away from the main pipeline and stored in the **Quarantine Area** (Dead Letter Queue) in Parquet format.
3. **Auditability:** This ensures that no data is permanently deleted, allowing for root-cause analysis and potential manual correction and re-submission.
4. **Alerting:** If the rejection rate exceeds a **5% threshold** within a single batch, the system triggers an automated alert to the data engineering team.

### 2.1.3 - Business Rule Validations (Domain Logic)**

We use these rules to make sure the data actually makes sense in a real-world retail context by checking how different fields interact with each other.

1. **Cancellation Consistency:** * **Rule:** If `InvoiceNo` starts with the letter **'C'**, the `Quantity` must be **negative** ($< 0$).
   * **Reason:** In retail, 'C' stands for "Cancelled" or "Returned" items, which must reduce the total inventory/sales.

2. **Standard Transaction Logic:**
   * **Rule:** If `InvoiceNo` is a standard 6-digit number (no 'C' prefix), the `Quantity` must be **positive** ($> 0$).
   * **Reason:** A standard sale cannot have a zero or negative quantity.

3. **Zero-Price Exception:**
   * **Rule:** Any transaction where `UnitPrice` is $0$ must be flagged or moved to Quarantine, unless the `StockCode` is a known "Manual" or "Promotion" entry.
   * **Reason:** Prevents accidental data entry errors from skewing revenue reports.

4. **Country-to-Customer Mapping:**
   * **Rule:** A single `CustomerID` should ideally be associated with only one `Country`. 
   * **Reason:** Ensures data integrity for regional sales analysis and prevents duplicate customer profiles across different regions.


## 2.2 - Design the error handling flow

For each validation category, specify what happens when a record fails:

    * Is the record rejected entirely, partially accepted, or flagged for review?
    * Where does the failed record go? (dead letter queue, quarantine table, error log)
    * How would an operator be alerted?
    * How would you recover quarantined records after fixing the source issue?

### **2.2.1. - Flagging & Isolation (Identifying the Problem)**

When a record fails validation, we don’t just throw it away. Instead, we "tag" it with extra information so we can fix it later.

* **Enrichment:** We add a "metadata" column to the record. This column includes the `error_type` (e.g., "Schema Error"), the `failed_rule_id` (e.g., "Rule_01_Negative_Quantity"), and the exact `timestamp` when the error happened.
* **Isolation:** The record is immediately separated from the "healthy" data to prevent it from reaching the BI dashboards or ML models, where it could cause incorrect results.

### **2.2.2. - Quarantine / Dead Letter Queue (The Holding Area)**

Think of this as a "hospital" for bad data.

* **Storage:** We store these records in a specific folder called the **Quarantine Area** (also known as a Dead Letter Queue).
* **Organization:** We use **Parquet** format and **partitioning**. For example, all "Missing Customer ID" errors go into one sub-folder, and all "Negative Price" errors go into another. This makes it very easy for a Data Engineer to find and analyze the biggest problems first.

### **2.2.3. - Automated Alerting (The Warning System)**

We don't want to check the quarantine folder manually every hour, so we automate the notification process.

* **The 5% Threshold:** If we process 1,000 rows and more than 50 of them (5%) fail, it usually means something is seriously wrong with the source file or the code.
* **Notifications:** The system automatically sends a message to **Slack** or **Email**. This allows the team to stop the pipeline before too much bad data piles up.

### **2.2.4. - Recovery & Reprocessing (The Fix)**

Once the error is identified, we have two ways to fix it:

* **Manual Correction:** If the error was a typo in the original Excel file (e.g., a user typed "ABC" instead of a number for price), we fix the source file and let the pipeline "Ingest" it again.
* **Pipeline Re-runs:** If the error was actually a bug in our code (e.g., we forgot that some items have a $0$ price for promotions), we update the transformation code. Then, we "re-run" the pipeline using the data stored in the **Quarantine Area** to move those records into the **Clean Layer**.



# **Task 3: Transformation and Storage Design**

### **3.1 — Detailed Transformation Steps**





Once the data is validated, it needs to be "transformed" or changed into a format that is actually useful for business reports and AI.

* **Cleaning & Casting (Standardizing):**

* Raw data often has messy formats (e.g., dates written in different ways or numbers stored as text). We "cast" or convert these into standard types, like turning "12.50" (text) into a `Decimal` (number). This ensures math operations are accurate.


Beyond simple type casting, we apply a multi-layered approach to ensure data quality.

#### **1. Handling Missing Values (Imputation Logic)**

In retail data, fields like `CustomerID` or `Description` are often missing.

* **The Operation:** We apply **Categorical Imputation**.
* **The Math/Logic:** Instead of leaving a `NULL`, we fill it with a placeholder like "Unknown" or "00000" for IDs.
* **Why?** Most Machine Learning models and GroupBy operations fail or exclude records with `NaN` values. By standardizing "Missing" as a specific string, we keep the record's visibility in reports.

#### **2. Outlier Detection & Capping (Z-Score Filtering)**

Sometimes a transaction might have a `Quantity` of 10,000 due to a sensor error or a massive wholesale order that skews the average.

* **The Operation:** We calculate the **Z-Score** ($z = (x - \mu) / \sigma$) for the `Quantity` and `UnitPrice` columns.
* **The Logic:** If a value is more than 3 standard deviations from the mean, we flag it or "cap" it (Winsorization) to a maximum logical value.
* **Why?** This prevents extreme anomalies from ruining the accuracy of your "Average Sales" metrics and ML predictions.

#### **3. Temporal Standardization (Timezone Alignment)**

Retailers often sell across different countries, meaning "10:00 AM" in London is different from "10:00 AM" in Baku.

* **The Operation:** We convert all `InvoiceDate` entries to **UTC (ISO 8601)** using `.dt.tz_localize()` and `.dt.tz_convert()`.
* **The Logic:** We standardize the format to `YYYY-MM-DD HH:MM:SS`.
* **Why?** This allows for accurate time-series analysis (e.g., "Global sales peak hour") without getting confused by local time shifts.

#### **4. Deduplication (Entity Resolution)**

In live streams, the same transaction might be sent twice due to network retries (the "at-least-once" delivery problem).

* **The Operation:** We use a **Composite Key** (e.g., `InvoiceNo` + `StockCode` + `CustomerID` + `InvoiceDate`).
* **The Logic:** We apply `.drop_duplicates(subset=[composite_key])`.
* **Why?** This ensures we don't count the same revenue twice, which would lead to inflated financial reporting.

#### **5. Categorical Mapping (Bucketing)**

Your `StockCode` might have thousands of unique values, which is too much for a simple dashboard.

* **The Operation:** We use **Regex Pattern Matching** to group items.
* **The Logic:** For example, any `StockCode` starting with "85" might be mapped to a "Home Decor" category.
* **Why?** This transforms raw codes into a "High-Level Category" column, making it much easier for the Product team to see which departments are performing best.

---

### **Summary of the "World of Cleaning"**

| Operation | Technical Action | Business Value |
| --- | --- | --- |
| **Type Casting** | `Float` → `Decimal(10,2)` | Financial precision (no rounding errors). |
| **String Normalization** | `.strip().upper()` | Uniformity in BI filters. |
| **Imputation** | `fillna("Unknown")` | Prevents data loss in ML/Analytics. |
| **Time Standardization** | `Local` → `UTC` | Accuracy in global time-series analysis. |
| **Deduplication** | `Drop Duplicates` | Prevents double-counting revenue. |
| **Outlier Handling** | `Z-Score Capping` | Protects averages from being skewed. |

--------------------------------

* **Line Total Calculation:** The original data shows `Quantity` and `UnitPrice`. We multiply these together to create a new `LineTotal` column. This saves time for the BI dashboard so it doesn't have to do math for every single row.
* **Cancellation Flagging:** Instead of just looking at negative numbers, we create a simple "Yes/No" flag (`is_cancelled`). This makes it much easier for non-technical users to filter out returns in their reports.
* **Customer Aggregation (Grouping):** This is where we move from "orders" to "customers." We group all transactions by `CustomerID` to calculate how much they have spent in total and how many times they have visited.
* **Feature Engineering (ML Prep):** For Machine Learning, we need specific metrics like **RFM** (Recency, Frequency, Monetary). We calculate how many days it has been since their last purchase. This helps the model predict if a customer is likely to leave or buy more.


### **3.2 — Detailed Storage Layers**

We use a "Medallion Architecture" (Raw → Clean → Feature) to keep the data organized and safe.

* **Raw Layer (The Original):** This is a 100% copy of what we received. We never change this data. If we ever make a mistake in our code, we can always come back here and start over. We use **Parquet** because it saves a lot of disk space compared to Excel or CSV.
* **Clean Layer (The Truth):** This contains the row-by-row data after it has been validated and cleaned. This is what Data Analysts use. It is partitioned by **Date**, meaning data for "March 15" is in its own folder. This makes searching through years of data very fast.
* **Feature Layer (The Summary):** This layer doesn't show every single order; it shows the "calculated" results (like total spent per customer). It is optimized for the **ML Model** and **BI Dashboards** so they can load instantly without processing millions of rows every time.


### **3.3 — Detailed Incremental Updates**

We don't want to process the entire history of the company every single day—that would be too expensive and slow.

* **High-Water Mark (The Bookmark):** Think of this as a bookmark. We save the timestamp of the last row we processed (e.g., "March 14, 10:00 PM"). The next time the pipeline runs, it only looks for data newer than that bookmark.
* **Handling Late Data:** Sometimes a "live" transaction gets delayed by a few hours due to internet issues. Because we partition our storage by the `InvoiceDate`, our pipeline is smart enough to find the correct "folder" (date) and add the late record there, even if the folder was created yesterday.
* **Refreshing Features:** Since customer behavior changes every day, we "refresh" the Feature Layer. Every night, the pipeline looks at the new sales and updates the "Total Spent" for those specific customers in the Feature Layer.










