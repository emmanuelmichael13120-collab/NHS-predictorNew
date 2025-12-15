# NHS DNA Predictor – Quick Setup Guide & Key Explanations

## Installation and Setup Guide

This works reliably on any machine (Mac, Windows with Anaconda, or Linux). Use Python 3.11 for best compatibility.

```bash
# 1. Deactivate whatever Conda environment you're in right now
conda deactivate

# 2. Create a clean new environment called "dna-pred"
conda create -n dna-pred python=3.11 -y

# 3. Activate it
conda activate dna-pred

# 4. Install everything needed – conda-forge has the most stable versions
conda install -c conda-forge --yes \
    streamlit pandas numpy xgboost shap plotly joblib scikit-learn openpyxl
```

Done! Now you're set.

To run the full pipeline (from your notebook converted to script):

```bash
python model_training.ipynb
```

It will:
- Enrich each monthly file with IMD
- Concatenate them into one big dataset
- Train the model
- Save the enriched CSV, model, and SHAP explainer

If you have a Streamlit dashboard (`main.py`):

```bash
streamlit run main.py
```

## Where the Data Comes From

Everything is public, aggregated (grouped counts per Sub-ICB, date, etc.), and fully privacy-safe.

You'll need:
- Monthly appointments CSVs – e.g., "SUB_ICB_LOCATION_CSV_Aug_25.csv" and similar for other months (Aug 2024 to Aug 2025 in your case).  
  Download latest from NHS England Digital: https://digital.nhs.uk/data-and-information/publications/statistical/appointments-in-general-practice/august-2025

  (For context: In the full 2024-25 year, England had ~146 million outpatient appointments and 8.1 million DNAs – about 5.5% national rate.)

- Geography lookup: "LSOA_(2021)_to_SICBL_to_ICB_to_Cancer_Alliances_to_LAD_(April_2024)_Lookup_in_EN.csv" – from ONS Geoportal or data.gov.uk.

- IMD 2019: Usually "File 5" or similar LSOA-level file from gov.uk English indices of deprivation 2019.

- LSOA crosswalk: "LSOA_(2011)_to_LSOA_(2021)_..._Exact_Fit_Lookup_(V3).csv" – ONS Geoportal.

Put appointments files in a `data/` folder and lookups in the project root (or adjust paths).

## How We Cleaned and Enriched the Data

Simple but effective steps to add deprivation info:

1. Strip spaces and clean codes in the NHS data.
2. Map Sub-ICB codes to Parent ICB using the lookup.
3. Clean IMD ranks/deciles from 2011 LSOAs → map to 2021 LSOAs via crosswalk → link to Parent ICB.
4. Average IMD rank and decile per Parent ICB (simple mean – works well here; population-weighted could be a future tweak).
5. Merge into the appointments data, keeping the original structure.
6. For multiple months: Process each, add IMD, then concatenate into one big file (`nhs_appointments_Aug_2024_2025_with_imd.csv`).
7. Sort exactly like official files and save.

Result: Same columns as original + two new IMD ones, ready for modelling or dashboards.

## How the Model Training Works

Straightforward XGBoost setup tailored for this aggregated data:

- **Target**: Binary `DNA` (1 if APPT_STATUS == 'DNA').
- **Features**: Categorical ones (Sub-ICB, ICB, region, HCP type, mode, booking-to-appt gap) + IMD decile (ICB-level) + time features (month, weekday, week of year).
- **Weights**: `COUNT_OF_APPOINTMENTS` – crucial so larger groups influence the model more.
- **Split**: Temporal – everything before Jan 2025 for training, 2025+ for testing (no future leakage).
- **Model**: XGBoost Classifier (300 trees, depth 9, etc.) with native categorical support and class imbalance handling.
- **Performance**: Achieved **weighted AUC 0.7291** on 2025 holdout – good predictive power, especially since key drivers like appointment mode, timing, location, and deprivation show up strong in SHAP explanations.
- Saves model (`xgb_dna_model.json`) and SHAP explainer for interpretability.

It runs quickly (minutes) and gives reliable group-level risk scores – perfect for spotting high-DNA patterns and targeting reminders.