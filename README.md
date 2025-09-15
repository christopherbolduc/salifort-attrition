> This project is the final Capstone Project of the [Google Advanced Data Analytics Professional Certificate](https://www.coursera.org/professional-certificates/google-advanced-data-analytics) and focuses on predicting employee attrition (turnover) using HR data for the fictional company Salifort Motors.

# Salifort Motors — HR Attrition Prediction

## Business Case
Employee turnover at Salifort Motors disrupts productivity, increases recruiting and onboarding costs, and erodes team expertise. Managers need early warning on which employees are likely to leave so they can target practical, budget-aware interventions where they will matter most.

**What decisions this model informs**
- Prioritize **retention outreach** (manager one-on-ones, career conversations, stay interviews).
- Target **compensation / promotion reviews** and recognition programs where risk is highest.
- Rebalance **workload and scheduling** to relieve burnout signals.
- Plan **hiring pipelines** and backfill timing with a clearer view of likely departures.

**Why now**
- Historical HR data contains stable signals (satisfaction, tenure patterns, workload).
- A **recall-first** approach minimizes missed churners so leaders can intervene earlier, while tiered thresholds keep outreach volumes manageable.

## Objective
Build a practical, explainable attrition model for Salifort Motors and set an **operating threshold** that aligns with a **recall-first** business priority—so managers catch as many true leavers as feasible while keeping outreach effort controlled. Translate scores into **actionable risk tiers** to guide targeted retention actions (stay interviews, workload relief, recognition/promotion review), and document the approach for reproducibility and auditability.

---

## What We Built

### Champion Model & Operating Point

- **Champion selection rule:** Select the model with the highest cross-validated Average Precision (CV-AP) across folds. (If statistically tied, break ties by calibration / decision quality; not needed here.)
- **Champion by CV-AP:** XGBoost (see notebooks for fold-wise CV-AP).  
- **Operating threshold (frozen on validation):** τ ≈ 0.912 for XGBoost, chosen to satisfy a ~0.90 recall target on the validation set. We pick the highest threshold that still meets the target to minimize outreach volume. No test-set tuning.
- **Flag rate at frozen τ:** ~15% of employees flagged "at risk" (capacity-aware outreach).

## Model Card (Key Metrics)

**Selection rule:** Champion is chosen by cross-validated Average Precision (CV-AP) across folds. Thresholds are frozen on validation to meet the business recall target; test is used only once for out-of-sample confirmation.

| Model               | Split                 | Accuracy | Precision | Recall | F1    | ROC-AUC | PR-AUC |
|---------------------|-----------------------|----------|-----------|--------|-------|---------|--------|
| Dummy               | Validation            | 0.726    | 0.174     | 0.173  | 0.174 | 0.505   | 0.167  |
| Logistic Regression | Validation            | 0.694    | 0.341     | 0.902  | 0.494 | 0.829   | 0.377  |
| Random Forest       | Validation            | 0.982    | 0.986     | 0.902  | 0.942 | 0.985   | 0.969  |
| Random Forest       | Test (frozen τ=0.883) | 0.979    | 0.978     | 0.892  | 0.933 | 0.981   | 0.959  |
| XGBoost             | Validation            | 0.982    | 0.986     | 0.902  | 0.942 | 0.986   | 0.966  |
| XGBoost             | Test (frozen τ=0.912) | 0.980    | 0.981     | 0.899  | 0.938 | 0.983   | 0.963  |

> **Notes**
> - **AUC metrics (ROC/PR)** are threshold-independent and are reported for context but not used to select the champion or set the operating point.
> - **No test peeking:** Thresholds are selected on validation and then evaluated once on test. Model + policy are saved for reproducibility.

---

## Key Drivers (Feature Importance & SHAP)

We combine **global importance** from the champion XGBoost model with SHAP to validate *directionality* and *interaction effects* on holdout data. Together, they explain *why* employees are flagged and guide targeted retention actions.

**Consistent signals (aligned with EDA):**
- **Satisfaction** — lower satisfaction strongly increases attrition risk.
- **Tenure** — a mid-tenure peak in risk; very short and very long tenure tend to be safer.
- **Workload / hours** — sustained high hours (and other intensity markers) elevate risk; managing capacity helps.
- **Performance & projects** — interacts with hours/tenure; mismatches (e.g., high hours with stagnant recognition) are risky.
- **Compensation & promotion** — low salary and no recent promotion are risk factors; advancements are protective.

### Global Feature Importance (XGBoost F-score)
<img src="visuals/feature_importance_weight.png" alt="Top feature importances from XGBoost (F-score / split frequency)">

*Hours, satisfaction, tenure, and promotion/compensation drive attrition risk; prioritize these.*

### SHAP Beeswarm (Holdout)
<img src="visuals/shap_beeswarm.png" alt="SHAP beeswarm plot showing feature impact on attrition predictions">

*Personalize outreach: low satisfaction/high hours raise risk; promotion lowers it.*

---

## Key Visuals

#### Side-by-Side Confusion Matrices (Test @ frozen τ)
<img src="visuals/cms_xgb_rf.png" alt="Side-by-side confusion matrices on TEST for XGBoost and Random Forest at their frozen validation-picked thresholds">

*Direct comparison of XGB (champion) vs RF at the policy thresholds locked on validation; choose XGBoost: fewer missed leavers at similar precision.*



#### Precision–Recall Curve with Policy Point
<img src="visuals/prec_rec_curve.png" alt="Precision–Recall curve with the frozen operating point (τ≈0.912) annotated">

*At τ≈0.912, hit recall with ~15% flagged; adjust τ to match capacity.*

#### Risk Tiers Distribution (Policy Cut-Points)
<img src="visuals/risk_tiers_bar.png" alt="Bar chart showing employee share by risk tiers derived from the validation-picked cut-points">

*Operationalize outreach: High—escalate now; Medium—check‑in; Low—monitor.*

---

## Data
- **Source:** HR attrition dataset provided by the course (Salifort Motors, synthetic).
- **Raw file:** `hr_dataset.csv`
- **Clean artifact:** `hr_clean.parquet` (leakage-safe; raw features only).

## EDA Snapshot

- **Target & split:** `left` (1 = employee left, 0 = stayed). Stratified 60/20/20 (Validation used to set the operating threshold; Test used once for out-of-sample confirmation).
- **Data quality:** Standardized column names and verified sensible ranges; modeling table is leakage-safe (raw features + target only).
- **Key patterns:** Lower satisfaction associates with higher attrition; tenure shows a mid-tenure risk peak; sustained high hours correlate with risk; recent promotion/compensation are protective.
- **Modeling features:**
  - **Numeric:** `satisfaction_level`, `last_evaluation`, `average_monthly_hours`, `tenure`, `work_accident`, `promotion_last_5years`
  - **Categorical:** `department` (One-Hot), `salary` (Ordinal: `low < medium < high`)
- **Design decisions:** A/B test for workload proxy (BASE vs PLUS adding `number_project`) with a preregistered rule: adopt PLUS only if ΔAP ≥ 0.005 on validation. **Outcome:** kept BASE (no meaningful AP/recall gain).
- **EDA-only helpers (not modeled):** `tenure_band` (e.g., 2, 3, 4, 5, 6, 7+) and `projects_band` (2, 3–5, 6–7) to visualize nonlinearity.
- **Leakage controls:** No post-event aggregates or target-derived features included.
 
---

## Project Stages (PACE Framework)

### Plan
- Define the business need: reduce unexpected attrition by prioritizing proactive retention actions.
- Success criteria: recall-first (miss fewer leavers) with manageable flag rate for HR capacity.
- Metric strategy: pick Champion by cross-validated Average Precision (CV-AP); set operating threshold on validation to meet recall target; test = one-time confirmation.

### Analyze
- Audit data quality (schema, ranges, category levels); standardize names; confirm leakage-safe features.
- EDA highlights nonlinearity for tenure and workload; lower satisfaction strongly associated with leaving.
- Feature A/B: adding `number_project` retained only if AP gain ≥ 0.005 (not adopted).

### Construct
- Split: Stratified 60/20/20 (Train/Val/Test).
- Pipelines:
  - Numeric: scale as needed; keep raw magnitudes for tree models.
  - Categorical: One-Hot (`department`), Ordinal (`salary`: low < medium < high).
- Candidates: Random Forest, XGBoost; hyperparameter search with CV.
- Select Champion by CV-AP; freeze τ on validation to hit recall target using the highest τ that still meets it.

### Execute
- Report validation metrics and test confirmation at frozen τ (no test tuning).
- Save artifacts: model, CV results, frozen policy (τ), and risk-tier cut-points.
- Communicate: PR curve with operating point, confusion matrices (XGB vs RF), risk-tier distribution, and feature explanations (F-score + SHAP).

---

## Folder Structure

```
salifort-attrition/
├── data/                                 # Raw & cleaned data
│   ├── hr_clean.parquet
│   └── hr_dataset.csv
├── models/                               # Saved models & CV artifacts
│   ├── rf_search.joblib
│   ├── xgb_champion_meta.json
│   ├── xgb_champion.joblib
│   └── xgb_search.joblib
├── notebooks/
│   ├── 01_hr_attrition.ipynb
│   └── 02_hr_attrition_models.ipynb
├── visuals/                              # Saved images & charts
│   ├── cms_xgb_rf.png
│   ├── feature_importance_weight.png
│   ├── prec_rec_curve.png
│   ├── risk_tiers_bar.png
│   └── shap_beeswarm.png
├── reports/                              # Executive summary / model card
│   ├── executive_report.md
│   ├── executive_report.pdf
│   └── model_card.md
├── requirements.txt                      # Python dependencies for analysis
├── .gitignore                            # Files to exclude from version control
├── LICENSE
└── README.md                             # Project overview
```

---

## Ethical Use & Monitoring

**Intended use**
- Support proactive retention outreach (stay interviews, workload relief, recognition) — not disciplinary or adverse actions.
- Scores inform decisions; managers retain judgment. Provide explanations (top factors) with each flag.

**Data handling**
- Dataset here is synthetic. For real deployments: minimize data, restrict access, encrypt at rest/in transit, and follow retention/deletion policies.

**Fairness & compliance**
- Exclude protected attributes (and clear proxies where feasible) from modeling and decision logic.
- Evaluate performance by segment (e.g., department, role family, tenure band, salary band, site) for disparities in precision/recall, flag rate, and calibration; investigate and remediate gaps.
- Document lawful basis for processing and ensure practices align with applicable employment and privacy laws.

**Threshold governance**
- Thresholds are business levers. Review with HR/Legal quarterly or when drift is detected. Record rationale for any change.

**Post-deployment monitoring**
- Track: flag rate, precision, recall, false-negative rate (missed leavers), false-positive rate among stayers, Brier/ECE (calibration), data drift (e.g., PSI), and model drift (degrading metrics).
- Maintain an intervention log (who was contacted, what action, outcome) to separate model quality from program efficacy.

**Human-in-the-loop & guardrails**
- Provide managers with SHAP-style explanations and playbooks (what to do next).
- Cap outreach frequency, honor opt-outs, and ensure messaging is constructive and non-coercive.
- Offer an appeals/feedback channel for employees and managers; use feedback to improve both the model and processes.

---

## Conclusion

- **Champion**: XGBoost with τ = 0.912 (frozen on validation). Test: Recall 0.899, Precision 0.981, Accuracy 0.980, F1 0.938; ROC-AUC 0.983, PR-AUC 0.963; ~15% flag rate.
- **Business impact**: High recall with manageable outreach volume; thresholding lets HR trade recall vs. workload while keeping decision quality strong.
- **Drivers**: Low satisfaction, mid-tenure peak, and extremes in average monthly hours elevate risk; higher salary and recent promotion are protective.
- **Feature scope**: Adding number_project to hours gave ~+0.0025 AP on validation with no recall gain; below the 0.005 materiality bar, so the simpler base features are retained.
- **Operating policy**: Score monthly/quarterly; route scores ≥ τ to HR. Optionally tier by validation quantiles (High 15%, Medium 35%, Low 50%) to scale interventions.
- **Monitoring & next steps**: Track recall, precision, and flag volume; add drift checks; retrain semi-annually or after policy changes. Pilot targeted retention for high-risk employees and review promotion/salary fairness.

---

## Acknowledgments

- Built as part of the **Google Advanced Data Analytics Professional Certificate**.
- "Salifort Motors" is fictional; this project is for educational purposes.

## Environment & Tools

- **Language:** Python 3.10+
- **Environment:** Jupyter (VS Code or JupyterLab)
- **Core Libraries:** pandas, numpy, scikit-learn, xgboost, matplotlib, seaborn, shap, joblib
- **Reproducibility:** `requirements.txt` and saved artifacts in `/models` (model + frozen policy τ)


## License

This project is licensed under the MIT License. See the [`LICENSE`](LICENSE) file for details.

## Author

**Christopher Bolduc**  
[LinkedIn](https://www.linkedin.com/in/christopher-david-bolduc/) • [GitHub](https://github.com/christopherbolduc)
