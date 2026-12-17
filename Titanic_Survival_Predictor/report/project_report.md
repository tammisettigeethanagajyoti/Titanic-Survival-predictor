# Titanic Survival Predictor

## Project Report

---

## 1. Project Overview

The Titanic Survival Predictor is a Machine Learning project that predicts whether a passenger would survive the Titanic disaster.

The project uses the Titanic dataset and Logistic Regression to build a model for predicting passenger survival.

The project includes data preprocessing, exploratory data analysis, data visualization, machine learning model training, prediction, and model evaluation.

---

## 2. Objectives

The main objectives of this project are:

- To understand the Titanic passenger dataset.
- To clean and preprocess the dataset.
- To analyze the factors related to passenger survival.
- To visualize important patterns in the data.
- To build a Machine Learning model using Logistic Regression.
- To predict whether a passenger is likely to survive.
- To evaluate the performance of the Machine Learning model.

---

## 3. Technologies Used

The following technologies and Python libraries were used:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

---

## 4. Dataset Description

The Titanic dataset contains information about passengers who were on the Titanic.

The dataset used in this project contains:

- Total passengers: 891
- Total columns: 15

Important features used in the project include:

| Feature | Description |
|---|---|
| survived | Survival status of the passenger |
| pclass | Passenger class |
| sex | Gender of the passenger |
| age | Age of the passenger |
| sibsp | Number of siblings/spouses aboard |
| parch | Number of parents/children aboard |
| fare | Passenger fare |

The target variable is `survived`.

The value `0` represents passengers who did not survive, while `1` represents passengers who survived.

---

## 5. Data Preprocessing

Before building the Machine Learning model, the dataset was cleaned and prepared.

### 5.1 Handling Missing Values

The dataset contained missing values in several columns.

The following preprocessing operations were performed:

- Missing values in the `age` column were replaced with the median age.
- Missing values in the `embarked` column were replaced with the most common value.
- The `deck` column was removed because it contained a large number of missing values.
- Missing values in the `embark_town` column were replaced with the most common value.

After preprocessing, the dataset was checked again for missing values.

### 5.2 Converting Categorical Data

The `sex` column contained categorical values.

It was converted into numerical form using one-hot encoding.

The resulting feature was:

`sex_male`

This allowed the categorical information to be used by the Machine Learning model.

---

## 6. Exploratory Data Analysis

Exploratory Data Analysis was performed to understand the dataset and identify relationships between passenger characteristics and survival.

### 6.1 Survival Count

The dataset contains:

- Survivors: 342
- Did not survive: 549

The survival count was visualized using a bar chart.

The graph is saved in:

`images/survival_count.png`

### 6.2 Survival Rate by Gender

The survival rate was analyzed based on passenger gender.

A bar chart was created to visualize the survival rate for different genders.

The graph is saved in:

`images/survival_by_gender.png`

### 6.3 Survival Rate by Passenger Class

The survival rate was also analyzed based on passenger class.

The survival rates obtained were:

- First class: approximately 62.96%
- Second class: approximately 47.28%
- Third class: approximately 24.24%

This indicates that passenger class was an important factor associated with survival.

The graph is saved in:

`images/survival_by_class.png`

### 6.4 Age Distribution

The age distribution of passengers was analyzed according to survival status.

A histogram was created to compare the age distributions of passengers who survived and those who did not survive.

The graph is saved in:

`images/age_distribution.png`

---

## 7. Features Used for Machine Learning

The following features were selected for building the model:

- `pclass`
- `sex`
- `age`
- `sibsp`
- `parch`
- `fare`

The target variable was:

`survived`

The input data contained 6 features.

---

## 8. Train-Test Split

The dataset was divided into training and testing data.

The following split was used:

- Training data: 80%
- Testing data: 20%

The training dataset contained 712 records.

The testing dataset contained 179 records.

The `random_state` was set to 42 to make the result reproducible.

---

## 9. Machine Learning Model

### Logistic Regression

Logistic Regression was selected as the Machine Learning algorithm for this project.

Logistic Regression is commonly used for classification problems where the output belongs to different classes.

In this project, the two possible classes are:

- `0` – Did not survive
- `1` – Survived

The model was trained using the training dataset.

---

## 10. Model Prediction

After training the Logistic Regression model, predictions were generated using the test dataset.

The trained model was able to classify passengers into the two survival categories.

A sample passenger was also provided to the model for prediction.

The sample passenger was predicted as:

**Passenger is likely to SURVIVE**

---

## 11. Model Evaluation

The performance of the Logistic Regression model was evaluated using accuracy, a confusion matrix, and a classification report.

### 11.1 Accuracy

The model achieved an accuracy of:

**81.01%**

This means that the model correctly classified approximately 81% of the passengers in the test dataset.

### 11.2 Classification Report

The classification report produced the following results:

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Did Not Survive | 0.81 | 0.88 | 0.84 |
| Survived | 0.80 | 0.72 | 0.76 |
| Overall Accuracy | 0.81 | 0.81 | 0.81 |

### 11.3 Confusion Matrix

A confusion matrix was created to understand the model's classification results.

The confusion matrix is saved in:

`images/confusion_matrix.png`

---

## 12. Feature Analysis

The Logistic Regression model coefficients were examined to understand the influence of the selected features.

The coefficients obtained were:

| Feature | Coefficient |
|---|---:|
| fare | 0.003434 |
| age | -0.031452 |
| parch | -0.125203 |
| sibsp | -0.315802 |
| pclass | -0.928188 |
| sex_male | -2.610598 |

The model coefficients provide an indication of how the selected features contributed to the prediction.

---

## 13. Project Results

The final project produced the following results:

- Total passengers analyzed: 891
- Survivors: 342
- Passengers who did not survive: 549
- Machine Learning model: Logistic Regression
- Training data: 80%
- Testing data: 20%
- Model accuracy: 81.01%
- Sample prediction: SURVIVE

---

## 14. Project Structure

The project is organized as follows:

```text
Titanic_Survival_Predictor
│
├── data
│   └── titanic.csv
│
├── images
│   ├── survival_count.png
│   ├── survival_by_gender.png
│   ├── survival_by_class.png
│   ├── age_distribution.png
│   └── confusion_matrix.png
│
├── notebooks
│   └── titanic_analysis.ipynb
│
├── results
│   └── model_results.txt
│
├── report
│   └── project_report.md
│
├── README.md
└── requirements.txt

