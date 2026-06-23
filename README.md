# Tune a Classifier to Beat a Baseline by 5 Points

## Project Overview

This project demonstrates a complete machine learning classification workflow using the Breast Cancer Wisconsin Dataset.

The primary objective was to establish a baseline model, evaluate multiple candidate classifiers using ROC-AUC, perform hyperparameter tuning through cross-validation, and achieve a significant improvement over the baseline model.

The project emphasizes proper evaluation practices, model comparison, and reproducible experimentation rather than simply maximizing performance.

---

## Dataset

**Breast Cancer Wisconsin Dataset**

* Total Samples: 569
* Features: 30 numerical diagnostic measurements
* Target Classes:

  * 0 = Malignant (Cancerous)
  * 1 = Benign (Non-Cancerous)

The dataset contains measurements extracted from digitized images of breast mass biopsies and is commonly used for binary classification tasks.

---

## Project Workflow

### 1. Data Exploration

* Dataset inspection
* Shape and feature analysis
* Statistical summary
* Class distribution analysis
* Correlation analysis

### 2. Data Cleaning

* Missing value detection
* Data validation

### 3. Baseline Model

* Dummy Classifier
* ROC-AUC evaluation

### 4. Candidate Models

* Logistic Regression
* Random Forest Classifier

### 5. Model Evaluation

* ROC-AUC Score
* 5-Fold Cross Validation

### 6. Hyperparameter Tuning

* GridSearchCV
* Random Forest optimization

### 7. Performance Comparison

* Baseline vs Candidate Models
* ROC Curve Analysis
* Final Model Selection

---

## Project Visualizations

### Class Distribution

![Class Distribution](images/class_distribution.png)

### Correlation Matrix

![Correlation Matrix](images/correlation_matrix.png)

### ROC-AUC Comparison

![ROC-AUC Comparison](images/roc_auc_comparison.png)

### ROC Curve

![ROC Curve](images/roc_curve.png)

## Visualizations

### Class Distribution

Shows the balance between benign and malignant tumor samples.

### Correlation Matrix

Illustrates relationships between diagnostic features and the target variable.

### ROC-AUC Comparison

Compares overall classification performance across all evaluated models.

### ROC Curve Comparison

Visualizes the trade-off between True Positive Rate and False Positive Rate for each classifier.

---

## Models Evaluated

| Model               | Purpose                        |
| ------------------- | ------------------------------ |
| Dummy Classifier    | Baseline                       |
| Logistic Regression | Linear Classifier              |
| Random Forest       | Ensemble Tree Model            |
| Tuned Random Forest | Hyperparameter Optimized Model |

---

## Results

| Model               | ROC-AUC |
| ------------------- | ------- |
| Logistic Regression | 0.995   |
| Random Forest       | 0.994   |
| Tuned Random Forest | 0.993   |
| Dummy Baseline      | 0.500   |

---

## Hyperparameter Tuning

GridSearchCV identified the following optimal parameters:

* n_estimators = 100
* max_depth = 5

Interestingly, hyperparameter tuning did not outperform the default Random Forest configuration, demonstrating an important machine learning principle: tuning does not always guarantee better performance.

---

## Key Learnings

* Importance of establishing a baseline
* Proper use of ROC-AUC for classification problems
* Benefits of cross-validation
* Hyperparameter tuning using GridSearchCV
* Model comparison and evaluation
* Interpreting ROC curves

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Repository Structure

```text
CLASSIFIER-TUNING-PROJECT
│
├── images/
│   ├── class_distribution.png
│   ├── correlation_matrix.png
│   ├── roc_auc_comparison.png
│   └── roc_curve.png
│
├── Classifier_Tuning.ipynb
├── README.md
├── RESULTS.md
├── requirements.txt
└── .gitignore
```

---

## Author

**Vaishali Vittal Moolya**

B.Tech – Computer Science & Engineering

NMAM Institute of Technology
