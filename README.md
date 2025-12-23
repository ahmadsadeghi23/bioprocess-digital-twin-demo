# Bioprocess Digital Twin Demo (Synthetic)
## Highlights

- End-to-end perfusion bioprocess analysis pipeline
- Growth and death rate estimation from time-series data
- Synthetic dataset generation (no proprietary data)
- Machine learning model predicting productivity metrics

Public GitHub-ready demo showing an end-to-end **perfusion data pipeline**:
- parsing a wide, irregularly-sampled dataset
- smoothing / rate estimation utilities
- exploratory screening plots (lag scan / contour examples)
- **quick ML demo** (predicting a CQA-like metric from process settings)

✅ **No proprietary data**: the repo includes a synthetic data generator and synthetic example files.

## What to run (fast)

1) Create a virtual environment (optional but recommended)

2) Install dependencies
- `pip install -r requirements.txt`

3) Open the notebook:
- `notebooks/perfusion_pipeline_public.ipynb`

Run cells from top to bottom.
The first section will create synthetic input files if they are missing.

## Repo structure

- `notebooks/` : main demo notebook
- `data/` : synthetic inputs used by the notebook

## Notes on anonymization

The original internal project prefix is replaced by `STUDY_PREFIX = "PROJECT001"` and the code is written so you can change the prefix without breaking parsing logic.
