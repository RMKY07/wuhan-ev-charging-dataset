# Wuhan EV Charging Dataset

This repository releases a compact research dataset for electric vehicle charging infrastructure analysis in Wuchang District, Wuhan, China. It is the dataset-only release derived from the study:

*A Bi-Level Optimization Framework for Electric Vehicle Charging Station Placement: Integrating Bayesian Optimization with Deep Reinforcement Learning Behavioral Simulation*

This release intentionally includes only four processed CSV files and minimal documentation. It does not include the SUMO simulation code, reinforcement learning code, intermediate crawled text files, or internal processing scripts.

## Dataset Summary

Study area: Wuchang District, Wuhan, China

| File | Rows | Columns | Description |
| --- | ---: | ---: | --- |
| `data/wuhan_pile.csv` | 95 | 6 | Static charging-station index with station names, brands, addresses, and coordinates |
| `data/wuhan_poi.csv` | 959 | 7 | Points of interest with land-use labels, category names, and coordinates |
| `data/wuhan_pile_raw.csv` | 17,385 | 17 | Charging-station occupancy and pricing snapshots for 95 stations on `2025-04-10` |
| `data/wuhan_community.csv` | 140 | 5 | Residential communities with coordinates and population counts |

Approximate file sizes:

| File | Size |
| --- | ---: |
| `data/wuhan_pile.csv` | 8 KB |
| `data/wuhan_poi.csv` | 116 KB |
| `data/wuhan_pile_raw.csv` | 1.9 MB |
| `data/wuhan_community.csv` | 8 KB |

## Contents

### `data/wuhan_pile.csv`

Static metadata for 95 public charging stations. Fields include:

- `ID`: station identifier
- `STATION_NAME`: station name
- `STATION_ADDRESS`: station address, when available
- `STATION_BRAND`: station brand label
- `X`, `Y`: longitude and latitude

### `data/wuhan_poi.csv`

Point-of-interest data used to represent urban functional destinations in the study area. Fields include:

- `ID`: POI identifier
- `NAME`: POI name
- `LAND_USE_TYPE`: one-letter land-use code
- `CORE_POI_CATEGORY`: category label
- `ADRESS`: source field name preserved as-is
- `X`, `Y`: longitude and latitude

Observed `LAND_USE_TYPE` codes in this release are `A`, `B`, `G`, `M`, and `R`.

### `data/wuhan_pile_raw.csv`

Time-series charging-station observations collected on `2025-04-10`, from `00:00:18` to `23:58:24`. The file contains 17,385 records covering the same 95 stations indexed in `wuhan_pile.csv`.

Fields include:

- `STATION_ID`: foreign key to `wuhan_pile.csv -> ID`
- time fields: `DATE`, `TIME`
- source-side station text labels: `STATION_NAME`, `STATION_BRAND`
- operational fields: `PRICE_PER_KWH`, charger counts, occupied counts, parking discount, location type, occupancy fee

This file is the main dynamic dataset for occupancy modeling and station utilization analysis.

### `data/wuhan_community.csv`

Residential community centroids and population counts for the study area. Fields include:

- `ID`: community identifier
- `NAME`: community name
- `X`, `Y`: longitude and latitude
- `POPULATION`: population count

## Recommended Join Logic

- Join `wuhan_pile_raw.csv` to `wuhan_pile.csv` using `STATION_ID` and `ID`.
- Prefer station IDs over station names for joins. Text labels vary slightly across files and reflect source-side display conventions.
- Use `X` as longitude and `Y` as latitude.

## Provenance

The dataset accompanies the charging-station placement study described above. The four released CSV files correspond to the core tabular inputs used in the paper:

- Charging station metadata and occupancy snapshots from public charging service platforms in 2025
- POI data from 2024 urban mapping and planning sources
- Community population and spatial distribution compiled from 2020 demographic and civil-affairs sources

According to the accompanying manuscript, coordinates are stored in WGS84.

## Notes and Limitations

- This repository releases processed CSV files only.
- The `ADRESS` column name in `wuhan_poi.csv` is preserved from the original file.
- Some `STATION_ADDRESS` values are blank.
- `DISTANCE` in `wuhan_pile_raw.csv` is preserved from the source platform output; the reference point is not explicitly encoded in the CSV itself.
- `STATION_BRAND` in `wuhan_pile_raw.csv` should be treated as a source-side label and may not exactly match the brand naming in `wuhan_pile.csv`.
- The repository contains no personal trip records or personally identifiable information.

## Repository Layout

```text
wuhan-ev-charging-dataset/
├── data/
│   ├── wuhan_community.csv
│   ├── wuhan_pile.csv
│   ├── wuhan_pile_raw.csv
│   └── wuhan_poi.csv
├── docs/
│   └── data_dictionary.md
├── CITATION.cff
├── LICENSE
├── README.md
└── SHA256SUMS
```

## License

This dataset is released under the Creative Commons Attribution 4.0 International License (`CC BY 4.0`). See `LICENSE` for the repository notice and the official license URL.

## Citation

If you use this dataset, cite the repository metadata in `CITATION.cff` and cite the associated paper when relevant.
