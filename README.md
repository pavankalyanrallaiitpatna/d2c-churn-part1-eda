# Part 1: Data Audit, EDA & Business Understanding

## D2C Customer Churn Intelligence - Exploratory Data Analysis

### 📋 Project Overview
This repository contains the exploratory data analysis (EDA) and data audit for a D2C personal-care brand's customer churn prediction project. The goal is to understand customer behavior, identify data quality issues, and develop churn-risk hypotheses before building any predictive models.

### 📁 Repository Structure
```
part1_eda/
├── README.md                    # This file
├── eda_audit.ipynb             # Main analysis notebook
├── data_quality_report.md      # Data quality findings
├── business_memo.md            # Business recommendations
├── requirements.txt            # Python dependencies
├── outputs/                    # Generated charts and tables
│   └── figures/               # Saved visualizations
└── data/                       # Data loading instructions
```

### 🗂️ Dataset Description
The analysis uses the following datasets:
- **customers.csv** (2,400 rows) - Customer demographics and profile
- **orders.csv** (~10,009 rows) - Transaction history
- **support_tickets.csv** (~1,921 rows) - Customer service interactions
- **web_events_snapshot.csv** (2,400 rows) - Web/app activity
- **churn_labels.csv** (2,400 rows) - Target variable
- **intervention_history.csv** (2,400 rows) - Campaign history

**Snapshot Date:** 2025-09-30  
**Churn Definition:** No purchase in 60 days post-snapshot (2025-10-01 to 2025-11-29)

### 🚀 Setup Instructions

1. **Clone the repository:**
```bash
git clone <repository-url>
cd part1_eda
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

3. **Data Setup:**
   - Download the dataset from: [Google Drive Link](https://drive.google.com/drive/folders/1PmLapJI1VSDgvl_AxARNKwM1MCd3WFX0)
   - Place all CSV files in a `data/` folder or update the `DATA_PATH` variable in the notebook

4. **Run the notebook:**
```bash
jupyter notebook eda_audit.ipynb
```

### 📊 Key Analysis Sections

1. **Data Loading & Schema Inspection**
   - Load all datasets and verify structure
   - Check data types and primary keys

2. **Data Quality Audit**
   - Missing values analysis
   - Duplicate detection
   - Outlier identification
   - Date consistency checks
   - Leakage risk assessment

3. **Exploratory Data Analysis**
   - Customer demographics distribution
   - Order behavior patterns
   - Support ticket analysis
   - Web activity patterns
   - Churn distribution

4. **Churn Risk Hypotheses**
   - Five evidence-backed hypotheses
   - Supporting visualizations

5. **Business Memo**
   - Key findings summary
   - Recommended investigations

### 📈 Key Findings Preview

- Overall churn rate: ~40%
- Identified data quality issues: duplicate orders, missing ratings, outlier transactions
- Strong churn indicators: low engagement, high support tickets, long recency

### 👤 Author
Created for D2C Customer Churn Intelligence Capstone Project

### 📝 License
This project is for educational purposes.
