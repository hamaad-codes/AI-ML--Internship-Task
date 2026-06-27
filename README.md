# AI/ML Internship Tasks Repository

Welcome to the AI/ML Internship Tasks repository. This repository contains a collection of machine learning tasks completed during the internship, ranging from Exploratory Data Analysis (EDA) to Regression and Classification problems. 

Each task is organized into its own self-contained directory containing the Jupyter Notebook, datasets (where applicable), and a detailed task-specific explanation.

---

## Repository Structure

```
AIML internship tasks/
├── README.md (Global overview - this file)
├── .gitignore (Excludes temporary and unnecessary environment files)
├── Task_1_Iris_EDA/
│   ├── Task_1.ipynb (EDA Jupyter Notebook)
│   └── README.md (Detailed objective, methodology & findings)
├── Task_2_Stock_Price_Prediction/
│   ├── Task_2.ipynb (Regression modeling & comparison)
│   └── README.md (Detailed evaluation metrics & comparison)
└── Task_3_Heart_Disease_Prediction/
    ├── Task_3.ipynb (Classification pipeline & cleaning)
    ├── heart.csv (Patient medical dataset)
    └── README.md (Detailed cleaning, AUC ROC results & feature importance)
```

---

## Executive Summary of Tasks

### 📊 [Task 1: Exploratory Data Analysis (EDA) on Iris Dataset](file:///c:/Users/hamaa/Downloads/AIML%20internship%20tasks/Task_1_Iris_EDA)
* **Objective:** Explore the properties of the Iris dataset, identify patterns, and visualize feature distributions and separations across flower species.
* **Dataset:** Iris dataset (150 rows, 5 features) loaded via `seaborn`.
* **Models Applied:** None (Exploratory Analysis only).
* **Key Findings:** 
  * The **Setosa** species is completely linearly separable from **Versicolor** and **Virginica** based on petal features (length and width).
  * Petal width and length show a distinct bimodal distribution, whereas sepal features follow a unimodal normal distribution.
  * *Read the full analysis in [Task 1 README](file:///c:/Users/hamaa/Downloads/AIML%20internship%20tasks/Task_1_Iris_EDA/README.md).*

---

### 📈 [Task 2: Short-Term Stock Price Prediction](file:///c:/Users/hamaa/Downloads/AIML%20internship%20tasks/Task_2_Stock_Price_Prediction)
* **Objective:** Predict the next day's stock closing price of Apple Inc. (AAPL) using daily historical market features.
* **Dataset:** AAPL historical stock data (2020-01-01 to 2023-01-01) downloaded via `yfinance`.
* **Models Applied:** Linear Regression, Random Forest Regressor.
* **Key Results:**
  * **Linear Regression:** Mean Squared Error (MSE) = **10.71** | $R^2$ = **0.90**
  * **Random Forest Regressor:** Mean Squared Error (MSE) = **12.02** | $R^2$ = **0.89**
* **Key Findings:** 
  * Linear Regression slightly outperformed Random Forest Regressor. Simple parametric models are highly robust in capturing the strong linear relation between consecutive daily stock prices and avoid extrapolation limitations of decision tree models.
  * *Read the full analysis in [Task 2 README](file:///c:/Users/hamaa/Downloads/AIML%20internship%20tasks/Task_2_Stock_Price_Prediction/README.md).*

---

### 🩺 [Task 3: Heart Disease Prediction](file:///c:/Users/hamaa/Downloads/AIML%20internship%20tasks/Task_3_Heart_Disease_Prediction)
* **Objective:** Predict the presence of heart disease in patients based on clinical, demographical, and cardiovascular test features.
* **Dataset:** [heart.csv](file:///c:/Users/hamaa/Downloads/AIML%20internship%20tasks/Task_3_Heart_Disease_Prediction/heart.csv) (918 rows, 12 features).
* **Preprocessing & Data Cleaning:** 
  * Replaced impossible `0` values in `RestingBP` and `Cholesterol` with `NaN` and imputed them using their median values.
  * Performed One-Hot Encoding on categorical attributes (`Sex`, `ChestPainType`, `RestingECG`, `ExerciseAngina`, `ST_Slope`).
* **Models Applied:** Logistic Regression.
* **Key Results:**
  * **Accuracy:** **89.13%**
  * **AUC Score:** **0.9344**
* **Key Findings:** 
  * The model achieved excellent discriminative ability with a **0.9344 AUC**.
  * Feature importance analysis shows that atypical chest pain (`ATA`), non-anginal pain (`NAP`), and an upward ST slope (`ST_Slope_Up`) are strong indicators of a lower risk of heart disease.
  * Being Male (`Sex_M`) and having elevated Fasting Blood Sugar (`FastingBS`) are major risk predictors.
  * *Read the full analysis in [Task 3 README](file:///c:/Users/hamaa/Downloads/AIML%20internship%20tasks/Task_3_Heart_Disease_Prediction/README.md).*

---

## Setup & Execution

### Prerequisites
Ensure you have the required Python libraries installed:
```bash
pip install pandas numpy scikit-learn seaborn matplotlib yfinance
```

### Running the Notebooks
1. Navigate to the task directory of interest (e.g., `cd Task_3_Heart_Disease_Prediction`).
2. Launch Jupyter Notebook or Jupyter Lab:
   ```bash
   jupyter notebook
   ```
3. Open and run all cells in the respective `.ipynb` file.
