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