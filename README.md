# 📊 Telco Customer Churn Analysis & Predictive Modeling (Python & SQL)

This repository contains an end-to-end data analysis and machine learning project examining telecommunications customer churn, featuring exploratory data analysis, SQL revenue leakage queries, and predictive modeling using Python.

## 📂 Repository Structure & Tech Stack
* **Files:** Includes Jupyter notebooks (`telco_churn_analysis.ipynb`), SQL scripts (`ecommerce_queries.sql`), model evaluation tables, JSON summaries, and visual charts (`churn_drivers.png`, `model_importance.png`).
* **Stack:** Python 3, SQL, Pandas, NumPy, Matplotlib, and Scikit-Learn.

## 🔍 Key Insights & Machine Learning
* **Attrition Drivers:** Month-to-month contracts (42.71% churn), new tenure under 1 year (48.28% churn), fiber optic internet service, and electronic check payments represent the highest risk factors.
* **Model Comparison:** Evaluated models include Gradient Boosting (Selected, Test ROC-AUC: 0.843), Logistic Regression (Test ROC-AUC: 0.842), and Random Forest (Test ROC-AUC: 0.841).
* **Top Features:** Contract type, tenure, and internet service are the most significant predictors of customer churn.

## 🚀 How to Run
Clone the repository and install the required dependencies (`pandas`, `numpy`, `matplotlib`, `scikit-learn`) to execute the analysis and SQL queries.
