# Mobile App User Engagement Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

An end-to-end exploratory data analysis (EDA) pipeline evaluating mobile application user engagement, retention factors, and behavioral trends. This repository provides a structured approach to extracting actionable product analytics from raw user data using Python's core data science stack.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Dataset Specifications](#dataset-specifications)
3. [Methodology & Pipeline](#methodology--pipeline)
4. [Key Analytical Insights](#key-analytical-insights)
5. [Repository Structure](#repository-structure)
6. [Getting Started](#getting-started)
7. [Roadmap & Future Work](#roadmap--future-work)

---

## Project Overview

This project analyzes a dataset of 20,000 mobile app users across multiple dimensions, including demographics, session behavior, subscription tiers, churn risk, and in-app purchasing. 

The primary objective is to programmatically answer core business questions regarding user retention and engagement, providing data-backed recommendations for product growth and marketing teams. The analysis evaluates:
* Platform-specific engagement metrics (Android vs. iOS).
* Version adoption rates.
* Geographic engagement distributions.
* Churn probability across distinct subscription tiers.
* Cohort-based session activity.

## Dataset Specifications

* **Total Records:** 20,000
* **Feature Count:** 15
* **Timeframe:** 2023-01 to 2025-06
* **Data Quality:** Complete dataset (0 missing values, 20,000 non-null across all features).

### Feature Dictionary

| Feature | Data Type | Description |
|---------|-----------|-------------|
| `User ID` | `object` | Unique alphanumeric user identifier. |
| `Gender` | `object` | Reported gender (Male / Female / Other). |
| `Age` | `int64` | User age in years. |
| `Country` | `object` | Country of residence. |
| `Device Type` | `object` | Operating system (Android / iOS). |
| `App Version` | `float64` | Installed client version (1.0 – 2.1). |
| `Sessions Per Day` | `int64` | Daily app initialization count. |
| `Avg Session Duration Min` | `float64` | Mean session length in minutes. |
| `Screens Viewed` | `int64` | Navigation depth per session. |
| `Push Notifications Clicked` | `int64` | Engagement with system push notifications. |
| `In App Purchases` | `int64` | Lifetime purchase count. |
| `Subscription Status` | `object` | Current tier (Free / Trial / Premium). |
| `Churn Risk Score` | `float64` | Algorithmic probability of churn (0.0 – 1.0). |
| `Last Login Date` | `object` | Timestamp of the most recent authentication. |
| `User Rating` | `float64` | App store feedback rating (1.0 – 5.0). |

## Methodology & Pipeline

The analysis follows a standard ETL and EDA workflow:

1. **Data Ingestion & Validation:** Loaded via Pandas, validated schema, and confirmed absence of null variables.
2. **Feature Engineering:** * Computed an `Engagement Score`: a weighted composite metric derived from sessions per day, average session duration, screens viewed, and in-app purchases to quantify lifetime value.
   * Discretized `Age` into standard demographic bins for cohort analysis.
3. **Data Aggregation:** Applied multidimensional `groupby` operations to isolate trends by OS, region, and subscription type.
4. **Time-Series Processing:** Cast `Last Login Date` to datetime objects and downsampled to monthly periods to evaluate DAU/MAU stability.
5. **Data Visualization:** Generated 8 publication-quality charts using Seaborn and Matplotlib (exported at 300 DPI) to visualize distributions, variances, and correlations.

## Key Analytical Insights

The EDA surfaced several critical findings relevant to product strategy:

* **Engagement Skew:** The engineered `Engagement Score` exhibits a strong right skew. A distinct minority cohort of power users (scores > 600) drives the majority of in-app activity, representing the primary target for premium upsells.
* **Platform Parity:** Average session durations are statistically similar across Android (30.57 min) and iOS (30.33 min), indicating consistent cross-platform performance and UI/UX stability.
* **Version Stagnation:** User distribution across app versions 1.0 through 2.1 is flat (~4,000 users per version). This lack of migration to the latest client version poses potential security and feature-adoption risks.
* **Churn Independence:** Churn risk distribution is uniform across Free, Trial, and Premium tiers. The parity in churn scores among paying users suggests that pricing is not the primary driver of retention; product friction is likely the root cause.
* **Demographic Peaks:** The 35–44 age cohort demonstrates the highest engagement (7.60 sessions/day), making it the most viable demographic for targeted feature marketing.

## Repository Structure

```text
mobile-app-user-engagement/
├── data/
│   └── Mobile App User Engagement.csv      # Raw dataset
├── charts/
│   ├── Avg_Session_Duration_by_Device_Type.png
│   ├── Churn_Risk_Distribution_by_Subscription_Type.png
│   ├── Country_User_Engagement_Sessions_Per_Day.png
│   ├── Key_User_Metrics_Dashboard.png
│   ├── Monthly_User_Logins.png
│   ├── Subscription_Distribution_Percentage.png
│   ├── User_Activity_by_Age_Group.png
│   └── User_Count_by_App_Version.png
├── notebooks/
│   └── Mobile_App_User_Engagement.ipynb    # Primary EDA notebook
├── requirements.txt                        # Environment dependencies
└── README.md
