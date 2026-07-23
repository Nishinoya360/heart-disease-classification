# Heart Disease Prediction Using Machine Learning and Neural Networks

## Project Overview

This project focuses on the binary classification problem of predicting whether a patient has heart disease based on clinical and diagnostic measurements. The objective was to compare several machine learning algorithms and a neural network model in terms of their ability to accurately classify patients as either having or not having heart disease.

The project covers the complete machine learning workflow, including exploratory data analysis, data preprocessing, model training, evaluation, and performance comparison.

## Project Objectives

* Analyze relationships between clinical variables and heart disease occurrence.
* Perform exploratory data analysis and feature inspection.
* Preprocess and standardize the dataset.
* Train and evaluate multiple machine learning models.
* Implement and train a neural network for binary classification.
* Compare model performance using classification accuracy.
* Identify the most effective approach for heart disease prediction.

## Dataset Description

The dataset contains medical and diagnostic information about patients together with a binary target variable indicating the presence of heart disease.

### Features

| Feature    | Description                                         |
| ---------- | --------------------------------------------------- |
| `cp`       | Chest pain type (0–3)                               |
| `trestbps` | Resting blood pressure                              |
| `chol`     | Serum cholesterol level                             |
| `fbs`      | Fasting blood sugar                                 |
| `restecg`  | Resting electrocardiographic results                |
| `thalach`  | Maximum heart rate achieved                         |
| `exang`    | Exercise-induced angina (0 = No, 1 = Yes)           |
| `oldpeak`  | Cardiac ischemia indicator                          |
| `slope`    | ST segment slope during exercise                    |
| `ca`       | Number of major vessels colored by fluoroscopy      |
| `thal`     | Thalassemia test result                             |
| `target`   | Target variable (1 = Heart Disease, 0 = No Disease) |

### ST Segment Slope

* `0` – Horizontal
* `1` – Upsloping (typically associated with a healthy heart)
* `2` – Downsloping (often associated with heart disease)

### Thalassemia Test Result

* `1` – Fixed defect
* `2` – Reversible defect
* `3` – Normal

## Exploratory Data Analysis

To better understand the dataset, several exploratory analyses were performed.

### Correlation Analysis

A correlation matrix was generated to identify relationships between variables and determine which features may have the strongest influence on the target variable.

### Feature Distributions

Distribution plots were created for selected numerical features:

* Age (`age`)
* Cholesterol level (`chol`)
* Resting blood pressure (`trestbps`)

These visualizations helped identify data distributions, potential outliers, and general trends within the dataset.

## Data Preparation

Before training the models, the dataset was divided into:

* Training set
* Test set

Feature scaling was performed using **StandardScaler** to normalize the input variables and improve model performance.

## Implemented Models

Six classification models were trained and evaluated.

### Model 1 – Random Forest

A tree-based ensemble learning algorithm using multiple decision trees.

**Library:**

```python id="1hslwx"
from sklearn.ensemble import RandomForestClassifier
```

### Model 2 – Logistic Regression

A classical statistical model commonly used for binary classification tasks.

**Library:**

```python id="3ggr7o"
from sklearn.linear_model import LogisticRegression
```

### Model 3 – K-Nearest Neighbors (KNN)

A distance-based classification algorithm that assigns labels based on neighboring observations.

**Library:**

```python id="x1l5p4"
from sklearn.neighbors import KNeighborsClassifier
```

### Model 4 – Support Vector Machine (SVM)

A classification algorithm that seeks an optimal decision boundary between classes.

**Library:**

```python id="o9gnci"
from sklearn.svm import SVC
```

### Model 5 – XGBoost

A gradient boosting algorithm widely used in structured data classification tasks.

**Library:**

```python id="v0u4mz"
from xgboost.sklearn import XGBClassifier
```

### Model 6 – Neural Network

A fully connected feed-forward neural network implemented using TensorFlow and Keras.

Architecture:

* Input layer
* Dense layer (64 neurons, ReLU activation)
* Dropout (30%)
* Dense layer (32 neurons, ReLU activation)
* Dropout (30%)
* Output layer (1 neuron, Sigmoid activation)

The network was optimized using the Adam optimizer and binary cross-entropy loss function.

## Model Evaluation

The models were evaluated using:

* Accuracy Score
* Classification Report
* Confusion Matrix

Performance metrics were calculated on the test dataset.

## Results

All models were trained and compared using classification accuracy as the primary evaluation metric.

A bar chart was generated to visualize and compare the performance of:

* Random Forest
* Logistic Regression
* K-Nearest Neighbors
* Support Vector Machine
* XGBoost
* Neural Network

This comparison provides insight into the strengths and weaknesses of traditional machine learning methods versus deep learning approaches for medical diagnosis tasks.

## Technologies Used

* Python
* NumPy
* Pandas
* Seaborn
* Matplotlib
* Scikit-learn
* TensorFlow
* Keras
* SciKeras
* XGBoost

## Skills Demonstrated

* Exploratory Data Analysis (EDA)
* Feature correlation analysis
* Data preprocessing and standardization
* Binary classification
* Model comparison and evaluation
* Ensemble learning methods
* Neural network implementation with TensorFlow/Keras
* Medical data analysis
* Data visualization
* Machine learning workflow development

## Future Improvements

* Hyperparameter optimization for all models
* Cross-validation-based evaluation
* Feature selection and importance analysis
* Explainable AI techniques (SHAP, LIME)
* Deployment as a web application or REST API
* Testing on larger medical datasets

