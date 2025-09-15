# Salifort Motors — HR Attrition Executive Report

## Issue / Problem
Unexpected employee turnover disrupts delivery, increases hiring costs, and erodes team know-how. Leaders need an early-warning signal to target proactive retention where it matters most.

## Response
- Built a **recall-first** attrition model and selected the **champion by cross-validated Average Precision (CV-AP)**.
- **Operating threshold** was **frozen on validation** to meet a ≈**0.90 recall** target; no test-set tuning.
- Translated scores into **risk tiers** to align outreach volume with HR capacity.

## Impact
- **Policy performance (Test, confirmation only):** Precision **0.981**, Recall **0.899**, Accuracy **0.980** (τ≈0.912).
- **Outreach volume:** ~**15%** of employees flagged under the policy; manageable for targeted 1:1s and stay-interviews.
- **Misses avoided:** ~**9 out of 10** likely leavers are caught before they exit.
- **Champion vs. challenger:** XGBoost deployed; Random Forest retained as a monitored challenger.

## Visuals
![Global Feature Importance (XGBoost F-score)](/visuals/feature_importance_weight.png)  
*Hours, satisfaction, tenure, and promotion/compensation drive attrition risk; prioritize these.*

![SHAP Beeswarm (Holdout)](/visuals/shap_beeswarm.png)  
*Personalize outreach: low satisfaction/high hours raise risk; promotion lowers it.*

## Insights/Next Steps
- **Where to act:** Low **satisfaction**, **mid-tenure** peaks, and sustained **high hours** are the strongest, consistent signals.
- **Playbook:** For each flagged employee, pair outreach with the top contributing factors (e.g., workload reset, career/progression conversation, recognition review).
- **Governance:** Review the **threshold** quarterly (HR + Legal) and monitor **flag rate, precision, recall, calibration**, and **segment parity** (department, tenure band, salary band).
- **Experiment:** Pilot interventions in 1–2 departments; log actions and outcomes to separate **model quality** from **program efficacy**.