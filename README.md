# NYC Yellow Taxi Fleet Performance & 2020 Demand Analysis

An interactive Power BI dashboard analyzing **217,338** NYC Taxi and Limousine Commission (TLC) yellow taxi trip records (1-in-500 sample) across **2019 and 2020** to evaluate the impact of COVID-19 on fleet volume, revenue, payment behavior, and neighborhood-level recovery[cite: 8, 9].

**Dashboard File:** [`A03_munther_zubyan.pbix`](A03_munther_zubyan.pbix)

---

## Executive Summary & Key Findings

* **Severe 2020 Contraction:** Total sampled trips fell **71.05%** year-over-year in 2020 (to **48,791** trips), generating **$898,025.57** in metered revenue at an average of **$18.41 per trip** (down from $19.10 in 2019)[cite: 8, 9].
* **April 2020 Trough & Partial Recovery:** Monthly volume plunged **96.64%** YoY in **April 2020**, rebounded gradually to a post-crash peak in **October (−76.84% YoY)**, and ended **December 2020 still 79.37% below** December 2019[cite: 11].
* **Neighborhood Resilience vs. Airport Collapse:**
  * **Manhattan** accounted for **91.3%** of all 2020 pickups[cite: 10].
  * Residential neighborhoods held up strongest—**Upper East Side North (−66.75% YoY)** and **Upper East Side South (−68.60% YoY)** experienced the smallest declines among top zones[cite: 11].
  * Transit hubs and tourist corridors suffered steepest losses, led by **JFK Airport (−78.68% YoY)**, **Times Sq/Theatre District (−77.22% YoY)**, and **Midtown Center (−73.64% YoY)**[cite: 11].
* **Payment & Tipping Behavior:** **Credit cards** remained the dominant payment method (**34.7K** trips in 2020 vs. **12.2K** cash), while average card tip percentages increased slightly from **22.57%** in 2019 to **23.38%** in 2020[cite: 9].

---

## Report Walkthrough

### Page 1: Overview (`NYC YELLOW TAXI`)
![Overview Page](images/01-overview-page.png)
* **KPI Summary Cards:** Tracks **Trips**, **Revenue**, **Average Per Trip**, and **Change on last year (`Trips YoY %`)** controlled by a single-select Year slicer (`2019` / `2020`)[cite: 8, 9].
* **Monthly Seasonality & Cumulative Revenue:** Compares monthly `Trips` against `Trips LY` and tracks cumulative `Revenue YTD` growth across the calendar year[cite: 9].
* **Payment & Tipping Breakdown:** Displays trip distribution by `payment_name` alongside a cross-year comparison of `Card Tip %` (isolated from the year slicer via Edit Interactions)[cite: 8, 9].

### Page 2: Places (`THE PLACES`)
![Places Page](images/02-places-page.png)
* **Borough Distribution:** Ranks pickup volume by borough with `% of Trips` secondary data labels[cite: 8, 10].
* **Zone-Level Pickup & Dropoff Analysis:** Compares `Trips`, `Trips LY`, and conditionally formatted `Trips YoY %` across pickup zones alongside `Dropoff Trips` powered by an inactive relationship (`USERELATIONSHIP`)[cite: 8, 10].
* **Airport Performance:** Compares 2019 vs. 2020 pickup demand across **JFK Airport**, **LaGuardia Airport**, and **Newark Airport**, isolated from page slicers for direct multi-year comparison[cite: 8, 10].

### Page 3: Executive Story (`THE STORY`)
![Story Page](images/03-story-page.png)
* **Monthly YoY Trajectory:** Highlights the **−96.64%** April floor, the October stabilization (**−76.84%**), and year-end gap (**−79.37%**)[cite: 11].
* **Zone Loss Comparison:** Ranks the top 10 historical zones by `Trips YoY %` loss, contrasting airport/Midtown declines against Upper East Side resilience[cite: 8, 11].
* **Actionable Recommendation:** Recommends reallocating fleet availability toward resilient residential corridors (such as the Upper East Side) rather than Midtown, while verifying patterns against the full un-sampled TLC dataset (since this report reflects a **1-in-500** sample)[cite: 11].

---

## Data Pipeline & Star Schema Model

### Power Query Cleaning (`trips`)
* **Source:** NYC TLC Yellow Taxi Trip Records (2019–2020, 1-in-500 sample: `217,911` raw rows → `217,338` cleaned rows, `14` columns)[cite: 8].
* **Data Quality Rules:** Filtered pickups to `2019-01-01` – `2020-12-31`, removed records where dropoff preceded pickup, excluded negative `total_amount` refunds, imputed missing `payment_type` (`5`) and `RatecodeID` (`99`), and engineered `pickup_date` for calendar relationships[cite: 8].

### Star Schema Relationships
* **`trips` (Fact Table)** connected Many-to-One to:
  * `dates[date]` via `pickup_date` (Active)[cite: 8]
  * `zones[LocationID]` via `PULocationID` (Active) and `DOLocationID` (Inactive)[cite: 8]
  * `payment_types[payment_type]` via `payment_type` (Active)[cite: 8]
  * `rate_codes[RatecodeID]` via `RatecodeID` (Active)[cite: 8]

### Key DAX Measures
```dax
Trips = COUNTROWS ( trips )
Revenue = SUM ( trips[total_amount] )
Average per Trip = DIVIDE ( [Revenue], [Trips] )
Trips LY = CALCULATE ( [Trips], SAMEPERIODLASTYEAR ( dates[date] ) )
Trips YoY % = DIVIDE ( [Trips] - [Trips LY], [Trips LY] )
Revenue YTD = TOTALYTD ( [Revenue], dates[date] )
% of Trips = DIVIDE ( [Trips], CALCULATE ( [Trips], REMOVEFILTERS ( zones ) ) )
Dropoff Trips = CALCULATE ( [Trips], USERELATIONSHIP ( trips[DOLocationID], zones[LocationID] ) )
Card Tip % = CALCULATE ( DIVIDE ( SUM ( trips[tip_amount] ), SUM ( trips[fare_amount] ) ), payment_types[payment_name] = "Credit card" )
```[cite: 8]

---

## How to Run
1. Clone this repository or download [`A03_munther_zubyan.pbix`](A03_munther_zubyan.pbix).
2. Open the file in **Power BI Desktop**.
3. Use the **Year** tile slicer (`2019` / `2020`) on Pages 1 and 2 and the **Borough** dropdown on Page 2 to explore segments interactively[cite: 8, 9, 10].
