# 📸 Output Gallery — All Visualizations & Results

> All images generated during the project pipeline.  
> **Location:** `outputs/plots/`

---

## 📓 Notebook 01 — Data Cleaning & Feature Engineering

### Missing Values Analysis
![Missing Values](outputs/plots/missing_values.png)

Shows the distribution of missing values across all columns. Key findings:
- `company` column had 94.3% missing values → dropped
- `agent`, `country`, and `children` had manageable missing values → imputed

---

### ADR Outliers (Before Cleaning)
![ADR Outliers Before](outputs/plots/adr_outliers_before.png)

Identifies extreme ADR values using the IQR method. Values above $5,000/night were flagged as outliers.

---

### Feature Engineering Results
![Feature Engineering](outputs/plots/feature_engineering.png)

Visualization of the 3 newly engineered features:
- `total_nights` — total duration of stay
- `total_guests` — party size
- `is_family_booking` — family indicator flag

---

## 📓 Notebook 02 — Exploratory Data Analysis (EDA)

### Hotel Type Distribution
![Hotel Distribution](outputs/plots/hotel_distribution.png)

Comparison of City Hotel vs. Resort Hotel booking volumes. City Hotel dominates with significantly more bookings.

---

### Cancellation Distribution
![Cancellation Distribution](outputs/plots/cancellation_distribution.png)

Overall cancellation rate: **~37%** of all bookings are canceled. This is the target variable for our prediction models.

---

### ADR Distribution
![ADR Distribution](outputs/plots/adr_distribution.png)

Distribution of Average Daily Rate across all bookings. Right-skewed with most bookings under $200/night.

---

### ADR vs. Cancellation
![ADR vs Cancellation](outputs/plots/adr_vs_cancellation.png)

Relationship between ADR and cancellation status. Canceled bookings have slightly higher ADR on average.

---

### Lead Time vs. Cancellation
![Lead Time vs Cancellation](outputs/plots/leadtime_vs_cancellation.png)

**Critical finding:** Bookings with lead time > 200 days have ~60% cancellation rate. Lead time is one of the strongest predictors.

---

### Deposit Type vs. Cancellation
![Deposit vs Cancellation](outputs/plots/deposit_vs_cancellation.png)

**Surprising result:** Non-refundable deposits are associated with paradoxically HIGH cancellation rates, contrary to business intuition.

---

### Market Segment vs. Cancellation
![Market Segment Cancellation](outputs/plots/market_segment_cancellation.png)

Cancellation rates vary across market segments. Online TA has the highest booking volume, while different segments show distinct cancellation patterns.

---

### Correlation Heatmap
![Correlation Heatmap](outputs/plots/correlation_heatmap.png)

Full correlation matrix for all numerical features. Reveals relationships between features and potential multicollinearity.

---

### Monthly Booking Trends
![Monthly Booking Trend](outputs/plots/monthly_booking_trend.png)

Seasonal booking patterns: August is the peak month, January is the lowest. Clear seasonal cycles visible.

---

### Seasonal Pricing Trends
![Seasonal Pricing](outputs/plots/seasonal_pricing.png)

ADR variation by month and hotel type. Shows how pricing fluctuates with seasonal demand.

---

### Country-wise Analysis (Top 10)
![Country Analysis](outputs/plots/country_analysis.png)

Top booking countries: Portugal (PRT), United Kingdom (GBR), and France (FRA) lead in volume.

---

### Customer Segmentation
![Customer Segmentation](outputs/plots/customer_segmentation.png)

Breakdown by customer type, market segment, and distribution channel. Transient customers dominate.

---

## 📓 Notebook 03 — Baseline Models

### Confusion Matrix — Logistic Regression
![CM Logistic Regression](outputs/plots/cm_logistic_regression.png)

Logistic Regression confusion matrix. Shows good specificity (TN) but moderate sensitivity (TP) — misses some cancellations.

- Accuracy: 0.7970
- ROC-AUC: 0.8655

---

### Confusion Matrix — Decision Tree
![CM Decision Tree](outputs/plots/cm_decision_tree.png)

Decision Tree confusion matrix. Better balanced performance with improved recall compared to Logistic Regression.

- Accuracy: 0.8369
- ROC-AUC: 0.9176

---

### ROC Curve Comparison (Baseline)
![ROC Curve Comparison](outputs/plots/roc_curve_comparison.png)

ROC curves for both baseline models. Decision Tree shows better AUC despite lower precision in some areas.

---

### Feature Importance (Decision Tree)
![Feature Importance Baseline](outputs/plots/feature_importance.png)

Top features from the baseline Decision Tree model. `deposit_type`, `lead_time`, and `total_of_special_requests` are the most important predictors.

---

## 📓 Notebook 04 — Advanced Models

### Confusion Matrix — Random Forest
![CM Random Forest](outputs/plots/cm_random_forest.png)

Random Forest confusion matrix. Higher precision (0.8856) but moderate recall (0.7074).

- Accuracy: 0.8578
- ROC-AUC: 0.9356

---

### Confusion Matrix — Gradient Boosting
![CM Gradient Boosting](outputs/plots/cm_gradient_boosting.png)

Gradient Boosting confusion matrix. Good balance between precision and recall.

- Accuracy: 0.8657
- ROC-AUC: 0.9428

---

### Confusion Matrix — XGBoost
![CM XGBoost](outputs/plots/cm_xgboost.png)

XGBoost confusion matrix. **Best overall accuracy** (0.8702) and strongest F1-Score (0.8186).

- Accuracy: 0.8702
- ROC-AUC: 0.9453

---

### Confusion Matrix — Tuned Random Forest
![CM Tuned RF](outputs/plots/cm_tuned_rf.png)

GridSearchCV-tuned Random Forest. **Best ROC-AUC** (0.9454) among all models.

- Best Params: max_depth=20, min_samples_leaf=3, min_samples_split=5, n_estimators=300
- Accuracy: 0.8683
- ROC-AUC: 0.9454

---

### All Models — Performance Comparison
![All Models Comparison](outputs/plots/all_models_comparison.png)

Side-by-side comparison of all 6 models across Accuracy, Precision, Recall, F1-Score, and ROC-AUC. Also includes combined ROC curves.

---

### Cross-Validation Comparison
![Cross Validation](outputs/plots/cross_validation_comparison.png)

5-Fold Stratified Cross-Validation box plot. Shows model stability — XGBoost achieves the highest mean AUC (0.9462) with the lowest variance (±0.0024).

---

### Feature Importance — Advanced (Tuned Random Forest)
![Feature Importance Advanced](outputs/plots/feature_importance_advanced.png)

Top 20 feature importances from the Tuned Random Forest model. Key predictors:
1. `deposit_type_Non Refund` (0.1780)
2. `country` (0.1279)
3. `lead_time` (0.1111)
4. `total_of_special_requests` (0.0787)
5. `agent` (0.0539)

---

## 📊 Final Model Metrics Summary

```
======================================================================
  FINAL MODEL COMPARISON — ALL MODELS
======================================================================

                     Accuracy  Precision  Recall  F1-Score  ROC-AUC
Logistic Regression    0.7970     0.8032  0.5986    0.6859   0.8655
Decision Tree          0.8369     0.8106  0.7304    0.7684   0.9176
Random Forest          0.8578     0.8856  0.7074    0.7865   0.9356
Gradient Boosting      0.8657     0.8446  0.7811    0.8116   0.9428
XGBoost                0.8702     0.8486  0.7906    0.8186   0.9453
Tuned Random Forest    0.8683     0.8807  0.7454    0.8074   0.9454

>>> Best Model by ROC-AUC: Tuned Random Forest (0.9454)
>>> Best Model by Accuracy: XGBoost (0.8702)

======================================================================
  CROSS-VALIDATION SUMMARY (5-Fold Stratified)
======================================================================

Logistic Regression       | AUC: 0.8689 +/- 0.0048
Decision Tree             | AUC: 0.9185 +/- 0.0026
Random Forest             | AUC: 0.9359 +/- 0.0028
Gradient Boosting         | AUC: 0.9433 +/- 0.0028
XGBoost                   | AUC: 0.9462 +/- 0.0024
```

---

*Full metrics available in `outputs/model_metrics.txt`*
