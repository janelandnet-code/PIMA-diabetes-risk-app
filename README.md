# PIMA Diabetes Risk App

An explainable AI diabetes risk-screening demo built on the PIMA Indians Diabetes Dataset. This project applies supervised machine learning to identify early risk indicators for Type 2 diabetes and demonstrates an interpretable, transparent approach to preventive health screening.

**Live demo:** https://janelandnet-code.github.io/PIMA-diabetes-risk-app/

## Overview

This tool is a research and demonstration project, not a clinical or diagnostic device. It illustrates how structured health data and machine learning can be combined to produce interpretable, early risk signals — a methodology that underpins the risk-screening approach used in the [FoodSafe Compliance Informatics Platform (FCIP)](https://github.com/janelandnet-code/foodsafe-compliance-intelligence), where the same architecture is applied to food-import compliance risk rather than clinical risk.

## Dataset

The model is trained on the PIMA Indians Diabetes Dataset, which includes 768 records across eight clinical variables (glucose, blood pressure, BMI, age, number of pregnancies, insulin, skin thickness, and diabetes pedigree function). Data preparation addressed biologically invalid zero values in several fields prior to model training.

## Methodology

- **Model:** Random Forest classifier
- **Explainability:** SHapley Additive exPlanations (SHAP), used to show which input variables most influenced each individual risk prediction
- **Key predictors identified:** glucose, BMI, age, number of pregnancies, and diabetes pedigree function

## Performance

| Metric | Result |
|---|---|
| AUC-ROC | 0.910 |
| Accuracy | 83% |
| Recall | 87% |

## Related Work

- Kolawole, J. (2025). *Leveraging Machine Learning for Early Diabetes Risk Screening: An Applied Study Supporting Innovation in Preventive Health Solutions.* University of Houston Institutional Repository (UHIR #20927).
- Kolawole, J. (2025). *Innovative Machine Learning Approaches for Predicting Type 2 Diabetes: An Applied Review Using the PIMA Indians Dataset.* University of Houston Institutional Repository (UHIR #20931).

## Author

Built by Janet Kolawole — [github.com/janelandnet-code](https://github.com/janelandnet-code)
