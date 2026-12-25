# FairLens AI — Experimental Research Findings

**Author:** Jaksika Sivakumar  
**Research Domain:** Responsible AI, Explainable AI and Machine Learning  
**Dataset:** UCI Statlog German Credit Dataset  
**Year:** 2026

## 1. Research Objective

FairLens AI investigates the relationship between predictive performance, model interpretability and algorithmic fairness in machine learning-based credit risk assessment.

The research evaluates whether machine learning models can maintain predictive performance while addressing demographic disparities through fairness-aware learning techniques.

## 2. Experimental Methodology

The experimental framework consists of:

- Data preprocessing and feature engineering.
- Exploratory data analysis.
- Machine learning classification.
- Comparative model performance evaluation.
- SHAP-based model explainability.
- Gender and age-based fairness assessment.
- Fairness-aware bias mitigation.
- Comparative evaluation before and after mitigation.

The dataset contains 1,000 credit records. An 80:20 train-test split was used in the experimental workflow.

## 3. Machine Learning Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7000 | 0.7817 | 0.7929 | 0.7872 | 0.7549 |
| Random Forest | 0.7400 | 0.7821 | 0.8714 | 0.8243 | 0.7855 |
| XGBoost | 0.7450 | 0.7909 | 0.8643 | 0.8259 | 0.7487 |

XGBoost achieved the highest classification accuracy, precision and F1 score among the evaluated models.

Random Forest achieved the highest ROC-AUC and recall, demonstrating stronger ranking performance and sensitivity to the positive class.

XGBoost was selected for subsequent explainability and fairness analysis based on its accuracy and F1 score.

## 4. Explainable AI Analysis

SHAP was applied to investigate the contribution of individual features to model predictions.

### Top Five Influential Features

| Feature | SHAP Importance |
|---|---:|
| Checking Account A14 | 0.559423 |
| Duration Months | 0.269712 |
| Credit Amount | 0.263717 |
| Purpose A41 | 0.209280 |
| Credit History A34 | 0.206592 |

The findings indicate that checking account status, loan duration and credit amount play substantial roles in the model's predictions.

SHAP improves model transparency by providing global feature importance and individual prediction explanations. However, feature importance does not establish causality.

## 5. Gender-Based Fairness Analysis

| Gender | Accuracy | Selection Rate | True Positive Rate | False Positive Rate |
|---|---:|---:|---:|---:|
| Female | 0.7000 | 0.7667 | 0.8500 | 0.6000 |
| Male | 0.7643 | 0.7643 | 0.8700 | 0.5000 |

Although selection rates were nearly identical, differences were observed in classification accuracy and false positive rates.

The female group experienced a false positive rate of 60%, compared with 50% for the male group.

These results demonstrate that similar selection rates do not necessarily guarantee equal predictive outcomes across demographic groups.

## 6. Age-Based Fairness Analysis

| Age Group | Accuracy | Selection Rate | True Positive Rate | False Positive Rate |
|---|---:|---:|---:|---:|
| 18–25 | 0.6286 | 0.8000 | 0.8947 | 0.6875 |
| 26–35 | 0.7500 | 0.7500 | 0.8276 | 0.5000 |
| 36–50 | 0.8125 | 0.7656 | 0.8936 | 0.4118 |
| 51+ | 0.7200 | 0.7600 | 0.8750 | 0.5556 |

The 36–50 age group achieved the highest classification accuracy of 81.25%.

The 18–25 age group achieved the lowest accuracy of 62.86% and the highest false positive rate of 68.75%.

These observations highlight potential age-related performance disparities that require further investigation.

## 7. Bias Mitigation Evaluation

Fairness-aware learning was implemented using Fairlearn.

| Metric | Before Mitigation | After Mitigation |
|---|---:|---:|
| Accuracy | 0.745000 | 0.745000 |
| F1 Score | 0.825939 | 0.827119 |
| Demographic Parity Difference | 0.002381 | 0.011905 |
| Demographic Parity Ratio | 0.996894 | 0.984709 |
| Equalized Odds Difference | 0.100000 | 0.075000 |

### Key Observations

- Classification accuracy remained unchanged at 74.50%.
- F1 score improved slightly following mitigation.
- Equalized odds difference decreased by 25%.
- Demographic parity difference increased.
- Demographic parity ratio moved slightly further from its ideal value of 1.

The results demonstrate a trade-off between different fairness objectives. Although equalized odds improved, demographic parity did not improve on the evaluated test set.

## 8. Project Contributions

FairLens AI integrates predictive modelling, explainable artificial intelligence and algorithmic fairness evaluation within a unified experimental framework.

The project demonstrates:

- Comparative evaluation of multiple machine learning algorithms.
- Transparent model interpretation using SHAP.
- Demographic subgroup performance auditing.
- Fairness-aware machine learning implementation.
- Quantitative analysis of fairness and performance trade-offs.
- Documented experimental results and reproducible workflows.

## 9. Research Limitations

- The dataset contains only 1,000 observations.
- Historical credit data may not represent modern financial populations.
- Some demographic subgroups may contain relatively few observations.
- Removing explicit sensitive attributes does not eliminate proxy discrimination.
- SHAP explanations do not establish causal relationships.
- Results from a single train-test split may not generalize.
- Statistical significance and uncertainty intervals have not been established.
- The mitigation experiment does not demonstrate that all forms of algorithmic bias have been eliminated.

## 10. Future Research Directions

- Evaluate larger and more diverse financial datasets.
- Implement repeated stratified cross-validation.
- Calculate confidence intervals for performance and fairness metrics.
- Investigate intersectional demographic fairness.
- Compare multiple bias mitigation algorithms.
- Explore fairness-performance optimization.
- Evaluate model calibration and cost-sensitive classification.
- Investigate counterfactual explanations.
- Assess model robustness under distribution shifts.

## 11. Conclusion

FairLens AI demonstrates the importance
