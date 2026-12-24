# Stock Trades & Order Log Anomaly Detection (Market Surveillance)

End-to-end exploratory data analysis, forensic statistical screening, directed broker network analysis, and multi-model unsupervised anomaly detection across **1,017,430 electronic exchange records** (`602,473` orders and `414,957` executed trades).

---

## Executive Highlights (Verified Findings)

| Metric | Result | Interpretation |
| :--- | :---: | :--- |
| **Total Records Audited** | `1,017,430` | `602,473` orders (`14` cols) + `414,957` trades (`20` cols) across `7` trading days & `4` scrips |
| **Active Brokers Analyzed** | `619` | `18,732` reciprocal broker pairs (`A ↔ B`) mapped via directed network graph |
| **Market Concentration** | `Gini = 0.833` | Top 10 brokers drive **36.28%** of executed value (`HHI = 228.4`) |
| **Benford's Law Test** | `MAD = 0.0413` | Deviates from natural digit curve (likely round-lot & tight price-band effects) |
| **Self-Client Matches** | `11,783 (2.84%)` | Peaks at **7.48%** in scrip `555835` and **7.79%** on July 31, 2007 |
| **Data Hygiene Defects** | `4,983 neg qty` | Also caught `2` zero-rate orders, `218` extreme rates (`>200K`), and `51` missing client IDs |
| **High-Priority Alerts** | `27 (4.4%)` | Flagged by ≥2/3 models; **6 unanimous critical alerts** (`635`, `469`, `254`, `927`, `971`, `313`) |
| **3D PCA Variance Explained** | `87.1%` | `PC1: 65.2%` · `PC2: 13.0%` · `PC3: 8.9%` |

> **Compliance Note:** Anonymized same-client or same-broker matches are *prioritization signals* for analyst review—not standalone proof of wash trading, as institutional omnibus accounts routinely execute legitimate internal crosses.

---

## Data Source (External Download)

Because the raw CSV logs exceed GitHub's file-size limits, they are **excluded from this repository** (see `.gitignore`) and downloaded directly from Mendeley Data:

- **Dataset:** [Anomaly bias Stock Trades and Order Dataset](https://data.mendeley.com/datasets/fsn6fn7ht8/1)
- **DOI:** `10.17632/fsn6fn7ht8.1` (Version 1, Published 25 April 2025)
- **License:** CC BY 4.0
- **Files:** `Orders .csv` and `Trades .csv` (anonymized `MEMBER_CODE`, `CLIENT_ID`, `TRADER_ID`)

> **Citation:** Ahtas, A., Kadam, R., Barshikar, R., Shitole, S., & Ghadge, P. (2025). *"Anomaly bias Stock Trades and Order Dataset"*, Mendeley Data, V1, doi: `10.17632/fsn6fn7ht8.1`.

---

## Repository Structure

```text
stock-trades-anomaly-detection/
├── README.md
├── .gitignore
├── notebooks/
│   ├── 01_EDA_and_Data_Cleaning.ipynb
│   ├── 02_Feature_Engineering_and_Network_Analysis.ipynb
│   └── 03_Anomaly_Detection_and_Modeling.ipynb
└── reports/
    └── Stock_Trades_Market_Surveillance_Executive_Report.pdf
```

---

## Notebook Workflow

1. **`01_EDA_and_Data_Cleaning.ipynb`** — Parquet-first / raw-CSV loader, schema & domain sanity audits, relational overlap checks, winsorization, daily activity & OTR trends, scrip-level VWAP, and **Benford's Law** digit test.
2. **`02_Feature_Engineering_and_Network_Analysis.ipynb`** — Self-match indicators (`self_member`, `self_client`, `self_trader`, `same_loc`), broker-level microstructure metrics, **Lorenz curve + Gini / HHI**, `NetworkX` PageRank & reciprocal pairs, and **Spearman correlation heatmap**.
3. **`03_Anomaly_Detection_and_Modeling.ipynb`** — `log1p` + `RobustScaler`, 5-model surveillance suite (`IsolationForest`, `EllipticEnvelope`, `Modified Z-Score`, `LocalOutlierFactor`, `OneClassSVM`), 3-model consensus alerts, `KMeans` clusters, **3D PCA**, surrogate `RandomForestClassifier` feature importance, **Mann-Whitney U** tests, and top-50 triage export.

---

## How to Run Locally

```bash
pip install pandas numpy scipy matplotlib seaborn scikit-learn networkx pyarrow jupyter
```

1. Place `Orders .csv` and `Trades .csv` from [Mendeley Data](https://data.mendeley.com/datasets/fsn6fn7ht8/1) into `data/raw/` (or your Parquet snapshots into `data/processed/`).
2. Run notebooks `01` → `02` → `03` in order.

---

## Executive Report

A plain-language, 8-page executive briefing with all verified 2D and 3D charts is available in [`reports/Stock_Trades_Market_Surveillance_Executive_Report.pdf`](reports/Stock_Trades_Market_Surveillance_Executive_Report.pdf).

---

## Author

**Omkar Mangesh Kharat**  
Data Analyst & Aspiring Data Scientist  
[GitHub](https://github.com/Osmk0927) · [kharatomkarkumar27@gmail.com](mailto:kharatomkarkumar27@gmail.com)
