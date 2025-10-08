# Forecasting Ethiopia’s CO₂ Emissions Using Machine Learning

## 🌍 Project Overview

Climate change is one of the greatest challenges of our time, with CO₂ emissions being a major contributor. Understanding and predicting these emissions can help policymakers plan effective mitigation strategies.  

This project focuses on **Ethiopia’s annual CO₂ emissions** and demonstrates how **machine learning** can support **UN Sustainable Development Goal 13 (Climate Action)** by providing actionable forecasts.

---

## 📊 Dataset

We used the **Our World in Data CO₂ dataset (OWID)**, which tracks country-level annual CO₂ emissions and related socio-economic indicators.  

**Columns used for this project:**

- `year` – Year of observation  
- `co2` – Total annual CO₂ emissions (million tonnes)  
- `population` – Country population  
- `gdp` – Gross Domestic Product  

For simplicity and focus, we only used data from **Ethiopia**.  

**Dataset source:** [OWID CO₂ Dataset](https://github.com/owid/co2-data/raw/master/owid-co2-data.csv)

---

## 🛠 ML Approach

**Objective:** Predict Ethiopia’s annual CO₂ emissions using historical data.  

**Model:** Linear Regression (chosen for interpretability and suitability for small time-series data)  

**Features:**

- `co2_lag1` – CO₂ emissions from the previous year  
- `co2_lag2` – CO₂ emissions from two years prior  
- `gdp` – Gross Domestic Product  
- `population` – Country population  

**Other models tested:** Random Forest (did not perform well due to small dataset and time-dependent trends)  

**Evaluation Metrics:**

- **MAE:** 0.91  
- **R²:** 0.93  

> The model shows strong predictive performance and aligns closely with actual historical emissions.

---

## 📈 Results

Predicted emissions closely follow actual CO₂ trends, providing a reliable forecast for Ethiopia.

**Screenshot of predicted vs actual CO₂ emissions:**  
<img width="842" height="547" alt="image" src="https://github.com/user-attachments/assets/65684173-38df-4180-beb4-b8812b5478f3" />


---

## 📄 Project Report

Read the full project report here:  
[Google Docs Report](https://docs.google.com/document/d/118WAFcyRcaREvoUS34PY-FqotwvuniMQEWi8L7X-8_E/edit?usp=sharing)

---

## 🎤 Presentation / Pitch Deck

View the project presentation here:  
[Gamma Presentation](https://gamma.app/docs/Climate-Change-and-CO-Emissions-in-Ethiopia-w0ijwiaso1g29qf)

---

## ⚖️ Ethical & Social Considerations

- **Bias:** CO₂ reporting accuracy varies across countries. Focusing on Ethiopia avoids cross-country inconsistencies.  
- **Equity:** This model provides insights for Ethiopia specifically; other countries would need separate models.  
- **Sustainability:** Helps policymakers make informed decisions to reduce greenhouse gas emissions.  
- **Transparency:** The dataset and code are open-source and fully reproducible.

---

## 🚀 Future Work

- Expand to multiple countries for a global model  
- Explore advanced models like LightGBM or XGBoost  
- Integrate real-time CO₂ data for dynamic forecasting

---

