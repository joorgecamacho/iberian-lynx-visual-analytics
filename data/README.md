# Data catalog and provenance

This directory contains the raw source files and processed tables used across the five analysis notebooks and the web application.

## Directory layout

```text
data/
├── raw/
│   ├── gbif_lynx_pardinus.csv               1,840 rows × 17 cols (GBIF REST API)
│   ├── gbif_rabbit_spain.csv                Spanish Oryctolagus cuniculus records (GBIF)
│   ├── copernicus_dem_10km_elevations.csv   Copernicus DEM elevation (m) and slope (deg)
│   ├── corine/CLC2018_ES.gpkg               CORINE Land Cover 2018 GeoPackage
│   ├── natural_earth/                       1:10m boundaries, roads, and rivers shapefiles
│   └── pdfs/                                Official MITECO census reports (2023–2025)
└── processed/
    ├── gbif_clean.csv                       1,834 rows × 18 cols
    ├── censos_poblacion_historica.csv       142 rows × 6 cols (2002–2025)
    ├── reintroducciones_cautividad.csv      52 rows × 6 cols (2010–2023, 321 releases)
    ├── mortalidad_anual.csv                 18 rows × 7 cols (2008–2025)
    ├── puntos_negros_carreteras.csv         12 rows × 8 cols
    ├── carreteras_siniestralidad_ranking.csv 11 rows × 8 cols (legacy road summary)
    ├── sdm_training_10km.csv                1,344 rows × 18 cols
    ├── habitat_and_risk_ml.csv              1,344 rows × 18 cols
    └── uncolonized_ranking.json             21 named uncolonized 10×10 km quadrants
```

## Raw datasets (`data/raw/`)

### `gbif_lynx_pardinus.csv`

- **Source:** [GBIF](https://www.gbif.org/) REST API (`taxonKey = 2435261`), extracted directly in [01_data_ingestion_and_cleaning.ipynb](../notebooks/01_data_ingestion_and_cleaning.ipynb).
- **Shape:** 1,840 rows × 17 columns (`key`, `decimalLatitude`, `decimalLongitude`, `coordinateUncertaintyInMeters`, `year`, `month`, `day`, `eventDate`, `stateProvince`, `basisOfRecord`, `datasetName`, `recordedBy`, `institutionCode`).
- **Role:** Raw Darwin Core input for [01_data_ingestion_and_cleaning.ipynb](../notebooks/01_data_ingestion_and_cleaning.ipynb).

### `gbif_rabbit_spain.csv`

- **Source:** GBIF occurrences for *Oryctolagus cuniculus* in Spain.
- **Role:** Used in [05_predictive_modeling_and_explainable_ai.ipynb](../notebooks/05_predictive_modeling_and_explainable_ai.ipynb) to verify urban observer bias (citizen-science records cluster around cities such as Madrid and Valencia rather than rural hunting estates), motivating the IREC-CSIC carrying-capacity index instead of raw rabbit counts.

### Spatial and governmental layers

- `corine/CLC2018_ES.gpkg`: CORINE Land Cover 2018 GeoPackage (IGN / Copernicus), sampled at 25 sub-points per 10×10 km quadrant in Notebook 05. *(Excluded from Git due to its 3.06 GB file size; see download links below.)*
- `natural_earth/`: Natural Earth 1:10m country polygons (`ne_10m_admin_0_countries.shp`), major roads (`ne_10m_roads.shp`), and rivers (`ne_10m_rivers_lake_centerlines.shp`).
- `copernicus_dem_10km_elevations.csv`: Altitude (`altitud_m`) and terrain slope (`pendiente_grados`) matched to each quadrant centroid.
- `pdfs/`: Official MITECO annual census reports (`censo_lince_iberico_2020_miteco.pdf`, `censolinceiberico2023.pdf`, `censolinceiberico2024.pdf`, `censolinceiberico2025.pdf`) and OAPN Ex-Situ captive-breeding bulletins (`boletin_cria_oapn_2021_miteco.pdf`, `boletin_cria_oapn_2023_miteco.pdf`).

### Excluded large files (`.gitignore`)

GitHub enforces a 100 MB per-file limit, so the following raw archives are excluded from the repository and can be downloaded from their official sources if re-running Notebook 05 from scratch:

- **`data/raw/corine/CLC2018_ES.gpkg` (3.06 GB):** Official CORINE Land Cover 2018 vector layer for Spain. Download from the [IGN / CNIG Download Center](https://centrodedescargas.cnig.es/CentroDescargas/index.jsp) or the [Copernicus Land Monitoring Service (CORINE 2018)](https://land.copernicus.eu/en/products/corine-land-cover/clc2018).
- **`data/raw/natural_earth/*.zip`:** Raw Natural Earth zip archives (all extracted `.shp`/`.dbf` shapefiles are already included in `data/raw/natural_earth/`, or available at [Natural Earth 1:10m](https://www.naturalearthdata.com/downloads/)).

## Processed datasets (`data/processed/`)

### `gbif_clean.csv`

- **Source:** Output of [01_data_ingestion_and_cleaning.ipynb](../notebooks/01_data_ingestion_and_cleaning.ipynb) from `gbif_lynx_pardinus.csv`.
- **Shape:** 1,834 rows × 18 columns.
- **Transformations:** Filters coordinates to the Iberian Peninsula (`35.5 <= lat <= 44.0`, `-10.0 <= lon <= 4.5`), recovers missing years from ISO `eventDate` strings without statistical year imputation, reconstructs missing `stateProvince` values via spatial KNN, and assigns `year_label`.
- **Role:** Sightings layer in [04_spatial_analysis_and_roadkill_risk.ipynb](../notebooks/04_spatial_analysis_and_roadkill_risk.ipynb) and presence labels (`year >= 2005`, uncertainty `<= 10 km`) in Notebook 05.

### `censos_poblacion_historica.csv`

- **Source:** Transcribed from MITECO, Junta de Andalucía, Junta de Castilla-La Mancha, Junta de Extremadura, and ICNF Portugal annual census reports (2002–2025).
- **Shape:** 142 rows × 6 columns (`año`, `comunidad_autonoma`, `subpoblacion`, `individuos`, `hembras_territoriales`, `cachorros`).
- **Role:** Used in [02_demographic_recovery_and_expansion.ipynb](../notebooks/02_demographic_recovery_and_expansion.ipynb) to plot recovery from 94 individuals in 2002 to 2,663 in 2025 (including 542 territorial breeding females).

### `reintroducciones_cautividad.csv`

- **Source:** Iberian Lynx Ex-Situ Conservation Program and LIFE LynxConnect release records (2010–2023).
- **Shape:** 52 rows × 6 columns (`año`, `centro_cria`, `poblacion_destino`, `machos`, `hembras`, `total_liberados`), totaling 321 released lynxes across five breeding centers (*El Acebuche*, *La Olivilla*, *CNRLI Silves*, *Zarza de Granadilla*, and *Zoo Botánico de Jerez*).
- **Role:** Used in [03_captive_breeding_and_reintroduction.ipynb](../notebooks/03_captive_breeding_and_reintroduction.ipynb) for release timelines and the interactive Sankey diagram.

### `mortalidad_anual.csv`

- **Source:** LIFE LynxConnect and MITECO non-natural mortality audits (2008–2025).
- **Shape:** 18 rows × 7 columns (`año`, `atropellos`, `furtivismo_lazos_disparos`, `ahogamiento_balsas_pozos`, `enfermedades_otras_causas`, `total_muertes_no_naturales`, `pct_atropellos`).
- **Role:** Used in [04_spatial_analysis_and_roadkill_risk.ipynb](../notebooks/04_spatial_analysis_and_roadkill_risk.ipynb) to track non-natural mortality causes (214 deaths in 2024, 273 in 2025, with roadkill consistently accounting for over 70%).

### `puntos_negros_carreteras.csv`

- **Source:** LIFE LynxConnect / Ministry of Transport road corridor inventory.
- **Shape:** 12 rows × 8 columns (`carretera`, `tramo_pk`, `municipio`, `provincia`, `latitud`, `longitud`, `tipo_via`, `medidas_correctoras`).
- **Scope note:** Coordinates correspond to documented road-section PK midpoints; individual carcass GPS coordinates and unverified per-section fatality counts are omitted because official MITECO 2024–2025 reports publish roadkill totals by Autonomous Community (162 roadkills in 2024, 212 in 2025) rather than per road ID.
- **Role:** Uniform corridor marker layer on the interactive GIS map in Notebook 04.

### `carreteras_siniestralidad_ranking.csv`

- **Shape:** 11 rows × 8 columns.
- **Status:** Legacy road-level summary retained for reference only. It is not used in the current Notebook 04 or web charts because 2024–2025 MITECO audits report roadkills at the regional level.

### `sdm_training_10km.csv` and `habitat_and_risk_ml.csv`

- **Source:** Generated directly inside [05_predictive_modeling_and_explainable_ai.ipynb](../notebooks/05_predictive_modeling_and_explainable_ai.ipynb) on a 10×10 km ETRS89 / UTM Zone 30N grid over peninsular Spain.
- **Shape:** 1,344 rows × 18 columns (336 presence cells `y=1` from GBIF records `>= 2005` with uncertainty `<= 10 km`, plus 1,008 background pseudo-absence cells `y=0` in a 3:1 ratio).
- **Features and provenance:**
  - Land cover (`cobertura_matorral_pct`, `dehesa_pct`, `bosque_pct`, `cultivo_pct`, `huella_humana_index`): 5×5 sub-point sampling (25 points per cell) from `CLC2018_ES.gpkg`.
  - Distance to major roads (`distancia_carreteras_km`) and water (`distancia_agua_km`): minimum Euclidean distance from each cell centroid to `ne_10m_roads.shp` and CORINE class `5xx` water bodies (`>= 25 ha`).
  - Topography (`altitud_m`, `pendiente_grados`): nearest Copernicus DEM point to each cell centroid.
  - Rabbit prey index (`densidad_conejo_indice`): theoretical carrying-capacity index (rabbits/ha) calibrated from IREC-CSIC equations (Delibes-Mateos et al., 2008, 2010; Palomares et al., 2001) using cell coordinates, slope, CORINE vegetation mosaic, water distance, and urban footprint.
- **Model performance:** The 5-feature Random Forest (`densidad_conejo_indice`, `cobertura_matorral_pct`, `distancia_carreteras_km`, `distancia_agua_km`, `pendiente_grados`) achieves `Test ROC-AUC = 0.7775` and `Spatial Block CV = 0.7278 ± 0.0493` across 50 km geographic blocks, while the 9-feature official-data-only Model A reaches `Test ROC-AUC = 0.8025` (`Spatial Block CV = 0.7689 ± 0.0367`).

### `uncolonized_ranking.json`

- **Source:** Exported by Notebook 05 from the 1,008 uncolonized quadrants (`y=0`).
- **Role:** Stores 21 named benchmark quadrants with model suitability scores and environmental features for the ranking table in [index.html](../index.html).

## Summary table

| File | Rows | Cols | Source | Analytical role |
| :--- | :---: | :---: | :--- | :--- |
| `gbif_lynx_pardinus.csv` | 1,840 | 17 | GBIF REST API | Raw Darwin Core audit (Notebook 01) |
| `gbif_clean.csv` | 1,834 | 18 | Cleaned GBIF | Map sightings & `y=1` labels (Notebooks 04–05) |
| `censos_poblacion_historica.csv` | 142 | 6 | MITECO / LIFE (2002–2025) | Recovery curve & female funnel (Notebook 02) |
| `reintroducciones_cautividad.csv` | 52 | 6 | OAPN / LIFE (2010–2023) | Captive-breeding Sankey flow (Notebook 03) |
| `mortalidad_anual.csv` | 18 | 7 | LIFE / MITECO (2008–2025) | Non-natural mortality breakdown (Notebook 04) |
| `puntos_negros_carreteras.csv` | 12 | 8 | LIFE / Transport Ministry | Road corridor midpoints on GIS map (Notebook 04) |
| `carreteras_siniestralidad_ranking.csv` | 11 | 8 | Legacy road summary | Retained for reference; unused in current charts |
| `sdm_training_10km.csv` | 1,344 | 18 | Notebook 05 spatial grid | 10×10 km SDM training matrix |
| `habitat_and_risk_ml.csv` | 1,344 | 18 | Notebook 05 spatial grid | Copy of SDM grid for ML & SHAP |
| `uncolonized_ranking.json` | 21 | JSON | Notebook 05 predictions | Named benchmark table in `index.html` |
