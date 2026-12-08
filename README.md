# NYC Yellow Taxi Fleet Performance & 2020 Demand Analysis

An interactive Power BI dashboard analyzing **217,338** NYC Taxi and Limousine Commission (TLC) yellow taxi trip records (1-in-500 stratified sample) across **2019 and 2020** to evaluate the impact of COVID-19 on fleet volume, revenue, payment behavior, and neighborhood-level recovery.

* **Power BI Report:** [`report/NYC_Taxi_Trips_2019_2020.pbix`](report/NYC_Taxi_Trips_2019_2020.pbix)
* **Executive Story & Documentation:** [`report/NYC_Taxi_Executive_Story_and_Documentation.pdf`](report/NYC_Taxi_Executive_Story_and_Documentation.pdf)

---

## Executive Summary & Key Findings

* **Severe 2020 Contraction:** Total sampled trips fell **71.05%** year-over-year in 2020 (to **48,791** trips from **168,547** in 2019), generating **$898,025.57** in metered revenue at an average of **$18.41 per trip** (down from $19.10 in 2019).
* **April 2020 Trough & Partial Recovery:** Monthly volume plunged **96.64%** YoY in **April 2020**, rebounded gradually to a post-crash peak in **October (−76.84% YoY)**, and ended **December 2020 still 79.37% below** December 2019.
* **Neighborhood Resilience vs. Airport Collapse:**
  * **Manhattan** accounted for **91.3%** of all 2020 pickups (**44,524** trips).
  * Residential neighborhoods held up strongest—**Upper East Side North (−66.75% YoY)** and **Upper East Side South (−68.60% YoY)** experienced the smallest declines among top zones.
  * Transit hubs and tourist corridors suffered the steepest losses, led by **JFK Airport (−78.68% YoY)**, **Times Sq/Theatre District (−77.22% YoY)**, and **Midtown Center (−73.64% YoY)**.
* **Payment & Tipping Behavior:** **Credit cards** remained the dominant payment method (**34,667** trips in 2020 vs. **12,200** cash), while average card tip percentages edged up slightly from **22.57%** in 2019 to **23.38%** in 2020.

---

## Report Walkthrough

### Page 1: Overview (`NYC YELLOW TAXI`)
![Overview Page](images/01-overview-page.png)
* **KPI Summary Cards:** Tracks **Trips**, **Revenue**, **Average Per Trip**, and **Change on last year (`Trips YoY %`)** controlled by a single-select Year slicer (`2019` / `2020`).
* **Monthly Seasonality & Cumulative Revenue:** Compares monthly `Trips` against `Trips LY` and tracks cumulative `Revenue YTD` growth across the calendar year.
* **Payment & Tipping Breakdown:** Displays trip distribution by `payment_name` alongside a cross-year comparison of `Card Tip %` (isolated from the year slicer via Edit Interactions).

### Page 2: Places (`THE PLACES`)
![Places Page](images/02-places-page.png)
* **Borough Distribution:** Ranks pickup volume by borough with `% of Trips` secondary data labels.
* **Top 10 Pickup & Dropoff Zones:** Compares `Trips`, `Trips LY`, and conditionally formatted `Trips YoY %` across the top 10 pickup zones alongside top 10 `Dropoff Trips` powered by an inactive relationship (`USERELATIONSHIP`).
* **Airport Performance:** Compares 2019 vs. 2020 pickup demand across **JFK Airport**, **LaGuardia Airport**, and **Newark Airport**, isolated from page slicers for direct multi-year comparison.

### Page 3: Executive Story (`THE STORY`)
![Story Page](images/03-story-page.png)
* **Monthly YoY Trajectory:** Highlights the **−96.64%** April floor, the October stabilization (**−76.84%**), and year-end gap (**−79.37%**).
* **Zone Loss Comparison:** Ranks the top 10 historical zones by `Trips YoY %` loss, contrasting airport and Midtown declines against Upper East Side resilience.
* **Actionable Recommendation:** Recommends reallocating fleet availability toward resilient residential corridors (such as the Upper East Side) rather than Midtown, while verifying patterns against the full un-sampled TLC dataset (since this report reflects a **1-in-500** sample).

---

## Data Pipeline & Star Schema Model

### Data Source & Scale
* **Source:** NYC Taxi and Limousine Commission (TLC) Yellow Taxi Trip Records (2019–2020) and Taxi Zone Lookup tables (see [`data/README.md`](data/README.md)).
* **Sampling Note:** Dataset represents a fixed **1-in-500** sample (`217,911` raw records; `217,338` cleaned records), meaning citywide fleet totals are approximately **500×** the displayed figures.

### Power Query Transformations (`trips`)
1. **Schema Enforcement:** Standardized `Date/Time`, `Decimal`, and `Whole Number` types across 18 raw fields.
2. **Anomaly Filtering:**
   * **Date Bounds (R1):** Filtered pickups to `2019-01-01` through `2020-12-31` (`217,908` rows retained).
   * **Chronological Integrity (R2):** Removed records where `tpep_dropoff_datetime < tpep_pickup_datetime` (`217,868` rows retained).
   * **Non-Negative Fares (R3):** Filtered out negative `total_amount` refunds/cancellations (`217,338` rows retained).
3. **Null Imputation & Feature Engineering:** Imputed missing `payment_type` (`5` = Unknown) and `RatecodeID` (`99` = Unknown) for 2,084 records, extracted `pickup_date` for calendar joins, and removed 5 unused operational columns (`14` final columns).
4. **Edge-Case Preservation:** Retained zero-mile trips (`2,081`), zero-passenger trips (`4,006`), and Unknown pickup zones (`2,139`) to avoid distorting true meter and cancellation behavior.

### Star Schema Relationships
* **`trips` (Fact Table)** connected Many-to-One to:
  * `dates[date]` via `pickup_date` (Active)
  * `zones[LocationID]` via `PULocationID` (Active) and `DOLocationID` (Inactive)
  * `payment_types[payment_type]` via `payment_type` (Active)
  * `rate_codes[RatecodeID]` via `RatecodeID` (Active)

### Key DAX Measures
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
```
> *Note: This README was drafted and structured with the assistance of AI based on my Power BI dashboard, data model, and analysis.*
