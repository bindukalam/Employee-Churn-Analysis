# 👔 Employee Churn Analysis

A Statistical Data Mining project that analyzes employee attrition patterns and builds 
predictive models to identify employees at risk of leaving an organization.

> **Course:** CDA541 – Statistical Data Mining  
> **Team:** Sreerag Venugopalan, Nitin Chandra Goud Viltapuram, Bindu Kalam  
> **Institution:** University at Buffalo  
> **Date:** December 2022

---

## 📌 Project Overview

Employee churn (attrition) is one of the most costly challenges organizations face. 
This project uses the **OSEMN data science pipeline** — Obtain, Scrub, Explore, Model, 
Interpret — to analyze HR data, identify key factors driving employee turnover, and 
build machine learning models to predict churn.

---

## 📂 Dataset

- **Source:** [HR Analytics Dataset – Kaggle](https://www.kaggle.com/ludobenistant/hr-analytics)
- **Size:** 14,999 employee records
- **Features:** 10 variables

| Column | Description |
|--------|-------------|
| `satisfaction_level` | Employee satisfaction score |
| `last_evaluation` | Last performance evaluation score |
| `number_project` | Number of projects assigned |
| `average_monthly_hours` | Average hours worked per month |
| `time_spend_company` | Years spent at the company |
| `work_accident` | Whether the employee had a work accident |
| `left` | Whether the employee left (target variable) |
| `promotion_last_5years` | Whether promoted in the last 5 years |
| `sales` | Department the employee belongs to |
| `salary` | Salary level (low / medium / high) |

---

## 🔬 Methodology – OSEMN Pipeline

1. **Obtain** – Collected HR dataset from Kaggle
2. **Scrub** – Cleaned and preprocessed the data
3. **Explore** – Performed EDA with visualizations and hypothesis testing
4. **Model** – Applied multiple classification algorithms
5. **Interpret** – Drew actionable business insights from results

---

## 📊 Exploratory Data Analysis

### Correlation Findings
- **Positive Correlations:**
  - Last evaluation ↔ Number of projects
  - Last evaluation ↔ Average monthly hours
  - Average monthly hours ↔ Number of projects
- **Negative Correlation:**
  - Satisfaction level ↔ Churn (lower satisfaction = higher churn)

### Hypothesis Testing
- **H₀:** No difference in satisfaction levels between employees who left and the overall workforce
- **Hₐ:** There IS a significant difference in satisfaction between churned and retained employees
- **Result:** Null hypothesis **rejected** — test score of **-39.109** fell outside the quantile range, confirming satisfaction level is a significant churn driver

### Key EDA Insights
- Salary and department are strong indicators of churn
- Employees with **2, 6, or 7 projects** showed high risk of leaving
- Satisfaction levels follow a **bimodal distribution** among churned employees
- Monthly hours show a **tri-modal distribution** pattern

---

## ⚙️ Feature Selection – Boruta Algorithm

Used the **Boruta Algorithm** for feature selection, which works by:
- Creating **shadow features** (randomized copies of original features)
- A feature is considered useful only if it performs better than the best randomized (shadow) feature
- Uses **binomial distribution** to statistically validate feature importance

---

## 🤖 Models & Results

| Model | Accuracy |
|-------|----------|
| Logistic Regression | 78.04% |
| Logistic Regression (10-Fold CV) | 78.44% |
| Decision Tree | **95.64%** |
| AdaBoost | 90.00% |

➡️ **Decision Tree** achieved the best accuracy at **95.64%**

---

## 💡 Key Interpretations

- Employees working **fewer than 150 hours/month** (underworked) tend to leave
- Employees working **more than 250 hours/month** (overworked) also tend to leave
- Employees with **extremely high or low performance ratings** contribute to high turnover
- **Low to medium salary** employees make up the majority of churned employees
- Employees with **4–5 years** at the company showed notably high turnover rates
- **Employee satisfaction** is the single best predictor of churn

---

## 🛠️ Technologies Used

- **Python** – Core programming language
- **Pandas / NumPy** – Data manipulation
- **Matplotlib / Seaborn** – Data visualization
- **Scikit-learn** – Machine learning models (Logistic Regression, Decision Tree, AdaBoost)
- **Boruta** – Feature selection

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `*.py` | Python scripts for EDA, feature selection, and modeling |
| `Project_ppt.pptx` | Full project presentation with visualizations |
| `README.md` | Project documentation |

---

## 📚 References

- [Employee Attrition Risk Assessment using Logistic Regression](http://rupeshkhare.com/wp-content/uploads/2013/12/Employee-Attrition-Risk-Assessment-using-Logistic-Regression-Analysis.pdf)
- [Boruta Algorithm Explained](https://towardsdatascience.com/boruta-explained-the-way-i-wish-someone-explained-it-to-me-4489d70e154a)
- [HR Analytics Dataset – Kaggle](https://www.kaggle.com/ludobenistant/hr-analytics)
