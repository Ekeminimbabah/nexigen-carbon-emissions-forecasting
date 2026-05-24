# Nexygen Carbon Emissions Forecasting  

![Python](https://img.shields.io/badge/Python-3.10-blue)  
![Time Series](https://img.shields.io/badge/Time%20Series-SARIMAX%20%7C%20ARIMA-orange)  
![API](https://img.shields.io/badge/API-FastAPI-green)  
![Status](https://img.shields.io/badge/Status-Completed-success)  

---

## Overview  

This project develops a carbon emissions forecasting system for Nexygen Energy Ltd., an energy provider with a strong focus on sustainability and data-driven decision-making.  

As the company continues to scale its operations and expand its renewable energy portfolio, accurately forecasting carbon emissions has become essential for tracking progress toward net-zero targets and meeting regulatory expectations.  

To address this, the project builds a time series forecasting framework for predicting Scope 1 and Scope 2 emissions. Different modeling approaches are applied based on the characteristics of each dataset, ensuring both seasonal and non-seasonal patterns are properly captured.  

The solution combines statistical modeling with an API layer, enabling scalable and reusable forecasts that support operational planning, sustainability reporting, and long-term strategic decisions.  

---

## Problem Statement  

As Nexygen Energy expanded its operations, it faced increasing pressure from regulators, investors, and customers to demonstrate measurable progress toward its net-zero commitments.  

Although the company had reliable systems for tracking historical emissions, it lacked the capability to forecast future Scope 1 and Scope 2 emissions. This limited its ability to plan ahead and make informed sustainability decisions.

---

## Business Challenges  

Several factors contributed to this gap:

- **Regulatory Pressure:** Increasing requirements for forward-looking emissions disclosures across EU frameworks  
- **Operational Complexity:** Emissions influenced by changing demand, fuel mix, infrastructure upgrades, and efficiency initiatives  
- **Investor Scrutiny:** Demand for transparent, data-driven projections aligned with net-zero commitments  
- **Decentralized Data:** Emissions data spread across multiple operational and reporting systems  

---

## Key Pain Points  

- Inability to assess whether current reduction strategies are sufficient for long-term targets  
- Limited visibility into future emissions trends  
- Manual and time-consuming ESG reporting processes  
- Difficulty translating emissions data into actionable insights  

---

## Business Risk  

These challenges expose the organisation to:  
- Regulatory non-compliance  
- Reputational risk  
- Inefficient capital allocation  

---

## Solution Approach  

To address these challenges, a data-driven forecasting system was developed to predict Scope 1 and Scope 2 emissions.  

This enables a shift from **reactive reporting to proactive emissions management**, supporting better planning, reporting, and strategic decision-making.  

---

## Key Features  

- Forecasting of Scope 1 and Scope 2 emissions  
- Model selection based on data characteristics  
- Time series analysis and decomposition  
- Automated forecasting pipeline  
- API deployment using FastAPI  
- Scalable prediction interface  

---

## Tech Stack  

- Python  
- Pandas, NumPy  
- Statsmodels (SARIMAX, ARIMA)  
- pmdarima (Auto ARIMA)  
- FastAPI  
- Uvicorn  

---

## Modeling Approach  

Two different time series models were used, selected based on the nature of each dataset:

### Scope 1 Emissions — SARIMAX (Seasonal)  
Scope 1 emissions showed clear seasonal patterns, making SARIMAX the appropriate choice.

- Captures both trend and seasonality  
- Incorporates seasonal cycles (e.g., monthly patterns)  
- Suitable for structured, repeating behaviour  

---

### Scope 2 Emissions — ARIMA (Non-Seasonal)  
Scope 2 emissions did not exhibit strong seasonal patterns, so ARIMA was used.

- Focuses on trend and short-term dependencies  
- Avoids unnecessary model complexity  
- Better suited for irregular patterns  

---

## 🔍 Model Selection Strategy  

Model selection was driven by data characteristics:

- Seasonal decomposition used to assess patterns  
- Scope 1 → Seasonal → SARIMAX  
- Scope 2 → Non-seasonal → ARIMA  

This ensured each model aligned with the underlying data, improving forecast reliability.

---

## 📈 Key Insights  

- Scope 1 emissions follow consistent seasonal patterns  
- Scope 2 emissions are more irregular and less predictable  
- Using tailored models improved both accuracy and interpretability  

---

## 🚀 API Deployment  

The models were deployed using FastAPI to enable real-time forecasting.
