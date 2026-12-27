# Iris Flower Classification

## Project Overview

This project uses machine learning to classify Iris flowers into three species: Setosa, Versicolor and Virginica. The analysis was performed using Python in a Jupyter Notebook.

## Dataset

The Iris dataset was loaded using `load_iris()` from Scikit-learn.

- Total records: 150
- Features: 4
- Target classes: 3
- Training records: 120 (80%)
- Testing records: 30 (20%)

The four features are:
- Sepal length
- Sepal width
- Petal length
- Petal width

The dataset was inspected for its structure, data types, missing values and descriptive statistics.

## Exploratory Data Analysis

The following visualisations were created to explore the dataset:

- Species distribution
- Pairplot showing relationships between flower measurements
- Boxplots comparing measurements across the three species

The visualisations show that petal length and petal width provide particularly useful separation between the Iris species.

### Visualisations

**Species Distribution**

![Species Distribution](outputs/figures/species_distribution.png)

**Iris Pairplot**

![Iris Pairplot](outputs/figures/iris_pairplot.png)

**Iris Boxplots**

![Iris Boxplots](outputs/figures/iris_boxplots.png)

## Machine Learning Models

Two classification algorithms were trained and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)

The dataset was divided into training and testing sets using an 80/20 split. `StandardScaler` was included in both model pipelines to scale the features before classification.

## Model Evaluation

Both models were evaluated using accuracy, precision, recall, F1-score and confusion matrices.

| Metric | Logistic Regression | KNN |
|---|---:|---:|
| Accuracy | 93.33% | 93.33% |
| Weighted Precision | 93.33% | 94.44% |
| Weighted Recall | 93.33% | 93.33% |
| Weighted F1-score | 93.33% | 93.27% |

Both models correctly classified 28 out of the 30 test samples.

## Conclusion

Both Logistic Regression and K-Nearest Neighbors achieved an accuracy of 93.33%.

Logistic Regression was selected as the preferred model because it provided more balanced classification performance across the three species. KNN achieved slightly higher weighted precision, but its recall for Virginica was lower.

The project demonstrated how exploratory data analysis, feature scaling, model training and evaluation can be used to solve a multi-class classification problem.

## Tools and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure

```text
DataScience-Task1-IrisFlowerClassification/
│
├── notebooks/
│   └── iris_flower_classification.ipynb
│
├── outputs/
│   └── figures/
│       ├── species_distribution.png
│       ├── iris_pairplot.png
│       └── iris_boxplots.png
│
└── README.md
```

## How to Run

1. Clone or download the repository.
2. Open the project in VS Code or Jupyter Notebook.
3. Install the required Python libraries if they are not already installed.
4. Open `notebooks/iris_flower_classification.ipynb`.
5. Run the notebook cells in order.