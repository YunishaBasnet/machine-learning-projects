# Breast Cancer Classification Using KNN

## Project Overview

This project implements a supervised machine learning model using the K-Nearest Neighbors (KNN) algorithm to classify breast tumors as malignant or benign based on numerical diagnostic features.

The project demonstrates an end-to-end machine learning workflow, including exploratory data analysis, feature standardization, model training, hyperparameter optimization, and performance evaluation.

## Dataset

| Characteristic | Description |
|---|---|
| Total samples | 569 |
| Input features | 30 |
| Target classes | Malignant and Benign |
| Benign samples | 357 |
| Malignant samples | 212 |
| Missing values | 0 |
| Duplicate records | 0 |
| Training samples | 455 |
| Testing samples | 114 |

Dataset source: [Wisconsin Diagnostic Breast Cancer Dataset](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)

## Methodology

1. Data loading and quality assessment
2. Exploratory data analysis
3. Data visualization and correlation analysis
4. Stratified 80/20 train-test split
5. Feature standardization using StandardScaler
6. Baseline KNN model training
7. Five-fold stratified cross-validation
8. Hyperparameter tuning using GridSearchCV
9. Final model evaluation and error analysis

## Model Performance

| Metric | Result |
|---|---:|
| Baseline CV Accuracy | 96.26% |
| Tuned CV Accuracy | 97.14% |
| Final Test Accuracy | 96.49% |
| Malignant Precision | 97.50% |
| Malignant Recall | 92.86% |
| Malignant F1-Score | 95.12% |
| Benign Recall | 98.61% |
| ROC-AUC | 0.9714 |
| Correct Predictions | 110/114 |
| Incorrect Predictions | 4/114 |

## Best Hyperparameters

| Parameter | Value |
|---|---|
| Algorithm | K-Nearest Neighbors |
| Number of neighbors | 3 |
| Distance metric | Manhattan |
| Weights | Uniform |
| Hyperparameter combinations evaluated | 44 |

## Confusion Matrix

| Actual / Predicted | Malignant | Benign |
|---|---:|---:|
| Malignant | 39 | 3 |
| Benign | 1 | 71 |

## Key Findings

- Mean radius, perimeter, and area exhibit strong positive correlations.
- Feature standardization is important because KNN relies on distance calculations.
- Hyperparameter tuning improved cross-validation accuracy by 0.88 percentage points.
- The optimized model correctly classified 110 out of 114 test samples.
- Three malignant cases were incorrectly classified as benign, highlighting the importance of evaluating recall alongside accuracy.

## Visualizations

The notebook includes:

- Target class distribution
- Feature correlation heatmap
- Feature relationship scatter plot
- Cross-validation accuracy chart
- Baseline versus tuned model comparison
- Confusion matrix
- ROC curve

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Google Colab

## Project Files

| File | Description |
|---|---|
| [breast_cancer_classification.ipynb](./breast_cancer_classification.ipynb) | Complete machine learning implementation, visualizations, and evaluation |
| [cancer.csv](./cancer.csv) | Breast cancer classification dataset |

## How to Run

Install the required dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Open the notebook from the project directory and execute all cells sequentially.

## Limitations

- The dataset contains a relatively small number of samples.
- The target classes are moderately imbalanced.
- Three malignant cases were misclassified.
- Performance has not been validated using independent external datasets.

## Future Improvements

- Compare KNN with Logistic Regression, Random Forest, and SVM.
- Explore feature selection and dimensionality reduction.
- Investigate methods to improve malignant-class recall.

## Disclaimer

This project is intended for educational and machine learning portfolio purposes only. It is not a clinically validated medical diagnostic tool.

## Author

Yunisha Basnet

[GitHub Profile](https://github.com/YunishaBasnet)

[Return to Machine Learning Projects](../README.md)
