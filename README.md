# Login Activity Classification Using Decision Tree

## Project Overview

This project focuses on classifying login activities as **Normal** or **Review** using a Decision Tree Classifier. The model analyzes failed login attempts, device information and login timing to identify activities that may require further investigation.

## Project Objectives

- Understand and analyze the login activity dataset.
- Identify missing values and examine label distribution.
- Train a Decision Tree classification model.
- Evaluate model performance using accuracy.
- Classify new login activities using the trained model.

## Technologies Used

- **Programming Language:** Python
- **Data Analysis:** Pandas
- **Machine Learning:** Scikit-learn
- **Development Environment:** Google Colab
- **Version Control:** GitHub

## Dataset Description

The `login_activity.csv` dataset contains 100 fictional login activity records with four columns.

| Column | Description |
|---|---|
| `failed_attempts` | Number of failed attempts before a login |
| `new_device` | 1 indicates a new device, and 0 indicates a known device |
| `outside_shift` | 1 indicates outside working hours, and 0 indicates normal working hours |
| `label` | Classification label: Normal or Review |

## Project Workflow

```text
Dataset Loading
       |
Exploratory Data Analysis
       |
Missing Value Check
       |
Feature and Target Separation
       |
Train-Test Split
       |
Decision Tree Model Training
       |
Model Evaluation
       |
New Login Prediction
```

## Project Implementation

### 1. Exploratory Data Analysis

The dataset was loaded using Pandas. Exploratory data analysis was performed to understand the dataset structure, data types, statistical information, missing values and label distribution.

### 2. Data Preparation

The dataset was separated into input features and a target variable.

**Input Features (X):**

- `failed_attempts`
- `new_device`
- `outside_shift`

**Target Variable (y):**

- `label`

### 3. Train-Test Split

The dataset was divided into training and testing sets using the `train_test_split` function from Scikit-learn.

- Training data: 80%
- Testing data: 20%
- Random state: 42

### 4. Model Training

A Decision Tree Classifier was trained using the training dataset. The model learns patterns and decision rules from the input features and their corresponding labels.

### 5. Model Evaluation

The trained model was evaluated using the testing dataset. The predicted labels were compared with the actual labels using the accuracy score metric.

## Model Configuration

| Parameter | Description |
|---|---|
| Algorithm | Decision Tree Classifier |
| Learning Type | Supervised Machine Learning |
| Problem Type | Binary Classification |
| Training Records | 80 |
| Testing Records | 20 |
| Split Random State | 42 |
| Evaluation Metric | Accuracy Score |

## Results

| Metric | Result |
|---|---:|
| Total Records | 100 |
| Normal Records | 59 |
| Review Records | 41 |
| Missing Values | 0 |
| Training Records | 80 |
| Testing Records | 20 |
| Correct Predictions | 20 |
| Incorrect Predictions | 0 |
| Test Accuracy | 100% |

## Sample Prediction

A new login activity was provided to the trained model with the following input values:

| Feature | Value |
|---|---:|
| Failed Attempts | 4 |
| New Device | 1 |
| Outside Shift | 1 |

**Predicted Output: Review**

The login activity may require further investigation because it involves multiple failed login attempts, a new device and a login outside working hours. However, this prediction does not necessarily indicate unauthorized access.

## Repository Structure

```text
Classify-login-activity/
|
|-- Task_1.ipynb
|-- login_activity.csv
|-- README.md
```

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/MOHAMMED-IBTEHAJ/Classify-login-activity.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Classify-login-activity
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy scikit-learn notebook
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Execute the Notebook

Open `Task_1.ipynb` and run all the cells sequentially. Ensure that the `login_activity.csv` file is available in the same directory.

## Limitations

- The dataset contains only 100 fictional login activity records.
- The model was evaluated using 20 testing records.
- Achieving 100% test accuracy does not guarantee perfect performance on unseen real-world data.
- A Review classification indicates the need for investigation rather than confirmation of a security threat.

## Conclusion

This project demonstrates the implementation of a Decision Tree Classifier for login activity classification. It covers the fundamental stages of machine learning, including data exploration, data preparation, model training, evaluation and prediction.

The trained model achieved 100% accuracy on the testing dataset and classified the sample login activity as Review.

## Author

**Mohammed Ibtehaj Ahmed**

Artificial Intelligence & Machine Learning Trainee
