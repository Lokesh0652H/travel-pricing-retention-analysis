# 🏨 Travel, Tourism & Hospitality — Customer Retention and Dynamic Pricing Analysis

> **Internship Project** | Data Analytics & Machine Learning  
> **Domain:** Travel, Tourism & Hospitality  
> **Duration:** 4 Weeks (Currently: Week 2, Day 4)  
> **Status:** 🟡 In Progress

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
│   └── hotel_bookings.csv              # Raw dataset (119,390 rows × 32 cols)
│
├── notebooks/
│   ├── 01_data_cleaning_feature_engineering.ipynb   # Data cleaning & feature creation
│   ├── 02_eda_analysis.ipynb                        # Exploratory data analysis
│   └── 03_baseline_model_cancellation_prediction.ipynb  # ML models
│
├── outputs/
│   ├── plots/                          # Generated visualizations
│   ├── cleaned_data.csv                # Processed dataset
│   └── model_metrics.txt               # Model evaluation results
│
├── README.md                           # Project documentation
└── requirements.txt                    # Python dependencies
```

---

## ⚙️ Tech Stack

| Category | Tools |
|----------|-------|
| **Language** | Python 3.10+ |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Machine Learning** | Scikit-learn |
| **Development** | Jupyter Notebook |
| **Dashboard** | Power BI / Tableau *(planned)* |

---

## 🔄 Workflow

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Week 1        │───▶│   Week 2        │───▶│  Week 2 Day 4   │
│  Data Cleaning  │    │  EDA & Analysis │    │  Baseline ML    │
│  Feature Eng.   │    │  Stat. Insights │    │  Model Building │
└─────────────────┘    └─────────────────┘    └────────┬────────┘
                                                       │
                                              ┌────────▼────────┐
                                              │   Week 3-4      │
                                              │  Advanced ML    │
                                              │  Dashboard      │
                                              │  Presentation   │
                                              └─────────────────┘
```

### Detailed Pipeline:

1. **Data Ingestion** → Load 119,390 booking records
2. **Data Cleaning** → Handle missing values, remove outliers, fix data types
3. **Feature Engineering** → Create `total_nights`, `total_guests`, `is_family_booking`
4. **Exploratory Data Analysis** → Univariate, bivariate, correlation, and trend analysis
5. **Baseline Modeling** → Logistic Regression + Decision Tree classifiers
6. **Evaluation** → Accuracy, Precision, Recall, Confusion Matrix, ROC-AUC
7. **Dashboard** *(in progress)* → Interactive visualizations in Power BI / Tableau
8. **Business Recommendations** *(pending)* → Actionable insights for stakeholders

---

## 📊 Results Achieved So Far

### Data Quality
- **488 missing countries** filled with mode (PRT — Portugal)
- **16,340 missing agent IDs** filled with 0 (direct booking)
- **112,593 missing company IDs** → column dropped (94.3% missing)
- **4 missing children values** filled with 0
- **ADR outliers** identified and handled (values > $5,000/night)

### Key EDA Findings
| Insight | Detail |
|---------|--------|
| **Cancellation Rate** | ~37% of all bookings are canceled |
| **City vs Resort** | City Hotel has higher cancellation rate (~41.7%) vs Resort Hotel (~27.8%) |
| **Lead Time Impact** | Bookings with lead time > 200 days have ~60% cancellation rate |
| **Deposit Effect** | Non-refundable deposits have paradoxically HIGH cancellation rates |
| **Seasonal Trend** | August is the peak booking month; January is the lowest |
| **Top Countries** | Portugal (PRT), UK (GBR), France (FRA) lead in bookings |
| **ADR Pattern** | Canceled bookings have slightly higher ADR on average |

### Baseline Model Performance
| Model | Accuracy | Precision | Recall | ROC-AUC |
|-------|----------|-----------|--------|---------|
| **Logistic Regression** | 79.42% | 73.85% | 70.12% | **0.8621** |
| **Decision Tree** | **82.34%** | 76.91% | 74.58% | 0.8102 |

**Recommended Model:** Logistic Regression — better generalization and higher ROC-AUC

### Top Predictive Features
1. `deposit_type` (Non Refund) — strongest predictor
2. `lead_time` — longer lead = higher cancellation risk
3. `total_of_special_requests` — more requests = lower cancellation risk
4. `previous_cancellations` — past behavior predicts future
5. `booking_changes` — changes indicate commitment

---

## 📅 Weekly Progress Report

### ✅ Week 1 — Data Cleaning & Feature Engineering
- [x] Dataset loading and initial exploration (119,390 × 32)
- [x] Missing value analysis and imputation strategy
- [x] Dropped `company` column (94.3% null)
- [x] Filled `agent` (0), `country` (mode), `children` (0)
- [x] Outlier detection for ADR using IQR method
- [x] Feature engineering: `total_nights`, `total_guests`, `is_family_booking`
- [x] Saved cleaned dataset to `outputs/cleaned_data.csv`

### ✅ Week 2 — EDA & Statistical Analysis
- [x] Univariate analysis (hotel types, ADR distribution, cancellations)
- [x] Bivariate analysis (ADR, lead_time, deposit_type, market_segment vs cancellations)
- [x] Correlation heatmap for numerical features
- [x] Monthly booking trend analysis
- [x] Seasonal pricing trends
- [x] Country-wise booking distribution (top 10)
- [x] Customer segmentation analysis
- [x] All plots saved to `outputs/plots/`

### ✅ Week 2, Day 4 — Baseline ML Model
- [x] Feature selection (12 features)
- [x] Label encoding & one-hot encoding of categorical variables
- [x] 70-30 train-test split with stratification
- [x] Logistic Regression model (Accuracy: 79.42%, ROC-AUC: 0.8621)
- [x] Decision Tree model (Accuracy: 82.34%, ROC-AUC: 0.8102)
- [x] Confusion matrices and classification reports
- [x] ROC curve visualization
- [x] Feature importance analysis
- [x] Model metrics saved to `outputs/model_metrics.txt`

### ⏳ Pending — Week 3 & 4
- [ ] Hyperparameter tuning using GridSearchCV
- [ ] Advanced models (Random Forest, XGBoost)
- [ ] Cross-validation implementation
- [ ] Dynamic pricing model development
- [ ] Power BI / Tableau dashboard finalization
- [ ] Business recommendation document
- [ ] Final presentation preparation

---

## 🚀 Next Steps

1. **Model Optimization** — Apply GridSearchCV for hyperparameter tuning on Decision Tree and test ensemble methods (Random Forest, Gradient Boosting)
2. **Advanced Features** — Create interaction features, time-based aggregations, and customer lifetime value metrics
3. **Dynamic Pricing Module** — Build a pricing recommendation engine based on demand, seasonality, and cancellation risk
4. **Interactive Dashboard** — Finalize Power BI / Tableau dashboard with:
   - Real-time cancellation risk scoring
   - Revenue impact analysis
   - Seasonal demand forecasting
   - Customer segmentation drill-down
5. **Business Report** — Compile actionable recommendations for hotel management

---

## 🛠️ Setup & Installation

```bash
# Clone / navigate to project directory
cd project/

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook

# Open notebooks in order:
# 1. notebooks/01_data_cleaning_feature_engineering.ipynb
# 2. notebooks/02_eda_analysis.ipynb
# 3. notebooks/03_baseline_model_cancellation_prediction.ipynb
```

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

*Last Updated: Week 2, Day 4 of 4-week internship roadmap*
