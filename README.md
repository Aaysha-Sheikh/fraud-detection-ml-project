# Fraud Detection in Financial Transactions

## 📌 Project Overview
This project builds an **end-to-end fraud detection system** using a dataset of **6.3M+ financial transactions**.  
The work covers **data cleaning, exploratory analysis, feature engineering, Gradient Boosting, and Deep Learning (MLP)**.  
The focus is on not only achieving high accuracy but also deriving **business insights and actionable strategies** to prevent fraud.

---

## 🔹 Features
- **Data Cleaning:** Removed redundant/collinear features, verified no missing values.  
- **Feature Engineering:**  
  - `balanceDiffOrig` (sender balance difference)  
  - `balanceDiffDest` (receiver balance difference)  
  - Time-based features: `hour`, `day`  
  - One-hot encoding for transaction `type`  
- **EDA Insights:**  
  - Fraud occurs only in **TRANSFER** and **CASH_OUT** transactions.  
  - Fraud amounts are typically much larger.  
  - Balance inconsistencies strongly indicate fraud.  
  - Fraud spikes during early hours (3–6) and at the end of the month.  
- **Models Implemented:**  
  - Gradient Boosting (HistGradientBoostingClassifier)  
  - Deep Learning (PyTorch MLP baseline)  
- **Evaluation Metrics:** ROC-AUC, PR-AUC, Confusion Matrix, Top-K Precision/Recall, Captured Fraud Amount.  

---

## 📊 Results

### Gradient Boosting
- **ROC-AUC:** 1.0000  
- **PR-AUC:** 0.9962  
- **Recall (Fraud):** 99.9%  
- **Precision (Fraud):** 97.6%  
- **Business Impact:** Reviewing just **0.5% of transactions** captured **42% of total fraud money** with precision 99.8%.  

### Deep Learning (MLP in PyTorch)
- **ROC-AUC:** 0.9757  
- **PR-AUC:** 0.7837  
- **Recall (Fraud):** 99.9%  
- **Precision (Fraud):** 4.1% (lower overall)  
- **Business Impact:** Reviewing **0.5% of transactions** captured **85.7% of total fraud money** with perfect precision at Top-K.  

### Key Comparison
- Gradient Boosting is superior for **balanced classification performance**.  
- Deep Learning is useful for **ranking high-value frauds** and maximizing captured fraud amount.  

---

## 📈 Business Recommendations
- Deploy **real-time fraud scoring** using Gradient Boosting.  
- Apply **step-up authentication** for large/unusual transfers.  
- Use **velocity checks** to block rapid repeated transactions.  
- Combine ML predictions with **simple rules** (e.g., block zero-balance outgoing transfers).  
- Monitor model performance using **Recall@K, Precision@K, Captured Fraud Amount**.  

---

## 📂 Repository Contents
- `fraud_detection_project.ipynb` → Full notebook with code, plots, and analysis.  
- `requirements.txt` → Dependencies for running the notebook.  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/fraud-detection-financial-transactions.git
   cd fraud-detection-financial-transactions
