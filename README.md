# 🌍 Life Expectancy Analysis  
**A Data-Driven Project for Global Health Planning**

## 📌 Project Overview
Life expectancy varies significantly across countries, and policymakers often struggle to identify which health, social, and economic levers have the greatest impact on improving population longevity. This project applies **data analytics and machine learning** to identify the key determinants of life expectancy and build accurate predictive models using global health data.

Using a curated **WHO / United Nations country–year dataset (2000–2015)**, the project balances **interpretability, predictive accuracy, and policy relevance** to support evidence-based health planning, funding allocation, and performance monitoring.

---

## 🎯 Problem Statement
Despite major investments in healthcare and social development, large gaps in life expectancy persist between countries. Decision-makers require:
- Clear identification of the most influential drivers of life expectancy
- Reliable predictive tools to estimate life expectancy with limited indicators
- Practical insights to guide funding, intervention design, and performance monitoring

This project addresses these needs by quantifying relationships between health outcomes and socioeconomic indicators, and by building regression models with low prediction error.

---

## ❓ Research Questions
1. Which **health, social, and economic factors** most strongly determine life expectancy across countries?
2. How do **GDP, health expenditure, and development status** influence population longevity?
3. What role do **immunisation programs and lifestyle factors** play in improving life expectancy?
4. Can **machine learning models** deliver reliable predictions with low error and actionable insights for stakeholders?

---

## 🗂️ Dataset Description
- **Source:** World Health Organization (WHO) & United Nations (UN)
- **Coverage:** 193 countries, 2000–2015 (2,938 observations)
- **Target Variable:** Life Expectancy (years)

### Feature Domains:
- Health & mortality (Adult Mortality, HIV/AIDS, under-five deaths)
- Immunisation & disease control (Polio, Diphtheria, Hepatitis B)
- Socioeconomic factors (GDP, income composition, schooling)
- Health system inputs (Total health expenditure)
- Demographics (Country, development status)

---

## 🧹 Data Preparation & Feature Engineering
Extensive preprocessing was performed to ensure data quality and model reliability:

- Removed rows with missing life expectancy (target variable)
- Dropped population due to excessive missing values
- Applied **hierarchical median imputation** (country–year → year level)
- Detected and treated outliers using **IQR-based capping**
- Applied `log1p` transformation to reduce skewness
- Encoded categorical variables (`Country`, `Status`)
- Standardised continuous variables for model stability

### Feature Selection Methods:
- Correlation analysis
- Kruskal–Wallis H-test for categorical significance
- Tree-based feature importance analysis

A final set of **17 features** (15 numerical, 2 categorical) was selected for modelling.

---

## 🔍 Exploratory Data Analysis (EDA)
Key insights from EDA include:

- **Education and income composition** show strong positive relationships with life expectancy
- **Adult mortality and HIV/AIDS prevalence** are the strongest negative drivers
- Higher GDP is associated with longer life expectancy, with diminishing returns at high income levels
- Strong immunisation coverage (e.g. Hepatitis B, Polio) aligns with higher life expectancy
- Developing countries show greater variability and higher potential gains from targeted interventions

---

## 🤖 Modelling Approach

### Baseline Model
- Dummy regressor predicting median life expectancy
- RMSE ≈ 10 years (no predictive power, reference only)

### Linear Regression
- RMSE ≈ 3.8 years (test)
- R² ≈ 0.85
- Strong interpretability for policy insights

### Random Forest Regression
- RMSE ≈ 1.98 years (test)
- R² ≈ 0.96
- Captures complex non-linear relationships

### Gradient Boosting Models
- **XGBoost:** RMSE ≈ 1.95, R² ≈ 0.96
- **LightGBM:** RMSE ≈ 1.93, R² ≈ 0.96 (best performance)
- **Gradient Boosting Regressor:** RMSE ≈ 1.97, R² ≈ 0.96

---

## 📈 Results
- **LightGBM and XGBoost** delivered the lowest prediction error (~2 years)
- Ensemble models consistently outperformed linear models
- Feature importance confirms:
  - Education and income composition increase life expectancy
  - HIV/AIDS and adult mortality sharply reduce longevity
  - Immunisation programs deliver high impact at low cost
- Models are accurate enough to support **planning, benchmarking, and early risk detection**

---

## 💡 Key Takeaways (Policy Perspective)
**Educate. Immunise. Reduce adult deaths.**

- Education and schooling are long-term drivers of population health
- Vaccination and primary healthcare yield rapid and cost-effective life gains
- Reducing adult mortality and HIV prevalence has large-scale impact
- Predictive models enable “within ±2 years” monitoring for underperformance
- Data-driven insights support targeted investment and accountability

---

## 🛠️ Tools & Technologies
- **Python:** pandas, numpy, matplotlib, seaborn
- **Machine Learning:** Linear Regression, Random Forest, Gradient Boosting, XGBoost, LightGBM
- **Evaluation:** RMSE, R², feature importance
- **Environment:** Jupyter Notebook

---

## 🤝 Contributing
Contributions to this project are welcome.  
If you have suggestions for improvements, alternative modelling approaches, or extensions using newer health datasets, feel free to:

1. Fork the repository  
2. Create a new branch  
3. Commit your changes  
4. Submit a pull request  

All constructive contributions are appreciated.

---

## 📜 License
This project is available under the **MIT License**.  
You are free to use, modify, and distribute this work with appropriate attribution.

---

## 📬 Contact
For any queries or discussions regarding this project, feel free to contact me at:

📧 **Email:** rathore10.sonu@gmail.com
