# 💾 Hard Drive Failure Prediction (Predictive Maintenance)

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![CatBoost](https://img.shields.io/badge/catboost-FFBC00?style=for-the-badge&logo=catboost&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)

Project focused on predicting HDD failures 7 days in advance using **Backblaze Hard Drive Stats** (2024-2025). The core objective is to maximize **Recall** to prevent critical data loss in cloud infrastructure.

---

## 🚀 Key Achievements
*   **Recall: 0.93** — Successfully identified **93%** of failing drives before the actual crash.
*   **Target Engineering** — Implemented a 7-day look-ahead window to capture degradation patterns.
*   **Advanced Feature Engineering** — Created rolling statistics (Mean, Std, Diffs) that significantly outperformed raw S.M.A.R.T. metrics.
*   **Business-Driven Optimization** — Tuned the decision threshold to **0.2287** to minimize catastrophic False Negatives.

---

## 📊 Performance Analysis

### 1. Confusion Matrix
The model demonstrates high sensitivity to failures. In the test set, **52 out of 56** failures were correctly predicted, with only **4** missed cases (False Negatives).

<p align="center">
  <img src="images/confusion_matrix.png" width="600" alt="Confusion Matrix">
</p>

### 2. Precision-Recall & Threshold Tuning
Predictive maintenance is a high-imbalance task. Precision is deliberately sacrificed to ensure maximum data safety. The optimal threshold was selected to maximize Recall before a significant drop in Precision occurs.

| Metric | Value |
| :--- | :--- |
| **Recall** | **0.93** |
| **Precision** | 0.02 |
| **Optimal Threshold** | 0.2287 |

<p align="center">
  <img src="images/pr_curve.png" width="450" alt="PR Curve">
  <img src="images/threshold_tuning.png" width="450" alt="Threshold Tuning">
</p>

---

## 🛠 Feature Engineering Insights
Temporal patterns (how a drive's health changes over time) proved to be more predictive than static daily snapshots. 

*   **Top Predictor:** `smart_197_raw` (Current Pending Sector Count).
*   **Engineered Value:** `smart_187_std` and `smart_187_7d_mean` showed higher importance than raw S.M.A.R.T. 187 values, proving that the *stability* of the error rate is a critical signal.

<p align="center">
  <img src="images/feature_importance.png" width="700" alt="Feature Importance">
</p>

---

## 🧰 Tech Stack
*   **Algorithm:** CatBoost (Gradient Boosting)
*   **Data Processing:** Pandas, NumPy
*   **Visualization:** Matplotlib, Seaborn
*   **Environment:** Google Colab

## 🏁 Conclusion
This model serves as a reliable early-warning system. By detecting **9 out of 10** failing drives, it allows data center operations to initiate proactive data migration, significantly reducing the risk of catastrophic data loss.