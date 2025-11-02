# Spotify Data Analysis & Song Popularity Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Enabled-1A73E8)
![Data](https://img.shields.io/badge/Dataset-~33%20MB-4C9A2A)

Analyze Spotify audio features and build a clean, reproducible pipeline to predict whether a song will be “popular” using only intrinsic audio features.

- Exploratory Data Analysis (EDA) with robust, schema-tolerant cells
- Feature-driven ML classification with multiple baseline models
- Clear, extendable workflow and requirements for quick setup

Quick links:
- Open EDA in Colab: [spotify-data-analysis-using-python.ipynb](https://colab.research.google.com/github/SatyamSingh-Git/Spotify-Data-Analysis-and-Song-Popularity-Prediction/blob/main/spotify-data-analysis-using-python.ipynb)
- Open Modeling in Colab: [spotify-song-popularity-prediction.ipynb](https://colab.research.google.com/github/SatyamSingh-Git/Spotify-Data-Analysis-and-Song-Popularity-Prediction/blob/main/spotify-song-popularity-prediction.ipynb)

---

## Table of Contents
- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Dataset](#dataset)
- [Notebooks](#notebooks)
- [Quickstart](#quickstart)
- [How It Works](#how-it-works)
- [Tips for Reproducibility](#tips-for-reproducibility)
- [Suggested Extensions](#suggested-extensions)
- [Troubleshooting](#troubleshooting)
- [License & Attribution](#license--attribution)

---

## Project Overview

This project explores track-level Spotify data and trains baseline models to predict track popularity from audio features. It is intentionally:
- Practical: Shows real-world EDA and feature prep for large CSVs
- Safe-by-default: Handles common schema differences (missing/renamed columns)
- Extendable: Offers multiple models and a clean path to tuning and improvements

What you’ll learn:
- How to profile and visualize audio features
- How to prepare features and avoid leakage
- How to benchmark classic ML models on a binary popularity task

---

## Repository Structure

- `spotify-data-analysis-using-python.ipynb` — EDA and visualizations
- `spotify-song-popularity-prediction.ipynb` — ML pipeline for popularity prediction
- `SpotifyFeatures.csv` — Dataset used by both notebooks (audio features + metadata)
- `requirements.txt` — Minimal Python dependencies

---

## Dataset

The included `SpotifyFeatures.csv` (~33 MB) contains metadata and audio features such as:

- Categorical/text: `genre`, `artist_name`, `track_name`, `time_signature`, etc.
- Numeric: `popularity`, `danceability`, `energy`, `loudness`, `tempo`, `valence`, `acousticness`, `instrumentalness`, `liveness`, `speechiness`, `duration_ms`, etc.

Notes:
- The EDA notebook can derive `year`/`date` fields when present (e.g., from `release_date` or `year`).
- Numeric-like object columns are coerced safely where needed.

---

## Notebooks

1) EDA — `spotify-data-analysis-using-python.ipynb`
- Load and inspect schema (dtypes, missing values, samples)
- Convert and normalize fields (e.g., `duration_ms` → seconds)
- Visualize correlations (Pearson) and key feature relationships
- Time-based and genre-level summaries
- Cells are defensive against small schema changes

2) Modeling — `spotify-song-popularity-prediction.ipynb`
- Build a binary target from `popularity` with a configurable threshold
- Clean and encode categorical attributes (keys, mode, time_signature)
- Train baseline models: Logistic Regression, Random Forest, KNN, Decision Tree, LinearSVC (on a sample), XGBoost
- Compare accuracy/AUC across models to establish baselines
- Focus on audio features only to avoid leakage from artist/genre/year

---

## Quickstart

1) Clone the repo
```bash
git clone https://github.com/SatyamSingh-Git/Spotify-Data-Analysis-and-Song-Popularity-Prediction.git
cd Spotify-Data-Analysis-and-Song-Popularity-Prediction
```

2) Create and activate a virtual environment

- macOS/Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
```

- Windows (PowerShell)
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

3) Install dependencies
```bash
pip install -r requirements.txt
```

4) Launch Jupyter and open a notebook
```bash
jupyter notebook
# or
jupyter lab
```

Optional (conda):
```bash
conda create -n spotify-ml python=3.10 -y
conda activate spotify-ml
pip install -r requirements.txt
```

---

## How It Works

- Target construction: Convert `popularity` into a binary label (popular vs not) using a simple threshold.
- Feature prep: Coerce numeric types, encode categorical attributes, scale or leave as-is depending on model.
- Models: Train multiple out-of-the-box classifiers and compare performance with standard metrics (e.g., accuracy, ROC-AUC).
- Evaluation: Keep the pipeline reproducible and easy to extend (e.g., cross-validation, hyperparameter search).

Why only audio features?
- To measure what the intrinsic track characteristics explain—without relying on metadata that can leak popularity (artist, genre, or year-based shortcuts).

---

## Tips for Reproducibility

- Large data? Start with a subset (e.g., a few thousand rows) to iterate quickly.
- Pin exact versions after your first run:
```bash
pip freeze > pinned-requirements.txt
```
- If a cell errors due to a missing column, check `tracks.columns` display near the top of the EDA notebook and adjust the parsing cells accordingly.
- On low-memory machines, reduce sample sizes for plots and for models like KNN/XGBoost.

---

## Suggested Extensions

- Regression variant: Predict the raw `popularity` score instead of a binary label.
- Better tuning: Add cross-validation and `RandomizedSearchCV`/`GridSearchCV`.
- Experiment tracking: Integrate MLflow or Weights & Biases.
- Interpretability: Use SHAP or permutation importance for model insights.
- Fresh data: Pull newer metadata via the Spotify Web API.

---

## Troubleshooting

- Jupyter not found:
  - Ensure the environment is active: `source .venv/bin/activate` (macOS/Linux) or `.venv\Scripts\Activate.ps1` (Windows)
  - Then `pip install notebook`
- Mixed dtypes or parsing issues:
  - Review the early EDA cells that coerce numeric columns and construct date/year fields.
- Slow/oom with full CSV:
  - Sample the dataset for EDA and baseline modeling; scale up after validating the pipeline.

---

## License & Attribution

This repository is provided as-is for educational purposes. If you publish results derived from this data, please attribute sources appropriately and verify dataset licensing where required.

Author: [SatyamSingh-Git](https://github.com/SatyamSingh-Git)
