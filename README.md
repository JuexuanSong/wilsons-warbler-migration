# Wilson’s Warbler Migration Classifier & Unity Visualization

## INFO 6105 - Final Project

## Project Overview

This project builds a complete machine learning pipeline that determines whether a Wilson’s Warbler observation occurs during migration season.

Tasks completed include:

1. **Operation Explore** – Data cleaning, exploratory analysis, and feature engineering
2. **Operation Learn** – Training and evaluating Decision Tree and Random Forest classifiers
3. **Operation Predict** – Deploying the saved model to generate predictions in a separate notebook

A bonus extension enables exporting ML-predicted migration behavior into **Unity**, enabling an interactive bird-flight simulation.

---

## Repository Structure

    ├── Data/
    │ ├── ebird_wilson_raw_sample.txt
    │ ├── wilsons_warbler_norcal_clean.csv
    │ ├── final_classified_data.csv
    │
    ├── Model/
    │ ├── rf_is_migrating.joblib
    │
    ├── Notebooks/
    │ ├── 01_eda.ipynb
    │ ├── 02_modeling.ipynb
    │ ├── 03_prediction_demo.ipynb
    │
    ├── Slides/
    │ ├── Final_Presentation.pdf
    │
    ├── summary/
    │ ├── one_page_summary.pdf
    │
    └── README.md

---

## How to Run the project

### Run in Order

### Notebook 1 — 01_eda.ipynb

Tasks performed:

- Load Data/ebird_wilson_raw_sample.txt
- Clean & filter Northern California observations
- Create engineered features:
- year, month, week,
- day_of_year,
- season,
- is_migrating (binary target)
- Produce required visualizations:
- histogram (day_of_year)
- bar chart (season counts)
- Save processed dataset → wilsons_warbler_norcal_clean.csv
  Output: Data/wilsons_warbler_norcal_clean.csv

### Notebook 2 — 02_modeling.ipynb

Tasks performed:

- Load cleaned dataset from EDA
- Train/validate:
- Decision Tree
- Random Forest (best model)
- Report metrics:
- Accuracy
- F1-score
- Confusion matrices
- Explain model errors (FP vs FN)
- Save best model → Model/rf_is_migrating.joblib
- Generate full predictions → final_classified_data.csv
  Output:
- Model/rf_is_migrating.joblib
- Data/final_classified_data.csv

### Notebook 3 — 03_prediction_demo.ipynb

Tasks performed:

- Load best model
- Load clean dataset
- Run predictions
- Display prediction samples
- Print summary + key observations
  Output: prediction table printed + optional CSV

## Notes for the Instructor / TA

- The original eBird raw dataset was too large for GitHub, so ebird_wilson_raw_sample.txt is a 3000-row representative sample.
- All notebooks run successfully end-to-end using sample data.
- The workflow and modeling logic remain identical to the full dataset pipeline.
