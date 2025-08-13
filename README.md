# ADHD Brain Activity Classification (fMRI + Demographics)

This repository contains the full pipeline for predicting **ADHD diagnosis** and **sex** using:
- Functional **fMRI connectome matrices**
- **Socio-demographic** and behavioural metadata (e.g., handedness, parental education, SDQ, APQ)
- Provided **labels** for ADHD and sex

The project follows a two-stage coursework structure:
- **Stage 1 — Data Exploration & Preprocessing:** load/check data, clean/encode, impute, reduce (PCA), split (train/val/test), and export final datasets.
- **Stage 2 — Modelling & Testing:** train/evaluate models, address **fairness** (esp. female under-diagnosis risk), provide **explainability** (e.g., SHAP), and report results.

> **NHS use-case:** support GPs with an explainable screening tool; ensure bias awareness and GDPR-friendly handling.

## Repository Structure

```
.
├── CE888_Final Code_Stage 1.ipynb      # Stage 1: exploration & preprocessing
├── CE888_Final Code_Stage_2.ipynb      # Stage 2: modelling, testing, explainability
├── docs/
│   └── 2024_25_CE888_Project_ADHD.pdf  # Assignment brief (do not edit)
├── data/                               # (local-only) place raw data here; see data/README.md
│   └── README.md
├── results/                            # optional: save metrics/plots here
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Dataset (local-only, not in git)

Place the provided files under `data/` (keep original filenames). Typical files:
- `FUNCTIONAL_CONNECTOME_MATRICES.csv` (connectome features for ~1200 subjects)
- `LABELS.xlsx` (ADHD diagnosis, Sex)
- `Data Dictionary.xlsx` (variable descriptions)
- `METADATA_A.xlsx`, `METADATA_B.xlsx` (socio-demographic/behavioural)
- Any train/val/test CSVs you exported in Stage 1 (`X_train_final.csv`, `y_train.csv`, etc.)

> **Do not commit raw data.** This repo is configured to ignore data files by default.

## Quickstart

### 1) Create an environment and install dependencies
```bash
python -m venv .venv
# Windows PowerShell
. .venv/Scripts/Activate.ps1
# macOS/Linux
source .venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
```

### 2) Add data (locally)
Put all provided data under `./data/` as described above.

### 3) Run Stage 1 (exploration & preprocessing)
Open `CE888_Final Code_Stage 1.ipynb` and run all cells to:
- Load/inspect datasets; merge by common identifiers
- Clean & impute; encode categoricals; scale numerics
- Optional dimensionality reduction (e.g., **PCA**)
- Split into **train/val/test**
- Save processed splits to `./data/processed/` (or export `X_*_final.csv`, `y_*.csv`)

### 4) Run Stage 2 (modelling & testing)
Open `CE888_Final Code_Stage_2.ipynb` to:
- Train baseline models (**Logistic Regression**, **Random Forest**)
- Train deep models if applicable (e.g., **CNN** with connectomes reshaped as images)
- Evaluate with accuracy, precision/recall, F1, ROC-AUC
- **Fairness analysis** (per-sex metrics, confusion matrices, parity checks)
- **Explainability** with **SHAP** (global & local importance)
- Export plots/metrics to `./results/`

## Expected Reporting

| Target | Model                | Accuracy | Recall (ADHD+) | AUC  | Notes |
|-------:|----------------------|:--------:|:--------------:|:----:|------|
| ADHD   | Random Forest        |   0.70   |     high       | TBD  | Good baseline; tune for balance |
| ADHD   | Logistic Regression  |   0.68   |     medium     | TBD  | Simple/transparent baseline     |
| Sex    | CNN / RF (compare)   |   TBD    |      —         | TBD  | Include fairness checks         |

> Replace with your final numbers and attach figures from `results/`.

## Reproducibility & Ethics

- Fix random seeds where appropriate.
- Keep personal/sensitive data out of the repo; follow **GDPR** principles.
- Provide **bias analysis** and **explainable** outputs suitable for clinical audiences.

## License

Code is released under the **MIT License**. The **dataset** is not included and remains governed by its original terms and conditions. See `LICENSE` for code terms.

## Acknowledgements

- University of Essex **CE888** module brief (see `docs/2024_25_CE888_Project_ADHD.pdf`).
- Open-source Python ecosystem (NumPy/Pandas/Scikit-learn/Matplotlib/SHAP/TensorFlow where applicable).
