# Lung Cancer Survival Prediction

**Author:** Raj Kamal Das  
**Date:** 2025-10-05

This repository contains the code, report, and assets for a machine‑learning study on lung cancer survival prediction using a large‑scale clinical dataset (≈890,000 rows, 17 features).

> **Key finding:** All features were statistically independent of the survival label (AUC ≈ 0.50 across models). The pipeline is sound; the dataset requires verification/replacement.

## Repository Structure
```
lung-cancer-survival-prediction-rkd/
├── data/                         # Place dataset(s) here (or a 10k sample if large)
├── figures/                      # Plots used in the report
├── notebook/                     # Jupyter notebook(s)
├── report/
│   └── Lung_Cancer_Survival_Prediction_RKD_Final_With_RF.pdf
├── requirements.txt
├── environment.yml               # Optional conda env
├── .gitignore
├── LICENSE
└── README.md
```

## Quickstart
```bash
# 1) Create and activate environment (conda recommended)
conda env create -f environment.yml   # or: python -m venv .venv && .venv\Scripts\activate

# 2) Install dependencies
pip install -r requirements.txt

# 3) Launch notebook
jupyter notebook notebook/lung_cancer_survival_prediction.ipynb
```

## Results (summary)
- Logistic Regression (val): AUC ≈ 0.501, PR-AUC ≈ 0.221  
- XGBoost (val): AUC ≈ 0.502, PR-AUC ≈ 0.221  
- Balanced Random Forest (test): AUC ≈ 0.501  
- PR-AUC ≈ prevalence (~0.22)

See `report/Lung_Cancer_Survival_Prediction_RKD_Final_With_RF.pdf` for full details.

## Reproducibility
- Fixed random seeds
- Pipeline implemented with scikit‑learn & XGBoost
- Sparse preprocessing and class weighting
- Train/Val/Test: 64/16/20 (stratified)

## Notes on Data
- If the dataset is larger than 100 MB, use **Git LFS** or upload a 10k sample in `data/` and link the full dataset source in this README.
- Do **not** commit private or licensed clinical data unless permitted.

## License
MIT License © Raj Kamal Das, 2025
