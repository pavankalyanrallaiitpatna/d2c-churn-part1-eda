# Business Memo: Pre-Retention Campaign Investigation Findings

**To:** Product, Marketing, and Customer Support Leadership  
**From:** Data Analytics Team  
**Date:** October 15, 2025  
**Re:** Customer Churn Analysis - Key Findings Before Retention Campaign Launch

---

## Executive Summary

Before launching any retention campaign, our analysis of 2,400 customers reveals critical insights about churn patterns. **The current churn rate is approximately 40%**, meaning 4 out of 10 customers do not make a purchase in a 60-day window. This memo summarizes key patterns and recommends areas for investigation.

---

## Key Churn Risk Indicators

### 1. 🔴 Recency is the Strongest Signal

**Finding:** Customers who haven't ordered in 90+ days show churn rates exceeding 60%, compared to 25% for recent purchasers.

**Business Implication:** Time-based triggers should be a primary intervention mechanism. Waiting too long to re-engage customers significantly reduces retention chances.

**Recommendation:** Implement automated outreach at 30, 60, and 90 days post-purchase.

---

### 2. 🔴 Support Ticket Patterns Predict Churn

**Finding:** 
- Customers with 3+ support tickets have ~50% higher churn rate
- Negative sentiment tickets (damaged items, wrong items, product reactions) correlate with higher churn
- Reopened tickets are a red flag for dissatisfaction

**Business Implication:** Support interactions are both a risk signal AND a retention opportunity.

**Recommendation:** 
- Flag customers with multiple or negative-sentiment tickets for proactive outreach
- Investigate "product_reaction" issues - customers reporting adverse reactions are likely to churn
- Prioritize first-call resolution to prevent ticket reopening

---

### 3. 🟡 Web/App Engagement Decline

**Finding:** Churned customers show:
- 40% fewer web sessions in the 30 days before snapshot
- 5+ more days since last website visit
- Lower email open rates and campaign clicks

**Business Implication:** Declining digital engagement precedes churn. This is detectable before the customer is "lost."

**Recommendation:** Create engagement scoring and trigger campaigns when scores drop below threshold.

---

### 4. 🟡 Loyalty Program is Working (But Not Everyone is Enrolled)

**Finding:**
- ~58% of customers are NOT enrolled in the loyalty program
- Non-enrolled customers show ~8-10% higher churn rate than Silver/Gold/Platinum members
- Platinum members have the lowest churn rate

**Business Implication:** The loyalty program creates stickiness, but over half the customer base is not benefiting from it.

**Recommendation:** 
- Investigate barriers to loyalty program enrollment
- Create targeted enrollment campaigns for high-value non-members
- Consider automatic enrollment or opt-out model

---

### 5. 🟡 Return Behavior Signals Dissatisfaction

**Finding:** Customers with return rates above 25% show significantly elevated churn risk.

**Business Implication:** Returns may indicate product quality issues, wrong recommendations, or unmet expectations.

**Recommendation:**
- Analyze return reasons by product category
- Improve product descriptions and recommendations
- Consider proactive outreach after returns to address concerns

---

## Segments Requiring Special Attention

Based on our analysis, the following customer segments should be prioritized:

| Segment | Size (Est.) | Churn Risk | Suggested Action |
|---------|-------------|------------|------------------|
| High-value customers with recent tickets | ~200 | HIGH | Personal outreach, premium support |
| Lapsed customers (90+ days) | ~400 | VERY HIGH | Win-back campaign, significant offer |
| Low engagement, no loyalty | ~300 | HIGH | Re-engagement + loyalty enrollment |
| High returners | ~150 | HIGH | Product satisfaction survey, quality check |
| New customers (< 90 days tenure) | ~300 | MEDIUM | Onboarding optimization |

---

## Data Quality Concerns

Before launching campaigns, be aware of these data issues:

1. **58% of customers have no loyalty tier data** - This represents non-enrolled customers, not missing data
2. **Some duplicate order records exist** - Will be cleaned before modeling
3. **Support tickets only available for ~50% of customers** - Absence of tickets may indicate satisfaction OR low engagement

---

## Recommended Investigations Before Campaign Launch

### Immediate (Week 1)

1. **Why aren't 58% of customers in the loyalty program?**
   - Is enrollment friction too high?
   - Are benefits not compelling?
   - Do they not know about it?

2. **What's causing "product_reaction" support tickets?**
   - Which products are involved?
   - Is this a quality control issue?
   - Do these customers get proper resolution?

### Short-term (Week 2-3)

3. **Why do some campaigns work better than others?**
   - "Bundle discount" shows lower churn - what's different about these customers?
   - "None" (no campaign) customers have highest churn - are we missing opportunities?

4. **Channel acquisition quality analysis**
   - Do some channels bring lower-quality customers?
   - Should marketing spend be reallocated?

### Medium-term (Month 1)

5. **Build automated churn scoring**
   - Integrate signals from this analysis
   - Create real-time risk flags in CRM
   - Enable proactive intervention

---

## Budget Prioritization Recommendation

Given limited retention budget, prioritize in this order:

1. **High-value customers showing early warning signs** (highest ROI)
2. **Recently lapsed customers (60-90 days)** (still recoverable)
3. **Loyalty program enrollment for engaged non-members** (long-term value)
4. **Long-lapsed customers (120+ days)** (lower probability but worth attempting)

⚠️ **Do NOT blindly discount to everyone** - This erodes margins and may train customers to wait for discounts.

---

## Next Steps

1. Review this memo with stakeholders
2. Approve priority segments for intervention
3. Design A/B tests for retention campaigns
4. Proceed to predictive modeling (Part 3) for automated scoring
5. Build API for CRM integration (Part 4)

---

*This analysis is based on data as of September 30, 2025. Findings should be validated with the most recent data before campaign execution.*

**Contact:** Data Analytics Team  
**Attachments:** See `eda_audit.ipynb` for detailed analysis and visualizations
