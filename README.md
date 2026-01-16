# Customer Segmentation & Churn Risk Analysis

## Project Overview
Customer churn is a major challenge in the telecom industry, as retaining existing customers is more cost-effective than acquiring new ones.  
This project focuses on **segmenting telecom customers into meaningful groups** using **unsupervised machine learning** to understand customer behavior and analyze churn risk.

The analysis uses **K-Means clustering** to identify distinct customer segments and derives actionable business insights to support retention strategies.

---

## Objective
- Segment telecom customers based on usage, billing, and service patterns  
- Identify customer groups with high churn risk  
- Analyze behavioral differences across customer segments  
- Provide business-oriented recommendations to reduce churn  

---

## Dataset
- **Name:** Telco Customer Churn Dataset  
- **Source:** Kaggle  
- **Size:** ~7,000 customer records  
- **Features Include:**  
  - Tenure  
  - MonthlyCharges  
  - TotalCharges  
  - Contract Type  
  - Internet Service  
  - Payment Method  
  - Churn (used only for evaluation)

---

## Methodology
1. Data cleaning and preprocessing  
2. Feature selection and encoding of categorical variables  
3. Feature scaling using **StandardScaler**  
4. Customer segmentation using **K-Means clustering**  
5. Selection of optimal number of clusters using the **Elbow Method**  
6. Cluster profiling using numerical and categorical analysis  
7. Churn analysis performed **after clustering** to avoid data leakage  
8. **PCA** applied for dimensionality reduction and cluster visualization  

---

## Key Results
- Identified **five distinct customer segments** with unique behavior patterns  
- Discovered a **high-risk customer segment with over 50% churn rate**, primarily driven by:  
  - Month-to-month contracts  
  - High monthly charges  
- Long-term contract customers showed significantly lower churn rates  

---

## Visualizations
- Boxplots to compare tenure and monthly charges across clusters  
- Stacked bar charts for categorical feature distribution  
- PCA-based 2D scatter plot for visual assessment of cluster separation  

---

## Tools & Technologies
- **Programming Language:** Python  
- **Libraries:**  
  - Pandas  
  - NumPy  
  - Scikit-learn  
  - Matplotlib  
  - Seaborn  
