# SAML-D — Forensic AML Analysis with SQL
### Money Laundering Detection through SQL, Network Analysis and Machine Learning

**Author:** Sebastián Ramos
**Specialization:** Data Science · Financial Forensics · AML Analytics

---

## Project Overview

This project applies forensic SQL analysis, network analysis and machine learning to detect money laundering patterns in the SAML-D dataset — one of the most comprehensive publicly available AML datasets, featuring 28 documented laundering typologies.

The methodology combines forensic exploratory analysis, graduated risk flag construction and predictive modeling, achieving a **98.8% reduction in undetected frauds** compared to the baseline approach.

---

## Dataset

| Attribute | Value |
|---|---|
| Source | [SAML-D — Kaggle](https://www.kaggle.com/datasets/goyaladi/saml-d) |
| Total records | 9.5 million transactions |
| AML typologies | 28 (11 normal + 17 suspicious) |
| Laundering rate | 0.1039% |
| Period | October 2022 — June 2023 |

---

## Project Structure

```
saml-d-aml-analysis/
├── SAML_Analysis.ipynb          # Full analysis notebook
├── SAML-D.csv                   # Dataset (download from Kaggle)
├── saml_forense.db              # Generated SQLite database
├── README_EN.md                 # This file
├── README_ES.md                 # Spanish version
├── technical_report.md          # Technical documentation (English)
├── informe_tecnico.md           # Technical documentation (Spanish)
├── executive_report.pdf         # Executive summary (English)
├── informe_ejecutivo.pdf        # Executive summary (Spanish)
└── visualizations/
    ├── viz_saml_montos_v2.png
    ├── viz_saml_frecuencia_v2.png
    ├── viz_saml_montos_frecuencia_v2.png
    └── viz_saml_grafo_paises.png
```

---

## Analysis Strategy

**Partition:** Balanced sample of 19,746 records (9,873 suspicious + 9,873 legitimate) for exploratory analysis. Final model trained on the complete sample.

**Methodology:** Hypothesis before data — each SQL query answers a specific forensic question before building model features.

---

## 14 Forensic Findings

| # | Finding | Evidence |
|---|---|---|
| H1 | Structuring dominates suspicious patterns | 1,870 txns (9.47%) |
| H2 | Fraud mimics legitimate amounts in central range | Median 5,322 vs 6,238 — <15% difference |
| H3 | Amount bimodality — two operating regimes | Low regime mimics normal; high regime +8,900% |
| H4 | Complete laundering cycle traced | Cash Deposit → Cross-border → Cash Withdrawal |
| H5 | Frequency bimodality | Mule accounts (1 txn) vs active nodes (max 37) |
| H6 | Structuring visually confirmed | Median 176 USD in accounts with 21+ transactions |
| H7 | UK as central network hub | 9,253 frauds as origin (93.7% of total) |
| H8 | Geographic layering — banking friction as evasion | Morocco, Nigeria, Albania as main receivers |
| H9 | Currency conversion — two operator profiles | 76.99% rate with conversion vs 41.45% without |
| H10 | Similar medians regardless of payment method | Range 140–6,904 USD with conversion |
| H11 | Smurfing confirmed | 473 ghost accounts vs 15 accumulation nodes |
| H12 | Routes: sample limitation documented | No direct connection in balanced sample |
| H13 | Fraud peak at 07:00 | 60.82% hourly rate — possible automation |
| H14 | Wednesday and Sunday show highest average amounts | 62,094 and 53,639 USD respectively |

---

## Risk Flags Built

| Flag | Type | Description |
|---|---|---|
| score_comportamental | Graduated 0–1 | Amount + Frequency + Typology combined |
| flag_tipo_pago | Binary | Cash Deposit / Withdrawal / Cross-border |
| flag_conversion | Binary | Currency conversion between origin and destination |
| flag_geografica | Graduated 0–1 | Origin + destination country with combination bonus |
| score_total | Graduated 0–1 | Final weighted score (threshold 0.3 selected) |

---

## Model Results

| Model | AUC-ROC | Precision | Recall | F1 | FN | FP |
|---|---|---|---|---|---|---|
| RF Baseline | 0.8650 | 0.7679 | 0.7858 | 0.7768 | 423 | 469 |
| RF + Forensic | 0.9996 | 0.9924 | 0.9944 | 0.9934 | 11 | 15 |
| **XGBoost + Forensic** | **0.9999** | **0.9934** | **0.9975** | **0.9955** | **5** | **13** |

**Selected model: XGBoost + Forensic Features**

Improvement over baseline:
- FN: 423 → 5 — **98.8% reduction**
- FP: 469 → 13 — **97.2% reduction**

---

## Network Analysis — Star Topology

18 countries as nodes, 34 flows as edges. UK operates as central hub with centrality 2.0 — distributes to all other nodes. Morocco, Nigeria and Albania as main receivers with fraud rates above 86%.

---

## Limitations

| Limitation | Impact |
|---|---|
| Balanced 50/50 sample | Hourly and daily rates distorted |
| No complete account history | Laundering routes not fully traceable |
| Synthetic dataset | Simpler patterns than real fraud |
| Limited time window | Deferred extraction cycles not observable |

---

## Technologies

- Python 3.14 · pandas · numpy · scikit-learn · XGBoost
- SQLite · NetworkX · matplotlib
- Anaconda · VS Code · Jupyter Notebooks

---

**Sebastián Ramos**
*Data Scientist · Financial Forensics & Fraud Detection Specialization*
