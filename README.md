

# FairLens AI

### Explainable and Fair Machine Learning for Credit Risk Assessment

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-00599C?style=for-the-badge)
![XGBoost](https://img.shields.io/badge/XGBoost-F97316?style=for-the-badge)
![SHAP](https://img.shields.io/badge/SHAP-8B5CF6?style=for-the-badge)
![Fairlearn](https://img.shields.io/badge/Fairlearn-059669?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

## Project Overview

FairLens AI is a responsible artificial intelligence research project that integrates machine learning, explainable AI and algorithmic fairness to investigate credit risk assessment.

The project explores how predictive models can balance classification performance, transparency and demographic fairness.

## Research Highlights

| Research Metric | Result |
|---|---:|
| Dataset Size | 1,000 records |
| Machine Learning Models | 3 |
| Best Classification Accuracy | 74.50% |
| Best F1 Score | 82.59% |
| Best ROC-AUC | 0.7855 |
| Equalized Odds Gap Reduction | 25% |
| Accuracy After Mitigation | 74.50% |

## Research Objectives

- Develop machine learning models for credit risk classification.
- Compare predictive performance across multiple algorithms.
- Explain model predictions using SHAP.
- Investigate gender and age-related performance disparities.
- Implement fairness-aware learning.
- Evaluate fairness and predictive performance trade-offs.

## System Architecture

```mermaid
flowchart TD
    A[German Credit Dataset] --> B[Data Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Engineering]
    D --> E[Machine Learning Models]
    E --> F[Performance Evaluation]
    F --> G[SHAP Explainability]
    F --> H[Fairness Assessment]
    H --> I[Bias Mitigation]
    G --> J[Research Findings]
    I --> J
```

## Dataset

The project uses the Statlog German Credit Dataset from the UCI Machine Learning Repository.

- 1,000 observations
- 20 original input attributes
- Binary credit risk classification
- Numerical and categorical variables

Dataset source:

https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data

## Machine Learning Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 70.00% | 0.7817 | 0.7929 | 0.7872 | 0.7549 |
| Random Forest | 74.00% | 0.7821 | 0.8714 | 0.8243 | 0.7855 |
| XGBoost | 74.50% | 0.7909 | 0.8643 | 0.8259 | 0.7487 |

XGBoost achieved the highest accuracy and F1 score, while Random Forest achieved the highest ROC-AUC.

### Model Comparison

![Model Comparison](images/model_comparison.png)

### Confusion Matrices

![Confusion Matrices](images/confusion_matrices.png)

### ROC Curves

![ROC Curves](images/roc_curves.png)

## Explainable Artificial Intelligence

SHAP was implemented to investigate the contribution of individual features to model predictions.

### Global Feature Importance

![SHAP Feature Importance](images/shap_feature_importance.png)

### SHAP Summary Plot

![SHAP Summary](images/shap_summary_plot.png)

### Individual Prediction Explanation

![Individual Prediction](images/shap_individual_prediction.png)

## Algorithmic Fairness

The project evaluates demographic disparities using:

- Demographic Parity Difference
- Demographic Parity Ratio
- Equalized Odds Difference
- Selection Rate
- True Positive Rate
- False Positive Rate

### Gender-Based Fairness

![Gender Fairness](images/gender_fairness_analysis.png)

### Age-Based Fairness

![Age Fairness](images/age_fairness_analysis.png)

## Bias Mitigation

Fairlearn was used to investigate fairness-aware machine learning.

| Metric | Before | After |
|---|---:|---:|
| Accuracy | 0.7450 | 0.7450 |
| F1 Score | 0.8259 | 0.8271 |
| Demographic Parity Difference | 0.0024 | 0.0119 |
| Demographic Parity Ratio | 0.9969 | 0.9847 |
| Equalized Odds Difference | 0.1000 | 0.0750 |

![Bias Mitigation](images/bias_mitigation_comparison.png)

### Key Research Finding

The fairness-aware experiment reduced the equalized odds difference by 25% without reducing classification accuracy.

However, demographic parity metrics worsened slightly, highlighting the trade-offs between different fairness objectives.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Explainable AI | SHAP |
| Responsible AI | Fairlearn |
| Visualization | Matplotlib, Seaborn |
| Development | Google Colab, Jupyter |
| Version Control | Git, GitHub |

## Repository Structure

```text
FairLens-AI/
├── data/
├── images/
├── notebooks/
├── results/
├── CITATION.cff
├── RESEARCH_FINDINGS.md
├── requirements.txt
├── LICENSE
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Jaksi-ka/FairLens-AI.git
cd FairLens-AI
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the experimental notebook in Jupyter or Google Colab and execute the cells in order.

## Research Documentation

For detailed experimental results, methodology, limitations and future research directions, see:

[Research Findings](RESEARCH_FINDINGS.md)

## Future Research

- Repeated stratified cross-validation
- Intersectional fairness evaluation
- Counterfactual explanations
- Model calibration
- Cost-sensitive classification
- Larger financial datasets
- Statistical uncertainty estimation
- Fairness-performance optimization

## Author

**Jaksika Sivakumar**

AI and Data Science Undergraduate

Research Interests:

- Artificial Intelligence
- Machine Learning
- Explainable AI
- Responsible AI
- Natural Language Processing

GitHub: https://github.com/Jaksi-ka

## Citation

If you use this project in your research, please refer to the citation metadata provided in [CITATION.cff](CITATION.cff).

## License

The project code is licensed under the MIT License. The original dataset remains subject to its source terms.

## Disclaimer

This project is intended for educational and experimental research purposes only. It is not validated for real-world lending decisions.

---

**Building intelligent, transparent and responsible AI systems.**
