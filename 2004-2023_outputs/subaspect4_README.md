## 1. Script

**`clean_subaspect4.py`**

This script analyzes land-use changes between 2004 and 2023 and compares housing growth across different land-use categories from 2005 to 2025.

It includes reusable functions to clean and standardize land-use categories, remove duplicate parcels, match housing records using parcel IDs and spatial joins, and calculate net housing additions by category.

The analysis uses one housing growth period (2005–2025) and compares the same housing records under both land-use snapshots.

## 2. Input

All input files are stored in the `input/` directory.

- **`planning_landuse.*`** — 2004 San Francisco Land Use Shapefile, containing parcel IDs, land-use classifications, and geometries.
- **`land_use_2023.csv`** — 2023 San Francisco Land Use dataset, containing updated land-use classifications and parcel geometries.
- **`housing_production_located_recovered.csv`** — Housing Production records for 2005–2025, including net housing additions, parcel IDs, and geographic coordinates.

## 3. Output

The script generates three CSV files in the `output/` directory.

- **`landuse_comparison_2004_2023.csv`** — Compares parcel counts, category shares, and changes in land-use composition between 2004 and 2023.
- **`landuse_transitions_2004_2023.csv`** — A transition matrix showing how matched parcels' land-use classifications differ between 2004 and 2023.
- **`housing_growth_2005_2025_common_sample.csv`** — Summarizes net housing additions from 2005–2025 across land-use categories, using housing records successfully classified under both snapshots.

**Note:** The 2004 and 2023 datasets represent land-use snapshots, not separate housing growth periods. Housing growth is calculated from Housing Production records using `Net Units Completed`.