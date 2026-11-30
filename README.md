# BMTC Bus Network Analytics: Urban Mobility Capstone

**Ward-level bus coverage assessment and preliminary feeder-route planning for Bengaluru**

Python | Pandas | GeoPandas | GTFS | Google Colab | Power BI | DAX

---

## In 30 seconds

- **Question:** How well do mapped BMTC bus stops and routes cover Bengaluru's wards, and which wards look underserved?
- **Method:** Joined unofficial BMTC GTFS data with Bengaluru ward boundaries, calculated three ward-level coverage indicators, and ranked wards with a percentile-threshold gap score tested under two weighting scenarios.
- **Result:** Two wards, **Old Guddadahalli (Ward 51)** and **Rayapuram (Ward 53)**, stood out as candidates for further study. Both have no mapped stops or routes inside their boundaries in this dataset, so I drafted conceptual feeder routes connecting them to nearby existing stops.
- **Deliverable:** A five-page interactive Power BI dashboard.

> This project measures **mapped network coverage**, not passenger ridership, demand or service reliability. It uses an **unofficial** GTFS source, and the feeder routes are **conceptual proposals**, not official BMTC plans.

## Dashboard preview

<!-- Replace each image path below with your own screenshot exported from Power BI (for example into a docs/images folder). -->

| Executive Overview | Ward Coverage Analysis |
| --- | --- |
| ![Executive Overview](docs/images/01_executive_overview.png) | ![Ward Coverage Analysis](docs/images/02_ward_coverage.png) |

| Underserved Ward Analysis | Feeder Route Proposals |
| --- | --- |
| ![Underserved Ward Analysis](docs/images/03_underserved_wards.png) | ![Feeder Route Proposals](docs/images/04_feeder_routes.png) |

![Findings and Recommendations](docs/images/05_findings.png)

## Key numbers

<!-- Fill these in from your notebook outputs (network_kpi_summary.csv, ward_priority_distribution.csv), then delete this comment. -->

| Metric | Value |
| --- | --- |
| Wards analysed | TODO |
| Mapped bus stops | TODO |
| Routes | TODO |
| High-priority wards | TODO |
| Moderate-priority wards | TODO |

## Background

BMTC operates Bengaluru's public bus network. Lists of stops and routes make it hard to see how coverage is spread across the city, so this project asks a simpler question: for each ward, how many stops does it have, how many routes serve it, and how far is the nearest stop? Wards that score poorly on these measures become candidates for deeper investigation and for feeder-route ideas.

## Objectives

1. Collect and inspect BMTC GTFS data and Bengaluru ward-boundary data.
2. Clean and validate both datasets.
3. Analyse stops, routes and trips.
4. Map bus stops to ward boundaries with spatial joins.
5. Calculate ward-level coverage indicators.
6. Identify potentially underserved wards with a transparent gap assessment.
7. Draft preliminary feeder-route proposals for the highest-priority candidates.
8. Present everything in an interactive Power BI dashboard.

## Data sources

| Data | Source | Notes |
| --- | --- | --- |
| BMTC GTFS (stops, routes, trips, stop times) | [github.com/ponraghuram/bmtc](https://github.com/ponraghuram/bmtc) | **Unofficial** repository; may be incomplete or outdated |
| Bengaluru ward boundaries | [Bharat Atlas](https://bharatlas.com/view/wards_bengaluru_gba) | Lists 369 GBA wards for 2025; TODO: state the boundary vintage and original CRS from your source files |

Raw files are kept untouched in `data/raw`; everything derived from them is written to `data/processed` and `outputs`.

## Approach

### 1. Data inspection and cleaning
- Inspected every GTFS table (`stops`, `routes`, `trips`, `stop_times`) for structure, data types, missing values and identifiers.
- Validated that stop, route and trip IDs link correctly across tables, checked for duplicates, verified coordinate ranges and dates, and inspected ward geometries.
- Exported cleaned datasets plus quality reports.

### 2. Network analysis
- Analysed routes, trips and stops and the stop-to-route relationships.
- Produced network KPIs and a route-stop summary.

### 3. Spatial analysis and ward-level coverage
- Assigned each mapped stop to a ward with a spatial join (stops that matched no ward are saved separately).
- Calculated, for every ward: number of stops, ward area, **stops per square kilometre**, **routes serving the ward**, and **nearest-stop distance**.
- Ward area and density are calculated in a projected, metric coordinate system. TODO: state the EPSG code you used (for Bengaluru, UTM zone 43N is EPSG:32643; verify against your notebook).

### 4. Gap assessment

Three indicators, each pointing to a different concern:

| Indicator | A weak value suggests |
| --- | --- |
| Stop density (stops per sq km) | Possible **coverage** concern |
| Routes serving the ward | Possible **connectivity** concern |
| Nearest-stop distance | Possible **accessibility** concern |

- **Thresholds:** percentile-based. The lower quartile for stop density and routes, and the upper quartile for nearest-stop distance, mark a ward's indicator as weak.
- **Gap score:** the weak-indicator flags are combined into a single score per ward.
- **Sensitivity analysis:** the ranking was checked under two alternative weighting scenarios.

| Indicator | Scenario 1 | Scenario 2 |
| --- | --- | --- |
| Stop density | 50% | 25% |
| Routes serving ward | 25% | 50% |
| Nearest-stop distance | 25% | 25% |

- **Priority classes:**

| Priority | Rule |
| --- | --- |
| High | Gap score of at least 0.75 and at least two weak indicators |
| Moderate | Gap score of at least 0.50 and at least one weak indicator |
| Lower | Remaining eligible wards |
| Insufficient data | Invalid or unavailable metrics |

These thresholds and weights are **exploratory and project-defined**. They are not official BMTC standards.

### 5. Feeder-route planning
- Selected high-priority wards for further investigation: **Old Guddadahalli (Ward 51)**, ranked 1st, and **Rayapuram (Ward 53)**, ranked 12th in the gap assessment. Neither contains a mapped stop or route within its boundary in this dataset.
- Examined nearby existing stops and checked route connectivity through the `stop_times` and `trips` tables.
- Chose terminal and intermediate stops, calculated approximate distances with the **Haversine formula**, and built preliminary stop sequences with straight-line route geometry.

### 6. Power BI dashboard

| Page | What it shows |
| --- | --- |
| Executive Overview | Headline totals, high-priority wards, average stop density, priority distribution, top 10 stop-density wards |
| Ward Coverage Analysis | Stops, routes, density and nearest-stop distance per ward, with a ward slicer |
| Underserved Ward Analysis | Priority distribution, gap-score ranking, gap indicators, priority slicer |
| Feeder Route Proposals | Proposed routes, distances, stop sequences and links to the existing network |
| Findings and Recommendations | Main findings, candidate wards, recommendations and limitations |

Validation: I checked visuals, relationships and aggregations, verified Top N filters, tested slicers and compared dashboard values with the exported CSV outputs.

## Repository structure

<!-- Adjust the paths below to match your repository exactly. -->

```text
capstone/
├── data/
│   ├── raw/             # original GTFS and ward-boundary files, unchanged
│   └── processed/       # cleaned datasets
├── notebooks/
│   ├── Day26_BMTC_Data_Inspection.ipynb
│   ├── Day27_BMTC_Network_and_Spatial_Analysis.ipynb
│   ├── Day28_BMTC_Gap_Assessment.ipynb
│   └── Day29_BMTC_Feeder_Route_Planning.ipynb
├── outputs/             # CSV and GeoJSON results (see below)
├── dashboard/
│   └── BMTC_Bus_Network_Analytics.pbix
└── README.md
```

### Main output files

| Stage | Files |
| --- | --- |
| Network and spatial | `network_kpi_summary.csv`, `route_stop_summary.csv`, `ward_level_bus_coverage.csv`, `ward_bus_coverage.geojson`, `unmatched_bus_stops.csv` |
| Gap assessment | `complete_ward_gap_assessment.csv`, `high_priority_underserved_ward_candidates.csv`, `moderate_priority_ward_candidates.csv`, `bengaluru_ward_coverage_priority.geojson`, `ward_priority_distribution.csv`, `gap_assessment_methodology.csv` |
| Feeder routes | `proposed_feeder_routes.csv`, `proposed_feeder_stop_sequence.csv`, `proposed_route_distance_summary.csv`, `proposed_feeder_routes.geojson`, `existing_network_connections.csv`, `selected_feeder_terminal_stops.csv`, `nearby_stop_connectivity_summary.csv` |

## How to run

1. Clone the repository and open the notebooks in Google Colab (or locally with Python 3).
2. Install the dependencies: `pandas`, `geopandas` and their requirements.
3. Place the raw GTFS files and the ward-boundary file in `data/raw`.
4. Run the notebooks in order: inspection, network and spatial analysis, gap assessment, then feeder-route planning.
5. Open `dashboard/BMTC_Bus_Network_Analytics.pbix` in Power BI Desktop to explore the results.

## Limitations

- The GTFS source is **unofficial** and may be incomplete, so a ward with no mapped stops may reflect missing data rather than missing service.
- GTFS schedules do not represent actual **ridership** or demand.
- Stop density is only a **proxy** for accessibility.
- Nearest-stop distance is **straight-line**, not walking distance, and stops just outside a ward may still serve its residents.
- Feeder routes use straight-line geometry and were **not validated against the road network**.
- Gap thresholds and weights are exploratory; frequency, reliability, fleet availability and operating cost were **not** evaluated.

## Future work

- Replace the unofficial GTFS data with a verified official BMTC dataset.
- Add passenger boarding and alighting data to measure demand.
- Use road-network or walking distances instead of straight lines.
- Validate candidate wards and route ideas with field surveys and transport authorities.
- Study frequency, service reliability, fleet availability and operating cost before proposing real route changes.

## Tools

Python, Pandas, GeoPandas, Google Colab, Google Drive, GTFS, CSV, GeoJSON, Microsoft Power BI, DAX, Git and GitHub.

## Author

**Manoj H S**, BCA (Data Science), MVJ Degree College, Bengaluru. Completed as the capstone of my Data Analyst internship at QABash.

[GitHub](https://github.com/manuhatescoding) | [LinkedIn](https://linkedin.com/in/manoj-hs-)
