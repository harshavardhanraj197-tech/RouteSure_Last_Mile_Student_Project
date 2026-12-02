# RouteSure Data Map

## Scope and evidence labels

This document is a read-only schema and relationship audit. It does not create a modelling table, target, feature set or cleaned copy of the source data.

- **Confirmed fact:** directly stated in the project documents or observed in the CSV files.
- **Reasonable inference:** a likely interpretation that should be validated before implementation.
- **Unresolved:** a business or modelling decision that cannot be made from this audit alone.

The EDA field guide was used only as methodological support. The assignment, README, relationship guide and data dictionary remain authoritative for this project.

## 1. Project and business context

### 1.1 Business context

**Confirmed fact:** RouteSure is a fictional India-based last-mile logistics operator. Dispatch controllers receive a live manifest at vehicle departure and can take limited proactive actions. Management wants to identify delivery commitments likely to miss their promised deadlines.

The supplied planning assumption is 15 interventions per operating day, ₹120 per intervention and ₹350 average operational impact per unmet promise. These are not observed causal effects.

### 1.2 Analytical task boundaries

**Confirmed fact:** the challenge is to rank commitments or another appropriately chosen operational unit using only information known at dispatch. Later attempts, outcomes and post-departure events cannot be predictors.

**Confirmed fact:** the data has no predefined final row unit or target label. It must be derived and justified from the operating decision.

**Confirmed fact:** all source data is synthetic. The timestamps are fictional and the data covers roughly January 2025 to June 2026 for the main dispatch history.

## 2. Source-table inventory

| Table | Rows | Columns | Role |
|---|---:|---:|---|
| `consignments.csv` | 46,628 | 8 | One booking/commitment lifecycle and customer promise |
| `delivery_attempts.csv` | 48,379 | 6 | Post-dispatch delivery attempt events |
| `delivery_outcomes.csv` | 46,628 | 5 | Final lifecycle outcome for one commitment |
| `depots.csv` | 8 | 5 | Depot master data |
| `dispatch_runs.csv` | 4,200 | 12 | One planned/recorded vehicle dispatch route |
| `dispatch_stops.csv` | 46,628 | 9 | One planned stop in a route manifest |
| `drivers.csv` | 280 | 5 | Driver master data |
| `forecast_updates.csv` | 5,116 | 7 | Route weather/traffic forecast revisions |
| `maintenance_events.csv` | 1,333 | 5 | Vehicle maintenance completion events |
| `parcels.csv` | 66,276 | 7 | Physical parcel records |
| `route_incidents.csv` | 434 | 5 | Post-dispatch route disruption events |
| `scan_events.csv` | 332,705 | 5 | Parcel scan events, including ingestion duplicates |
| `vehicles.csv` | 200 | 6 | Vehicle master data |
| `zones.csv` | 40 | 6 | Delivery-zone master data |

## 3. Table-level grain and key analysis

The inferred primary and foreign keys below were cross-checked against actual values. All non-null foreign-key values examined had a matching parent record.

### 3.1 Master and location tables

#### `depots.csv`

- **Row grain:** confirmed as one depot.
- **Columns and observed types:** `depot_id` text; `city` text; `region_code` text; `dock_capacity` integer; `opened_on` date text.
- **Candidate primary key:** `depot_id`, unique for 8 rows.
- **Foreign keys:** none.
- **Timestamp:** `opened_on`, covering 2021-06-01 to 2023-06-01.
- **Duplicate/unusual key behaviour:** none observed.

#### `drivers.csv`

- **Row grain:** one driver.
- **Columns and observed types:** `driver_id` text; `home_depot_id` text; `joined_on` date text; `training_band` text; `contract_type` text.
- **Candidate primary key:** `driver_id`, unique for 280 rows.
- **Foreign keys:** `home_depot_id` → `depots.depot_id`.
- **Timestamp:** `joined_on`, covering 2017-01-06 to 2024-08-27.
- **Duplicate/unusual key behaviour:** none observed. Multiple runs can reference the same recurring driver.

#### `vehicles.csv`

- **Row grain:** one vehicle.
- **Columns and observed types:** `vehicle_id` text; `home_depot_id` text; `vehicle_type` text; `commissioned_on` date text; `rated_capacity_kg` integer; `fuel_type` text.
- **Candidate primary key:** `vehicle_id`, unique for 200 rows.
- **Foreign keys:** `home_depot_id` → `depots.depot_id`.
- **Timestamp:** `commissioned_on`, covering 2017-01-14 to 2024-08-06.
- **Duplicate/unusual key behaviour:** none observed. Multiple runs can reference the same recurring vehicle.

#### `zones.csv`

- **Row grain:** one delivery zone.
- **Columns and observed types:** `zone_id` text; `depot_id` text; `zone_name` text; `zone_type` text; `typical_access_score` decimal; `avg_road_distance_km` decimal.
- **Candidate primary key:** `zone_id`, unique for 40 rows.
- **Foreign key:** `depot_id` → `depots.depot_id`.
- **Timestamp:** none.
- **Duplicate/unusual key behaviour:** none observed.

### 3.2 Dispatch and commitment tables

#### `dispatch_runs.csv`

- **Row grain:** one dispatch run/route.
- **Columns and observed types:** `route_id` text; `depot_id` text; `driver_id` text; `vehicle_id` text; `plan_created_at` datetime text; `loading_started_at` datetime text; `planned_departure_at` datetime text; `actual_departure_at` datetime text; `planned_stops` integer; `planned_distance_km` decimal; `planned_duration_minutes` decimal; `routing_strategy` text.
- **Candidate primary key:** `route_id`, unique for 4,200 rows.
- **Foreign keys:** `depot_id`, `driver_id`, `vehicle_id`.
- **Timestamps:** plan creation, loading start, planned departure and actual departure.
- **Coverage:** plan creation 2025-01-02 through 2026-06-16; actual departure 2025-01-03 07:50 through 2026-06-16 11:29.
- **Duplicate/unusual key behaviour:** no duplicate routes. Recurring depot, driver and vehicle identifiers are expected.

#### `dispatch_stops.csv`

- **Row grain:** one planned stop on one dispatch manifest.
- **Columns and observed types:** `stop_id` text; `route_id` text; `consignment_id` text; `planned_stop_number` integer; `planned_arrival_at` datetime text; `planned_service_minutes` decimal; `building_access_type` text; `geo_quality_score` decimal; `delivery_instructions` text.
- **Candidate primary keys:** `stop_id`, unique for 46,628 rows. The `(route_id, consignment_id)` combination is also unique in the observed file.
- **Foreign keys:** `route_id` → `dispatch_runs.route_id`; `consignment_id` → `consignments.consignment_id`.
- **Timestamp:** `planned_arrival_at`, covering 2025-01-03 08:03 to 2026-06-16 14:02.
- **Missingness:** `building_access_type` is null in 1,170 rows.
- **Duplicate/unusual key behaviour:** no duplicate stop IDs or consignment assignments.

#### `consignments.csv`

- **Row grain:** one shipment/commitment record.
- **Columns and observed types:** `consignment_id` text; `booking_at` datetime text; `route_id` text; `recipient_zone_id` text; `service_tier` text; `promise_deadline_at` datetime text; `recipient_type` text; `contact_verified_at` datetime text.
- **Candidate primary key:** `consignment_id`, unique for 46,628 rows.
- **Foreign keys:** `route_id` → `dispatch_runs.route_id`; `recipient_zone_id` → `zones.zone_id`.
- **Timestamps:** booking, promise deadline and contact verification.
- **Coverage:** booking 2024-12-31 through 2026-06-16; promise deadline 2025-01-03 through 2026-06-16.
- **Missingness:** `contact_verified_at` is null in 5,600 rows.
- **Duplicate/unusual key behaviour:** no duplicate consignment IDs. Each route has about 11 consignments, although route stop counts range from 4 to 20.

### 3.3 Parcel and physical handling tables

#### `parcels.csv`

- **Row grain:** one physical parcel.
- **Columns and observed types:** `parcel_id` text; `consignment_id` text; `category` text; `weight_kg` decimal; `volume_litres` decimal; `fragile_flag` integer/binary; `declared_value_inr` integer.
- **Candidate primary key:** `parcel_id`, unique for 66,276 rows.
- **Foreign key:** `consignment_id` → `consignments.consignment_id`.
- **Timestamp:** none in this table.
- **Missingness:** `weight_kg` is null in 883 rows.
- **Duplicate/unusual key behaviour:** no duplicate parcel IDs. Parcels have one-to-many multiplicity for consignments: 1 to 4 parcels per consignment, median 1.

#### `scan_events.csv`

- **Row grain:** one recorded parcel scan event, subject to explicit ingestion duplication.
- **Columns and observed types:** `scan_id` text; `parcel_id` text; `scan_at` datetime text; `scan_type` text; `scanner_location` text.
- **Candidate primary key:** `scan_id` is intended to identify an event but is not unique: 331,380 distinct IDs and 1,325 duplicate key rows.
- **Foreign key:** `parcel_id` → `parcels.parcel_id`.
- **Timestamp:** `scan_at`, covering 2024-12-31 13:52 to 2026-06-17 19:15.
- **Duplicate/unusual key behaviour:** 1,325 exact duplicate rows. There are 332,705 rows for 331,380 distinct scan IDs, so scan deduplication is required before counting events.
- **Temporal mix:** 266,176 scans occur on or before the corresponding route departure; 66,529 occur after departure.

### 3.4 Outcomes and later operational events

#### `delivery_attempts.csv`

- **Row grain:** one delivery attempt.
- **Columns and observed types:** `attempt_id` text; `consignment_id` text; `attempt_number` integer 1 or 2; `attempt_at` datetime text; `attempt_status` text; `failure_reason` text.
- **Candidate primary key:** `attempt_id`, unique for 48,379 rows.
- **Foreign key:** `consignment_id` → `consignments.consignment_id`.
- **Timestamp:** `attempt_at`, covering 2025-01-03 07:59 to 2026-06-17 19:15.
- **Missingness:** `failure_reason` is null for 46,119 successful or not-failing rows.
- **Duplicate/unusual key behaviour:** no duplicate attempt IDs. 46,628 consignment IDs occur at least once, and 1,751 extra rows represent repeated attempts.
- **Availability:** all attempt timestamps observed are later than the corresponding recorded dispatch departure and therefore cannot be dispatch-time features.

#### `delivery_outcomes.csv`

- **Row grain:** one final lifecycle outcome for one commitment.
- **Columns and observed types:** `consignment_id` text; `final_status` text; `delivered_at` datetime text; `case_closed_at` datetime text; `proof_quality_flag` decimal/binary.
- **Candidate primary key:** `consignment_id`, unique for 46,628 rows.
- **Foreign key:** `consignment_id` → `consignments.consignment_id`.
- **Timestamps:** successful delivery time and case closure time.
- **Coverage:** delivered timestamps 2025-01-03 07:59 to 2026-06-17 19:15; case closure 2025-01-03 11:23 to 2026-06-18 05:48.
- **Outcome categories:** 46,119 `DELIVERED`, 158 `UNDELIVERABLE`, 351 `RETURNED_TO_HUB`.
- **Missingness:** `delivered_at` and `proof_quality_flag` are both null for 509 rows, corresponding to the non-delivered outcomes.
- **Duplicate/unusual key behaviour:** exactly one outcome row for every consignment.

#### `route_incidents.csv`

- **Row grain:** one route disruption event.
- **Columns and observed types:** `incident_id` text; `route_id` text; `occurred_at` datetime text; `incident_type` text; `resolution_minutes` integer.
- **Candidate primary key:** `incident_id`, unique for 434 rows.
- **Foreign key:** `route_id` → `dispatch_runs.route_id`.
- **Timestamp:** `occurred_at`, covering 2025-01-03 12:53 to 2026-06-16 10:38.
- **Duplicate/unusual key behaviour:** each of the 434 observed incident IDs has a distinct route ID.
- **Availability:** no observed incident occurs before dispatch; all 434 are post-departure and are not valid dispatch features.

### 3.5 Forecast and maintenance events

#### `forecast_updates.csv`

- **Row grain:** one forecast update for a route.
- **Columns and observed types:** `forecast_id` text; `route_id` text; `forecast_issued_at` datetime text; `forecast_rain_mm` decimal; `forecast_traffic_index` decimal; `forecast_wind_kph` decimal; `forecast_visibility_km` decimal.
- **Candidate primary key:** `forecast_id`, unique for 5,116 rows.
- **Foreign key:** `route_id` → `dispatch_runs.route_id`.
- **Timestamp:** `forecast_issued_at`, covering 2025-01-03 01:41 to 2026-06-16 11:47.
- **Duplicate/unusual key behaviour:** 4200 routes have at least one update; 916 rows are revisions after the first update. Counts by route range from 1 to 2 updates.
- **Availability:** 4,200 route-update rows are issued on or before the corresponding actual departure. The remaining 916 rows are revisions issued after departure and must be filtered by `forecast_issued_at <= actual_departure_at`.

#### `maintenance_events.csv`

- **Row grain:** one completed maintenance job.
- **Columns and observed types:** `maintenance_id` text; `vehicle_id` text; `service_completed_at` datetime text; `maintenance_type` text; `workshop_cost_inr` integer.
- **Candidate primary key:** `maintenance_id`, unique for 1,333 rows.
- **Foreign key:** `vehicle_id` → `vehicles.vehicle_id`.
- **Timestamp:** `service_completed_at`, covering 2024-09-27 18:00 to 2026-08-01 18:00.
- **Duplicate/unusual key behaviour:** no duplicate maintenance IDs; several jobs can belong to one vehicle.
- **Availability:** maintenance is point-in-time data. A completed service can become usable only if it is known by the scored dispatch timestamp; the implementation rule for an equal timestamp remains to be established. Some maintenance rows are still later than a vehicle's next dispatch.

## 4. Entity relationship overview

```text
depots 1 ─── many dispatch_runs
  1 ─── many drivers
  1 ─── many vehicles
  1 ─── many zones

drivers 1 ─── many dispatch_runs
vehicles 1 ─── many dispatch_runs

dispatch_runs 1 ─── many dispatch_stops
dispatch_runs 1 ─── many consignments
dispatch_runs 1 ─── many forecast_updates
dispatch_runs 1 ─── 0..many route_incidents

zones 1 ─── many consignments

consignments 1 ─── 1 dispatch_stop
consignments 1 ─── 1 delivery_outcome
consignments 1 ─── many parcels
consignments 1 ─── 1..many delivery_attempts

parcels 1 ─── many scan_events
vehicles 1 ─── many maintenance_events
```

### Relationship classification

| Parent | Child | Confirmed link | Cardinality observed/documented |
|---|---|---|---|
| Depot | Dispatch run | `depot_id` | 1-to-many |
| Depot | Driver | `depot_id` = `home_depot_id` | 1-to-many |
| Depot | Vehicle | `depot_id` = `home_depot_id` | 1-to-many |
| Depot | Zone | `depot_id` | 1-to-many |
| Dispatch run | Dispatch stop | `route_id` | 1-to-many |
| Dispatch run | Consignment | `route_id` | 1-to-many |
| Dispatch run | Forecast update | `route_id` | 1-to-many |
| Dispatch run | Route incident | `route_id` | 1-to-many in schema; 434 incident routes observed |
| Zone | Consignment | `zone_id` = `recipient_zone_id` | 1-to-many |
| Consignment | Stop | `consignment_id` | 1-to-1 in observed files |
| Consignment | Delivery outcome | `consignment_id` | 1-to-1 in observed files |
| Consignment | Parcel | `consignment_id` | 1-to-many |
| Consignment | Delivery attempt | `consignment_id` | 1-to-many |
| Parcel | Scan event | `parcel_id` | 1-to-many |
| Vehicle | Maintenance event | `vehicle_id` | 1-to-many |
| Driver | Dispatch run | `driver_id` | 1-to-many |
| Vehicle | Dispatch run | `vehicle_id` | 1-to-many |

## 5. Important timestamp fields

### Timestamp semantics

| Field | Table | Type of time | Dispatch availability |
|---|---|---|---|
| `booking_at` | `consignments` | Booking/creation | Pre-dispatch |
| `plan_created_at` | `dispatch_runs` | Route plan creation | Pre-dispatch |
| `loading_started_at` | `dispatch_runs` | Operational loading start | Pre-departure, but not yet final at exact departure |
| `planned_departure_at` | `dispatch_runs` | Schedule | Pre-departure |
| `actual_departure_at` | `dispatch_runs` | Recorded cutoff/event | Prediction cutoff |
| `planned_arrival_at` | `dispatch_stops` | Planned stop arrival | Pre-dispatch |
| `promise_deadline_at` | `consignments` | Customer commitment deadline | Pre-dispatch |
| `contact_verified_at` | `consignments` | When contact was verified | Eligible if known by the cutoff; the equal-timestamp boundary remains to be established |
| `forecast_issued_at` | `forecast_updates` | Forecast availability | Only revisions known by departure; the equal-timestamp boundary remains to be established |
| `service_completed_at` | `maintenance_events` | Maintenance completion/availability | Only completions known by departure; the equal-timestamp boundary remains to be established |
| `scan_at` | `scan_events` | Scan event time | Mixed: early scans can be pre-dispatch; later scans are post-dispatch |
| `occurred_at` | `route_incidents` | Incident occurrence | Post-departure in observed data |
| `attempt_at` | `delivery_attempts` | Attempt occurrence | Post-departure |
| `delivered_at` | `delivery_outcomes` | Successful delivery resolution | Post-departure/future outcome |
| `case_closed_at` | `delivery_outcomes` | Outcome availability/recording | Post-departure/future outcome |

### Pre-dispatch sources

**Confirmed fact:** dispatch-run planning fields, consignments, stops, route vehicles/drivers, zones and depots describe static or planned information. They can become candidate features when their values are available at departure.

**Confirmed fact:** forecast revisions and maintenance completions are event-timestamp dependent. Their availability must be determined with an explicit temporal filter relative to `actual_departure_at`, including a documented rule for equal timestamps.

**Confirmed fact:** `dispatch_runs.depot_id` identifies the depot associated with that actual dispatch run. `drivers.home_depot_id` and `vehicles.home_depot_id` are home-depot reference attributes. They must not automatically be substituted for the run's dispatch depot.

**Reasonable inference:** pre-departure parcel and stop scans can describe loading or sorting history, but their availability must be checked individually against the run cutoff; not every `scan_events` row is safe.

**Confirmed fact:** the assignment fixes prediction at the recorded departure event, `dispatch_runs.actual_departure_at`. The exact implementation boundary for features remains to be established, including whether an event timestamp equal to `actual_departure_at` is available at the instant of prediction.

### Post-dispatch sources

**Confirmed fact:** route incidents, delivery attempts and delivery outcomes are post-departure evidence. They cannot be features for predicting the first dispatch risk.

**Confirmed fact:** scan events include post-dispatch states such as delivered and return scans. Although `scan_at` can precede a departure for a few stops or parcels, only the pre-cutoff subset should be considered for dispatch-time features.

**Confirmed fact:** an outcome, delivery attempt or route incident for the same delivery or route that is being scored must not be used as a feature, because it occurs after or at the unresolved delivery process. A previously resolved outcome or historical attempt/incident may potentially be used to construct a feature for a later dispatch only if it is resolved and available before that later dispatch's `actual_departure_at`. Thus, the temporal restriction depends on the scored dispatch, not on the source table alone.

**Important:** occurrence time and availability time are not assumed to be interchangeable. Outcome maturity and data-recording delay, if present, must be handled using the relevant outcome timestamp and a chronological cutoff.

## 6. Join cardinality and row-multiplication risks

### High-risk joins

1. **Consignments × parcels:** each consignment may have 1 to 4 parcel rows. Joining raw parcels to consignments produces 66,276 parcel rows if all parcels match. Parcel measures must be aggregated before joining to a consignment-level table.
2. **Consignments × delivery attempts:** 48,379 attempts correspond to 46,628 consignments. Raw joins can duplicate consignment labels and cannot represent one commitment as one feature row without aggregation.
3. **Dispatch runs × dispatch stops:** 46,628 stops across 4,200 runs. Route-level measures must be aggregated or joined carefully to stop/consignment grain.
4. **Dispatch runs × forecast updates:** 1 to 2 updates per route. Multiple revisions require filtering and an explicit latest-as-of rule rather than a raw merge.
5. **Parcels × scan events:** 332,705 raw scan rows across 66,276 parcels, with 1,325 exact duplicate rows. They must be deduplicated and aggregated.
6. **Vehicles × maintenance events:** maintenance is repeated per vehicle. Raw joining can duplicate all run-level vehicle attributes unless maintenance is filtered and aggregated.
7. **Dispatch runs × route incidents:** incidents are later operational events. If used only for post hoc journey analysis, there is no dispatch-time join without aggregation and temporal filtering.
8. **Multiple child joins combined at once:** joining parcels, scans, attempts and outcomes without an intermediate grain can create an unnecessary Cartesian product. Each child should be collapsed to the chosen base grain before merging.

### Safe aggregation anchors

- Route grain: aggregate stops, forecasts and incidents to `route_id`.
- Consignment grain: aggregate parcels, attempts and scans through parcel/consignment paths to `consignment_id`.
- Parcel grain: deduplicate and aggregate `scan_events` by `parcel_id`, then optionally roll up to consignment.
- Vehicle grain: filter maintenance at the dispatch cutoff and aggregate it before joining to runs or consignments.

## 7. Schema/documentation discrepancies

No unresolved foreign-key orphan values were found in the relationships tested.

| Item | Observed fact | Documentation status |
|---|---|---|
| Row counts | All 14 row counts match the README inventory. | Consistent |
| Foreign-key links | All sampled relationship paths have 0 unmatched parent values for the checked joins. | Consistent with `RELATIONSHIPS.md` |
| Consignment-to-outcome | 46,628 unique outcomes cover 46,628 unique consignments exactly. | Consistent with the dictionary and relationship guide |
| Stop-to-consignment | 46,628 unique stop records match 46,628 unique consignments. | Consistent |
| Parcel-to-consignment | 66,276 parcels cover 46,628 consignments, with 1–4 parcels per consignment. | Consistent; many-to-one side requires aggregation |
| Scan duplication | `scan_id` has 1,325 duplicate key rows and 1,325 exact duplicate rows. | Disclosed in README and assignment; dictionary identifies the ingestion-duplicate risk |
| Forecast revisions | 1 to 2 forecast rows per route; 916 rows issued after route departure. | Consistent with the relationship guide and as-of guidance |
| Maintenance timing | Maintenance can occur before or after individual dispatches. | Consistent with assignment timing rule |
| Outcome status | `DELIVERED`, `UNDELIVERABLE`, `RETURNED_TO_HUB`; 509 outcomes have no delivered timestamp. | Consistent with dictionary meanings; unresolved as target semantics |
| Source timestamps | Maintenance and some planning/scan files extend outside the README's main January 2025–June 2026 dispatch window. | README explicitly says this is the main dispatch history, not necessarily all support-table coverage |
| Route incidents | Observed route IDs are unique across the 434 incident rows. | Not contradictory; relationship guide describes the valid foreign key, not a required incidence frequency |

There is no confirmed schema contradiction in the files inspected. The main discrepancies are conceptual rather than structural: source availability labels are broad in `DATA_DICTIONARY.csv`, and exact prediction-grain and target rules must be inferred under the assignment.

## 8. Unresolved questions for the next phase

1. **Prediction grain**
   - Is one row per consignment/commitment, one per parcel, one per dispatch stop or one per route?
   - **Unresolved:** no grain is supplied and raw source grain is not automatically the operational prediction grain.
   - A reasonable candidate for ranking a customer commitment is consignment grain, but this has not been decided.
   - **Next-phase requirement:** compare at least two plausible prediction-output designs.
   - Each design must include 4–5 illustrative prediction rows and explain how the operations team would use that output.

2. **Feature-availability boundary**
   - **Confirmed fact:** the prediction event is fixed as `dispatch_runs.actual_departure_at`.
   - **Unresolved:** the implementation convention for the exact feature-availability boundary, including whether events with timestamps equal to `actual_departure_at` are considered available.
   - The rule must be explicit and consistently applied to forecasts, maintenance completions, scans and other time-dependent sources.

3. **Missed-delivery commitment**
   - **Unresolved:** whether missed means delivered after `promise_deadline_at`, resolved late/failed, unresolved at a maturity window, or a combination.
   - The meaning of `UNDELIVERABLE` and `RETURNED_TO_HUB` in relation to the promise is not settled.

4. **Unresolved/incomplete deliveries**
   - **Unresolved:** exclude, label as missed, label as unresolved, or evaluate only commitments mature by a cutoff.
   - The 509 non-delivered outcomes and 509 null delivery/proof values require a documented policy.

5. **Historical and static features**
   - **Unresolved:** which historical driver, vehicle, zone or depot performance summaries are available before each scored departure.
   - **Confirmed fact:** the outcome for the same delivery being scored is not a permitted feature.
   - A previously resolved outcome may be used for a later dispatch only if it was resolved and available before that later dispatch's `actual_departure_at`.
   - The same distinction applies to historical delivery attempts and route incidents: same-scoring-record evidence is leakage, while older records may be potential features only after their resolution/occurrence is known and available before the cutoff.

6. **As-of forecast and maintenance rules**
   - **Unresolved:** latest revision versus selected revision, and whether missing forecast or maintenance history means unavailable or no event.
   - Forecast revisions after departure must be excluded.

7. **Pre-dispatch scans**
   - **Unresolved:** which scan types are known before loading versus by actual departure.
   - A scan can be pre-departure but still not yet available to the controller at the exact cutoff.

8. **Chronological validation**
   - **Unresolved:** the split unit and gap/embargo between training and validation.
   - Random splits could mix related consignments, stops and outcomes from the same dispatch and leak temporal information.

9. **Intervention capacity**
   - **Unresolved:** how to rank and allocate 15 interventions per day across multiple commitments and how tied probabilities should be handled.
   - Precision/recall trade-offs should reflect service tier, depot and operational cost.

10. **Target maturity**
    - **Unresolved:** how long after promise deadline or departure a final outcome must exist to count in the study population.
    - This affects the final weeks of the observation period and avoids immature labels.

## 9. Brief summary

The most important findings are:

- There are 14 relational CSVs; all documented row counts match and all checked foreign keys resolve.
- `consignments` is a strong operational commitment candidate because every consignment has a stop and exactly one outcome, but the final prediction grain is still unresolved.
- Raw child tables can multiply rows. Parcels, attempts, scans, stops, forecasts and maintenance require deduplication or pre-aggregation.
- `actual_departure_at` is the confirmed prediction cutoff. Plan, booking, stop, static master, eligible forecast and completed maintenance data are the main pre-dispatch sources.
- Delivery attempts, incidents and outcome tables are confirmed post-departure evidence. Scans and forecasts contain mixed timing and must be filtered by availability.
- The scan table has deliberate duplicate scan IDs/rows, and forecast and maintenance events require explicit as-of rules.

The next investigation should be to trace one uncomplicated delivery and one exception, then define and defend the prediction grain and missed-commitment target using those timelines. This should precede all feature engineering or modelling.
At that stage, the prediction-grain selection must compare at least two plausible output designs, each with 4–5 illustrative rows and a clear explanation of how the operations team would consume it.
