<div align="center">

# 📱 **MOBILE APP USER ENGAGEMENT ANALYSIS**
### 🐍 End-to-End Exploratory Data Analysis | Python

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<br/>

> 🚀 *Uncovering what drives user engagement, churn risk, and subscription behavior across 20,000 mobile app users — through Python-powered exploratory data analysis and rich visualizations.*

<br/>

</div>

---

## 📌 **PROJECT OVERVIEW**

This project delivers a comprehensive **Exploratory Data Analysis (EDA)** of a Mobile App User Engagement dataset containing **20,000 user records** across multiple countries, devices, and subscription tiers. Using **Python** (Pandas, Matplotlib, Seaborn, and Plotly), the analysis answers 8 critical business questions related to user behavior, session patterns, churn risk, push notification engagement, and subscription conversion — translating raw behavioral data into actionable product and marketing insights.

---

## 🎯 **BUSINESS OBJECTIVES**

| # | Business Question Answered |
|---|---------------------------|
| 1️⃣ | What is the **average session duration** by device type (Android vs iOS)? |
| 2️⃣ | How are users **distributed across app versions** — and which version dominates? |
| 3️⃣ | Which **countries have the highest and lowest** daily user engagement (sessions/day)? |
| 4️⃣ | How does **churn risk score** vary across Free, Trial, and Premium subscription types? |
| 5️⃣ | Which **age groups** are the most active users per day? |
| 6️⃣ | What is the **subscription tier breakdown** — Free vs Trial vs Premium? |
| 7️⃣ | How often do users **click push notifications** — and what does the distribution look like? |
| 8️⃣ | How has **monthly user login activity** trended over time (2023–2025)? |

---

## 🗂️ **DATASET INFORMATION**

| 📋 Attribute | 📝 Details |
|-------------|-----------|
| **Domain** | 📱 Mobile App / Product Analytics |
| **Total Records** | 👥 20,000 Users |
| **Total Features** | 📊 15 Columns |
| **Time Period** | 📅 2023 – 2025 |
| **Geography** | 🌍 Multi-country (USA, India, Canada, Brazil, UK, Germany, Australia) |
| **File Format** | 📄 CSV |

### 📐 **Feature Dictionary**

| Feature | Type | Description |
|---------|------|-------------|
| `User ID` | object | Unique user identifier |
| `Gender` | object | Male / Female / Other |
| `Age` | int64 | User age in years |
| `Country` | object | Country of the user |
| `Device Type` | object | Android or iOS |
| `App Version` | float64 | Version of the app in use (1.0–2.1) |
| `Sessions Per Day` | int64 | Daily app session count |
| `Avg Session Duration Min` | float64 | Average session length in minutes |
| `Screens Viewed` | int64 | Number of screens visited per session |
| `Push Notifications Clicked` | int64 | Count of push notifications clicked |
| `In App Purchases` | int64 | Number of in-app purchases made |
| `Subscription Status` | object | Free / Trial / Premium |
| `Churn Risk Score` | float64 | Churn probability score (0.0 – 1.0) |
| `Last Login Date` | object | Date of last user login |
| `User Rating` | float64 | App rating given by user (1.0 – 5.0) |

---

## 🛠️ **TOOLS & TECHNOLOGIES**

| 🔧 Tool / Library | 💡 Purpose |
|------------------|-----------|
| ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white&style=flat-square) | Core programming language for data analysis |
| ![Pandas](https://img.shields.io/badge/-Pandas-150458?logo=pandas&logoColor=white&style=flat-square) | Data loading, cleaning, feature engineering, and aggregations |
| ![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557C?logo=python&logoColor=white&style=flat-square) | Base plotting framework for all chart rendering and saving |
| ![Seaborn](https://img.shields.io/badge/-Seaborn-4C72B0?logo=python&logoColor=white&style=flat-square) | Statistical visualizations — histplots, barplots, violinplots |
| ![Plotly](https://img.shields.io/badge/-Plotly-3F4F75?logo=plotly&logoColor=white&style=flat-square) | Interactive chart creation for deeper data exploration |
| ![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?logo=jupyter&logoColor=white&style=flat-square) | Notebook environment for iterative analysis and documentation |

---

## ⚙️ **METHODOLOGY & WORKFLOW**

```text
📥 Data Loading  ──►  🔍 Data Profiling  ──►  🧹 Data Cleaning & Feature Engineering
                                                              │
                                                              ▼
📤 Chart Export (PNG)  ◄──  🎨 Visualization (8 Charts)  ◄──  📊 Grouped Aggregations
```

### 🔷 **Step 1 — Data Loading & Profiling**
Loaded the dataset using `pd.read_csv()` and ran `df.info()` and `df.head()` to profile data types, null counts, and column structure across all 15 features and 20,000 rows.

### 🔷 **Step 2 — Feature Engineering**
Created two new analytical features:
- **`Engagement Score`** — a composite metric combining Sessions Per Day × Avg Session Duration + (Screens Viewed × 0.5) + (In-App Purchases × 2), weighting each engagement signal appropriately
- **`Age Group`** — binned users into 7 brackets (`<18`, `18–24`, `25–34`, `35–44`, `45–54`, `55–64`, `65+`) using `pd.cut()` for cohort-level analysis

### 🔷 **Step 3 — Data Cleaning**
- Converted `Last Login Date` to datetime using `pd.to_datetime()` with `errors='coerce'`
- Extracted `Login Month` in `YYYY-MM` format using `.dt.to_period('M')` for time-series analysis
- Validated zero null values across all 15 columns — dataset was clean

### 🔷 **Step 4 — Grouped Aggregations**
Used `df.groupby()` with `.mean()`, `.value_counts()`, and `.sort_values()` to compute country-level, age-group-level, and device-level summaries for visualization.

### 🔷 **Step 5 — Visualization (8 Charts)**
Produced 8 publication-quality charts using **Seaborn** and **Matplotlib**, all saved at 300 DPI. Each chart addresses a specific business question with annotated bar values, KDE curves, and clean axis labels.

---

## 📊 **VISUALIZATIONS PRODUCED**

| 🖼️ Chart | 📌 Chart Type | 📝 Description |
|---------|-------------|---------------|
| **Key User Engagement Metrics** | 2×3 Subplot Grid | 6-panel overview — Session Duration, Screens Viewed, Purchases, Engagement Score, Churn Risk, User Rating |
| **Avg Session Duration by Device** | Bar Chart | Android (30.57 min) vs iOS (30.33 min) comparison |
| **User Count by App Version** | Bar Chart | Distribution across versions 1.0, 1.1, 1.2, 2.0, 2.1 (~3,900–4,084 users each) |
| **Avg Sessions Per Day by Country** | Horizontal Bar | USA 🥇 (7.53) · Brazil 🥈 (7.51) · Germany 🥉 (7.48) · UK 🔻 (7.43) |
| **Churn Risk by Subscription Type** | Violin Plot | Full distribution shape for Free, Trial, and Premium users |
| **Sessions Per Day by Age Group** | Bar Chart | 35–44 age group most active (7.60) · 45–54 least active (7.37) |
| **Subscription Type Breakdown** | Pie Chart | Premium 33.8% · Free 33.3% · Trial 32.9% — near-equal split |
| **Push Notification Distribution** | Histogram + KDE | Uniform distribution across 0–10 clicks |
| **Monthly User Logins Over Time** | Bar Chart (Time-Series) | Jan 2023 – Jun 2025 login trends with monthly annotated counts |

---

## 🔍 **KEY INSIGHTS & FINDINGS**

> 💡 *Business-ready insights derived from the EDA — suitable for product, marketing, and retention strategy discussions.*

- 📱 **Android and iOS session durations are nearly identical** (30.57 vs 30.33 min) — meaning platform type does not significantly influence how long users engage, so product improvements should focus on content rather than platform optimization.

- 📦 **App version adoption is evenly distributed** (~3,900–4,084 users per version) — indicating no dominant version, which may signal that **forced or incentivized upgrades** have not been implemented and could be a growth lever.

- 🌍 **USA leads in daily engagement at 7.53 sessions/day**, followed closely by Brazil and Germany — while the UK trails at 7.43. The variance is small overall, suggesting engagement is globally consistent but with room to boost lower-performing markets.

- ⚠️ **Churn Risk Score is uniformly distributed (0.0–1.0) across ALL three subscription tiers** — including Premium users. This is a critical product signal: even paying users show high churn risk, indicating that **subscription conversion alone does not guarantee retention**.

- 👶➡️👴 **The 35–44 age group is the most active (7.60 sessions/day)**, while the 45–54 bracket dips to 7.37 — suggesting mid-career professionals are the core power users and should be the primary persona for feature development.

- 💰 **Subscription tiers are nearly equally split** (Premium 33.8% · Free 33.3% · Trial 32.9%) — a balanced monetization funnel, but the **high Free and Trial percentages** represent a significant conversion opportunity for upsell campaigns.

- 🔔 **Push notification clicks are uniformly distributed** — no strong clustering at 0 (ignoring) or high values (highly engaged). This suggests push messaging lacks personalization, and **targeted, behavior-triggered notifications** could significantly improve CTR.

- 📅 **Monthly logins were consistently high from Jan 2023 through late 2024** (~650–742 logins/month), with a sharp drop to just 20 in June 2025 — likely reflecting a **data collection cutoff**, not actual user decline.

---

## 💼 **BUSINESS VALUE DEMONSTRATED**

```
✅  Analysed 20,000 user records to surface actionable product and retention insights
✅  Engineered a custom Engagement Score combining 3 behavioral signals
✅  Identified churn risk patterns across all subscription tiers — including premium users
✅  Mapped country-level engagement disparities to inform regional marketing strategies
✅  Quantified age-group activity patterns to define core user personas
✅  Produced 8 publication-quality charts saved at 300 DPI for stakeholder presentations
✅  Built a reusable EDA pipeline applicable to any user behavior dataset
```

---

## 🧠 **SKILLS DEMONSTRATED**

<div align="center">

`Python` &nbsp; `Pandas` &nbsp; `Matplotlib` &nbsp; `Seaborn` &nbsp; `Plotly` &nbsp; `Jupyter Notebook`
`Exploratory Data Analysis (EDA)` &nbsp; `Feature Engineering` &nbsp; `Data Cleaning` &nbsp; `GroupBy Aggregations`
`Statistical Visualization` &nbsp; `Churn Analysis` &nbsp; `Cohort Analysis` &nbsp; `Time-Series Analysis`
`User Behavior Analytics` &nbsp; `Product Analytics` &nbsp; `Data Storytelling` &nbsp; `KDE Distributions`

</div>

---

## 📁 **PROJECT STRUCTURE**

```
📦 mobile-app-user-engagement/
│
├── 📓 Mobile_App_User_Engagement.ipynb       # Main Jupyter Notebook (full analysis)
├── 📂 data/
│   └── 📄 Mobile App User Engagement.csv     # Raw dataset (20,000 users)
├── 📂 charts/
│   ├── 🖼️  Key_User_Metrics_Dashboard.png
│   ├── 🖼️  Avg_Session_Duration_by_Device_Type.png
│   ├── 🖼️  User_Count_by_App_Version.png
│   ├── 🖼️  Country_User_Engagement_Sessions_Per_Day.png
│   ├── 🖼️  Churn_Risk_Distribution_by_Subscription_Type.png
│   ├── 🖼️  User_Activity_by_Age_Group.png
│   ├── 🖼️  Subscription_Distribution_Percentage.png
│   ├── 🖼️  Push_Notification_Interaction_Distribution.png
│   └── 🖼️  Monthly_User_Logins.png
└── 📝 README.md                              # Project documentation
```

---

## 🚀 **HOW TO RUN THIS PROJECT**

```bash
# Step 1 — Clone the repository
git clone https://github.com/your-username/mobile-app-user-engagement.git

# Step 2 — Navigate into the project folder
cd mobile-app-user-engagement

# Step 3 — Install required libraries
pip install pandas matplotlib seaborn plotly jupyter

# Step 4 — Launch Jupyter Notebook
jupyter notebook Mobile_App_User_Engagement.ipynb
```

> ▶️ **Step 5** — Run all cells sequentially (`Kernel → Restart & Run All`) to reproduce all 8 charts and insights.

---

## 📈 **FUTURE ENHANCEMENTS**

- [ ] 🤖 Build a **Churn Prediction ML Model** (Logistic Regression / Random Forest) using `Churn Risk Score` as the target
- [ ] 📊 Create an **interactive dashboard** using Plotly Dash or Streamlit for live filtering
- [ ] 🔗 Perform **correlation heatmap analysis** to identify feature relationships driving engagement
- [ ] 🧪 Conduct **A/B test simulation** on push notification strategies by segment
- [ ] 🌐 Integrate with a **live app analytics API** (Firebase / Mixpanel) for real-time data refresh
- [ ] 🗂️ Add **RFM (Recency, Frequency, Monetary) scoring** for user segmentation

---

## 📬 **CONNECT WITH ME**

<div align="center">



📧 **Email:** maheshsriram52@gmail.com  
🔗 **LinkedIn:** (https://www.linkedin.com/in/srirammaheshbabu)


</div>

---

<div align="center">

### ⭐ If you found this project helpful, please consider giving it a star!

*📌 This project is part of my Data Analytics Portfolio — showcasing Python-based EDA, user behavior analytics, and data storytelling for mobile product insights.*

<br/>

**Made with ❤️ and lots of ☕ by [Your Name]**

</div>

---

## ⭐ **PROJECT HIGHLIGHT — STAR METHOD**

> 💼 *Structured for interviews and recruiter conversations — demonstrating real-world impact using the STAR framework.*

---

### 🔴 **S — SITUATION**

> A mobile app company had accumulated behavioral data from **20,000 users** across multiple countries, devices, and subscription tiers — but had **no structured analysis** in place to understand why users were churning, which segments were most engaged, or how subscription conversion could be improved. The raw CSV data was sitting unused, with no visibility into user patterns or product performance.

---

### 🟠 **T — TASK**

> As the Data Analyst on this project, my responsibility was to:
> - **Design and execute a full EDA pipeline** from raw data to business insights
> - **Answer 8 critical product and marketing questions** using Python-based analysis
> - **Engineer meaningful features** (Engagement Score, Age Groups) not present in the raw data
> - **Produce 8 publication-quality visualizations** that could be directly used in stakeholder presentations
> - **Translate technical findings** into clear, actionable business recommendations

---

### 🟡 **A — ACTION**

> I took the following steps to deliver the analysis end-to-end:

> **1. 🧹 Data Profiling & Cleaning** — Loaded 20,000 records using Pandas, validated zero null values across all 15 columns, and converted `Last Login Date` to datetime for time-series analysis.

> **2. ⚙️ Feature Engineering** — Designed a custom **Engagement Score** formula combining Sessions Per Day × Avg Session Duration + Screens Viewed (×0.5) + In-App Purchases (×2), weighting behavioral signals by their business importance. Also binned users into 7 age cohorts using `pd.cut()` for demographic analysis.

> **3. 📊 Grouped Aggregations** — Used `groupby()`, `value_counts()`, and `sort_values()` to compute device-level, country-level, age-group-level, and subscription-level performance summaries.

> **4. 🎨 Visualization** — Built 8 charts using Seaborn and Matplotlib — including histograms with KDE curves, annotated bar charts, violin plots, pie charts, and a multi-panel 2×3 subplot dashboard — all exported at 300 DPI.

> **5. 💡 Insight Generation** — Translated each chart into a specific, numbered business insight with a clear "so what" recommendation — ready for product team or stakeholder review.

---

### 🟢 **R — RESULT**

> ✅ Delivered a **complete, reproducible EDA notebook** covering all 8 business questions across 20,000 users

> ✅ Discovered that **churn risk is uniformly high even among Premium subscribers** — a critical retention insight that challenges the assumption that paid users are automatically loyal

> ✅ Identified the **35–44 age group as the highest-engagement cohort** (7.60 sessions/day), enabling the product team to define a focused core persona for feature prioritization

> ✅ Revealed that **push notification clicks are uniformly distributed** with no personalization signal — directly recommending behavior-triggered notifications as a growth lever

> ✅ Showed that **subscription tiers are nearly equally split** (~33% each) — surfacing a major upsell opportunity among the 66% of Free and Trial users

> ✅ Produced **8 charts saved at 300 DPI** — ready for direct use in executive decks, product reviews, or marketing strategy sessions

> ✅ Built a **reusable Python EDA pipeline** that can be adapted to any user behavior or product analytics dataset with minimal modification

---

<div align="center">

*🎯 This project demonstrates the ability to go from raw behavioral data → structured analysis → visual storytelling → actionable business strategy — the complete Data Analyst workflow.*

</div>
