# 🧠 AI-Driven Health Risk Score Prediction System  
Predicting an individual's health risk score using Machine Learning based on biometric & lifestyle features.

---

## 📍 Project Overview

This project builds a **Machine Learning Regression model** to estimate a person's **Health Risk Score** using physiological and lifestyle parameters such as:

- Age, BMI, Blood Pressure, Cholesterol, Glucose, Insulin
- Heart Rate, Activity Level, Diet Quality
- Smoking & Alcohol Intake

The goal is to develop a model that assists in **preventive healthcare analytics** by identifying high-risk individuals early.

---

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA)
- Train multiple regression models
- Evaluate performance using regression metrics
- Compare models and choose the best one
- Tune XGBoost for advanced performance insights

---

## 💡 Key Features

✔️ End-to-end ML workflow  
✔️ Data cleaning, scaling, encoding  
✔️ Model comparison  
✔️ Health-focused dataset  
✔️ Visualizations & insights  

---

## 📂 Dataset Description

| Feature | Meaning |
|--------|--------|
age | Person’s age |  
bmi | Body Mass Index |  
blood_pressure | Systolic BP level |  
cholesterol | Cholesterol level |  
glucose | Blood sugar level |  
insulin | Insulin level |  
heart_rate | Heart beats per minute |  
activity_level | Physical activity score |  
diet_quality | Nutritional quality score |  
smoking_status | Smoker / Non-smoker |  
alcohol_intake | Amount consumed |  
**health_risk_score (Target)** | Overall health-risk score |

Dataset used: **Synthetic medical dataset generated for educational ML purposes.**

---

## 🧠 Machine Learning Models Used

- Linear Regression  
- Ridge / Lasso Regression  
- **Random Forest Regressor** ✅ *(Best generalization)*
- **XGBoost Regressor** *(Advanced tuning)*  
- Train-Test Split + Evaluation

---

## 📈 Model Performance

### ✅ **Final Selected Model: Random Forest**

| Metric | Score |
|---|---|
Training R² | **0.87**  
Testing R² | **0.76**  

**Interpretation:**  
The model generalizes well without overfitting. Best balance of accuracy & stability.

---

### 🚀 **XGBoost Model (Advanced Testing)**

| Metric | Score |
|---|---|
Training R² | **0.97**  
Testing R² | **0.70**  
MSE | **141.38**  
RMSE | **11.89**  

**Interpretation:**  
XGBoost fits training strongly but shows **mild overfitting** — can be improved with tuning.

---

## 📦 Installation & Usage

### ✅ Clone the Repository

```bash
git clone <your-github-link>
cd ML_Regression_Exercise5
