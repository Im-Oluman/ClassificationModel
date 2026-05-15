# Credit Risk Classification Model

## Project Overview

This project uses machine learning classification techniques to predict whether a borrower is likely to default on a loan.

The model was trained using the Credit Risk Dataset and built with Python and Scikit-learn.

---

## Problem Statement

Financial institutions need reliable systems to identify risky borrowers before approving loans.

This project predicts loan default risk using customer financial and demographic information.

---

## Dataset

Dataset used:

* Credit Risk Dataset

Target variable:

* `loan_status`

  * `0` = No Default
  * `1` = Default

---

## Machine Learning Workflow

The project followed these steps:

1. Data loading
2. Data cleaning
3. Handling missing values
4. Encoding categorical variables
5. Train-test split
6. Feature scaling
7. Model training
8. Model evaluation
9. Model serialization

---

## Models Used

### Logistic Regression

* Accuracy: 84%

### Random Forest Classifier

* Accuracy: 92.9%

The Random Forest Classifier achieved the best performance and was selected as the final model.

---

## Evaluation Metrics

The models were evaluated using:

* Accuracy Score
* Confusion Matrix
* Precision
* Recall
* F1-Score

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Joblib
* Jupyter Notebook

---

## Project Structure

```
Credit-Risk-Classification/
│
├── Data/
│   └── credit_risk_dataset.csv
│
├── Model/
│   └── random_forest_model.pkl
│
├── notebooks/
│   └── credit Risk Classification.ipynb
│
├── .gitignore 
├── main.py
├── pyproject.toml
├── README.md
├── Requirements.txt

## Model Performance

| Model                    | Accuracy |
| ------------------------ | -------- |
| Logistic Regression      | 84%      |
| Random Forest Classifier | 92.9%    |


---

## Author

Olumide Adeyanju
