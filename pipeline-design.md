## Task 1: Pipeline Architecture Diagram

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


### Deliverable for Task 1

An architecture diagram and component descriptions covering the full pipeline from sources to consumers.


                           DATA SOURCES
        ┌──────────────────────────────────────┐
        │ Historical Batch Dataset             │
        │ Online Retail (.xlsx transactions)   │
        └─────────────────────┬────────────────┘
                              │
                              ▼

                         INGESTION LAYER
              ┌─────────────────────────────────┐
              │ Load dataset using pandas       │
              │ Read Excel file into dataframe  │
              │ df = pd.read_excel(...)         │
              └─────────────────┬───────────────┘
                                ▼

                        RAW DATA COPY
              ┌─────────────────────────────────┐
              │ Create working copy             │
              │ df_ = df.copy()                 │
              │ Prevents modifying original data│
              └─────────────────┬───────────────┘
                                ▼

                       LANDING ZONE (RAW)
              ┌─────────────────────────────────┐
              │ Raw transaction records         │
              │ Columns:                        │
              │ InvoiceNo                       │
              │ StockCode                       │
              │ Description                     │
              │ Quantity                        │
              │ InvoiceDate                     │
              │ UnitPrice                       │
              │ CustomerID                      │
              │ Country                         │
              └─────────────────┬───────────────┘
                                ▼

                         VALIDATION STAGE
              ┌─────────────────────────────────┐
              │ Check missing CustomerID        │
              │ Validate data types             │
              │ Detect abnormal quantities      │
              │ Verify InvoiceDate format       │
              └───────────────┬─────────────────┘
                              │
                 ┌────────────┴────────────┐
                 ▼                         ▼

        QUARANTINE / ERROR DATA        VALID DATA
     ┌──────────────────────────┐
     │ Invalid or corrupted     │
     │ records stored here      │
     │ for inspection           │
     └──────────────┬───────────┘
                    ▼

                    TRANSFORMATION
      ┌────────────────────────────────────────┐
      │ Feature Engineering                    │
      │                                        │
      │ Revenue = Quantity * UnitPrice         │
      │                                        │
      │ Customer-level aggregation:            │
      │ groupby(CustomerID)                    │
      │ total_revenue                          │
      │ num_orders                             │
      │ num_products                           │
      │ first_purchase                         │
      │ last_purchase                          │
      └──────────────────┬─────────────────────┘
                         ▼

                     STORAGE LAYERS
      ┌────────────────────────────────────────┐
      │ RAW LAYER                              │
      │ Original dataset                       │
      │                                        │
      │ CLEAN LAYER                            │
      │ Clean validated transaction data       │
      │                                        │
      │ FEATURE LAYER                          │
      │ Customer-level features dataset        │
      └──────────────────┬─────────────────────┘
                         ▼

                   CONSUMER SYSTEMS
        ┌──────────────────────┐   ┌──────────────────────┐
        │ BI / Analytics       │   │ Machine Learning     │
        │ Sales reports        │   │ High-value customer  │
        │ Revenue analysis     │   │ prediction models    │
        └──────────────┬───────┘   └──────────────┬───────┘
                       ▼                          ▼

                        MONITORING
            ┌───────────────────────────────────┐
            │ Data quality checks               │
            │ Validation alerts                 │
            │ Pipeline performance monitoring   │
            └───────────────────────────────────┘

### 1.2 — Describe each component

For every box in your diagram, write a short paragraph (3-5 sentences) explaining:
- What the component does
- What it receives as input and produces as output
- What technology or format you would use (e.g., "raw storage uses Parquet files organized by date")


##### Data Sources
The main data source in my pipeline is the Online Retail dataset, which contains transaction records from December 2010 to December 2011. Each row represents a purchase and includes fields like `InvoiceNo`, `Quantity`, `UnitPrice`, `InvoiceDate`, and `CustomerID`. The dataset is stored as an Excel file. The input of the pipeline is this raw file, and the output is the transaction data that will be loaded for processing.

##### Ingestion Layer
In the ingestion step, I load the dataset into Python using pandas. I read the Excel file and convert it into a dataframe so that I can work with it more easily. The input is the Excel dataset, and the output is a dataframe containing all transaction records. This dataframe becomes the starting point of the pipeline.

##### Raw Storage (Landing Zone)
To avoid modifying the original dataset, I create a copy of the dataframe using `df.copy()`. This copy acts as the raw working dataset in my pipeline. The input is the loaded dataframe, and the output is a preserved version of the original transaction data. This helps keep the raw data safe while I perform transformations on the copied dataset.

##### Validation Stage
In the validation stage, I check whether the data looks correct and usable. For example, I check for missing values in `CustomerID`, verify that `Quantity` and `UnitPrice` contain valid numbers, and make sure `InvoiceDate` is in datetime format. The input is the raw dataset and the output is a validated dataset. This step helps prevent errors in later stages.

##### Quarantine / Error Data
If some records fail the validation checks, they can be separated from the main dataset. These records go to a quarantine area where they can be inspected later. The input is the set of invalid records, and the output is a list of problematic rows. This prevents bad data from affecting the rest of the pipeline.

##### Transformation Stage
In the transformation stage, I create new features and prepare the data for analysis. For example, I created a `Revenue` column by multiplying `Quantity` and `UnitPrice`. Then I aggregated the data by `CustomerID` to create customer-level features like total revenue and number of orders. The input is the validated dataset and the output is a transformed dataset with new features.

##### Feature Storage Layer
After transformation, the dataset contains customer-level features that can be used for modeling or analysis. The input is the transformed dataset and the output is a structured feature dataset. This dataset includes metrics such as total spending and purchase behavior for each customer. It can be stored in formats such as CSV or Parquet.

##### Consumer Interfaces
The processed data can be used by different systems. For example, analytics tools can use it to analyze sales and customer behavior. Machine learning models can also use the dataset to predict things like high-value customers. The input is the feature dataset and the output is insights or predictions.

##### Monitoring
Monitoring helps ensure that the pipeline continues to work correctly. I can track things like missing values, validation errors, or unexpected changes in the data. The input is the processed data and pipeline checks, and the output can be alerts or logs. This helps maintain the quality and reliability of the pipeline.

## Task 2: Validation and Error Handling Design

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



##### 1. Schema Validations (Structural Correctness)

First, I checked that all columns had the correct structure and data types so that later calculations would work properly.

- `InvoiceNo` must be a string representing the invoice number.
- `StockCode` must be a string representing the product code.
- `Description` should be stored as text since it contains product descriptions.
- `Quantity` must be an integer because it represents the number of purchased items.
- `UnitPrice` must be a numeric value (float).
- `InvoiceDate` must be converted to a datetime format because I later use it for temporal analysis.
- `CustomerID` must be numeric since it represents a customer identifier.
- `Country` must be a string indicating the customer's country.

##### 2. Value Range Validations (Sensible Values)

After confirming the structure, I checked whether the numeric values made sense.

- `UnitPrice` should generally be greater than 0 for normal purchases.
- `Quantity` should usually be greater than 0 because it represents purchased items.
- `CustomerID` should not be missing when creating customer-level features.
- `InvoiceDate` should fall within the dataset's time range (December 2010 – December 2011).
- Extremely large values in `Quantity` or `UnitPrice` should be checked because they may indicate data errors.

##### 3. Business Rule Validations (Domain Logic)

Finally, I applied validation rules based on the business logic of the retail dataset.

- If `InvoiceNo` starts with `"C"`, it indicates a cancellation and the `Quantity` value should be negative.
- Revenue is calculated as `Quantity × UnitPrice`, so both fields must contain valid numeric values.
- The same `CustomerID` can appear multiple times because customers can make multiple purchases.
- When aggregating data by `CustomerID`, I calculate features such as `total_revenue`, `num_orders`, `num_products`, `first_purchase`, and `last_purchase`.
- These features must be computed from valid transaction records to ensure the customer-level dataset is accurate.


### 2.2 — Design the error handling flow

For each validation category, specify what happens when a record fails:
- Is the record rejected entirely, partially accepted, or flagged for review?
- Where does the failed record go? (dead letter queue, quarantine table, error log)
- How would an operator be alerted?
- How would you recover quarantined records after fixing the source issue?


#### Schema Validation Failures

During the initial exploration of the dataset, I inspected column types, missing values, and general dataset structure using functions such as `df.dtypes`, `df.isnull().sum()`, and `df.describe()`.

One major issue I found was missing `CustomerID` values. Since later in the analysis I needed to aggregate transactions at the customer level, records without a `CustomerID` could not be used. Because of this, I rejected those records entirely and removed them from the dataset using:


```python
df_ = df_.dropna(subset=["CustomerID"])
```


In a real pipeline scenario, these rejected records would be stored in a **quarantine table or error log** for further inspection. An operator could be alerted through data quality monitoring dashboards that track missing key identifiers. If the issue in the source system was fixed later, the quarantined records could be reprocessed and added back into the dataset.

#### Value Range Validation Failures

While analyzing the numeric fields, I checked whether the values in `Quantity` and `UnitPrice` were reasonable.

First, I identified invalid quantities where the quantity was less than or equal to zero but the invoice was not a cancellation. These records violated the expected retail transaction logic. I filtered them out using:


```python
df_ = df[~((df["Quantity"]<=0) & (~df["InvoiceNo"].str.startswith("C",na=False)))]
```

I also detected records where `UnitPrice` was zero or negative. These transactions were removed because they would produce incorrect revenue calculations:

```python
df_ = df_[df_["UnitPrice"] > 0].copy()
```

Additionally, I checked for extreme outliers using the **IQR method** to detect unusually large or small values in `Quantity` and `UnitPrice`. These values were inspected and capped using clipping to prevent extreme values from distorting the analysis.

In a production pipeline, such invalid records would usually be **flagged for review** and stored in a **quarantine dataset**. Operators could be alerted if the number of such records exceeded a certain threshold. After correcting the source data, the records could be revalidated and added back into the clean dataset.

#### Business Rule Validation Failures

For example, invoices starting with `"C"` represent **cancellations**, which usually correspond to negative quantities. I used this rule to distinguish valid cancellations from invalid transactions.

Another issue was missing product descriptions. Some rows had missing `Description` values, but the same `StockCode` sometimes had valid descriptions in other rows. To fix this, I created a mapping from `StockCode` to `Description` and filled the missing values using that mapping.

```python
desc_map = df_.dropna(subset=["Description"]).drop_duplicates(subset=["StockCode"])
df_ = df_.merge(desc_map, on="StockCode", how="left", suffixes=("","filled"))
df["Description"] = df_["Description"].fillna(df_["Description_filled"])
```

In a production system, records that fail business rules would typically be stored in a **dead letter queue or quarantine table**. Data quality monitoring systems could trigger alerts when these inconsistencies appear frequently.

Once the root cause is fixed (for example, incorrect transaction records or missing product metadata), the quarantined records could be corrected and reprocessed through the pipeline.



## Task 3: Transformation and Storage Design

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




#### Cleaning Operations

Input: The validated transaction-level dataset containing fields such as `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `UnitPrice`, `CustomerID`, and `InvoiceDate`.

Output: A cleaned transaction dataset where invalid rows are removed and missing critical values are handled.

In this step I removed records with missing `CustomerID`, filtered invalid quantity values that do not correspond to cancellations, and removed transactions where `UnitPrice` was zero or negative.

```python
df_ = df_.dropna(subset=["CustomerID"])
df_ = df[~((df["Quantity"]<=0) & (~df["InvoiceNo"].str.startswith("C",na=False)))]
df_ = df_[df_["UnitPrice"] > 0].copy()
```

These operations are idempotent because applying them multiple times produces the same cleaned dataset. Once invalid rows are removed, running the transformation again does not change the result.


#### Derived Columns

Input: The cleaned transaction-level dataset.

Output: The same dataset with additional calculated columns such as transaction revenue and cancellation indicators.

In this step I created a derived column representing the revenue of each transaction line.
```python
df_["Revenue"] = df_["Quantity"] * df_["UnitPrice"]
```

This transformation is idempotent because the revenue calculation is deterministic. Re-running the calculation produces the same values without changing the dataset.



#### Customer-Level Aggregations

Input: The cleaned transaction dataset containing the Revenue column.

Output: A customer-level dataset where each row represents a single customer with aggregated behavioral metrics.

In this step I aggregated the data by CustomerID to calculate features such as total revenue, number of orders, number of unique products purchased, and purchase dates.

```python
customer = df_.groupby("CustomerID").agg(
    total_revenue=("Revenue","sum"),
    num_orders=("InvoiceNo","nunique"),
    num_products=("StockCode","nunique"),
    first_purchase=("InvoiceDate","min"),
    last_purchase=("InvoiceDate","max")
).reset_index()
```

This aggregation is idempotent because grouping the same dataset by CustomerID always produces the same aggregated results.

#### Feature Engineering for the ML Model

Input: The customer-level dataset with aggregated metrics.

Output: A feature table containing behavioral features that can be used for the machine learning model.

In this step I used metrics such as total revenue, number of orders, and number of products as features. I also created additional features such as recency using the difference between the observation end date and the last purchase date.

These feature engineering steps are also idempotent because they are deterministic calculations based on the aggregated dataset. Re-running them produces the same feature values.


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


| Layer | Contents | Format | Update frequency | Retention |
|---|---|---|---|---|
| Raw | Original Online Retail dataset exactly as downloaded (all transaction rows before any cleaning) | Parquet | One-time ingestion or whenever new data arrives | Long-term retention |
| Clean | Cleaned transaction dataset after validation: removed missing CustomerID, filtered invalid Quantity and UnitPrice values, and added Revenue column | Parquet | Updated after each cleaning step in the pipeline | Medium-term retention |
| Feature | Customer-level dataset created using aggregation (total_revenue, num_orders, num_products, first_purchase, last_purchase) and additional ML features | Parquet | Updated when feature engineering or model training is performed | Versioned per training cycle |

###### Raw Layer Format 

The raw layer stores the Online Retail dataset exactly as it was ingested before any transformations. This means it still contains all original fields such as `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `UnitPrice`, `CustomerID`, and `InvoiceDate`. I would store this layer in **Parquet format** because it is efficient for large datasets and supports column-based storage, which makes it faster for analytical queries later. This layer is mainly used for reproducibility and debugging, because if any transformation logic changes I can always reprocess the pipeline from the original raw data. Over time this layer can grow if multiple versions of the dataset are stored, so keeping it compressed is important.

###### Clean Layer Format 

The clean layer contains the dataset after applying the validation and cleaning steps that I implemented in my notebook. In this stage I removed rows with missing `CustomerID`, filtered invalid quantities that were not cancellations, removed transactions where `UnitPrice` was less than or equal to zero, and created the `Revenue` column using `Quantity * UnitPrice`. I would store this cleaned dataset in **Parquet format** because it allows efficient storage and fast access for downstream transformations. This layer is mainly read by aggregation steps and analytics tasks. Since it represents a processed but still detailed transaction dataset, it may grow over time but remains manageable with columnar storage.

###### Feature Layer Format 

The feature layer contains the customer-level dataset created after aggregating transactions by `CustomerID`. In this step I calculated behavioral features such as `total_revenue`, `num_orders`, `num_products`, `first_purchase`, and `last_purchase`. This dataset is much smaller than the transaction-level data because each row represents a single customer instead of a transaction. The main consumers of this layer are the machine learning model and analysis notebooks that train models or evaluate customer behavior. I would store this layer in **Parquet format** because it loads quickly into pandas or ML pipelines and can easily support versioning for different training runs.

### 3.3 — Design incremental updates

Explain how your pipeline handles new data arriving over time:
- How do you track what has already been processed? (high-water mark, change data capture, etc.)
- How do you handle late-arriving records?
- When and how do customer-level features get refreshed?


#### Tracking Processed Data

To support incremental updates in my pipeline, I need a way to track which records have already been processed. In the Online Retail dataset I am working with, each transaction has an `InvoiceDate`, so I can use this column as a **high-water mark**. I store the latest processed `InvoiceDate`, and when the pipeline runs again I only process records that have a later timestamp.

Input: Newly arriving transaction data.  
Output: Only the records with `InvoiceDate` greater than the stored high-water mark are processed.

#### Handling Late-Arriving Records

In some cases, transactions might arrive late with timestamps earlier than the current high-water mark. If I only process records newer than the high-water mark, those late records could be missed.

To handle this, I would include a **small time buffer** when processing new data. For example, I could reprocess transactions from the last few days and then remove duplicates using identifiers such as `InvoiceNo`.

Input: New transaction data that may include late-arriving records.  
Output: A corrected dataset where late records are included without creating duplicates.


#### Refreshing Customer-Level Features

In my pipeline I also create customer-level features by aggregating transactions by `CustomerID`. These features include metrics such as `total_revenue`, `num_orders`, `num_products`, `first_purchase`, and `last_purchase`.

When new transactions arrive, these features need to be updated. I can do this by recomputing the aggregation for customers who appear in the new data. This updates metrics like revenue and order count whenever a customer makes a new purchase.

Input: The cleaned transaction dataset that includes new records.  
Output: An updated customer-level feature dataset used for machine learning.



```python

```
