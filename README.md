# NYC Yellow Taxi Fleet Performance & COVID-19 Impact Analysis (2019–2020)

An end-to-end Power BI business intelligence solution analyzing **217,338** NYC Taxi and Limousine Commission (TLC) yellow taxi trip records (1-in-500 stratified sample) across 2019 and 2020 to quantify pandemic-driven demand shifts, geographic trip losses, and December 2020 recovery levels.

---

## Executive Summary & Key Findings

* **Severe Annual Contraction:** Total fleet trips dropped **71.1%** YoY in 2020 (from **168,547** sampled trips in 2019 to **48,791** in 2020), while total metered revenue fell **72.1%** (from **$3,218,691.90** to **$898,025.57**).
* **April 2020 Demand Floor:** Monthly trip volume hit its lowest point in **April 2020**, plunging **96.6%** compared to April 2019[cite: 8].
* **Geographic Concentration:** Manhattan accounted for **91.3%** of all 2020 pickups (**44,524** trips), with high-density residential and commercial corridors like **Upper East Side South** (**−68.6%** YoY) and **Upper East Side North** leading pickup and dropoff volume[cite: 8].
* **Airport Travel Collapse:** Airport pickups experienced sharper declines than city-center rides—for example, **JFK Airport** pickups fell **78.7%** YoY (from **5,379** in 2019 to **1,147** in 2020)[cite: 8].
* **Payment & Tipping Resilience:** Credit card payments remained dominant (**34,667** trips in 2020, ~71.1% of rides), and average card tip percentages edged up slightly from **22.6%** in 2019 to **23.4%** in 2020[cite: 8].

---

## Dashboard Pages

### 1. Overview (`01-overview-page.png`)
![Overview Page](images/01-overview-page.png)
* **Executive KPIs:** Dynamic cards tracking **Trips**, **Revenue**, **Average per Trip** ($18.41 in 2020 vs. $19.10 in 2019), and **Trips YoY %**[cite: 8].
* **Seasonality & Cumulative Growth:** Monthly comparison of `Trips` vs. `Trips LY` and cumulative `Revenue YTD` progression through December[cite: 8].
* **Payment & Tipping Behavior:** Breakdown of trips by payment method alongside an interaction-isolated cross-year comparison of `Card Tip %`[cite: 8].

### 2. Places (`02-places-page.png`)
![Places Page](images/02-places-page.png)
* **Borough Pickup Share:** Horizontal bar chart displaying pickup volume and `% of Trips` secondary data labels across NYC boroughs[cite: 8].
* **Top 10 Pickup & Dropoff Zones:** Dynamic Top-N visuals comparing `Trips`, `Trips LY`, and conditionally formatted `Trips YoY %` for pickups, plus `Dropoff Trips` leveraging an inactive role-playing relationship[cite: 8].
* **Airport Demand:** Cross-year comparison isolated from page slicers for **JFK Airport**, **LaGuardia Airport**, and **Newark Airport (EWR)**[cite: 8].

### 3. Executive Story (`03-story-page.png`)
![Story Page](images/03-story-page.png)
* **Headline-Driven Narrative:** Quantifies the 2020 contraction, isolates the April 2020 trough (−96.6% YoY) and worst-hit high-volume zones, and outlines fleet reallocation recommendations accounting for the 1-in-500 sampling scale[cite: 8].

---

## Data Architecture & ETL Pipeline

### Data Source & Scale
* **Source:** NYC Taxi and Limousine Commission (TLC) Yellow Taxi Trip Records (2019–2020) and Taxi Zone Lookup tables[cite: 8].
* **Sampling Note:** Dataset represents a fixed **1-in-500** sample (`217,911` raw records; `217,338` cleaned records), meaning citywide fleet totals are approximately **500×** the displayed figures[cite: 8].

### Power Query Transformations (`trips`)
1. **Schema Enforcement:** Standardized `Date/Time`, `Decimal`, and `Whole Number` types across 18 raw fields[cite: 8].
2. **Anomaly Filtering:**
   * **Date Bounds (R1):** Filtered pickups to `2019-01-01` through `2020-12-31` (`217,908` rows retained)[cite: 8].
   * **Chronological Integrity (R2):** Removed records where `tpep_dropoff_datetime < tpep_pickup_datetime` (`217,868` rows retained)[cite: 8].
   * **Non-Negative Fares (R3):** Filtered out negative `total_amount` refunds/cancellations (`217,338` rows retained)[cite: 8].
3. **Null Imputation & Feature Engineering:** Imputed missing `payment_type` (`5` = Unknown) and `RatecodeID` (`99` = Unknown) for 2,084 records, extracted `pickup_date` for calendar joins, and removed 5 unused operational columns (`14` final columns)[cite: 8].
4. **Edge-Case Preservation:** Retained zero-mile trips (`2,081`), zero-passenger trips (`4,006`), and Unknown pickup zones (`2,139`) to avoid distorting true meter and cancellation behavior[cite: 8].

### Star Schema Data Model
* **Fact Table:** `trips` (217,338 rows)[cite: 8]
* **Dimension Tables:**
  * `dates` (731 rows, 2019–2020 calendar marked as Date Table) → `trips[pickup_date]` (Active, Many-to-One)[cite: 8]
  * `zones` (265 TLC zones) → `trips[PULocationID]` (Active, Many-to-One) & `trips[DOLocationID]` (Inactive, Many-to-One)[cite: 8]
  * `payment_types` (7 lookup codes) → `trips[payment_type]` (Active, Many-to-One)[cite: 8]
  * `rate_codes` (7 lookup codes) → `trips[RatecodeID]` (Active, Many-to-One)[cite: 8]

---

## Core DAX Measures

```dax
Trips = COUNTROWS ( trips )

Revenue = SUM ( trips[total_amount] )

Average per Trip = DIVIDE ( [Revenue], [Trips] )

Trips LY = CALCULATE ( [Trips], SAMEPERIODLASTYEAR ( dates[date] ) )

Trips YoY % = DIVIDE ( [Trips] - [Trips LY], [Trips LY] )

Revenue YTD = TOTALYTD ( [Revenue], dates[date] )

% of Trips = DIVIDE ( [Trips], CALCULATE ( [Trips], REMOVEFILTERS ( zones ) ) )

Dropoff Trips =
CALCULATE (
    [Trips],
    USERELATIONSHIP ( trips[DOLocationID], zones[LocationID] )
)

Card Tip % =
CALCULATE (
    DIVIDE ( SUM ( trips[tip_amount] ), SUM ( trips[fare_amount] ) ),
    payment_types[payment_name] = "Credit card"
)
