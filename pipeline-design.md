Lab: Designing a Data Pipeline Architecture
Author: Revan Xanbabayev
Date: 2026-03-12

------------------------------------------------------------
1.2 Component Descriptions
------------------------------------------------------------

Batch File
- Provides historical transactions for initial load.
- Input: Excel file; Output: raw CSV/Parquet for ingestion.

Live Stream
- Receives real-time transactions.
- Input: row-by-row events; Output: ingested stream.

Ingestion Layer
- Consolidates batch + streaming data.
- Output: raw data in landing zone.

Landing Zone (Raw Storage)
- Stores unprocessed data for audit & reprocessing.
- Format: Parquet, partitioned by date.

Validation Layer
- Applies schema, value, and business rule checks.
- Failed rows → Quarantine; Passed → Clean Storage.

Quarantine / Dead Letter Queue
- Stores invalid rows for manual review or corrections.

Clean Storage
- Stores validated rows; optimized for analytics.

Transformation & Feature Engineering
- Computes derived columns, aggregates, flags anomalies.

Feature Storage
- Stores customer-level features for ML model.

BI Dashboard & ML Model
- Consume clean and feature data for reporting & predictions.

Monitoring
- Tracks schema, quality, volume, freshness; sends alerts.

============================================================
Task 2: Validation and Error Handling
============================================================

2.1 Validation Rules

Schema Validations
1. InvoiceNo: non-empty string, required
2. StockCode: non-empty string
3. Description: non-empty string
4. Quantity: integer, required
5. InvoiceDate: datetime, required
6. UnitPrice: float, required
7. CustomerID: optional string
8. Country: string, required

Value Range Validations
9. Quantity > 0 (for non-cancellation)
10. UnitPrice ≥ 0
11. InvoiceDate ≤ today

Business Rule Validations
12. If InvoiceNo starts with 'C', Quantity < 0
13. LineTotal = Quantity × UnitPrice ≥ 0
14. Country in allowed ISO list
15. CustomerID cannot be null if InvoiceNo is not cancelled

------------------------------------------------------------
2.2 Error Handling Flow
------------------------------------------------------------

| Validation Type       | Failed Record Handling      | Storage/Alerts                  | Recovery |
|-----------------------|----------------------------|---------------------------------|----------|
| Schema                | Reject                     | DLQ; log error                  | Fix & reload batch |
| Value Range           | Flag / correct minor       | Quarantine table; alert ops     | Operator review; reprocess |
| Business Rule         | Reject                     | DLQ; reason code                | Manual review; resubmit |

============================================================
Task 3: Transformation & Storage
============================================================

Transformations

| Transformation                  | Input                | Output                       | Idempotent? |
|---------------------------------|--------------------|-------------------------------|-------------|
| Clean text fields               | Description, Country | Standardized text             | Yes         |
| Compute line totals             | Quantity, UnitPrice | LineTotal                     | Yes         |
| Cancellation flag               | InvoiceNo           | IsCancelled (bool)            | Yes         |
| Date components                 | InvoiceDate         | Year, Month, Week, Day        | Yes         |
| Customer-level aggregation      | Clean rows          | TotalRevenue, OrderCount, ProductDiversity, Recency | Yes if overwrite |
| Anomaly detection               | Quantity, UnitPrice | Anomaly flag                  | Yes         |
| Feature engineering             | Aggregated customer | ML features (RFM, avg order value) | Yes |

------------------------------------------------------------
Storage Layers
------------------------------------------------------------

| Layer   | Contents                                      | Format    | Update Frequency  | Retention               |
|---------|-----------------------------------------------|-----------|-----------------|-------------------------|
| Raw     | Raw ingested transactions                     | Parquet   | Batch/Stream    | 1–2 years               |
| Clean   | Validated and cleaned rows                     | Parquet   | Daily           | 1–2 years               |
| Feature | Customer-level features                        | Parquet   | Daily/Weekly    | 1 year                  |

------------------------------------------------------------
Incremental Updates
------------------------------------------------------------

- Track high-water mark for last processed InvoiceDate / BatchID
- Late-arriving records go to raw storage; reprocessed daily
- Customer-level features refreshed daily
- ML model retrains weekly using latest features