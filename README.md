# Alzheimer's Disease Prediction and Explainability using SHAP

## Overview

This project presents a machine learning pipeline for predicting Alzheimer's disease using clinical and neuroimaging data from the OASIS (Open Access Series of Imaging Studies) datasets. A Random Forest classifier is trained on both cross-sectional and longitudinal datasets to classify subjects as demented or non-demented.

To improve transparency and interpretability, the project integrates SHAP (SHapley Additive exPlanations), enabling feature-level explanations of model predictions. This allows users to understand which clinical and imaging variables contribute most to the prediction of dementia.

---

## Objectives

- Predict dementia using demographic, cognitive, and neuroimaging features.
- Compare model performance on cross-sectional and longitudinal OASIS datasets.
- Interpret model predictions using SHAP explainability.
- Visualize feature relationships and distributions between dementia classes.

---

## Dataset

The project utilizes publicly available datasets from the **Open Access Series of Imaging Studies (OASIS)**.

### Datasets Used

- OASIS Cross-Sectional Dataset
- OASIS Longitudinal Dataset

### Features

The model uses the following variables:

| Feature | Description |
|----------|-------------|
| Age | Age of the subject |
| Sex | Encoded biological sex |
| Hand | Handedness |
| Educ | Years of education |
| SES | Socioeconomic status |
| eTIV | Estimated Total Intracranial Volume |
| nWBV | Normalized Whole Brain Volume |
| ASF | Atlas Scaling Factor |

The following variables are used during preprocessing:

- MMSE (Mini-Mental State Examination)
- CDR (Clinical Dementia Rating)

The target variable is derived from CDR:

- Demented = 1 if CDR ≥ 0.5
- Demented = 0 otherwise

---

## Methodology

### Data Preprocessing

The preprocessing pipeline performs the following steps:

- Encodes categorical variables
- Converts sex and handedness into numerical values
- Creates the binary target variable
- Selects relevant clinical and imaging features
- Removes missing observations

### Model

A Random Forest Classifier is trained using:

- 100 decision trees
- Balanced class weights
- Stratified train-test split (80/20)
- Fixed random seed for reproducibility

### Model Evaluation

Performance is evaluated using:

- Classification Report
    - Precision
    - Recall
    - F1-score
    - Support

---

## Explainable AI using SHAP

To improve model interpretability, SHAP (SHapley Additive exPlanations) is applied after model training.

The project generates SHAP Summary Plots that:

- Rank features by importance
- Show positive and negative contributions
- Explain how each feature influences dementia prediction

This provides a transparent explanation of the Random Forest model's decisions.

---

## Data Visualization

The project also generates exploratory visualizations using Seaborn.

Pairplots are created for selected variables including:

- Age
- Education
- MMSE
- CDR
- nWBV

The plots compare relationships between features for:

- Demented subjects
- Non-demented subjects

---

## Project Structure

```
.
├── Alzheimers.ipynb
├── oasis_cross-sectional.csv
├── oasis_longitudinal.csv
├── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/<username>/Alzeimer-SHAP.git
cd Alzeimer-SHAP
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn shap
```

---

## Usage

Place the following datasets in the project directory:

- oasis_cross-sectional.csv
- oasis_longitudinal.csv

Run the notebook:

```bash
jupyter notebook Alzheimers.ipynb
```

or execute the Python script after converting the notebook.

---

## Results

The project produces:

- Classification report for the Cross-Sectional dataset
- Classification report for the Longitudinal dataset
- SHAP Summary Plot for both datasets
- Pairplot visualizations of selected clinical variables

These outputs provide both predictive performance and model interpretability.

---

## Libraries Used

- Python
- Pandas
- NumPy
- Scikit-learn
- SHAP
- Matplotlib
- Seaborn

---

## Future Improvements

Potential extensions include:

- Hyperparameter optimization
- Cross-validation
- Comparison with Gradient Boosting, XGBoost, and LightGBM
- Deep learning models for MRI-based prediction
- Additional explainability methods such as LIME
- ROC-AUC and Precision-Recall analysis
- Feature selection and dimensionality reduction
- Interactive SHAP dashboards

---

## References

1. Marcus, D. S., et al. *Open Access Series of Imaging Studies (OASIS).*
2. Lundberg, S. M., & Lee, S.-I. *A Unified Approach to Interpreting Model Predictions.* NeurIPS 2017.
3. Scikit-learn Documentation
4. SHAP Documentation

---

## License

This project is intended for academic and research purposes.

Users should comply with the licensing and usage terms of the OASIS datasets before redistribution or commercial use.
