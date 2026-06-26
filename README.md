# ML-Based Vascular Access Thrombosis Prediction

A machine learning pipeline for predicting vascular access thrombosis within 6 months in hemodialysis patients using LightGBM, XGBoost, survival analysis, and multimodal clinical data.

## 📌 Project Overview

Vascular access thrombosis is one of the leading causes of vascular access failure in hemodialysis patients. Early identification of high-risk patients could enable closer monitoring and timely clinical intervention.

This project presents a proof-of-concept machine learning framework that integrates biological biomarkers, clinical variables, and vascular/hemodynamic features to predict thrombosis risk.

## 📊 Dataset

Synthetic cohort: 300 hemodialysis patients

### Features

* 🧬 20 Biological biomarkers
* 🩺 18 Clinical variables
* ❤️ 15 Vascular, mechanical, and hemodynamic features

### Target Variables

* Thrombosis within 6 months
* Time to event
* Event type (None, Partial Occlusion, Stenosis)

## 🧠 Machine Learning Pipeline

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* LightGBM
* XGBoost
* Cox Proportional Hazards Survival Analysis
* Model evaluation

## 📈 Results

### Model Performance

| Metric      | Score |
| ----------- | ----: |
| AUC         |  0.70 |
| Sensitivity |   74% |
| F1-score    |  0.56 |

### Key Biological Findings

The Cox survival analysis identified:

* Ferritin (P = 0.0076)
* ICAM-1 (P = 0.0327)

as the strongest biomarkers associated with vascular access thrombosis.

Biologically, elevated Ferritin may reflect systemic inflammation, while ICAM-1 reflects endothelial activation. Both are associated with biological processes that promote thrombosis.

## ⚠️ Limitations

* Synthetic dataset
* Limited cohort size (n = 300)
* Proof-of-concept study requiring validation on larger real-world patient datasets

## 🛠️ Technologies

* Python
* LightGBM
* XGBoost
* Scikit-learn
* Lifelines (Cox Survival Analysis)
* Pandas
* NumPy
* Matplotlib
* Seaborn

## 🚀 Future Work

* Validation on real-world clinical datasets
* External validation
* Explainable AI (SHAP)
* Hyperparameter optimization
* Calibration analysis
* Deployment as a clinical decision-support tool

---

Keywords: Machine Learning, Healthcare AI, Hemodialysis, Vascular Access, Thrombosis Prediction, LightGBM, XGBoost, Survival Analysis, Biomarkers, Cardiovascular Modeling.
