# Flood Severity Prediction with INDOFLOODS

An honest, station-generalising machine learning pipeline for predicting whether a flood event that has already crossed a gauge's **Warning Level** will go on to cross its **Danger Level** (Severe Flood) using the INDOFLOODS dataset.

## Contents

- `flood_severity_indofloods (4).ipynb` — End-to-end Jupyter notebook covering:
  - Data loading & merging across `floodevents_indofloods.csv`, `precipitation_variables_indofloods.csv`, `catchment_characteristics_indofloods.csv`, and `metadata_indofloods.csv`
  - Leakage audit & station-grouped splitting (`StratifiedGroupKFold`, `GroupShuffleSplit`)
  - Exploratory data analysis (missingness, skewness, hydrological patterns)
  - Early-warning feature engineering (rainfall, seasonality, upstream gauges, station flood history, Danger−Warning gap)
  - Model training, calibration, and comparison (Logistic Regression, Random Forest, XGBoost, and post-event Model B comparison)
  - Ablation study, SHAP explainability, and geographic risk visualization (`folium`, `geopandas`, `plotly`)
  - Artifact export (`flood_severity_model.joblib`, `station_summary.csv`, `flood_station_map.html`)

## Setup

1. Install the required packages (also included in Cell 2 of the notebook):

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost lightgbm catboost shap optuna folium imbalanced-learn geopandas plotly joblib branca
```

2. Provide the four INDOFLOODS CSV files (`floodevents_indofloods.csv`, `precipitation_variables_indofloods.csv`, `catchment_characteristics_indofloods.csv`, `metadata_indofloods.csv`) and set `FLOOD_DATA_DIR` (defaults to `/content`):

```bash
export FLOOD_DATA_DIR=/path/to/indofloods_csvs
```

3. Open and run `flood_severity_indofloods (4).ipynb` in Jupyter, VS Code, or Google Colab.
