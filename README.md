# Cyber Threat Analyzer

**AI-Based Network Intrusion Detection and Security Log Analysis System**  
Python desktop application for analysing the original CIC-IDS2017 flow CSV files.

## Run on Windows

Use Python 3.13 (64-bit):

```powershell
py -3.13 -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python main.py
```

The interface uses the standard Tkinter/ttk desktop toolkit and embeds Matplotlib charts. It remains a Windows desktop application; it is not a web app.

## Obtain the official CIC-IDS2017 dataset

1. Visit the Canadian Institute for Cybersecurity dataset page: https://www.unb.ca/cic/datasets/ids-2017.html
2. Follow the official download link for CIC-IDS2017 / MachineLearningCSV.
3. Extract the original CSV files locally.
4. In Cyber Threat Analyzer, select **Import / replace CSV files** and choose the official CSV files. For meaningful supervised experiments, include Monday (BENIGN) and the attack-day files so both benign and attack labels are represented.

The dataset is not bundled with this source ZIP. No synthetic traffic or fabricated CIC-IDS2017 results are included.

## Dataset persistence and sampling

- Full-source label counts are computed while CSV files are scanned in chunks.
- Up to 50,000 records per selected file are retained in a local analysis cache to keep desktop memory and training time bounded.
- The cache is stored in `data/dataset_cache.pkl`; dataset metadata and activity are stored in `database/analyzer.db` (SQLite).
- On the next launch, the app validates each original file's path, size and modification timestamp, then restores the cached DataFrame without rescanning the CSVs.
- If a source file moves or changes, import it again to refresh the cache.
- Importing a new selection replaces the active dataset cache. The original CSV files are not modified.

## Machine-learning methods

- **Naive Bayes:** GaussianNB, training, holdout prediction, classification report and confusion matrix.
- **Decision Tree:** bounded-depth decision tree, training, holdout evaluation, confusion matrix and feature importance.
- **K-Means:** unsupervised clustering, PCA projection, cluster summaries and silhouette score.
- **Hierarchical:** Ward-linkage agglomerative clustering, PCA projection and truncated dendrogram.

Supervised models retain original CIC-IDS2017 labels as classes. Numeric conversion, infinite/missing-value handling, duplicate removal and feature selection are applied. Imputation, feature selection and scaling are fitted inside the training pipeline after the stratified train/test split to reduce leakage.

Clustering is unsupervised: true labels are not supplied to the clustering estimator. Labels are used only after clustering to describe the resulting groups.

## Important interpretation limits

- The dashboard's total and label counts represent all labelled rows scanned from the selected source CSVs. Model training and the traffic explorer use the bounded cached sample.
- A random holdout split from the same dataset is not equivalent to testing on a separate network or future capture.
- Very rare labels may be absent from the per-file sample or excluded from supervised training if fewer than five sampled examples remain.
- External prediction accepts compatible CIC-IDS2017-style CSVs with the feature columns used at training time. Up to 100,000 rows are classified per run.
- This is an offline flow-record analysis tool. It does not capture live packets, block traffic, or replace a production SIEM/IDS.

## Project structure

```text
Cyber_Threat_Analyzer/
├── main.py
├── gui/
│   └── app.py
├── modules/
│   └── core.py
├── data/             # local dataset cache (created at runtime)
├── database/         # SQLite state and activity log
├── models/           # persisted Joblib model bundles
├── reports/          # exported reports
└── requirements.txt
```

## Troubleshooting

- If Tkinter is missing from a custom Python installation, install the official Windows Python build with Tcl/Tk support.
- If a dataset restore warning appears, check that the original CSVs are still in the same locations and have not been modified, then import them again.
- If a CSV is rejected, confirm that it is an original CIC-IDS2017 flow CSV and contains a `Label` column.
