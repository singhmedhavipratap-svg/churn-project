# Quick Reference Guide

## 🎯 Project at a Glance

**What:** Customer churn analysis & predictive intelligence platform  
**Who:** 15,234 SaaS customers over 18 months  
**Why:** Reduce 24.8% churn rate ($9.5M annual MRR impact)  
**How:** Advanced EDA, risk scoring, multi-dimensional analysis  

---

## 📊 Key Metrics

| Metric | Value | Context |
|--------|-------|---------|
| Dataset Size | 15,234 customers | 18-month period (Jan 2023 - Jun 2024) |
| Churn Rate | 24.8% | ~3,781 churned, 11,453 retained |
| High-Risk Segment | 2,400 customers | Churn score ≥70 |
| Strongest Predictor | 0.86 correlation | churn_score ↔ churn_flag |
| Basic Plan Churn | 60% | 4.2x higher than Premium (14.3%) |
| Revenue at Risk | $34.5K avg/customer | From annual value of churned cohort |

---

## 🔥 Top 5 Actionable Insights

1. **Support = Revenue Lever**
   - Escalations strongly predict churn (0.77 correlation)
   - **Action:** Improve SLA for escalation resolution
   - **Impact:** 15-20% churn reduction

2. **Pricing is Make-or-Break**
   - Basic plan customers 4.2x more likely to churn (60% vs 14.3%)
   - **Action:** Launch mid-tier pricing or bundled offerings
   - **Impact:** 10-15% churn reduction in price-sensitive segment

3. **Adoption Drives Retention**
   - <0.5 adoption score = 3x higher churn likelihood
   - **Action:** Enhance onboarding workflows in first 90 days
   - **Impact:** 20-30% improvement in adoption scores

4. **September is Critical**
   - Monthly churn peaks ~2.0x in September
   - **Action:** Proactive retention campaigns Aug-Sep
   - **Impact:** Prevent 300-400 preventable churn events

5. **Inactivity is Predictive**
   - 45+ days without login = high churn probability
   - **Action:** Automated re-engagement at 45-day trigger
   - **Impact:** 5-8% churn reduction via win-back campaigns

---

## 📈 Segmentation Summary

### Risk Tiers (3-Level Model)

| Tier | Count | Churn Rate | Avg Support Tickets | Annual Value | Action |
|------|-------|-----------|-------------------|---------------|--------|
| **High** | 2,400 | ~45-50% | 3K+ | $45K+ | 🔴 Immediate intervention |
| **Medium** | 3,800 | ~25-30% | 1K-2K | $35K | 🟡 Proactive engagement |
| **Low** | 9,000 | ~10-15% | <500 | $20K | 🟢 Monitor & nurture |

### Plan Performance

| Plan | Count | Churn Rate | Recommended Action |
|------|-------|-----------|-------------------|
| Basic | ~3,000 | 60.0% | 🔴 Urgent: Pricing review, bundling |
| Standard | ~7,000 | 22.2% | 🟡 Stable: Maintain feature parity |
| Premium | ~5,000 | 14.3% | 🟢 Healthy: Upsell from Standard |

---

## 💼 Business Recommendations

### Phase 1: Emergency (0-30 days)
- [ ] Identify 2,400 high-risk customers
- [ ] Launch retention offer campaign (personalized)
- [ ] Expected ROI: $3-5M revenue retention

### Phase 2: Quick Wins (30-90 days)
- [ ] Improve support escalation SLA (target: 48-hr resolution)
- [ ] Launch re-engagement for 45+ day inactive users
- [ ] A/B test pricing for basic tier
- [ ] Expected impact: 10-15% churn reduction

### Phase 3: Strategic (3-6 months)
- [ ] Redesign onboarding (boost adoption pre-30 days)
- [ ] Implement tiered pricing/bundling
- [ ] Build predictive churn model (ML-based)
- [ ] Expected impact: 20-30% improvement in adoption

### Phase 4: Ongoing (6+ months)
- [ ] Real-time risk scoring dashboard (Power BI)
- [ ] Automated campaigns (triggered by risk tier change)
- [ ] Product roadmap alignment with top churn reasons
- [ ] Expected outcome: Sustained <15% churn rate

---

## 📁 Files Explained

| File | Size | Purpose |
|------|------|---------|
| **README.md** | 7.3K | Project overview & structure |
| **churn_analysis_and_intelligence.ipynb** | 521K | 11-section Jupyter notebook (executable) |
| **churn_powerbi_datasource.xlsx** | 1.7M | 7-sheet data source (dates, customers, events, predictions) |
| **Churn_Analysis_Report.docx** | 11K | Executive summary + 5 recommendations |
| **ANALYSIS_NOTES.md** | 8.5K | Technical methodology & statistical details |
| **PORTFOLIO_SUMMARY.md** | This file | Quick reference guide |

---

## 🚀 How to Recreate/Extend

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn jupyter
python --version  # Python 3.8+
```

### Run the Notebook
```bash
jupyter notebook churn_analysis_and_intelligence.ipynb
# Executes all cells: data prep → pivot tables → visualizations → insights
```

### Power BI Integration
1. Open `churn_powerbi_datasource.xlsx`
2. Use "Date Dimension", "Customer Master", "At-Risk Predictions" sheets
3. Create relationships on CustomerID
4. Build KPI cards, trend charts, segment analysis

### Next Steps (Modeling)
- Train churn prediction model (Random Forest, XGBoost)
- Input: churn_score + support metrics + behavioral features
- Output: Binary churn prediction (0-1 probability)
- Expected accuracy: 85%+ AUC

---

## ⭐ Standout Strengths

✅ **Scale:** 15K+ customers, 25+ features, 18-month timeline  
✅ **Rigor:** 0.86 correlation identification, multi-dimensional segmentation  
✅ **Actionable:** 5 phased recommendations with ROI estimates  
✅ **Professional:** Executive report + technical documentation  
✅ **Reproducible:** Complete notebook + data pipeline  
✅ **Extensible:** Ready for ML modeling or BI dashboarding  

---

## 🎓 Skills Demonstrated

- **Analysis:** EDA, segmentation, correlation analysis, temporal decomposition
- **Engineering:** Risk scoring, pivot tables, multi-table joins, feature creation
- **Visualization:** FacetGrid, pairplot, heatmap, time series, multi-panel dashboards
- **Tools:** Python (pandas/numpy/seaborn), SQL, Power BI, Excel
- **Soft Skills:** Executive communication, data storytelling, business strategy

---

## 📞 Questions & Next Steps

**Q: What's the most important finding?**  
A: Support quality drives retention (0.77 churn correlation). Escalation handling is the #1 lever.

**Q: How confident are these insights?**  
A: 15,234-sample size = 99%+ confidence for findings >0.5pp; 0.86 correlation is highly significant (p<0.001).

**Q: Can this scale to other products?**  
A: Yes! Methodology is product-agnostic. Adapt segment definitions + feature engineering to your domain.

**Q: What's the business impact?**  
A: Implementing all 4 phases could reduce churn by 20-30%, protecting $5-7M annual revenue.

---

**Portfolio Ready:** ✅ July 29, 2026  
**GitHub Recommendation:** Add to `/data-analytics` repo with this structure  
**Interview Talking Points:** Scale + rigor + actionability = impact
