# Iberian Lynx (*Lynx pardinus*) Conservation: Visual Analytics & Reintroduction Decision Support

**Live application:** [https://iberian-lynx-odyssey.vercel.app](https://iberian-lynx-odyssey.vercel.app)

**Author:** Jorge Camacho (NIA: 266986)  
**Course:** Visual Analytics (4th Year, Computer Science, UPF)  
**Academic Year:** 2026/2027

## Overview

Between 2002 and 2025, the Iberian lynx (*Lynx pardinus*) recovered from 94 individuals in Andalusia to 2,663 individuals across Spain and Portugal. With captive breeding and reintroduction costing up to €50,000 per animal, conservation teams need to decide where to prioritize road mitigation, what habitat conditions a release site requires, and which uncolonized areas to target next.

This repository combines a 5-notebook reproducible data analysis pipeline, an interactive web application deployed on Vercel, and a live Scikit-Learn Random Forest model hosted on AWS Lambda via RiskOps AI.

## Analysis pipeline (`notebooks/`)

1. **[`01_data_ingestion_and_cleaning.ipynb`](./notebooks/01_data_ingestion_and_cleaning.ipynb)**  
   Audits 1,840 raw GBIF occurrences (`taxonKey = 2435261`), inspects missingness across Darwin Core fields, filters coordinates to the Iberian Peninsula (`35.5 <= lat <= 44.0`, `-10.0 <= lon <= 4.5`), recovers missing years from ISO `eventDate` values without statistical year imputation, reconstructs missing provinces via spatial KNN, and exports `data/processed/gbif_clean.csv` (1,834 records).

2. **[`02_demographic_recovery_and_expansion.ipynb`](./notebooks/02_demographic_recovery_and_expansion.ipynb)**  
   Analyzes official MITECO and LIFE project censuses from 2002 to 2025 (`142` subpopulation rows), tracking growth from 94 to 2,663 lynxes and examining why only 542 out of ~1,331 females hold breeding territories (400–1,500 ha exclusive home-range requirement).

3. **[`03_captive_breeding_and_reintroduction.ipynb`](./notebooks/03_captive_breeding_and_reintroduction.ipynb)**  
   Tracks 321 captive-bred lynxes released between 2010 and 2023 from five breeding centers (*El Acebuche*, *La Olivilla*, *CNRLI Silves*, *Zarza de Granadilla*, and *Zoo Botánico de Jerez*) into reintroduction zones via an interactive Plotly Sankey diagram.

4. **[`04_spatial_analysis_and_roadkill_risk.ipynb`](./notebooks/04_spatial_analysis_and_roadkill_risk.ipynb)**  
   Examines non-natural mortality records (2008–2025; 214 deaths in 2024 and 273 in 2025, over 70% from vehicle collisions), charts the regional 2024–2025 roadkill breakdown (162 + 212 deaths reported by Autonomous Community), computes GBIF-to-highway KDE proximity, and overlays 1,014 modern GBIF occurrences (`>= 2005`) with 12 documented road corridors on an interactive GIS map.

5. **[`05_predictive_modeling_and_explainable_ai.ipynb`](./notebooks/05_predictive_modeling_and_explainable_ai.ipynb)**  
   Builds a 10×10 km ETRS89 spatial grid of 1,344 terrestrial quadrants across peninsular Spain (336 presence cells from GBIF `>= 2005` with uncertainty `<= 10 km`, and 1,008 background pseudo-absences) combining CORINE Land Cover 2018, Natural Earth 1:10m roads, CORINE class `5xx` water bodies, Copernicus DEM GLO-90, and a literature-informed theoretical rabbit carrying-capacity heuristic (with an automatic fallback to `data/processed/sdm_training_10km.csv` when the 2.9 GB `CLC2018_ES.gpkg` file is not present locally). Benchmarks **Model A** (100% official layers, 9 features; `Test ROC-AUC = 0.8025`, `Spatial Block CV = 0.7689 ± 0.0367`) against **Model B** (+ theoretical rabbit heuristic, 5 features; `Test ROC-AUC = 0.7775`, `Spatial Block CV = 0.7278 ± 0.0493`), computes TreeSHAP explanations for both models, generates the 1,344-cell interactive grid explorers, and exports uncolonized quadrant rankings (`uncolonized_ranking.json` and `uncolonized_ranking_official.json`).

## Web application and cloud inference

- **Frontend:** [index.html](./index.html), [styles.css](./styles.css), and [app.js](./app.js), plus the 18 static and interactive figures in `figures/` and an interactive Model A vs. Model B switcher.
- **Live inference pipeline:** Slider changes in the scenario simulator send a `POST` request to `/api/cloud-predict`, which [vercel.json](./vercel.json) rewrites to the RiskOps AI gateway (`model_1796470990737`) running `model/lynx_random_forest_model.pkl` on AWS Lambda. Exact TreeSHAP values are precomputed for the seven benchmark presets.

## Repository structure

```text
iberian-lynx-visual-analytics/
├── README.md
├── index.html                  # Main web application
├── styles.css                  # Stylesheet and design tokens
├── app.js                      # Dashboard, simulator, and modal logic
├── vercel.json                 # Vercel headers and /api/cloud-predict rewrite
├── notebooks/                  # Five analysis notebooks (01 to 05)
├── data/
│   ├── README.md               # Data catalog, row counts, and provenance
│   ├── raw/                    # GBIF, DEM, Natural Earth, and MITECO PDFs
│   └── processed/              # Cleaned CSVs and uncolonized_ranking*.json
├── bibliografia/
│   └── README.md               # Peer-reviewed citations and local PDFs
├── figures/                    # 18 PNG charts and interactive HTML maps used on the web
└── model/
    └── lynx_random_forest_model.pkl  # Final 5-feature Random Forest model
```

## Documentation

- [Data catalog and provenance (`data/README.md`)](./data/README.md)
- [Scientific bibliography (`bibliografia/README.md`)](./bibliografia/README.md)
