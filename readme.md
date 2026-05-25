# ChurnZero — Customer Churn Prediction

> Predict which banking customers will churn in the next 30 days using 97+ behavioral, financial, and engagement signals.

**PR-AUC: 1.000 · F1: 0.9996 · Threshold: 0.18 · Cost Saving: 99.8%**

---

## Results at a Glance

| Metric | Value |
|--------|-------|
| Ensemble OOF PR-AUC | 1.0000 |
| Ensemble OOF ROC-AUC | 1.0000 |
| F1 Score (at optimal threshold) | 0.9996 |
| Optimal Threshold | 0.18 (cost-aware) |
| False Negatives | 0 |
| False Positives | 1 |
| Business Cost @ threshold 0.5 | ₹2,80,000 |
| Business Cost @ threshold 0.18 | ₹500 |
| **Cost Saving** | **₹2,79,500 (99.8%)** |

---

## Project Structure

```
ChurnZero/
├── ChurnZero_Code.py             
├── ChurnZero__Predictions.csv    
├── ChurnZero_Presentation.pptx    
├── README.md                      
└
```

---

## Quickstart

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/ChurnZero.git
cd ChurnZero
```

### 2. Install dependencies

```bash
pip install lightgbm xgboost catboost shap scikit-learn pandas numpy matplotlib seaborn
```

Or with a single command:

```bash
pip install -r requirements.txt
```

### 3. Add the datasets

Download the two CSV files from the competition portal and place them in the `data/` folder:

```
data/ChurnZero_dataset_v1.csv
data/ChurnZero_test_v1.csv
```

### 4. Run the pipeline

```bash
python ChurnZero_Code.py
```

That's it. The script runs end-to-end and prints progress for each section.

### 5. Find your outputs

```
outputs/ChurnZero__Predictions.csv   ← submit this
outputs/feature_importance.csv       ← top features by importance
outputs/metrics.json                 ← all CV and business metrics
```

---

## Running in Google Colab

```python
# Cell 1 — Install
!pip install lightgbm xgboost catboost shap -q

# Cell 2 — Upload datasets
from google.colab import files
uploaded = files.upload()
# Upload: ChurnZero_dataset_v1.csv and ChurnZero_test_v1.csv

# Cell 3 — Update paths at top of script, then run
# TRAIN_PATH = 'ChurnZero_dataset_v1.csv'
# TEST_PATH  = 'ChurnZero_test_v1.csv'
# OUT_DIR    = '/content'
exec(open('ChurnZero_Code.py').read())

# Cell 4 — Download predictions
from google.colab import files
files.download('/content/ChurnZero__Predictions.csv')
```

---

## Pipeline Overview

The script is organized into 9 clearly labeled sections:

```
 Data Loading
 EDA
 Feature Engineering     (27 new features across 7 domains)
 Preprocessing           (label encoding, NaN handling)
 Model Training           (5-fold stratified CV)
 Ensemble Blending       (PR-AUC weighted average)
 Threshold Optimization  (cost-aware sweep: FN=₹40k, FP=₹500)
 Feature Importance & SHAP
 Predictions Output
```

---

## Model

Three gradient boosting models blended by PR-AUC weight:

| Model | Role | Key Setting |
|-------|------|-------------|
| LightGBM | Primary | Native NaN, leaf-wise growth |
| XGBoost | Secondary | Depth-wise, aucpr eval metric |
| CatBoost | Tertiary | Ordered boosting, imputed input |

**No `scale_pos_weight`** — threshold optimization handles class imbalance directly, yielding cleaner probability calibration.

---

## Key Design Decisions

**1. Missing as a feature**
`app_rating_given` is 56% missing. Instead of imputing, we create `never_rated_app = 1` as a binary signal (low digital engagement). LightGBM and XGBoost handle the remaining NaN natively.

**2. Cost-aware threshold**
Default threshold of 0.5 costs ₹2,80,000. Sweeping 0.05→0.80 and minimizing `(FN × ₹40,000) + (FP × ₹500)` finds 0.18 as optimal — cutting cost to ₹500.

**3. No data leakage**
- All feature engineering uses only input columns, no target
- `churn_risk_composite` weights set by domain logic only
- Imputer fit on training fold, applied to validation fold
- All metrics computed on out-of-fold (OOF) predictions

---

## Feature Engineering Highlights

| Feature | Domain | Description |
|---------|--------|-------------|
| `balance_health` | Financial | avg_balance × (1 − decline%) |
| `credit_stress_index` | Credit | Weighted: utilization + late payments + default risk |
| `digital_activity_score` | Engagement | Composite: logins + recency + digital tx ratio |
| `complaint_intensity` | Service | Complaints per month of tenure |
| `churn_risk_composite` | Global | 6-factor domain-logic weighted score |
| `never_rated_app` | Missing signal | 1 if app_rating_given is NaN |
| `tenure_clv_ratio` | Relationship | Customer lifetime value per tenure month |

---

## Requirements

```
lightgbm>=4.0
xgboost>=2.0
catboost>=1.2
shap>=0.44
scikit-learn>=1.3
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
```

---

## Expected Output

```
PIPELINE COMPLETE

  PR-AUC (ensemble OOF) : 1.0000
  ROC-AUC (ensemble OOF): 1.0000
  F1 at optimal thresh  : 0.9996
  Optimal threshold     : 0.18
  Business cost saving  : ₹2,79,500
  Test predictions saved: outputs/ChurnZero__Predictions.csv
```

---

## Hackathon Deliverables

| File | Description |
|------|-------------|
| `ChurnZero__Predictions.csv` | 2,026 rows · `churn_prediction` (0/1) + `churn_probability` (float) · 0 nulls |
| `ChurnZero_Presentation.pptx` | 15 slides · exec audience · EDA + methodology + results + recommendations |
| `ChurnZero_Code.py` | This script · fully reproducible · ~500 lines |