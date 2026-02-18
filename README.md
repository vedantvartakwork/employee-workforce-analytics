# Employee Segmentation & Workforce Analytics

**Portfolio Project:** People Analytics using Python, Pandas, Scikit-Learn, and Jupyter

---

## 📌 Overview

A data science project analyzing employee attrition and workforce segmentation. The goal was to identify retention risks, profile workforce segments, and generate actionable HR recommendations.

**Key Finding:** Employees working overtime show **3x higher attrition** (30.5% vs 10.4%), and the first 2 years are critical for retention (29.8% leave rate).

---

## 📊 Dataset

- **Source:** IBM HR Analytics Employee Attrition Dataset
- **Size:** 1,470 employees, 35+ workforce attributes
- **Target:** Attrition (Yes/No)

---

## 🎯 Project Objectives

1. ✅ Analyze workforce patterns and attrition drivers
2. ✅ Segment employees using KMeans clustering (4 segments)
3. ✅ Identify high-risk retention profiles
4. ✅ Deliver data-driven HR recommendations
5. ✅ Produce cleaned dataset for Power BI dashboards

---

## 🧠 Methodology

### 1. Data Preparation
- Removed redundant HR system fields (`EmployeeCount`, `StandardHours`, `Over18`, `EmployeeNumber`)
- Encoded categorical variables (Label encoding for binary, one-hot for multi-class)
- Validated data quality and distributions

### 2. Feature Engineering
- **Tenure groups:** 0-2, 3-5, 6-10, 10+ years
- **Income bands:** Low, Medium, High (using quantiles)
- **Overtime flag:** Binary indicator for OT work
- **Satisfaction score:** Aggregated 4 satisfaction metrics (0-1 normalized)

### 3. Exploratory Data Analysis (EDA)
- Attrition distribution
- Attrition vs Overtime (strong signal)
- Satisfaction by attrition status
- Tenure KDE plot (early tenure = higher risk)
- Department-level rates
- Correlation heatmap (all numeric features)

### 4. Employee Segmentation (KMeans)
- **Features:** MonthlyIncome, YearsAtCompany, JobSatisfaction, PerformanceRating, Age
- **Elbow method:** Determined k=4 as optimal
- **Clusters:**
  - **Cluster 0** (393): Low income, low satisfaction, **20.4% attrition** (burnout risk)
  - **Cluster 1** (229): High income, 15+ tenure, **7.4% attrition** (loyal core)
  - **Cluster 2** (640): Mid income, high satisfaction, **16.1% attrition** (stable)
  - **Cluster 3** (208): Top performers, **17.8% attrition** (high potential)
- **Visualization:** PCA 2D projection with cluster and attrition overlays

### 5. Risk Analysis
- **Attrition by overtime:** 30.5% (OT) vs 10.4% (no OT)
- **Attrition by tenure:** 29.8% (0-2 yrs) → 8.1% (10+ yrs)
- **High-risk profile:** Young, lower income, lower satisfaction, works OT

### 6. HR Recommendations
1. **Reduce sustained overtime** – implement workload balance initiatives
2. **Strengthen onboarding** – critical first 2-year retention window
3. **Engagement programs** – targeted for low-satisfaction groups
4. **Department-specific plans** – based on departmental attrition rates
5. **Monitor dashboards** – track cluster metrics and early warning signals

---

## 📁 Project Structure

```
employee-workforce-analytics/
├── Employee_Segmentation_Workforce_Analytics.ipynb    # Main analysis notebook
├── cleaned_hr_data.csv                                 # Processed dataset (with cluster labels)
├── hr_data.csv                                         # Raw dataset
├── README.md                                           # This file
└── .gitignore                                          # Git ignore patterns
```

---

## 🛠️ Tech Stack

- **Python 3.9+**
- **Pandas** – data manipulation & analysis
- **NumPy** – numerical computing
- **Scikit-Learn** – preprocessing, clustering, PCA
- **Matplotlib & Seaborn** – visualizations
- **Jupyter Notebook** – interactive analysis

---

## 📈 Key Insights

| Metric | Finding |
|--------|---------|
| **Overall Attrition** | 16.1% (237 of 1,470 employees) |
| **Overtime Impact** | 3x higher attrition (30.5% vs 10.4%) |
| **Tenure Risk** | 29.8% in 0-2 years; 8.1% in 10+ years |
| **Satisfaction Signal** | Mean satisfaction score: 0.52 for leavers vs 0.59 for stayers |
| **Age Profile** | Leavers avg. 33.6 years old (early career risk) |
| **Best Retention** | Cluster 1 (loyal core): 7.4% attrition, high tenure & income |

---

## 🚀 Usage

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Run the Notebook
```bash
jupyter notebook Employee_Segmentation_Workforce_Analytics.ipynb
```

### Outputs
- **Cleaned dataset:** `cleaned_hr_data.csv` (with cluster labels for Power BI)
- **Visualizations:** 6 plots embedded in notebook (attrition, clustering, correlations)
- **Cluster profiles:** Summary tables by segment

---

## 🔍 Cluster Interpretation

**Cluster 0: Burnout Risk** (393 employees, 20.4% attrition)
- Lower income (~$4,880), mid-tenure (5.4 yrs), low satisfaction (1.5/4)
- Requires: workload balance, engagement programs, career development

**Cluster 1: Loyal Core** (229 employees, 7.4% attrition)
- High income (~$14,983), long tenure (15.2 yrs), solid satisfaction (2.7/4)
- Requires: retention bonuses, leadership development, succession planning

**Cluster 2: Stable Contributors** (640 employees, 16.1% attrition)
- Mid income (~$4,813), mid-tenure (5.4 yrs), high satisfaction (3.5/4)
- Requires: career paths, growth opportunities, continued engagement

**Cluster 3: High Performers** (208 employees, 17.8% attrition)
- Mid-high income (~$5,434), mid-tenure (6.1 yrs), top rating (4/4)
- Requires: career acceleration, executive coaching, retention incentives

---

## 💡 Business Impact

This analysis enables HR leadership to:
- **Identify risk:** Early-career employees and overtime workers need urgent retention focus
- **Segment interventions:** Tailor programs by cluster (engagement, balance, development)
- **Measure ROI:** Monitor cleaned dataset in dashboards to track attrition trends post-intervention
- **Reduce cost:** Prevent costly turnover (avg. 1.5–2x salary replacement cost per departure)

---

## 📊 Next Steps (Optional Enhancements)

- Build a **predictive attrition model** (Logistic Regression / XGBoost)
- Add **SHAP explainability** for feature-level insights
- Deploy **Power BI dashboard** for real-time HR monitoring
- Implement **automated monthly updates** with new employee data
- A/B test **retention interventions** by cluster

---

## 📝 Author

**Vedant Vartak**  
People Analytics Data Scientist  
*Portfolio Project – Employee Retention & Workforce Segmentation*

---

## 📄 License

Open for portfolio and educational use.

---

*Last updated: February 18, 2026*
