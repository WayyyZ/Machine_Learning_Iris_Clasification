# Exploring Machine Learning Models with Python: Classification Techniques
## Project Overview
This project explores supervised machine learning classification techniques using the Iris Flower Dataset.  
The objective is to develop, evaluate, and compare different classification algorithms to predict iris flower species based on their physical characteristics.

## Objectives
- Understand and explore the Iris dataset.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Analyze relationships between numerical features and target variables.
- Implement multiple machine learning classification algorithms.
- Evaluate and compare model performance.

## Dataset
The project uses the Iris Flower Dataset, containing four numerical features and three target classes.
### Features:
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width
### Target Classes:
  - Iris Setosa
  - Iris Versicolor
  - Iris Virginica

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- KaggleHub

## Methodology
1. Data Collection and Preparation
2. Data Cleaning and Duplicate Removal
3. Outlier Detection using Z-Score
4. Exploratory Data Analysis (EDA)
5. Statistical Relationship Analysis
6. Train-Test Split
7. Label Encoding and Feature Scaling
8. Model Training
9. Model Evaluation and Interpretation

## Machine Learning Algorithms
Three classification algorithms were implemented:
1. K-Nearest Neighbors (KNN)
2. Logistic Regression
3. Decision Tree Classifier

## Model Evaluation
The models were evaluated using:
1. Accuracy
2. Precision
3. Recall
4. F1-Score
### Test Dataset Result:
| Algorithm | Accuracy
|---|---
| K-Nearest Neighbors | 100%
| Logistic Regression | 96.67%
| Decision Tree | 100%

## Key Findings
- Petal Length and Petal Width show strong relationships with iris species.
- Petal Width is the most influential feature in the Decision Tree model.
- KNN and Decision Tree achieved 100% accuracy on the test dataset.
- Logistic Regression achieved 96.67% accuracy.

## Conclusion
This project demonstrates the implementation of supervised machine learning classification techniques, from data exploration and preprocessing to model evaluation.

The results highlight how different classification algorithms can be applied to identify patterns and predict categories from structured datasets.

Further improvements can include cross-validation, hyperparameter tuning, and additional evaluation techniques to assess model generalization.
