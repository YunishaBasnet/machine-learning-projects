# Handwritten Digit Recognition Using SVM

## Project Overview

This project implements a supervised machine learning model to classify handwritten digits (0–9) using a Support Vector Machine (SVM).

## Dataset

- Total samples: 1,797
- Input features: 64 pixel intensity values
- Image dimensions: 8 × 8 pixels
- Pixel intensity range: 0–16
- Target classes: 10
- Missing values: 0
- Duplicate rows: 0

## Methodology

- Exploratory data analysis and visualization
- Stratified 80/20 train-test split
- Feature standardization using StandardScaler
- SVM classification using a scikit-learn pipeline
- Five-fold cross-validation
- Hyperparameter optimization using GridSearchCV
- Confusion matrix and misclassification analysis

## Model Performance

| Metric | Result |
|---|---:|
| Baseline CV Accuracy | 98.12% |
| Tuned CV Accuracy | 98.19% |
| Final Test Accuracy | 97.50% |
| Weighted Precision | 97.59% |
| Weighted Recall | 97.50% |
| Weighted F1-Score | 97.49% |
| Correct Predictions | 351/360 |
| Incorrect Predictions | 9 |

## Best Hyperparameters

- Kernel: RBF
- C: 1
- Gamma: auto

## Key Findings

- The dataset is well-balanced across all ten digit classes.
- Hyperparameter tuning produced a marginal improvement in cross-validation accuracy.
- Digits 0, 2, and 3 achieved perfect precision and recall on the test set.
- Digits 8 and 9 accounted for six of the nine misclassifications.

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Scikit-learn, Google Colab.

## Project Files

- `handwritten_digit_recognition.ipynb` — Complete machine learning workflow.
- `digits.csv` — Handwritten digit dataset.

## Conclusion

The optimized SVM model achieved 97.50% accuracy on unseen test samples, demonstrating effective handwritten digit classification on this dataset. Performance on external handwritten images has not been evaluated.