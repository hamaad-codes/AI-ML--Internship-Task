# Task 3: Heart Disease Prediction

This directory contains the code, dataset, and documentation for Task 3 of the AI/ML internship.

## Task Objective
The objective of this task is to build a binary classification model to predict whether a patient has heart disease based on demographic, clinical, and physiological characteristics.

## Dataset Used
* **Dataset Name:** Heart Disease Dataset
* **File:** [heart.csv](file:///c:/Users/hamaa/Downloads/AIML%20internship%20tasks/Task_3_Heart_Disease_Prediction/heart.csv)
* **Size:** 918 rows, 12 columns
* **Features:**
  * `Age` (Numerical)
  * `Sex` (Categorical: M/F)
  * `ChestPainType` (Categorical: TA, ATA, NAP, ASY)
  * `RestingBP` (Numerical)
  * `Cholesterol` (Numerical)
  * `FastingBS` (Binary: 0/1)
  * `RestingECG` (Categorical: Normal, ST, LVH)
  * `MaxHR` (Numerical)
  * `ExerciseAngina` (Categorical: Y/N)
  * `Oldpeak` (Numerical)
  * `ST_Slope` (Categorical: Up, Flat, Down)
  * `HeartDisease` (Target Binary Class: 1 = Heart Disease, 0 = Normal)

## Data Cleaning & Feature Engineering
1. **Implausible Zero Identification:** During Exploratory Data Analysis, we identified that `RestingBP` and `Cholesterol` had minimum values of `0`. This is clinically impossible for living individuals.
2. **Imputation:**
   * Replaced the `0` values in `RestingBP` and `Cholesterol` with `NaN`.
   * Imputed these missing values using the robust **median** value of each respective column to maintain distribution shape without introducing outlier bias.
3. **Categorical Encoding:** One-hot encoded categorical columns (`Sex`, `ChestPainType`, `RestingECG`, `ExerciseAngina`, `ST_Slope`) to convert them into numeric features suitable for model training.

## Model Training & Evaluation
* **Model Applied:** Logistic Regression
* **Data Splitting:** 80/20 train/test split (randomly shuffled).
* **Metrics & Performance:**
  * **Accuracy Score:** 89.13%
  * **AUC (Area Under ROC Curve):** 0.9344

### Confusion Matrix
* **True Negatives (Normal correctly identified):** 71
* **True Positives (Heart Disease correctly identified):** 93
* **False Positives (Normal predicted as Heart Disease):** 11
* **False Negatives (Heart Disease predicted as Normal):** 9

## Key Findings & Feature Importance
The feature importance was evaluated by inspecting the absolute magnitude of the Logistic Regression coefficients. 

### Top Predictors of Heart Disease:
1. **Chest Pain Type:**
   * `ChestPainType_NAP` (Non-Anginal Pain) and `ChestPainType_ATA` (Atypical Angina) have the largest absolute coefficients and are **negatively** associated with heart disease. Patients exhibiting these pain types are significantly less likely to have heart disease compared to those showing asymptomatic chest pain (`ASY`).
2. **ST Slope:**
   * `ST_Slope_Up` is strongly **negatively** associated with heart disease. Conversely, flat or downslope ST segments on an ECG indicate higher risk.
3. **Sex:**
   * `Sex_M` (Male) has a strong **positive** coefficient, showing that male patients have a significantly higher risk of heart disease in this cohort.
4. **Fasting Blood Sugar:**
   * `FastingBS` has a strong **positive** coefficient, indicating that blood sugar levels above 120 mg/dl correlate heavily with increased risk.
