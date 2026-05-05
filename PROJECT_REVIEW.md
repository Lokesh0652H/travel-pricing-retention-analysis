# 🏨 Travel, Tourism & Hospitality — Customer Retention and Dynamic Pricing Analysis

> **Internship Project** | Data Analytics & Machine Learning  
> **Domain:** Travel, Tourism & Hospitality  
> **Duration:** 4 Weeks  
> **Status:** ✅ Modeling Complete

---

## 📋 Business Problem

The hotel industry faces a critical challenge with **booking cancellations**, which directly impact revenue, resource allocation, and operational planning. With cancellation rates reaching **37%** in this dataset, hotels lose significant revenue and struggle with:

- **Revenue leakage** from last-minute cancellations
- **Suboptimal pricing strategies** that don't account for demand fluctuations
- **Poor resource planning** due to unpredictable occupancy rates
- **Inability to identify high-risk bookings** before cancellation occurs

### Objective

Analyze **119,390 hotel booking records** to uncover cancellation patterns, seasonal demand trends, and pricing insights. Build predictive models to estimate booking cancellation probability and generate actionable business recommendations for **revenue optimization** and **customer retention**.

---

## 🏗️ Project Architecture

```
project/
│
├── data/
│   └── hotel_bookings.csv                  # Raw dataset (119,390 rows × 32 cols)
│
├── notebooks/
│   ├── 01_data_cleaning_feature_engineering.ipynb   # Data cleaning & feature creation
│   ├── 02_eda_analysis.ipynb                        # Exploratory data analysis
│   ├── 03_baseline_model_cancellation_prediction.ipynb  # Baseline ML models
│   ├── 04_advanced_models.ipynb                     # Advanced models notebook
│   └── run_advanced_models.py                       # Advanced models execution script
│
├── outputs/
│   ├── plots/                              # 26 generated visualizations
│   ├── cleaned_data.csv                    # Processed dataset (119,388 rows × 34 cols)
│   └── model_metrics.txt                   # Complete model evaluation results
│
├── PROJECT_REVIEW.md                       # This file — project explanation
├── OUTPUT_GALLERY.md                       # All output visualizations
├── README.md                               # Project documentation
└── requirements.txt                        # Python dependencies
```

---

## ⚙️ Tech Stack

| Category | Tools |
|----------|-------|
| **Language** | Python 3.10+ |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Machine Learning** | Scikit-learn, XGBoost |
| **Development** | Jupyter Notebook |
| **Hyperparameter Tuning** | GridSearchCV (3-fold CV) |
| **Model Validation** | StratifiedKFold (5-fold CV) |

---

## 📓 Notebook-by-Notebook Walkthrough

### Notebook 01 — Data Cleaning & Feature Engineering
**File:** `notebooks/01_data_cleaning_feature_engineering.ipynb`

This notebook handles the complete data preparation pipeline:

#### Steps Performed:
1. **Dataset Loading** — Loaded 119,390 booking records with 32 columns from `hotel_bookings.csv`
2. **Missing Value Analysis:**
   - `company` column — **94.3% null** → **Dropped entirely** (too sparse to impute)
   - `agent` — 16,340 missing → Filled with `0` (interpreted as direct booking, no agent)
   - `country` — 488 missing → Filled with mode (`PRT` — Portugal, the most common country)
   - `children` — 4 missing → Filled with `0`
3. **Outlier Detection:**
   - ADR (Average Daily Rate) outliers identified using IQR method
   - Extreme values (> $5,000/night) flagged and handled
4. **Feature Engineering — 3 new features created:**
   - `total_nights` = `stays_in_weekend_nights` + `stays_in_week_nights`
   - `total_guests` = `adults` + `children` + `babies`
   - `is_family_booking` = 1 if children or babies > 0, else 0
5. **Output:** Cleaned dataset saved to `outputs/cleaned_data.csv` (119,388 rows × 34 columns)

#### Key Decisions:
- Dropping the `company` column was justified since 94.3% of values were missing — imputation would introduce more noise than signal
- Using mode imputation for `country` is appropriate since Portugal dominates bookings
- The engineered features capture meaningful business concepts (total stay duration, party size, family vs. non-family)

---

### Notebook 02 — Exploratory Data Analysis (EDA)
**File:** `notebooks/02_eda_analysis.ipynb`

This notebook performs comprehensive visual and statistical analysis of the cleaned dataset.

#### Analysis Categories:

**1. Univariate Analysis:**
- Hotel type distribution (City Hotel vs. Resort Hotel)
- ADR distribution — right-skewed, with majority of bookings under $200/night
- Cancellation distribution — ~37% cancellation rate overall

**2. Bivariate Analysis:**
- **ADR vs. Cancellation:** Canceled bookings have slightly higher ADR on average
- **Lead Time vs. Cancellation:** Bookings with lead time > 200 days have ~60% cancellation rate — strong predictor
- **Deposit Type vs. Cancellation:** Non-refundable deposits paradoxically have HIGH cancellation rates
- **Market Segment vs. Cancellation:** Online TA bookings show highest volume; Groups and Direct segments differ

**3. Correlation Analysis:**
- Correlation heatmap for all numerical features
- Identified multicollinearity concerns between related features

**4. Temporal Analysis:**
- Monthly booking trend — August is peak, January is lowest
- Seasonal pricing trends — ADR varies significantly by month and hotel type

**5. Geographic Analysis:**
- Top 10 countries by booking volume: Portugal (PRT), UK (GBR), France (FRA) lead

**6. Customer Segmentation:**
- Analysis by customer type, market segment, and distribution channel
- Transient customers dominate the dataset

#### Key EDA Findings:

| Insight | Detail |
|---------|--------|
| **Cancellation Rate** | ~37% of all bookings are canceled |
| **City vs Resort** | City Hotel has higher cancellation rate (~41.7%) vs Resort Hotel (~27.8%) |
| **Lead Time Impact** | Bookings with lead time > 200 days have ~60% cancellation rate |
| **Deposit Effect** | Non-refundable deposits have paradoxically HIGH cancellation rates |
| **Seasonal Trend** | August is peak booking month; January is lowest |
| **Top Countries** | Portugal (PRT), UK (GBR), France (FRA) lead in bookings |
| **ADR Pattern** | Canceled bookings have slightly higher ADR on average |

**All 16+ visualizations saved to `outputs/plots/`**

---

### Notebook 03 — Baseline Model: Cancellation Prediction
**File:** `notebooks/03_baseline_model_cancellation_prediction.ipynb`

This notebook establishes baseline predictive models.

#### Preprocessing Pipeline:
1. **Feature Selection:** 27 features selected (excluding `reservation_status` to avoid data leakage)
2. **Encoding:**
   - `country` → Label Encoded (177 unique values — too many for one-hot)
   - 8 categorical columns → One-Hot Encoded (with `drop_first=True`)
   - Final feature count: **60 features**
3. **Train-Test Split:** 70/30 stratified split (83,571 train / 35,817 test)
4. **Scaling:** StandardScaler applied to numerical features (for Logistic Regression)

#### Models Trained:

**Model 1 — Logistic Regression:**
- Solver: `lbfgs`, max_iter: 1000
- Results: Accuracy 0.7970, ROC-AUC 0.8655
- Good generalization but lower recall (0.5986) — misses many cancellations

**Model 2 — Decision Tree:**
- Hyperparameters: max_depth=10, min_samples_split=20, min_samples_leaf=10
- Results: Accuracy 0.8369, ROC-AUC 0.9176
- Better overall performance, especially in recall (0.7304)

#### Outputs:
- Confusion matrices for both models
- ROC curve comparison
- Feature importance analysis (Decision Tree)
- Classification reports
- Metrics saved to `outputs/model_metrics.txt`

---

### Notebook 04 / Script — Advanced Models & Hyperparameter Tuning
**Files:** `notebooks/04_advanced_models.ipynb` + `notebooks/run_advanced_models.py`

This phase implements advanced ensemble models and systematic hyperparameter optimization.

#### Models Trained:

**Model 3 — Random Forest Classifier:**
- Configuration: n_estimators=200, max_depth=15, min_samples_split=10, min_samples_leaf=5
- Results: Accuracy 0.8578, Precision 0.8856, ROC-AUC 0.9356
- Significant improvement over baseline; highest precision among all models

**Model 4 — Gradient Boosting Classifier:**
- Configuration: n_estimators=200, max_depth=5, learning_rate=0.1, subsample=0.8
- Results: Accuracy 0.8657, Recall 0.7811, ROC-AUC 0.9428
- Strong balanced performance; good recall improvement

**Model 5 — XGBoost Classifier:**
- Configuration: n_estimators=200, max_depth=6, learning_rate=0.1, subsample=0.8, colsample_bytree=0.8
- Results: **Accuracy 0.8702 (Best)**, F1-Score 0.8186, ROC-AUC 0.9453
- Best overall accuracy and F1-Score; fast training (2.77s)

**Model 6 — Tuned Random Forest (GridSearchCV):**
- Search space: 36 parameter combinations × 3 folds = 108 fits
- Best parameters: max_depth=20, min_samples_leaf=3, min_samples_split=5, n_estimators=300
- Results: Accuracy 0.8683, Precision 0.8807, **ROC-AUC 0.9454 (Best)**
- Marginal but consistent improvement from tuning

#### Cross-Validation Results (5-Fold Stratified):

| Model | Mean AUC | Std |
|-------|----------|-----|
| Logistic Regression | 0.8689 | ±0.0048 |
| Decision Tree | 0.9185 | ±0.0026 |
| Random Forest | 0.9359 | ±0.0028 |
| Gradient Boosting | 0.9433 | ±0.0028 |
| **XGBoost** | **0.9462** | **±0.0024** |

Cross-validation confirms that all models are stable across folds (low standard deviation), and XGBoost achieves the highest mean CV AUC.

---

## 📊 Complete Model Comparison

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC | Train Time |
|-------|----------|-----------|--------|----------|---------|------------|
| Logistic Regression | 0.7970 | 0.8032 | 0.5986 | 0.6859 | 0.8655 | 14.69s |
| Decision Tree | 0.8369 | 0.8106 | 0.7304 | 0.7684 | 0.9176 | 0.79s |
| Random Forest | 0.8578 | 0.8856 | 0.7074 | 0.7865 | 0.9356 | 4.27s |
| Gradient Boosting | 0.8657 | 0.8446 | 0.7811 | 0.8116 | 0.9428 | 48.85s |
| **XGBoost** | **0.8702** | 0.8486 | **0.7906** | **0.8186** | 0.9453 | 2.77s |
| Tuned Random Forest | 0.8683 | **0.8807** | 0.7454 | 0.8074 | **0.9454** | 6.87s |

### Model Selection Recommendation:

- **Best by ROC-AUC:** Tuned Random Forest (0.9454) — best discriminative ability
- **Best by Accuracy:** XGBoost (0.8702) — best overall classification
- **Best by Precision:** Tuned Random Forest (0.8807) — fewest false positives
- **Best by Recall:** XGBoost (0.7906) — catches most actual cancellations
- **Best by F1-Score:** XGBoost (0.8186) — best precision-recall balance
- **Fastest Training:** Decision Tree (0.79s)

**Recommended Production Model: XGBoost** — best balance of accuracy (0.8702), F1-score (0.8186), ROC-AUC (0.9453), and fast training time (2.77s).

---

## 🔑 Top Predictive Features

From the Tuned Random Forest feature importance analysis:

| Rank | Feature | Importance |
|------|---------|------------|
| 1 | `deposit_type_Non Refund` | 0.1780 |
| 2 | `country` | 0.1279 |
| 3 | `lead_time` | 0.1111 |
| 4 | `total_of_special_requests` | 0.0787 |
| 5 | `agent` | 0.0539 |
| 6 | `previous_cancellations` | 0.0512 |
| 7 | `adr` | 0.0439 |
| 8 | `required_car_parking_spaces` | 0.0347 |
| 9 | `market_segment_Online TA` | 0.0327 |
| 10 | `customer_type_Transient-Party` | 0.0256 |

### Business Interpretation:
1. **Deposit type** is the #1 predictor — non-refundable deposits are strongly associated with cancellations
2. **Country of origin** significantly impacts cancellation behavior — different markets have different patterns
3. **Lead time** — the further ahead a booking is made, the more likely it is to be canceled
4. **Special requests** — guests who make special requests are less likely to cancel (shows commitment)
5. **Past behavior** — previous cancellations predict future cancellations

---

## 💡 Business Recommendations

Based on the analysis and model findings:

1. **Target high lead-time bookings** — Implement progressive confirmation reminders for bookings made > 200 days in advance
2. **Rethink deposit policies** — Non-refundable deposits are associated with higher cancellation; consider flexible deposit structures
3. **Encourage special requests** — Guests who make special requests are less likely to cancel; prompt guests to customize their stay
4. **Segment by country** — Different countries show different cancellation patterns; tailor retention strategies by market
5. **Deploy real-time scoring** — Use the XGBoost model to score new bookings at the time of reservation to flag high-risk cancellations
6. **Dynamic pricing** — Adjust pricing based on predicted cancellation risk and demand forecasting

---

## 📅 Project Timeline

| Week | Phase | Status |
|------|-------|--------|
| Week 1 | Data Cleaning & Feature Engineering | ✅ Complete |
| Week 2 | EDA & Statistical Analysis | ✅ Complete |
| Week 2, Day 4 | Baseline ML Models (LR + DT) | ✅ Complete |
| Week 3 | Advanced Models (RF, GB, XGBoost) + Tuning | ✅ Complete |
| Week 3-4 | Cross-Validation & Model Comparison | ✅ Complete |
| Week 4 | Dashboard & Business Recommendations | ⏳ Pending |

---

## 📝 Dataset Source

**Hotel Booking Demand Dataset**  
- **Authors:** Nuno Antonio, Ana de Almeida, Luis Nunes  
- **Source:** [Kaggle - Hotel Booking Demand](https://www.kaggle.com/jessemostipak/hotel-booking-demand)  
- **Records:** 119,390 bookings | **Features:** 32 columns  
- **Hotels:** Resort Hotel (H1) and City Hotel (H2)  
- **Period:** July 2015 – August 2017

---

## 📄 License

This project is developed for educational and internship review purposes.

---

*Last Updated: Advanced Modeling Phase Complete*
