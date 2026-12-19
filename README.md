# Lab_2_1-Machine-Learning-Credit-Risk-Assessment
A Python-based Machine Learning project for Credit Risk Assessment using Logistic Regression, Decision Tree, and Random Forest algorithms. The project analyses customer loan information, predicts credit risk, evaluates model performance using Accuracy and AUC scores, and demonstrates a basic loan underwriting decision framework.

 Repository Summary

- Machine Learning-based Credit Risk Assessment project.
- Uses Python and Scikit-learn.
- Implements Logistic Regression, Decision Tree and Random Forest.
- Predicts customer credit risk based on loan-related information.
- Evaluates model performance using Accuracy and AUC scores.
- Demonstrates a basic loan underwriting decision framework.

 This project demonstrates the application of Machine Learning in credit risk assessment and loan underwriting.

 The analysis uses a dataset containing **5,000 customer records and 22 variables** to identify customers belonging to Risk and No Risk categories.

Six numerical features were selected for model development:

- Loan Duration
- Loan Amount
- Installment Percentage
- Age
- Existing Credits Count
- Dependents

The target variable was converted into binary format, and the dataset was divided into 70% training data and 30% testing data.

Three Machine Learning classification algorithms were implemented:

- Logistic Regression
- Decision Tree
- Random Forest

Logistic Regression Results:

- Accuracy: 74.27%
- AUC Score: 0.801

Decision Tree Results:

- Accuracy: 68.80%

Random Forest Results:

- Accuracy: 74.73%
- AUC Score: 0.800

Random Forest achieved the highest accuracy among the three models, while Logistic Regression achieved a slightly higher AUC score.

The project also includes feature importance analysis using Random Forest to understand the contribution of selected variables to credit risk prediction.

 A basic loan underwriting decision framework was developed using predicted risk probabilities.

 The framework classifies loan applications into three categories:

  Approve – Standard Rate
  Approve – Higher Rate / Lower Limit
  Reject or Manual Review
  
 This approach demonstrates how Machine Learning predictions can support lending decisions and improve the consistency of credit assessment.

The project provided practical knowledge of Python programming, data preparation, feature selection, classification algorithms, model evaluation and data visualisation.

However, the models have limitations because only six numerical features were selected from the available dataset.
Further improvements can include:

- Including additional relevant customer features.
- Applying cross-validation and hyperparameter tuning.
- Improving model performance through feature engineering.
- Evaluating precision, recall and F1-score.
- Testing models on independent datasets.

Fairness, customer privacy, transparency and human supervision should also be considered before implementing these models in real financial institutions.

 Overall, this project demonstrates how Machine Learning can support data-driven credit risk assessment and provide a foundation for developing more efficient and reliable FinTech lending solutions.
