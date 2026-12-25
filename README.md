
<div align="center">

# FairLens AI

### Explainable Machine Learning & Algorithmic Fairness

*Investigating the intersection of predictive performance,
transparency and responsible artificial intelligence.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-2563EB?style=for-the-badge)
![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?style=for-the-badge)
![SHAP](https://img.shields.io/badge/Explainable_AI-SHAP-blue?style=for-the-badge)
![Fairlearn](https://img.shields.io/badge/Responsible_AI-Fairlearn-06B6D4?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## Abstract

FairLens AI is a research-oriented machine learning project
investigating predictive performance, model interpretability,
and demographic disparities in credit risk assessment.

The project compares Logistic Regression, Random Forest,
and XGBoost, integrates SHAP for model explainability,
and evaluates fairness-aware optimization using Fairlearn.

The objective is to explore the trade-off between predictive
performance and algorithmic fairness in financial
decision-support systems.

## Research Question

Can fairness-aware machine learning reduce demographic
disparities while maintaining reliable predictive
performance in credit risk assessment?

## Research Objectives

- Develop reproducible machine learning pipelines.
- Compare three classification algorithms.
- Investigate demographic disparities in predictions.
- Explain model decisions using SHAP.
- Evaluate fairness-aware optimization.
- Analyze the accuracy-fairness trade-off.

## System Architecture

```mermaid
flowchart TD
    A[German Credit Dataset] --> B[Data Preprocessing]
    B --> C[Feature Engineering]
    C --> D[Exploratory Data Analysis]
    C --> E[Machine Learning]
    E --> F[Logistic Regression]
    E --> G[Random Forest]
    E --> H[XGBoost]
    F --> I[Model Evaluation]
    G --> I
    H --> I
    H --> J[SHAP Explainability]
    H --> K[Fairness Analysis]
    K --> L[Bias Mitigation]
    L --> M[Comparative Evaluation]
```

## Dataset

| Attribute | Description |
|---|---|
| Source | UCI Machine Learning Repository |
| Dataset | Statlog German Credit Data |
| Records | 1,000 |
| Original Features | 20 |
| Task | Binary Classification |
| Target | Good or Bad Credit Risk |

[Original Dataset](https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data)

## Technical Methodology

| Component | Technology |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Explainability | SHAP |
| Algorithmic Fairness | Fairlearn |
| Visualization | Matplotlib, Seaborn |
| Development | Google Colab |
| Version Control | GitHub |

## Experimental Design

- Stratified 80:20 training and testing split
- Training-only preprocessing
- Standardization of numerical features
- One-hot encoding of categorical features
- Comparative model evaluation
- Demographic fairness assessment
- Before-and-after mitigation analysis

## Evaluation Metrics

### Predictive Performance

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix

### Algorithmic Fairness

- Demographic Parity Difference
- Demographic Parity Ratio
- Equalized Odds Difference
- Group-specific Selection Rates
- True and False Positive Rates

## Experimental Results

Verified experimental results and visualizations
will be added following final output validation.

## Explainable AI

SHAP is used to investigate global feature importance
and individual model predictions.

## Responsible AI

FairLens AI investigates demographic disparities
using group-level fairness metrics and evaluates
Exponentiated Gradient as a mitigation technique.

## Research Limitations

- Limited dataset size.
- Historical demographic categories.
- Potential historical and sampling bias.
- A single train-test split limits generalizability.
- Fairness metrics do not establish causal discrimination.
- Credit risk labels are not actual loan approval decisions.

This project is intended for educational and research
purposes, not real-world automated lending decisions.

## Future Research

- Cross-validation and uncertainty estimation
- Intersectional fairness analysis
- Alternative fairness constraints
- External dataset validation
- Interactive Tableau dashboard
- Model monitoring and drift detection

## Author

**Jaksika Sivakumar**

AI & Data Science | Machine Learning | Responsible AI

[GitHub Profile](https://github.com/Jaksi-ka)

## License

Original project code is released under the MIT License.
The source dataset remains subject to its own licensing
and attribution requirements.

---

<div align="center">

**Building intelligent systems that are not only
accurate, but also transparent and responsible.**

</div>
