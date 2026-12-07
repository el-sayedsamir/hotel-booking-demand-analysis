<div align="center">

# 🏨 Hotel Booking Demand Analysis & Cancellation Prediction

**An End-to-End Data Processing, Statistical Analysis, and Predictive Modeling Project**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Modeling-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Hypothesis%20Testing-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

[Overview](#-overview) • [Data Cleaning](#-data-cleaning--preprocessing) • [EDA](#-exploratory-data-analysis-eda) • [Hypothesis Testing](#-statistical-hypothesis-testing) • [Modeling](#-predictive-modeling--evaluation) • [Recommendations](#-business-recommendations) • [How to Run](#-how-to-run)

</div>

---

## 📌 Overview

Booking cancellations create major revenue loss and operational uncertainty for the hospitality industry. This project applies a structured **Data Processing & Analysis** pipeline to real-world hotel reservation records to uncover booking patterns, validate cancellation drivers statistically, and predict high-risk bookings.

### Project Snapshot
| Metric | Value |
| :--- | :--- |
| **Dataset Source** | [Hotel Booking Demand (Kaggle)](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) |
| **Raw Dataset Size** | `119,390` rows × `32` columns |
| **Cleaned Dataset Size** | `87,221` rows × `31` columns (`0` nulls, `0` duplicates) |
| **Overall Cancellation Rate** | `27.5%` Canceled vs. `72.5%` Completed |
| **Best Predictive Model** | Random Forest (`82.03%` Accuracy \| `0.859` ROC-AUC) |

---

## 🧹 Data Cleaning & Preprocessing

The raw dataset contained significant data quality issues that were audited and resolved systematically before analysis:

| Issue / Column | Affected Records | Action Taken | Rationale |
| :--- | :---: | :--- | :--- |
| `company` (Missing) | `112,593` (>94%) | Dropped column | Too sparse for reliable imputation |
| `agent` (Missing) | `16,340` | Imputed with `0` (`int`) | Represents direct bookings without an agent |
| `country` (Missing) | `488` | Imputed with `'Unknown'` | Preserves geographic distribution |
| `children` (Missing) | `4` | Imputed with `0` (`int`) | Minimal impact; prevents data loss |
| Exact Duplicates | `31,994` | Dropped duplicate rows | Prevents bias in EDA and model evaluation |
| Zero-Guest Bookings | `166` | Removed invalid rows | Illogical records (`adults + children + babies == 0`) |
| Extreme `adr` Outliers | `2` | Removed (`adr < 0` or `> 5000`) | Eliminates data entry anomalies |
| `reservation_status_date` | All rows | Converted to `datetime` | Ensures proper temporal formatting |

---

## 📊 Exploratory Data Analysis (EDA)

Key patterns uncovered from `87,221` unique reservations:

* **Cancellation Split:**
