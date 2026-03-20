# Data Dictionary

This document describes the four released CSV files in the `Wuhan EV Charging Dataset`.

## `wuhan_pile.csv`

Static charging-station index.

| Column | Type | Description |
| --- | --- | --- |
| `ID` | integer | Unique station identifier |
| `STATION_NAME` | string | Charging-station name |
| `STATION_ADDRESS` | string | Station address as stored in the processed file; may be blank |
| `STATION_BRAND` | string | Station brand label in the static station index |
| `X` | float | Longitude |
| `Y` | float | Latitude |

## `wuhan_poi.csv`

Point-of-interest records for the study area.

| Column | Type | Description |
| --- | --- | --- |
| `ID` | integer | Unique POI identifier |
| `NAME` | string | POI name |
| `LAND_USE_TYPE` | string | One-letter land-use code observed in this release (`A`, `B`, `G`, `M`, `R`) |
| `CORE_POI_CATEGORY` | string | Category label from the source data |
| `ADRESS` | string | Address field name preserved exactly as in the source CSV |
| `X` | float | Longitude |
| `Y` | float | Latitude |

## `wuhan_pile_raw.csv`

Dynamic charging-station occupancy and pricing observations.

| Column | Type | Description |
| --- | --- | --- |
| `ENTRY_ID` | integer | Sequential record identifier |
| `DATE` | string | Observation date in `YYYYMMDD` format |
| `TIME` | string | Observation time in zero-padded `HHMMSS` format |
| `STATION_ID` | integer | Station identifier; join to `wuhan_pile.csv -> ID` |
| `STATION_NAME` | string | Station name from the source-side display output |
| `STATION_BRAND` | string | Source-side short label or brand-like display field |
| `DISTANCE` | integer | Distance value reported by the source platform, in meters |
| `PARKING_DISCOUNT` | string | Parking discount text, for example `2h`; may be blank |
| `LOCATION_TYPE` | string | Parking or station location type, such as `Aboveground` or `Underground` |
| `PRICE_PER_KWH` | float | Electricity price in CNY per kWh |
| `SUPER_OCCUPATION_COUNT` | integer | Number of occupied super-charging piles |
| `SUPER_TOTAL_COUNT` | integer | Total number of super-charging piles |
| `FAST_OCCUPATION_COUNT` | integer | Number of occupied fast-charging piles |
| `FAST_TOTAL_COUNT` | integer | Total number of fast-charging piles |
| `SLOW_OCCUPATION_COUNT` | integer | Number of occupied slow-charging piles |
| `SLOW_TOTAL_COUNT` | integer | Total number of slow-charging piles |
| `OCCUPANCY_FEE_PER_MIN` | float | Occupancy fee in CNY per minute |

## `wuhan_community.csv`

Residential community centroids and population counts.

| Column | Type | Description |
| --- | --- | --- |
| `ID` | integer | Unique community identifier |
| `NAME` | string | Community name |
| `X` | float | Longitude |
| `Y` | float | Latitude |
| `POPULATION` | integer | Population count |

## Cross-File Relationships

- `wuhan_pile_raw.csv -> STATION_ID` joins to `wuhan_pile.csv -> ID`
- `wuhan_community.csv` and `wuhan_poi.csv` are spatial reference tables
- Longitude and latitude are stored as `X` and `Y` across files

## Preservation Notes

- Original column names are preserved, including the `ADRESS` spelling in `wuhan_poi.csv`.
- Use station IDs rather than station text fields when joining charging-station tables.
