# Machine Learning Projects

A collection of machine learning projects demonstrating data preprocessing, exploratory data analysis, supervised learning, cross-validation, hyperparameter optimization, and model evaluation using Python and scikit-learn.

## Projects

### 1. Breast Cancer Classification

A supervised machine learning project focused on classifying breast tumors as malignant or benign using diagnostic features.

**Key skills demonstrated:**

- Exploratory data analysis
- Data preprocessing
- Binary classification
- Model training and evaluation
- Classification performance analysis

[View Breast Cancer Classification Project](https://github.com/YunishaBasnet/machine-learning-projects/tree/main/breast_cancer_classification)

### 2. Handwritten Digit Recognition Using SVM

A multiclass classification project that recognizes handwritten digits from 0 to 9 using Support Vector Machines (SVM).

The project uses 1,797 samples with 64 pixel-based features and implements feature scaling, stratified train-test splitting, five-fold cross-validation, and hyperparameter tuning using GridSearchCV.

**Model performance:**

| Metric | Result |
|---|---:|
| Baseline CV Accuracy | 98.12% |
| Tuned CV Accuracy | 98.19% |
| Final Test Accuracy | 97.50% |
| Weighted Precision | 97.59% |
| Weighted Recall | 97.50% |
| Weighted F1-Score | 97.49% |
| Correct Predictions | 351 / 360 |

**Key skills demonstrated:**

- Multiclass classification
- Support Vector Machines
- Feature standardization
- Machine learning pipelines
- Hyperparameter optimization
- Confusion matrix analysis
- Misclassification analysis

[View Handwritten Digit Recognition Project](https://github.com/YunishaBasnet/machine-learning-projects/tree/main/handwritten-digit-recognition)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Google Colab

## Repository Structure

```text
machine-learning-projects/
├── breast_cancer_classification/
│   ├── breast_cancer_classification.ipynb
│   ├── cancer.csv
│   └── README.md
├── handwritten-digit-recognition/
│   ├── handwritten_digit_recognition.ipynb
│   ├── digits.csv
│   └── README.md
└── README.md
```

## How to Run

1. Clone the repository.
2. Install the required Python libraries.
3. Open the desired project folder.
4. Open the Jupyter Notebook.
5. Run the notebook cells sequentially.

```bash
git clone https://github.com/YunishaBasnet/machine-learning-projects.git
```

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

## Learning Objectives

These projects demonstrate practical experience in building, optimizing, and evaluating machine learning models while applying reproducible workflows and appropriate validation techniques.

## Author

Yunisha Basnet

B.S. in Computer Science

Interested in Data Science, Data Analytics, and Machine Learning.

[GitHub Profile](https://github.com/YunishaBasnet)
