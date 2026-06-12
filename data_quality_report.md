# Data Quality Report

## D2C Customer Churn Intelligence Project

**Report Date:** 2025-10-15  
**Snapshot Date:** 2025-09-30  
**Prepared by:** Data Analytics Team

---

## Executive Summary

This report documents data quality issues identified in the D2C customer churn dataset. Understanding these issues is critical before building any predictive model or retention strategy.

**Key Finding:** The dataset contains several intentional data quality challenges that must be addressed to ensure accurate analysis and prevent data leakage in modeling.

---

## 1. Dataset Overview

| File | Rows | Columns | Primary Key |
|------|------|---------|-------------|
| customers.csv | 2,400 | 9 | customer_id |
| orders.csv | ~10,009 | 10 | order_id |
| support_tickets.csv | ~1,921 | 8 | ticket_id |
| web_events_snapshot.csv | 2,400 | 10 | customer_id |
| churn_labels.csv | 2,400 | 4 | customer_id |
| intervention_history.csv | 2,400 | 5 | customer_id |
| rfm_modeling_snapshot.csv | 2,400 | 27 | customer_id |

---

## 2. Missing Values

### 2.1 Customers Table

| Column | Missing Count | Missing % | Impact | Recommendation |
|--------|---------------|-----------|--------|----------------|
| loyalty_tier | ~1,386 | 57.8% | High | Create "Not Enrolled" category for missing values; this is meaningful data indicating non-membership |
| skin_type | ~401 | 16.7% | Medium | Create "Unknown" category; do not impute with mode as this may introduce bias |

### 2.2 Orders Table

| Column | Missing Count | Missing % | Impact | Recommendation |
|--------|---------------|-----------|--------|----------------|
| rating | ~80 | 0.8% | Low | Exclude from average calculations; do not impute as rating absence may be meaningful |

### Treatment Strategy
- **loyalty_tier:** Missing values represent customers not enrolled in loyalty program. Treat as a valid category "Not Enrolled" rather than imputing.
- **skin_type:** Missing values represent customers who did not provide this information. Use "Unknown" category.
- **rating:** When calculating average ratings, exclude null values rather than imputing.

---

## 3. Duplicate Records

### 3.1 Duplicate-like Orders (_DUP Suffix)

**Issue:** Some order IDs end with "_DUP" suffix, indicating potential duplicate entries.

| Metric | Value |
|--------|-------|
| Orders with _DUP suffix | ~100+ records |
| Pattern | ORD000XXX_DUP |

**Impact:** Including these records would:
- Inflate order frequency metrics
- Overstate monetary values
- Lead to incorrect RFM calculations

**Recommendation:** 
1. Remove all _DUP records before feature engineering
2. Investigate the source of duplicates in production systems
3. Document deduplication logic for reproducibility

### 3.2 Primary Key Validation

| Table | Duplicate Key Count | Status |
|-------|---------------------|--------|
| customers | 0 | ✓ Clean |
| support_tickets | 0 | ✓ Clean |
| web_events | 0 | ✓ Clean |
| churn_labels | 0 | ✓ Clean |

---

## 4. Outliers

### 4.1 Order Gross Amount

| Statistic | Value |
|-----------|-------|
| Mean | ~₹1,500 |
| Median | ~₹1,200 |
| Max | ₹24,789.38 |
| IQR Upper Bound | ~₹3,500 |
| Outliers Count | ~200-300 records |

**Extreme Outliers:** Several orders exceed ₹10,000, which is 8x the median order value.

**Recommendation:**
1. Investigate if extreme values are valid bulk orders or data entry errors
2. Consider capping at 99th percentile for modeling
3. Create a flag for high-value orders rather than removing them

### 4.2 Resolution Hours (Support Tickets)

| Statistic | Value |
|-----------|-------|
| Min | 1.0 hours |
| Max | 74.6 hours |
| Mean | ~24 hours |

**Observation:** Resolution times up to 74.6 hours (~3 days) appear reasonable for complex issues. No action needed.

---

## 5. Date Consistency Issues

### 5.1 Order Date Range

| Category | Date Range | Record Count |
|----------|------------|--------------|
| Pre-snapshot (Safe) | 2024-01-09 to 2025-09-30 | ~8,500 |
| Post-snapshot (Labels Only) | 2025-10-01 to 2025-11-29 | ~1,500 |

### 5.2 ⚠️ CRITICAL: Data Leakage Risk

**Issue:** The orders.csv file contains records dated after the snapshot date (2025-09-30).

**Impact:** Using post-snapshot orders as features would:
- Introduce data leakage
- Create artificially inflated model performance
- Result in a model that cannot work in production

**Recommendation:**
1. **ALWAYS filter orders where order_date <= '2025-09-30'** before feature engineering
2. Add explicit date filters in all data loading scripts
3. Add validation checks to ensure no post-snapshot data is used as features

---

## 6. Join/Key Consistency

### 6.1 Customer Coverage

| Table | Customers with Records | Customers Missing |
|-------|------------------------|-------------------|
| orders | 2,400 (100%) | 0 |
| support_tickets | ~1,200 (~50%) | ~1,200 |
| web_events | 2,400 (100%) | 0 |
| churn_labels | 2,400 (100%) | 0 |
| intervention | 2,400 (100%) | 0 |

**Observation:** Not all customers have support tickets. This is expected behavior, not a data quality issue. Approximately 50% of customers have not raised any support tickets.

### 6.2 Orphan Records

| Check | Result |
|-------|--------|
| Orders with unknown customer_id | 0 |
| Tickets with unknown customer_id | 0 |
| Web events with unknown customer_id | 0 |

**Status:** ✓ All records have valid customer references.

---

## 7. Data Type Issues

### 7.1 Date Columns

| Column | Current Type | Should Be |
|--------|--------------|-----------|
| order_date | string/object | datetime |
| signup_date | string/object | datetime |
| ticket_date | string/object | datetime |
| snapshot_date | string/object | datetime |

**Recommendation:** Convert all date columns to datetime type during data loading.

### 7.2 Categorical Variables

All categorical variables are stored as strings, which is correct. No encoding issues detected.

---

## 8. Potential Leakage Columns

### Columns That Must NOT Be Used as Features

| Column | Table | Reason |
|--------|-------|--------|
| churn_next_60d | rfm_modeling_snapshot | This IS the target variable |
| order_date > 2025-09-30 | orders | Post-snapshot data reveals future behavior |

### Columns That Are Safe to Use

All columns in:
- customers.csv
- support_tickets.csv (tickets before snapshot only)
- web_events_snapshot.csv
- intervention_history.csv
- rfm_modeling_snapshot.csv (except churn_next_60d)

---

## 9. Summary of Required Actions

### Before Feature Engineering

| Priority | Action | Impact |
|----------|--------|--------|
| 🔴 Critical | Filter orders to <= 2025-09-30 | Prevents data leakage |
| 🔴 Critical | Remove _DUP suffix orders | Prevents inflated metrics |
| 🟡 High | Handle missing loyalty_tier as "Not Enrolled" | Improves model accuracy |
| 🟡 High | Handle missing skin_type as "Unknown" | Maintains data integrity |
| 🟢 Medium | Cap gross_amount outliers or flag them | Reduces model sensitivity to outliers |
| 🟢 Medium | Convert date columns to datetime | Enables proper date arithmetic |

### Data Validation Checks

Add these checks to all data pipelines:

```python
# Check 1: No post-snapshot orders used
assert orders['order_date'].max() <= '2025-09-30', "Leakage: Post-snapshot orders detected"

# Check 2: No duplicate orders
assert orders['order_id'].str.contains('_DUP').sum() == 0, "Duplicate orders not removed"

# Check 3: All customers present
assert len(customers) == 2400, "Customer count mismatch"
```

---

## 10. Recommendations for Modeling

1. **Use the provided rfm_modeling_snapshot.csv** for quick modeling - it has pre-computed features without leakage
2. **If creating custom features**, always validate date filters
3. **Document all data cleaning steps** for reproducibility
4. **Create a validation set from the train split** to tune hyperparameters, keeping test set completely held out

---

*Report Version: 1.0*  
*Last Updated: 2025-10-15*
