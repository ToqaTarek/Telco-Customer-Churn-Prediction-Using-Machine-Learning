# 📊 Customer Churn Prediction — Telco Customer Churn

A complete, end-to-end churn analysis and prediction project built on the [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn), structured as a real consulting deliverable rather than an academic exercise.

---

## 🎯 Project Overview

Customer churn is one of the most critical metrics for subscription-based businesses. This project analyzes a telecom company's customer data to:

- Identify the key drivers behind customer churn
- Build and compare machine learning models to predict at-risk customers
- Translate findings into actionable retention strategies for the business team

---

## 📁 Repository Structure

```
├── Telco_Customer_Churn_Prediction.ipynb   # Main analysis notebook
├── WA_Fn-UseC_-Telco-Customer-Churn.csv    # Dataset (download from Kaggle)
├── requirements.txt                        # Python dependencies
├── images/                                  # Exported charts from the notebook
│   ├── churn_distribution.png
│   ├── churn_by_contract.png
│   ├── correlation_heatmap.png
│   ├── roc_curve_comparison.png
│   └── feature_importance.png
└── README.md
```

---

## 📦 Dataset

- **Source:** [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Size:** 7,043 customers × 21 attributes
- **Target variable:** `Churn` (Yes/No)

> ⚠️ The dataset is not included in this repo due to Kaggle's licensing. Download it from the link above and place the CSV file in the project's root directory before running the notebook.

---

## 🧰 Tech Stack

- **Python 3.10+**
- `pandas`, `numpy` — data manipulation
- `matplotlib`, `seaborn` — visualization
- `scikit-learn` — machine learning (Logistic Regression, Random Forest)

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/ToqaTarek/telco-churn-prediction.git
   cd telco-churn-prediction
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Download the dataset from Kaggle and place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the project root.

4. Launch the notebook:
   ```bash
   jupyter notebook Telco_Customer_Churn_Prediction.ipynb
   ```

5. Run all cells from top to bottom.

---

## 📋 Notebook Structure

| Section | Description |
|---|---|
| 1. Business Understanding | The business problem and why churn matters |
| 2. Project Objectives | Defined goals and success criteria |
| 3. Data Loading | Importing libraries and the dataset |
| 4. Data Exploration | Initial structure, types, and quality checks |
| 5. Data Cleaning | Fixing data types, handling missing values |
| 6. Exploratory Data Analysis | Churn distribution, contract type, tenure, monthly charges, internet service, payment method — each with business interpretation |
| 7. Feature Engineering | Tenure grouping, encoding, scaling, train/test split |
| 8. Model Building | Logistic Regression & Random Forest |
| 9. Model Evaluation | Accuracy, Precision, Recall, F1, ROC-AUC, confusion matrix, feature importance |
| 10. Business Insights | Key findings translated for executives |
| 11. Actionable Recommendations | Prioritized retention strategies |
| 12. Conclusion | Executive summary, key findings, strategic recommendations |

---

## 🔑 Key Findings

- **~26.5%** overall churn rate
- **Month-to-month contracts** churn at ~42% vs. ~3% for two-year contracts
- **The first 12 months** of customer tenure carry the highest churn risk
- **Fiber optic** customers churn more despite paying premium prices
- **Electronic check** users churn at nearly 3x the rate of automatic-payment users

---

## ✅ Model Performance

Both **Logistic Regression** (interpretable baseline) and **Random Forest** (higher predictive power) were trained and evaluated using Accuracy, Precision, Recall, F1 Score, and ROC-AUC — see the notebook for full results and the ROC curve comparison.

---

## 💡 Strategic Recommendations

1. Launch a contract conversion campaign (month-to-month → annual)
2. Build a structured onboarding program for the first 12 months
3. Conduct a fiber service value review and introduce premium bundles
4. Drive automatic payment adoption through incentives
5. Operationalize the churn model as a monthly retention-scoring tool

---

## 📄 License

This project uses a publicly available dataset for educational purposes. Feel free to fork, adapt, and use this project as a template for your own churn analysis work.
