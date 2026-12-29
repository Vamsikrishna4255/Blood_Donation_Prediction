# Blood Donation Prediction

Machine Learning-based prediction of repeat blood donors
using historical donation information.

## Project Overview

This project predicts whether a donor is likely to donate
blood again based on previous donation history.

## Dataset

- Total Records: 576
- Original Predictive Features: 4
- Final Input Features: 6
- Target: Made Donation in March 2007
- Classes: Donated and Not Donated

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- XGBoost
- Joblib

## Models Implemented

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Support Vector Machine
- Naive Bayes
- Gradient Boosting
- XGBoost

## Best Model

Logistic Regression with Random Undersampling and
threshold optimization.

- Test Accuracy: 73.04%
- Precision: 42.31%
- Recall: 40.74%
- F1-Score: 0.4151
- ROC-AUC: 0.6372
- Decision Threshold: 0.48

## Project Files

- Blood_Donation_Prediction.ipynb
- requirements.txt

## Conclusion

The project demonstrates the use of machine learning
for repeat blood donation prediction and preliminary
donor outreach prioritization.

Further independent validation is required before
production deployment.
