# Titanic Survival Predictor

## Project Overview

The Titanic Survival Predictor is a Machine Learning project that predicts whether a passenger would survive the Titanic disaster.

The project uses the Titanic dataset and Logistic Regression for prediction.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

## Dataset

The dataset contains information about Titanic passengers, including:

- Passenger class
- Gender
- Age
- Number of siblings/spouses
- Number of parents/children
- Fare
- Survival status

The dataset contains 891 passengers.

## Data Preprocessing

The following preprocessing steps were performed:

- Missing ages were replaced with the median age.
- Missing embarkation values were replaced with the most common value.
- The `deck` column was removed because it contained many missing values.
- Gender was converted into numerical form using one-hot encoding.

## Machine Learning Model

Logistic Regression was used to predict passenger survival.

The dataset was divided into:

- 80% training data
- 20% testing data

## Model Performance

The Logistic Regression model achieved an accuracy of approximately:

**81.01%**

## Sample Prediction

The model was tested with a sample passenger and predicted:

**Passenger is likely to SURVIVE**

## Project Structure

```text
Titanic_Survival_Predictor
│
├── data
│   └── titanic.csv
│
├── images
│
├── notebooks
│   └── titanic_analysis.ipynb
│
├── results
│
└── README.md