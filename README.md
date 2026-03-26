# 📊 Telco Customer Churn Analysis (EDA)

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Telco Customer Churn dataset to identify key factors influencing customer churn.
The analysis focuses on understanding customer behavior, service usage patterns, and financial factors that contribute to churn, using **data-driven insights and visualizations**.

---

## 🎯 Objectives

* Analyze customer demographics and service usage
* Identify patterns leading to customer churn
* Perform percentage-based analysis for better insights
* Visualize trends using meaningful plots
* Provide actionable business recommendations

---

## 📂 Dataset Description

The dataset contains telecom customer information including:

* 👤 **Demographics**: Gender, Senior Citizen
* 📞 **Services**: Internet, Phone, Streaming, Security
* 💳 **Payment Info**: Payment Method, Billing Type
* 📅 **Account Info**: Contract Type, Tenure
* 💰 **Financials**: Monthly Charges, Total Charges
* 🎯 **Target Variable**: Churn (Yes/No)

---

## 🛠️ Tools & Technologies

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 📊 Key Insights (with Percentage Analysis)

* 📉 **Month-to-month contracts** show the highest churn rate compared to long-term contracts
* 👴 **Senior citizens** have higher churn (~41.7%) compared to non-senior customers (~23.6%)
* 💳 Customers using **electronic check payment method** exhibit higher churn behavior
* 🔐 Customers without **online security and tech support** are more likely to churn
* 📺 Lack of additional services (streaming, backup) increases churn probability
* 💰 Higher **monthly charges** are associated with increased churn risk
* 📅 Customers with **short tenure** are more likely to leave

---

## 📸 Visualizations

### 🔹 Churn by Senior Citizen

![Churn](churn_by_senior_citizen.png)

### 🔹 Contract vs Churn

![Contract](contract_vs_churn.png)

### 🔹 Monthly Charges Distribution

![Charges](monthly_charges_distribution.png)

### 🔹 Correlation Heatmap

![Heatmap](correlation_heatmap.png)

### 🔹 Payment Method vs Churn

![Payment](payment_method_churn.png)

### 🔹 Tenure vs Churn

![Tenure](tenure_vs_churn.png)

---

## 📈 Business Insights

* Customers on **short-term contracts** are high-risk → target for retention offers
* Providing **bundled services** can reduce churn
* Focus on **high-paying customers with low tenure**
* Improve support services to increase customer satisfaction

---

## ✅ Conclusion

The analysis highlights that churn is strongly influenced by **contract type, service usage, payment method, and customer demographics**.

By identifying high-risk segments, businesses can implement targeted strategies to **reduce churn and improve customer retention**.

---

## 🚀 Future Enhancements

* Build a **Machine Learning model** to predict churn
* Perform **feature importance analysis**
* Develop an **interactive dashboard (Power BI / Tableau)**

---

## 📁 Files Included

* 📘 `EDA First Project.ipynb` – Complete analysis notebook
* 📊 Visualizations (PNG images)
* 📄 `TELCO CUSTOMER CHURN ANALYSIS.pdf` – Final report
* 📂 Dataset file

---

## 🙌 Author

**Suhani Patra**
