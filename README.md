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

* **Cancellation Split:** **27.5%** of bookings are canceled. **City Hotels** receive more total bookings and experience a higher cancellation volume than **Resort Hotels**.
* **Seasonality & Pricing (ADR):** Booking demand and Average Daily Rates (ADR) peak sharply in **July and August** across both hotel types, with Resort Hotel rates spiking most dramatically during summer and dropping in winter (November–January).
* **Lead Time Effect:** Canceled bookings exhibit a noticeably higher median `lead_time` compared to non-canceled reservations.
* **Deposit Policy:** The overwhelming majority of reservations fall under `No Deposit`, which accounts for the bulk of cancellation volume.

---

## 🧪 Statistical Hypothesis Testing

To confirm that observed EDA patterns are statistically significant ($\alpha = 0.05$):

| Test | Variables | Statistic | p-value | Decision | Key Takeaway |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Chi-Square Test of Independence** | `hotel` vs. `is_canceled` | $\chi^2 = 454.01$ | $9.67 \times 10^{-101}$ | **Reject $H_0$** | Hotel type and cancellation rate are statistically dependent |
| **Mann-Whitney U Test** | `lead_time` vs. `is_canceled` | $U = 980,543,671$ | $< 0.0001$ | **Reject $H_0$** | Canceled bookings have significantly longer lead times |

---

## ⚙️ Feature Engineering & Selection

* **Engineered Features:**
  * `total_nights` = `stays_in_weekend_nights + stays_in_week_nights`
  * `total_guests` = `adults + children + babies`
  * `is_room_changed` = binary flag indicating `reserved_room_type != assigned_room_type`
  * `has_agent` = binary flag indicating whether a travel agent was involved
* **Data Leakage Prevention:** Dropped `reservation_status` and `reservation_status_date` (post-outcome variables), along with high-cardinality identifiers (`country`, `agent`).
* **Encoding & Splitting:** Applied One-Hot Encoding (`71` final features), stratified 80/20 Train-Test Split (`69,776` train / `17,445` test), and `StandardScaler` for linear modeling.
* **Top Correlated Cancellation Drivers:** `is_room_changed`, `market_segment_Online TA`, `lead_time`, `required_car_parking_spaces`, and `deposit_type_Non Refund`.

---

## 🤖 Predictive Modeling & Evaluation

Two classification models were trained and evaluated on the unseen test set (`17,445` bookings):

### Model Comparison
| Model | Accuracy | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: |
| Logistic Regression *(Baseline)* | `79.58%` | `0.547` | `0.819` |
| **Random Forest Classifier** *(Best)* | **`82.03%`** | **`0.633`** | **`0.859`** |

### Best Model Breakdown (Random Forest)
* **Classification Report:**
  * **Not Canceled (`0`):** Precision `0.85` | Recall `0.92` | F1-Score `0.88` *(Support: 12,643)*
  * **Canceled (`1`):** Precision `0.72` | Recall `0.56` | F1-Score `0.63` *(Support: 4,802)*
* **Confusion Matrix:**
  * **True Negatives:** `11,603` | **False Positives:** `1,040`
  * **False Negatives:** `2,095` | **True Positives:** `2,707`

---

## 💡 Business Recommendations

1. **Tighten Policies for Long Lead-Time Bookings:** Introduce partial deposits or stricter cancellation windows for reservations booked far in advance.
2. **Improve Room Allocation Accuracy:** Since `is_room_changed` is the top correlated driver, aligning assigned rooms with reserved categories can directly reduce cancellations.
3. **Leverage Summer Peak Pricing:** Capitalize on July–August demand spikes with dynamic pricing and non-refundable early-bird tiers, particularly for Resort Hotels.
4. **Proactive Cancellation Flagging:** Use the Random Forest classifier to flag high-risk reservations early and trigger automated confirmation reminders or targeted retention offers.

---

## 📁 Repository Structure

```text
hotel-booking-demand-analysis/
├── hotel_booking_analysis.ipynb   # Full end-to-end analysis & modeling notebook
├── hotel_bookings.csv             # Raw dataset (Kaggle Hotel Booking Demand)
└── README.md                      # Project documentation
```

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/el-sayedsamir/hotel-booking-demand-analysis.git](https://github.com/el-sayedsamir/hotel-booking-demand-analysis.git)
   cd hotel-booking-demand-analysis
   ```

2. **Install required libraries:**
   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
   ```

3. **Run the notebook:**
   ```bash
   jupyter notebook hotel_booking_analysis.ipynb
   ```

---

## 👤 Author

**El Sayed Samir Farag**  
*Computer Science Student — Data Processing & Analysis Project*  

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github)](https://github.com/el-sayedsamir)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/elsayedfarag)
