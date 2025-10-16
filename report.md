# SDG 11: Predicting Urban Air Quality (PM2.5)

## Problem & SDG Alignment
We forecast hourly PM2.5 to enable proactive urban interventions aligned with SDG 11.6 (reduce environmental impact of cities with focus on air quality).

## Approach
- Supervised regression using tree-based models
- Features: meteorology (temperature, humidity), co-pollutants where available, temporal features (hour, weekday)
- Target: PM2.5 (from dataset)

## Data
- Primary: UCI Beijing PM2.5 Data Set (hourly measurements)
- Cleaning: handle missing/invalid values, outlier clipping, scaling where helpful

## Results (to be updated after training)
- Metrics: MAE, RMSE on unseen test set
- Key findings: top features, temporal patterns, high-risk periods

## Ethics & Risks
- Data gaps can underrepresent vulnerable neighborhoods; complement with additional stations where possible
- Model should not be used to downplay emissions; communicate uncertainty
- Ensure accessibility of alerts to all groups

## Next Steps
- Compare XGBoost/LightGBM vs. RandomForest
- Integrate OpenAQ for multi-city generalization
- Deploy simple dashboard for city ops centers
