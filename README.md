# Spotify Data Analysis & Song Popularity Prediction

This repository contains two complementary Jupyter notebooks that explore and model Spotify track-level data using standard Python data-science tools (pandas, seaborn, scikit-learn, XGBoost). The notebooks are intended as a compact, reproducible starting point for music analytics, audio-feature research, and quick modeling experiments.

Contents
- `spotify-data-analysis-using-python.ipynb` — exploratory data analysis (EDA) and visualizations for Spotify audio features.
- `spotify-song-popularity-prediction.ipynb` — a feature-driven binary classification pipeline that predicts whether a song is "popular" using only intrinsic audio features.
- `SpotifyFeatures.csv` — the dataset used by both notebooks (audio features + metadata). The file includes columns such as `genre, artist_name, track_name, track_id, popularity, acousticness, danceability, duration_ms, energy, instrumentalness, key, liveness, loudness, mode, speechiness, tempo, time_signature, valence`.
- `requirements.txt` — pip-installable Python dependencies used by the notebooks.

Why this project

- Demonstrates practical EDA techniques for large music datasets.
- Shows how to clean and prepare audio features for analysis and modeling.
- Compares several off-the-shelf ML models for a simple binary popularity prediction task and provides a reproducible pipeline you can extend.

Notebook summaries

1) `spotify-data-analysis-using-python.ipynb`
- Purpose: provide a clean, visual-first exploration of the Spotify features CSV and highlight relationships between audio features and popularity.
- Key steps:
  - Load dataset and basic schema checks (missing values, dtypes, quick samples).
  - Normalize and convert duration/time columns (duration_ms -> duration in seconds).
  - Build and display a numeric correlation heatmap (Pearson) with a safe, numeric-only approach.
  - Sample subsamples for regressions to keep visuals responsive.
  - Time-based analysis: construct a `dates`/`years` column from available metadata and visualize the number of tracks per year.
  - Genre-level summaries (top genres by popularity and duration distributions).
- Notes: Cells were made robust to schema differences (missing columns, renamed columns, non-datetime indexes) so you can run the notebook even if your CSV differs slightly.

2) `spotify-song-popularity-prediction.ipynb`
- Purpose: walk through a concise machine-learning pipeline that predicts whether a track is "popular" based purely on audio features.
- Key steps:
  - Load `SpotifyFeatures.csv` and inspect fields.
  - Clean and encode categorical attributes (keys, mode, time_signature) and create a binary target (popular vs not, based on a threshold applied to `popularity`).
  - Train and evaluate several classifiers: Logistic Regression, Random Forest, K-Nearest Neighbors, Decision Tree, LinearSVC (on a smaller sample), and XGBoost.
  - Compare model performance (accuracy, AUC) and summarize results.
- Notes: The notebook focuses on feature-based modeling (no artist/genre/year leakage) so results reflect what audio features alone explain.

Getting started (recommended)

1. Clone or download this repository to your local machine.
2. Create a virtual environment and install dependencies.

Windows (cmd.exe) example:

```cmd
cd "c:\Users\Satyam\Downloads\Spotify_song_popularity_and_data_analysis"
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

If you don't have `python` on PATH, use your platform's Python executable path. The `requirements.txt` included lists common versions; pin exact versions if you need deterministic installs.

3. Start Jupyter and open the notebooks.

```cmd
venv\Scripts\activate
jupyter notebook
```

4. Run the notebooks top-to-bottom. The EDA notebook contains safer, schema-tolerant cells; if your CSV differs, look at the small diagnostic cells early in the notebooks which print column names and dtypes.

Dataset notes

- The CSV `SpotifyFeatures.csv` in this repo includes a `genre` column as its first field and standard Spotify audio features.
- Some columns are textual (`genre`, `artist_name`, `track_name`, `time_signature`) and some are numeric (danceability, energy, loudness, tempo, valence, etc.).
- The notebooks include defensive code to coerce and parse numeric-like object columns and to build a datetime `dates` column from `release_date` or `year` when available.

Reproducibility & tips

- If a plot or cell errors due to a missing column, check the `tracks.columns` output cell near the top of the EDA notebook. Many of the notebook fixes are tolerant but will print helpful messages.
- For model experiments in the prediction notebook, reduce the sample size if your machine has limited RAM (a few thousand rows is fine for testing).
- Use `pip freeze > pinned-requirements.txt` if you want an exact environment snapshot after installing packages.

Suggested next steps / extensions

- Replace the binary popular/not-popular target with a regression target to predict the raw popularity score.
- Use the Spotify Web API to fetch more recent and richer metadata (release date, explicit track popularity updates, audio analysis).
- Add cross-validation and more rigorous hyperparameter tuning (e.g., `RandomizedSearchCV`), and track experiments with MLflow or Weights & Biases.
- Try feature importance analysis (SHAP or permutation importance) to better interpret what drives the model's predictions.

License & attribution

- This repository is provided as-is for educational purposes. If you publish results derived from this data, please attribute sources appropriately and verify dataset licensing where required.



