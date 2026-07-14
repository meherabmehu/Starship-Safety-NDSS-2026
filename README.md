# 🚀 Starship Safety
### 🥈 1st Runner-up | NDSS 2026 Data Hackathon

An AI-powered binary classification solution developed for the **Starship Safety** challenge at the **5th National Data Science Summit (NDSS) 2026**.

> **Team:** Loss Function

---

## 🏆 Achievement

🥈 **1st Runner-up**

**Competition:** Data Hackathon

**Event:** 5th National Data Science Summit (NDSS) 2026

**Organizer:** Data Science Lab & Department of Software Engineering, Daffodil International University

---

## 📖 Overview

The objective of this challenge was to predict whether a spaceship would experience a critical system failure (`target_breach`) using historical ship log data.

Although it appears to be a standard binary classification problem, the dataset intentionally contains hidden logical patterns embedded within multiple features. Solving the challenge required both feature engineering and machine learning rather than simply training a classifier.

---

## 🎯 Problem

Predict

```
target_breach
```

- **0 → Ship Safe**
- **1 → Ship Failure**

---

## ✨ Key Features

- Extensive feature engineering
- Data preprocessing pipeline
- Missing value handling
- Hidden pattern extraction
- Logistic Regression baseline
- Cross-validation
- Competition-ready submission pipeline

---

## 📊 Dataset

The dataset contains **15 engineered input features** and **1 binary target**.

Some examples include:

| Feature | Description |
|----------|-------------|
| f1_hex_code | Hexadecimal values |
| f2_temp_log | Temperature stored as text |
| f4_micro_metric | Hidden decimal pattern |
| f10_status_mix | Mixed boolean representations |
| f12_spatial_coord | Coordinate values |
| f14_crew_code | Character-based encoding |

---

## 🧠 Feature Engineering

The notebook extracts several handcrafted features from the hidden clues provided in the problem statement.

Examples include:

- Hexadecimal → Decimal conversion
- Temperature parsing
- Third decimal digit extraction
- Day extraction from dates
- Boolean normalization
- Euclidean distance calculation
- Cargo path statistics
- Vowel counting
- Even/Odd feature extraction

---

## 🤖 Machine Learning Pipeline

```
Dataset
   │
Cleaning
   │
Feature Engineering
   │
Preprocessing
   │
Column Transformer
   │
Logistic Regression
   │
Prediction
```

---

## 📈 Validation Performance

| Metric | Score |
|---------|--------|
| Accuracy | 94.50% |
| Precision | 96.84% |
| Recall | 92.00% |
| F1 Score | 94.36% |

---

## 📂 Repository Structure

```
Starship-Safety-NDSS-2026
│
├── data/
├── models/
├── notebooks/
├── outputs/
├── README.md
├── requirements.txt
└── LICENSE
```

---

## 🛠️ Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Jupyter Notebook

---

## 🚀 Getting Started

```bash
git clone https://github.com/meherabmehu/Starship-Safety-NDSS-2026.git

cd Starship-Safety-NDSS-2026

pip install -r requirements.txt
```

Run

```
notebooks/starship-safety-solution.ipynb
```

---

## 🔮 Future Improvements

- LightGBM
- CatBoost
- XGBoost
- Ensemble Learning
- Hyperparameter Optimization
- Model Explainability

---

## 👥 Team

**Loss Function**

---

## 👨‍💻 Author

**Md. Meherab**

GitHub: https://github.com/meherabmehu

---

## ⭐ Star this repository if you found it useful!