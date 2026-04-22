# 📊 Business Vitality Prediction (Machine Learning)

## 📌 Project Overview
This project builds a **multiclass machine learning model** to predict the **financial health of small and medium businesses** (Low / Medium / High).

The approach combines **demographic, financial, and behavioral data** to provide a robust framework for decision-making in emerging economies.

📄 Full report: see attached PDF.

---

## 🎯 Objectives
- Analyze business financial health using **EDA**
- Build and compare **classification models**
- Identify key drivers of **business resilience**
- Support decisions for **lenders and policymakers**

---

## 📊 Dataset
- Multidimensional dataset of businesses
- Features include:
  - Demographics (owner age, business age)
  - Financial indicators (turnover, expenses)
  - Behavioral factors (attitudes, record keeping)
  - Digital finance usage

⚠️ Challenges:
- Class imbalance (few “High” cases)
- Missing values
- Self-reported variables (bias risk)

---

## ⚙️ Methodology

### 🔹 Data Preprocessing
- Removed duplicates
- Dropped high-missing variable (>50%)
- Imputation:
  - Median (numeric)
  - Mode (categorical)

### 🔹 Feature Engineering
- Resilience score
- Digital finance score
- Business efficiency
- Financial ratios

➡️ Key insight: engineered features significantly improved performance.

---

## 🤖 Models Implemented
- Random Forest ✅ (best)
- XGBoost
- LightGBM
- Decision Tree
- KNN

---

## 🔧 Training Setup
- Multiclass classification
- Evaluation metrics:
  - ROC-AUC (primary)
  - Accuracy, Precision, Recall, F1
  - Cohen’s Kappa

---

## 📈 Results

### 🏆 Best Model: Random Forest (Simulated Annealing)
- Accuracy: ~0.879
- ROC-AUC: ~0.859 (test), ~0.934 (CV tuning)

➡️ As shown in ROC curves (page 11), strong discrimination across classes.

### 📊 Performance Insights
- Ensemble models dominate
- KNN underperforms
- Class imbalance affects recall for “High” class

---

## 🔍 Feature Importance
Top predictors:
1. Funeral insurance  
2. Financing type (engineered)  
3. Credit card ownership  
4. Financial cushion ratio  
5. Business efficiency  

➡️ Feature engineering plays a critical role.

---

## ⚠️ Limitations
- Class imbalance
- Country-specific challenges (heterogeneity)
- Self-reported bias

---

## 💡 Key Insights
- Financial health is **multidimensional**
- Digital finance strongly improves outcomes
- Behavioral and attitudinal variables matter

---

## 🚀 Future Work
- Handle imbalance (SMOTE / weighting)
- Add macroeconomic indicators
- Improve generalization across countries

---

## 🛠️ Tech Stack
- R / R Markdown  
- tidymodels  
- LightGBM, XGBoost, Random Forest  
- ggplot2, dplyr  

---

## 📂 Repository Structure
```
├── code.Rmd
├── report.pdf
├── README.md
```

---

## ▶️ How to Run
```bash
git clone https://github.com/your-username/your-repo.git
```

```r
install.packages(c("tidymodels","dplyr","ggplot2"))
```

```r
rmarkdown::render("code.Rmd")
```

---

## 👤 Author
Amine Ahmed  
ENSSEA – Data / Actuarial  

---

## ⭐ Final Note
This project demonstrates how machine learning can support **financial risk assessment and business sustainability analysis** in emerging economies.
