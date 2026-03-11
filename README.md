# Naive Bayes Diabetes Classification

This project implements a Naive Bayes classification model using the diabetes dataset.

## Dataset
Dataset used: `diabetes.csv`

The dataset contains medical information used to predict whether a patient has diabetes.

Features in the dataset:
- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age

Target:
- Outcome (0 = No Diabetes, 1 = Diabetes)

## Method
The method used in this project is **Gaussian Naive Bayes**, which is suitable for continuous numerical data.

## Steps
1. Load the dataset
2. Split data into training and testing sets
3. Train the Naive Bayes model
4. Predict the test data
5. Calculate model accuracy

## Tools
- Python
- Pandas
- Scikit-learn
- Google Colab / Jupyter Notebook

## Output
The model predicts whether a patient has diabetes based on the given medical attributes and calculates the accuracy of the prediction.

## Repository Structure
```
Naive-Bayes-Diabetes
│
├── naive_bayes_diabetes.ipynb
├── diabetes.csv
└── README.md
```

## Author
Abid Abdussalam
Universitas Bengkulu
