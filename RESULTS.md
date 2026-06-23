# Results Report

## Objective

Build a classification model that improves significantly over a baseline classifier while following proper machine learning evaluation practices.

---

## Dataset Summary

Dataset: Breast Cancer Wisconsin Dataset

Samples: 569

Features: 30

Task: Binary Classification

Target Classes:

* 0 = Malignant
* 1 = Benign

---

## Baseline Model

### Dummy Classifier

The baseline model predicts without learning meaningful patterns from the data.

| Metric  | Value |
| ------- | ----- |
| ROC-AUC | 0.500 |

Observation:

A ROC-AUC score of 0.500 indicates random guessing and serves as the benchmark for evaluating real machine learning models.

---

## Logistic Regression

| Metric                   | Value |
| ------------------------ | ----- |
| Test ROC-AUC             | 0.995 |
| Cross Validation ROC-AUC | 0.992 |

Observation:

Logistic Regression achieved the highest ROC-AUC score among all evaluated models and demonstrated excellent generalization.

---

## Random Forest Classifier

| Metric                   | Value |
| ------------------------ | ----- |
| Test ROC-AUC             | 0.994 |
| Cross Validation ROC-AUC | 0.991 |

Observation:

Random Forest delivered highly competitive performance and successfully captured complex non-linear relationships within the dataset.

---

## Hyperparameter Tuning

### GridSearchCV

Parameters Tuned:

* n_estimators
* max_depth

Best Parameters Found:

```python
{
    'n_estimators': 100,
    'max_depth': 5
}
```

Best Cross Validation ROC-AUC:

```text
0.989
```

---

## Tuned Random Forest

| Metric       | Value |
| ------------ | ----- |
| Test ROC-AUC | 0.993 |

Observation:

The tuned model remained highly effective but did not surpass the untuned Random Forest. This highlights that hyperparameter tuning does not always lead to improved test-set performance.

---

## Final Comparison

| Model               | ROC-AUC |
| ------------------- | ------- |
| Logistic Regression | 0.995   |
| Random Forest       | 0.994   |
| Tuned Random Forest | 0.993   |
| Dummy Baseline      | 0.500   |

---

## Improvement Over Baseline

Baseline ROC-AUC:

```text
0.500
```

Best Model ROC-AUC:

```text
0.995
```

Improvement:

```text
0.495 ROC-AUC points
```

Equivalent to:

```text
49.5 percentage-point improvement
```

Required Improvement:

```text
≥ 5 percentage points
```

Status:

✅ Requirement Successfully Achieved

---

## Conclusion

This project successfully established a baseline classifier, evaluated multiple machine learning models, applied cross-validation, and performed hyperparameter tuning using GridSearchCV.

Among all evaluated approaches, Logistic Regression achieved the highest ROC-AUC score and emerged as the best-performing model.

The project demonstrates the importance of rigorous evaluation, proper metric selection, baseline comparison, and controlled model tuning in real-world machine learning workflows.
