# 📊 Telco Customer Churn Analysis
### Future Interns — Data Science & Analytics | Task 2 (2026)

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?style=for-the-badge&logo=powerbi)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📌 Project Overview

This project is a complete **Customer Retention & Churn Analysis** built on real-world Telco customer data. The goal is to understand why customers leave, identify high-risk segments, and provide actionable business recommendations to reduce churn and protect revenue.

This analysis simulates the actual work done by data analysts in **product, growth, and retention teams** at SaaS and subscription-based businesses.

---

## 🎯 Business Problem

> *"Why are customers leaving — and what can we do to keep them?"*

Customer churn directly impacts revenue and growth. In this project, I analyzed 7,043 Telco customers to answer:

- What is the overall churn rate?
- Which customer segments are most likely to churn?
- How long do customers stay before leaving?
- What services and contract types drive retention?
- How much revenue is lost due to churn?
- What actions can the business take to reduce churn?

---

## 📁 Project Structure

```
Telco-Customer-Churn-Analysis/
│
├── 📂 data/
│   └── TelcoCustomerChurn.csv         # Original raw dataset
│
├── 📂 cleaned_data/
│   └── telco_churn_cleaned.csv         # Cleaned dataset used for analysis
│
├── 📂 notebooks/
│   └── churn_analysis.ipynb            # Full Python EDA & analysis notebook
│
├── 📂 dashboard/
│   └── Telco_Churn_Dashboard.pbix      # Power BI dashboard file
│
├── 📂 screenshots/
│   ├── overview.png                    # Dashboard Overview page
│   ├── churn_analysis.png              # Churn Analysis page
│   ├── cohort_segmentation.png         # Cohort & Segmentation page
│   ├── retention_drivers.png           # Retention Drivers page
│   └── revenue_impact.png             # Revenue Impact page
│
└── README.md                           # Project documentation
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python** | Data cleaning, EDA, cohort analysis |
| **Pandas** | Data manipulation and transformation |
| **Matplotlib & Seaborn** | Data visualization |
| **Power BI** | Interactive dashboard and final report |
| **GitHub** | Version control and portfolio showcase |

---

## 📊 Dataset

- **Source:** [Telco Customer Churn Dataset — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Records:** 7,043 customers
- **Features:** 21 columns including demographics, services, contract, billing, and churn status

| Column | Description |
|--------|-------------|
| `customerID` | Unique customer identifier |
| `gender` | Customer gender |
| `SeniorCitizen` | Whether the customer is a senior citizen |
| `Partner` | Whether the customer has a partner |
| `Dependents` | Whether the customer has dependents |
| `tenure` | Number of months with the company |
| `Contract` | Contract type (Month-to-month, One year, Two year) |
| `MonthlyCharges` | Monthly billing amount |
| `TotalCharges` | Total amount billed |
| `Churn` | Whether the customer churned (Yes/No) |

---

## 🔄 Project Workflow

```
Raw Data
   │
   ▼
Data Cleaning
(Null handling, type conversion, label standardization)
   │
   ▼
Exploratory Data Analysis
(Churn by demographics, services, contracts, charges)
   │
   ▼
Cohort & Segmentation Analysis
(Tenure cohorts, high-risk & loyal customer profiles)
   │
   ▼
Customer Lifetime Metrics
(Avg tenure, avg charges, revenue lost)
   │
   ▼
Retention Drivers
(Top factors reducing & increasing churn)
   │
   ▼
Power BI Dashboard
(5-page interactive dashboard)
   │
   ▼
Business Recommendations
(5 actionable strategies for the business)
```

---

## 🔍 Key Findings

| Metric | Value |
|--------|-------|
| Overall Churn Rate | ~26% |
| Highest Risk Segment | Month-to-month + Fiber Optic + No add-ons |
| Lowest Churn Segment | Two-year contracts |
| Highest Risk Tenure | 0–12 months |
| Payment Method Risk | Electronic Check (highest churn) |
| Top Retention Driver | Online Security + Tech Support add-ons |

---

## 📈 Power BI Dashboard Pages

| Page | Content |
|------|---------|
| **Overview** | KPI cards, Churn pie chart, Customer breakdown |
| **Churn Analysis** | Churn by contract, internet, payment, demographics |
| **Cohort & Segmentation** | Tenure cohorts, heatmap, segment comparison |
| **Retention Drivers** | Service adoption, top reduce/increase churn factors |
| **Revenue Impact** | Revenue lost by contract, internet, tenure cohort |

---

## 💡 Business Recommendations

### 1. 📋 Convert Month-to-Month Customers to Long-Term Contracts
Month-to-month customers have the highest churn rate. Offer discounts or free add-ons to encourage switching to annual or two-year contracts.

### 2. 🌐 Improve Fiber Optic Service Quality or Pricing
Fiber Optic customers churn at surprisingly high rates despite paying the most. Investigate pricing competitiveness and service quality issues.

### 3. 🔒 Promote Online Security & Tech Support Add-ons
Customers with these services churn significantly less. Offer free trials to new customers to increase add-on adoption and switching costs.

### 4. 🤝 Launch an Early Retention Program (0–12 Months)
New customers are the highest churn risk. Implement welcome calls, 30-day check-ins, and loyalty rewards at the 3-month milestone.

### 5. 💳 Reduce Electronic Check Payment Friction
Electronic Check users churn the most. Incentivize switching to automatic payments with small monthly discounts.

---

## 🚀 How to Run This Project

### Python Analysis
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Telco-Customer-Churn-Analysis.git
cd Telco-Customer-Churn-Analysis

# Install required libraries
pip install pandas matplotlib seaborn

```

### Power BI Dashboard
1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/)
2. Open `dashboard/Telco_Churn_Dashboard.pbix`
3. Explore all 5 dashboard pages interactively

---

## 📸 Dashboard Preview

### Overview Page
![Overview](screenshots/overview.png)

### Churn Analysis Page
![Churn Analysis](screenshots/churn_analysis.png)

### Revenue Impact Page
![Revenue Impact](screenshots/revenue_impact.png)

---

## 🎓 Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Cohort analysis and customer segmentation
- Customer lifetime metrics calculation
- Business-focused insight generation
- Interactive dashboard design (Power BI)
- Data-driven business recommendations

---

## 👤 Author

**Vijaya Kumar Kanipakam**
- 🔗 LinkedIn: [Connect with me professionally](https://www.linkedin.com/in/vijay-kumar-2705m/)
- 💻 GitHub: [Your GitHub Profile](https://github.com/Vijay2705bp)
- 📧 Email: kanipakamvijayakumar2004@gmail.com

---

## 🏢 Internship

This project was completed as part of the **Data Science & Analytics Internship** at:

**[Future Interns](https://futureinterns.com/)** — Task 2: Customer Retention & Churn Analysis

[![Future Interns](https://img.shields.io/badge/Future%20Interns-Data%20Science%20Task%202-blue?style=for-the-badge)](https://futureinterns.com/data-science-analytics-task-2-2026/)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ **If you found this project helpful, please give it a star!** ⭐
