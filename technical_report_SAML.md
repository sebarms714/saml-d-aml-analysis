# Technical Report
## SAML-D — Forensic AML Analysis with SQL
### Money Laundering Detection through SQL, Network Analysis and Machine Learning

**Author:** Sebastián Ramos
**Specialization:** Data Science · Financial Forensics · AML Analytics

---

## 1. Problem Statement

Money laundering represents one of the most complex challenges for automated detection systems. With a real rate of 0.1039%, fraudulent patterns are deliberately designed to mimic legitimate behavior — making threshold-based rule systems insufficient on their own.

This analysis demonstrates that the forensic approach — building features from domain understanding before applying models — significantly outperforms statistical modeling without context. The 98.8% reduction in false negatives compared to the baseline confirms that criminal behavior knowledge is the real differentiator.

---

## 2. Dataset

**Source:** SAML-D — Synthetic AML Dataset (Oztas et al., IEEE ICEBE 2023)

| Attribute | Value |
|---|---|
| Total records | 9,500,000 |
| Laundering rate | 0.1039% |
| AML typologies | 28 (11 normal + 17 suspicious) |
| Period | October 2022 — June 2023 |
| Null values | 0 |

### Working Sample

Balanced sample of **19,746 records** (9,873 suspicious + 9,873 legitimate) for exploratory analysis and feature construction.

**Methodological limitation:** Hourly and daily percentage rates are distorted by the artificial balance. In production, thresholds would be calibrated on the full unbalanced dataset.

---

## 3. Methodology

**Guiding principle:** hypothesis before data. Each SQL query answers a specific forensic question. Model features are derived from findings, not blind statistical exploration.

**Workflow:**
1. Chunk-based loading for efficient handling of 972MB
2. SQLite database creation for structured queries
3. Forensic exploratory analysis across 9 dimensions
4. Graduated flag construction from findings
5. Comparative modeling: baseline vs forensic features

---

## 4. Exploratory Analysis — 14 Findings

### 4.1 Laundering Typologies

| Typology | Count | % of total |
|---|---|---|
| Structuring | 1,870 | 9.47% |
| Cash_Withdrawal | 1,334 | 6.76% |
| Deposit-Send | 945 | 4.79% |
| Smurfing | 932 | 4.72% |
| Layered_Fan_In | 656 | 3.32% |

**F1:** Structuring dominates by design — each individual operation is small and innocent. Frequency is the signature, not the amount.

### 4.2 Amount Analysis

| | Legitimate | Suspicious |
|---|---|---|
| Minimum | 9.02 | 15.82 |
| Median | 6,238 | 5,322 |
| Average | 8,514 | 40,587 |
| Maximum | 535,911 | 12,618,498 |

**F2:** Suspicious median (5,322) nearly identical to legitimate (6,238) — less than 15% difference. Average skewed by extreme outliers.

**F3:** Amount bimodality — low regime (0–10K) mimics legitimate; high regime (+500K) exceeds legitimate by 8,900%.

### 4.3 Payment Types by Regime

| Type | Low Rate (0–25K) | High Rate (+25K) |
|---|---|---|
| Cash Deposit | 86.49% | 100.00% |
| Cash Withdrawal | 81.24% | — |
| Cross-border | 72.87% | 83.67% |
| ACH | 32.75% | 65.48% |

**F4:** Complete laundering cycle traced — Cash Deposit (placement) → Cross-border (layering) → Cash Withdrawal (integration).

### 4.4 Frequency Analysis

- Average: 1 transaction per account
- Maximum: 37 transactions
- Most active account: median 172 USD in 37 txns — deliberate structuring

**F5:** Frequency bimodality — single-use mule accounts coexist with high-activity nodes.

**F6:** Higher frequency correlates with lower median amount. Segment 21+ txn: median 176 USD. Structuring visually confirmed.

### 4.5 Geographic Analysis

**Origin countries by absolute frauds:**
- UK: 9,253 (93.7% of total)
- Morocco: 55, Italy: 45, Mexico: 44

**Main destination countries:**
- Morocco: 253 (86.64% internal rate)
- Nigeria: 251 (86.25%)
- Albania: 235 (88.01%)

**F7:** UK as central hub with network centrality 2.0 — star topology confirmed.

**F8:** Morocco, Nigeria and Albania are not classic tax havens but jurisdictions with less optimized banking infrastructure — longer processing time as a tactical advantage for laundering.

### 4.6 Currency Conversion

| | With conversion | Without conversion |
|---|---|---|
| Fraud rate | 76.99% | 41.45% |
| Total txns | 4,750 | 14,996 |
| Total fraud amount | 76,125,652 | 324,596,383 |

**F9:** Two operator profiles — conservative (with conversion, lower volume, more complex) and aggressive (without conversion, higher volume, shorter cycle).

**F10:** Similar medians across all payment types with conversion (140–6,904 USD) — fraud mimics normal amounts regardless of method.

### 4.7 Laundering Routes

- Ghost entry accounts identified: 473
- Accumulation nodes identified: 15
- Direct connection between nodes: 0

**F11:** More entries than exits — smurfing signature. 473 ghost accounts converging toward 15 accumulation nodes.

**F12:** No direct connection between nodes in balanced sample. Documented limitation — inter-layer connections require the full 9.5M transaction dataset.

### 4.8 Temporal Patterns

**Hourly:**
- Fraudulent activity peak at 07:00 (60.82%)
- Early morning 04:00: highest average amount (33,244 USD)

**Day of week:**
- Wednesday: average amount 62,094 USD
- Sunday: average amount 53,639 USD

**F13/F14:** Temporal patterns with methodological limitation due to balanced sample.

---

## 5. Risk Flag Construction

### 5.1 Behavioral Score (0 to 1)

| Condition | Score |
|---|---|
| Amount > 25K only | 0.10 |
| Frequency > 7 only | 0.50 |
| Suspicious typology only | 0.40 |
| Amount + Frequency | 0.60 |
| Frequency + Typology | 0.90 |
| Amount + Typology | 0.50 |
| All three conditions | 1.00 |

### 5.2 Payment Type Flag (Binary 0/1)

Cash Deposit, Cash Withdrawal or Cross-border → 1

### 5.3 Conversion Flag (Binary 0/1)

Payment_currency ≠ Received_currency → 1

### 5.4 Geographic Flag (Graduated 0 to 1)

Weights based on % of total frauds per country:

**Main destinations:**
- Morocco, Nigeria, Albania → 0.85
- Mexico, UAE, Turkey, Pakistan → 0.75
- Austria, Netherlands, India, Italy → 0.60
- Germany, USA, Spain, Japan → 0.40

**Bonus:** +0.15 if both origin AND destination are high-risk (maximum 1.0)

### 5.5 Weighted Total Score

| Component | Weight |
|---|---|
| score_comportamental | 40% |
| flag_tipo_pago | 20% |
| flag_conversion | 15% |
| flag_geografica | 25% |

### 5.6 Threshold Distribution

| Threshold | Alerts | TP | FP | FN | Precision | Recall |
|---|---|---|---|---|---|---|
| 0.3 | 11,349 | 9,641 | 1,708 | 232 | 85.0% | 97.7% |
| 0.5 | 7,074 | 6,142 | 932 | 3,731 | 86.8% | 62.2% |
| 0.6 | 4,688 | 4,556 | 132 | 5,317 | 97.2% | 46.1% |
| 0.7 | 3,933 | 3,933 | 0 | 5,940 | 100.0% | 39.8% |

**Selected threshold: 0.3** — compliance criterion: minimize FN over FP.

---

## 6. Modeling

### 6.1 Train/Test Split

| Set | Records | Frauds |
|---|---|---|
| Training (80%) | 15,796 | 1,580 |
| Test (20%) | 3,950 | 1,975 |

### 6.2 Model Comparison

| Model | AUC-ROC | Precision | Recall | F1 | FN | FP |
|---|---|---|---|---|---|---|
| RF Baseline | 0.8650 | 0.7679 | 0.7858 | 0.7768 | 423 | 469 |
| RF + Forensic | 0.9996 | 0.9924 | 0.9944 | 0.9934 | 11 | 15 |
| **XGBoost + Forensic** | **0.9999** | **0.9934** | **0.9975** | **0.9955** | **5** | **13** |

### 6.3 Selected Model: XGBoost + Forensic Features

**Rationale:**
- 98.8% reduction in FN (423 → 5)
- 97.2% reduction in FP (469 → 13)
- In banking compliance the cost of an FN exceeds the cost of an FP — absolute priority in minimizing undetected fraud
- The 13 FP represent manageable additional investigations in production

---

## 7. Limitations

| Limitation | Description | Impact |
|---|---|---|
| Balanced sample | 50/50 artificial distorts rates | Thresholds require recalibration in production |
| No account history | Complete routes not traceable | Inter-layer connections undetectable |
| Synthetic dataset | Simpler patterns than real fraud | Lower production performance possible |
| Time window | No complete cycle visibility | Deferred extraction not observable |

---

## 8. Future Work

- Analysis with full dataset (9.5M txns) for route tracing
- Threshold calibration without balanced sample
- Account-level graph analysis
- Validation with real financial institution data
- TMS production system integration

---

## 9. Technologies

- Python 3.14 · pandas · numpy · scikit-learn 1.8.0 · XGBoost 3.0.1
- SQLite · NetworkX 3.6.1 · matplotlib
- Anaconda · VS Code · Jupyter Notebooks

---

**Sebastián Ramos**
*Data Scientist · Financial Forensics & Fraud Detection Specialization*
*Methodology: Forensic-first analysis — domain reasoning before statistical exploration*
