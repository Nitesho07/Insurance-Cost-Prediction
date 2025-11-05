# 🩺 Insurance Cost Prediction Project

## 📝 Overview

This project is a complete machine learning workflow to predict medical insurance costs based on personal attributes. The notebook covers the entire process, from initial data loading and exploratory analysis to data cleaning, feature engineering, and training a predictive model.

The final model is a **Linear Regression** that predicts a user's insurance charges based on their key attributes.

---
## ✅ Project Status

**Completed.**

This repository contains the complete project, which includes:
* A thorough exploratory analysis of the dataset.
* Data cleaning and preprocessing.
* Feature engineering and feature selection.
* A trained `LinearRegression` model with performance evaluation.
* A functional script to predict new data from user input.

---
## 📁 Dataset

The project uses the `insurance.csv` dataset, which contains 7 personal attributes and the associated medical costs billed by a health insurance provider.

---
## 🛠️ Analysis & Model Workflow

1.  **Exploratory Data Analysis (EDA):** The dataset was inspected and visualized using histograms, boxplots, and a correlation heatmap to understand feature distributions and their relationships with insurance `charges`.

2.  **Data Cleaning & Preprocessing:**
    * Duplicate rows were removed.
    * Categorical features (`sex`, `smoker`) were mapped to binary values (0/1).
    * The `region` feature was one-hot encoded.

3.  **Feature Engineering & Selection:**
    * A new categorical feature, `bmi_category`, was created by binning the `bmi` values into 'Underweight', 'Normal', 'Overweight', and 'Obese' categories. These were then one-hot encoded.
    * **Pearson Correlation** (for numeric features) and **Chi-Square Test** (for categorical features) were used to find the most significant predictors.
    * The final features selected for the model were: `age`, `is_female`, `bmi`, `is_smoker`, and `bmi_category_Obese`.

4.  **Feature Scaling:** `StandardScaler` was applied to the final numeric features (`age`, `bmi`) to normalize their scale before training.

---
## 🚀 Model & Results

* **Model:** A `LinearRegression` model was trained on the selected and processed features.
* **Performance:** The final model achieved an **R-squared (R²) score of 80.05%** on the test set, indicating it can explain approximately 80% of the variance in insurance charges.

---
## ▶️ How to Run

1.  Clone this repository to your local machine.
2.  Install the required libraries (Pandas, NumPy, Seaborn, Matplotlib, Scikit-learn).
3.  Open and run the `insurance_analysis.ipynb` file in a Jupyter environment to see the complete analysis, model training, and evaluation.
4.  The final cells of the notebook contain functions that allow you to interactively enter a new user's information and receive a predicted insurance cost.