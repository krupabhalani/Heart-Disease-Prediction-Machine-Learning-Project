# Heart-Disease-Prediction-Machine-Learning-Project

This project focuses on a classification task to predict whether a patient has heart disease using two machine learning models: Logistic Regression and Decision Tree Classifier.

1. Data Loading and Understanding:

Imported the required library: pandas

Loaded the dataset (heart.csv) into a DataFrame

Displayed the first and last rows to understand the data

The dataset contains 1025 rows and 14 columns

Columns represent patient health attributes (age, cholesterol, blood pressure, etc.) and the target label (presence of heart disease)

2. Data Splitting:

Used train_test_split to divide the data into: 80% training data & 20% testing data

Features (X): All columns except the last

Target (y): The last column (heart disease indicator)

random_state=2 ensures the split is reproducible

3. Model Initialization:

Two machine learning models were created: Logistic Regression & Decision Tree Classifier

Both models were imported from sklearn and initialized using default parameters.

4. Model Training:

Logistic Regression was trained using the training data - A warning appeared indicating more iterations or feature scaling might improve convergence

Decision Tree Classifier was trained without issues

5. Making Predictions:

Both models predicted outcomes on the test dataset: y_pred1 — Logistic Regression predictions & y_pred2 — Decision Tree Classifier predictions

6. Model Evaluation:

Accuracy - Logistic Regression: 84.9% & Decision Tree Classifier: 98%

Confusion Matrix - Logistic Regression: More misclassifications & Decision Tree: Very few errors

F1 Score - Logistic Regression: 0.856 & Decision Tree: 0.98

Recall - Logistic Regression: Lower recall & Decision Tree: Perfect recall (1.0) — correctly identified all positive cases

Precision - Logistic Regression: 0.80 & Decision Tree: 0.96

Classification Report - Decision Tree outperformed Logistic Regression across all metrics for both classes (0 and 1)

Overall accuracy: Logistic Regression: 0.85 & Decision Tree: 0.98

The Decision Tree Classifier clearly outperformed Logistic Regression for this heart disease prediction task, achieving 98% accuracy and excellent precision, recall, and F1 scores.
