# Marketing A/B Testing Analysis

## 📌 Project Overview

This project analyzes a real-world marketing A/B testing dataset to evaluate whether **advertisement exposure leads to higher user conversion rates compared to public service announcements (PSA)**. In addition, it explores how **ad frequency and timing (day/hour)** influence conversion behavior.

The project is designed to demonstrate **statistical reasoning, business-oriented analysis, and clean, reproducible analytics workflows**.

---

## 🎯 Business Questions

* Does the advertisement group convert significantly better than the PSA group?
* Is there a statistically significant relationship between ad exposure frequency and conversion?
* Which days of the week and hours of the day show higher conversion rates?
* How can these insights inform data-driven ad scheduling and budget allocation?

---

## 🧠 Methodology

* Exploratory Data Analysis (EDA)
* Feature engineering (ad exposure bins)
* Conversion rate analysis
* **Chi-square hypothesis testing** for categorical and binary outcomes
* Data visualization using Matplotlib and Seaborn

Statistical methods were selected based on the data structure (categorical variables and binary conversion outcome), avoiding incorrect assumptions of normality.

---

## 📊 Key Findings

* The advertisement group shows a **statistically significant higher conversion rate** compared to the PSA group
* Conversion rates vary meaningfully by **ad exposure frequency**, indicating diminishing or optimal ranges
* **Time-based patterns** exist, with certain hours and days producing higher conversion rates
* Results support **data-driven ad delivery optimization** rather than uniform exposure

---

## 💡 Business Recommendations

* Prioritize advertisement campaigns over PSA messaging for conversion-focused objectives
* Optimize ad frequency to avoid overexposure while maximizing conversion likelihood
* Schedule ads during high-performing hours and days to improve campaign efficiency
* Use experimentation results to guide future marketing budget allocation

---

## ⚠️ Limitations

* Observational data may include uncontrolled confounding factors
* Conversion is measured as a binary outcome without revenue or customer lifetime value
* User-level behavioral segmentation was not available

---

## 🛠 Tools & Technologies

* Python (Pandas, NumPy)
* Matplotlib & Seaborn
* SciPy (statistical testing)
* Jupyter Notebook

---

## 📂 Project Structure

```
├── marketing_ab_testing.ipynb
├── marketing_AB.csv
└── README.md
```

---
