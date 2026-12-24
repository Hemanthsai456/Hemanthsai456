<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0B0F19,50:1E3A8A,100:2C81F5&text=Hemanth%20Sai%20Charagundla&fontSize=44&fontColor=FFFFFF&fontAlignY=36&desc=Data%20Engineering%20%E2%80%A2%20Analytics%20%E2%80%A2%20Business%20Intelligence%20%E2%80%A2%20Machine%20Learning&descAlignY=56&descColor=C7D6FF&animation=fadeIn" width="100%"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=2C81F5&center=true&vCenter=true&width=700&lines=Building+production-style+data+%2B+ML+systems;16M%2B+records+%E2%80%A2+PostgreSQL+%E2%80%A2+ETL+%E2%80%A2+Power+BI;Turning+raw+data+into+business+decisions;Open+to+Data%2FAI+internships" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://hemanth-sai.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-2C81F5?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/hemanthsai456/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://leetcode.com/u/hemanthsai456/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" /></a>
  <a href="mailto:hemanthsai.ch456@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<p align="center">
  <img src="https://profilepulse-rayd.onrender.com/badge/Hemanthsai456?label_color=2ea043&color=2C81F5" alt="Profile Views">
</p>

---

## About

- 🎓 B.E. **Artificial Intelligence & Data Science**, Chaitanya Bharathi Institute of Technology (CBIT), Hyderabad. **CGPA 8.80/10**
- 💼 Selected for the **Evernorth (Cigna) AI/ML Industry Training Program (2026)**, covering deep learning, GenAI, NLP, and healthcare analytics
- 📊 I turn **raw data → reliable analytical systems → actionable business decisions**
- 🟢 **Open to internships** in Data Engineering, Data Analytics, Business Intelligence, and Machine Learning

**Quick links:** [Portfolio](https://hemanth-sai.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/hemanthsai456/) · [LeetCode](https://leetcode.com/u/hemanthsai456/) · [Email](mailto:hemanthsai.ch456@gmail.com)

---

## ⭐ Flagship Projects

### 🏥 Healthcare Analytics & Business Intelligence System

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Hemanthsai456/sparcs-healthcare-bi-platform) [![Case Study](https://img.shields.io/badge/Case_Study-2C81F5?style=flat-square)](https://github.com/Hemanthsai456/sparcs-healthcare-bi-platform/tree/main/DOCS)

*A dimensional data warehouse and BI platform on PostgreSQL 18 that turns 7 years of NYS hospital discharge data into decision-ready analytics.*

```
RAW DATA → STAGING → ETL + VALIDATION → STAR SCHEMA → SQL ANALYTICS → POWER BI
```

**Warehouse design**
- Star schema with **8 dimension tables and 1 fact table**. The fact grain is one inpatient discharge event.
- Reusable multi-year **ETL pipeline** with surrogate keys, audit logging, and post-load validation
- **11 analytics views and 6 materialized views**, tuned with indexing and `EXPLAIN ANALYZE`

| Records | Years | Schema | Views | Dashboard |
|:---:|:---:|:---:|:---:|:---:|
| 16.3M+ | 7 | 8 dims + 1 fact | 11 + 6 materialized | 8-page Power BI |

`PostgreSQL` `SQL` `ETL` `Star Schema` `Power BI` `DAX`

<br/>

### 📦 Medical Inventory Forecasting & Decision Support System

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Hemanthsai456/Medical-Inventory-Forecasting-Decision-Support-System) [![Live Demo](https://img.shields.io/badge/Live_Demo-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://hemanthsai-medical-inventory-decision-support.streamlit.app/)

*An end-to-end ML system that forecasts demand and turns predictions into procurement decisions.*

```
DATA → PREPROCESSING → FEATURE ENGINEERING → 14-MODEL COMPARISON → FORECASTING → EXPLAINABILITY → DECISION SUPPORT
```

| Metric | Score |
|:---|:---:|
| R² | **0.7978** |
| RMSE | **9.692** |
| MAE | **4.415** |

**Beyond the model**
- Benchmarked **14 ML and ensemble models**, then tuned the best performer
- **SHAP** explainability for both global and per-prediction interpretation
- **K-Means segmentation** → demand classification → inventory risk → procurement recommendations
- Packaged as an 8-page **Streamlit** decision-support app

`Python` `Scikit-learn` `XGBoost` `SHAP` `Streamlit`

*Live demo runs on free-tier hosting, so the first load may take about 30 seconds.*

<br/>

### 🎬 Multimodal Cold-Start Movie Recommender

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Hemanthsai456/Multimodal-Cold-Start-Movie-Recommender) [![Live Demo](https://img.shields.io/badge/Live_Demo-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://hemanth-cold-start-user-based-movie-recommendation.streamlit.app/)

*A deep learning recommender that fuses CLIP poster embeddings and VGGish trailer-audio embeddings to recommend movies with no rating history.*

- Trained on **MovieLens 20M** (**19,232 movies**), comparing 5 approaches including Neural Collaborative Filtering
- Multimodal model: MAE **0.6622**, RMSE **0.8523**
- Cold-start model for **2,107 unseen movies** cut MAE by **19.81%** and RMSE by **21.35%** against the global-mean baseline

`Python` `TensorFlow` `Keras` `CLIP` `VGGish` `Streamlit`

*Live demo runs on free-tier hosting, so the first load may take about 30 seconds.*

---

## 🛠️ More Projects

| Project | What it does | Stack |
|---|---|---|
| 🚀 [**NIDHI: AI Investor Super App**](https://github.com/Hemanthsai456/NIDHI) · [Live](https://nidhiapp.vercel.app) | Team project (4 members). Unifies 7 asset classes in one portfolio with health, diversification, and liquidity scores, plus a Gemini assistant grounded in the user's own holdings | React · TypeScript · FastAPI · PostgreSQL · Firebase · Gemini |
| 🖥️ [**Data Center Resource Analytics**](https://github.com/Hemanthsai456/Data-Center-Resource-Analytics) | Analyzes 2.7M rows of server telemetry linked to heat load and cooling-water demand, using a leakage-free model (R² 0.98) | Python · Scikit-learn · Pandas · Plotly |
| 🧠 [**Human Decision Intelligence**](https://github.com/Hemanthsai456/Human-Decision-Intelligence) | Explainable modeling of 105K human decisions under risk (70.95% accuracy, 0.79 ROC-AUC) with SHAP and LIME | R · Shiny · XGBoost · SHAP |
| 📈 [**ProfilePulse** *(Beta)*](https://github.com/Hemanthsai456/ProfilePulse) | Privacy-first visitor badge service for GitHub profile READMEs (the badge above). Counts requests through GitHub's Camo proxy using daily-rotating HMAC visitor keys. No IPs or User-Agents are stored, retention is 30 days, and rate limiting is applied | Python · FastAPI · PostgreSQL · Docker · pytest |

---

## 🧰 Tech Stack

**Programming & Querying**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Data Engineering & Databases**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![ETL](https://img.shields.io/badge/ETL-005599?style=flat-square)
![Star Schema](https://img.shields.io/badge/Star_Schema-005599?style=flat-square)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)

**Data Analysis & BI**
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Machine Learning & Deep Learning**
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-006ACC?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-005599?style=flat-square)

**Development & Deployment**
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)

---

## 🎯 Current Focus

- 🗄️ **SQL & Data Engineering:** Advanced SQL, PostgreSQL, ETL design, and data modeling
- 🧠 **ML / DL / AI:** Model evaluation, explainability, and ML system design through the Evernorth training program
- 💻 **DSA:** Problem-solving practice on LeetCode
- 📐 **Aptitude & Communication:** Logical reasoning, quantitative aptitude, and clear technical communication

---

## 📈 GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile/contributions.light.svg">
    <img src="./assets/profile/contributions.dark.svg" alt="GitHub contribution graph" width="97%" />
  </picture>
</p>

---

## 🤝 Let's Connect

<p align="center">
  <b>Looking for a Data / ML intern?</b><br/>
  I'm happy to walk through any project here: the data, the methods, and what I'd change next time.
</p>

<p align="center">
  <a href="mailto:hemanthsai.ch456@gmail.com"><img src="https://img.shields.io/badge/Email_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/hemanthsai456/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://hemanth-sai.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-2C81F5?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://leetcode.com/u/hemanthsai456/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" /></a>
</p>

<p align="center">
  <sub>📍 Hyderabad, India · 🕐 Usually replies within 24–48 hours</sub>
</p>

<p align="center">
  <sub>Building data and ML systems that turn real-world problems into actionable decisions.</sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&color=0:2C81F5,100:0B0F19&section=footer" width="100%"/>
