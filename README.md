# PCOS Prediction Using Machine Learning

An exploratory Machine Learning project focused on predicting Polycystic Ovary Syndrome (PCOS) using patient-related health attributes, statistical analysis, and multiple machine learning algorithms.

## Project Overview

Polycystic Ovary Syndrome (PCOS) is a hormonal condition that can affect women's reproductive health. Early identification and awareness of associated health indicators are important for seeking appropriate medical evaluation.

This project uses Machine Learning techniques to analyze a PCOS dataset and classify whether a record indicates PCOS or non-PCOS based on available features.

The project explores multiple classification and regression algorithms, data preprocessing techniques, feature selection, dimensionality reduction, clustering, and model evaluation methods.

The primary classification target is `PCOS_Diagnosis`, while BMI is also explored as a regression target.

## Project Objectives

- Analyze and understand PCOS-related health data.
- Perform data cleaning and preprocessing.
- Explore relationships between different health attributes.
- Develop machine learning models for PCOS classification.
- Compare multiple classification algorithms.
- Evaluate models using standard performance metrics.
- Identify important features influencing model predictions.
- Apply clustering and dimensionality reduction techniques.
- Explore regression techniques for BMI prediction.

## Key Features

### 1. Exploratory Data Analysis (EDA)
- Dataset overview and statistical summaries.
- Data types and missing-value analysis.
- Mean, median, and mode calculations.
- Duplicate-record inspection.
- Correlation analysis.
- Distribution analysis using histograms.
- Boxplots and outlier detection.

### 2. Data Preprocessing
- Handling missing values using median imputation.
- Conversion of categorical target values into numerical labels.
- Feature selection and target separation.
- Standardization using StandardScaler.
- Normalization using MinMaxScaler.
- Train-test splitting.

### 3. PCOS Classification

The notebook explores the following classification algorithms:

- Logistic Regression
- Gaussian Naive Bayes
- Support Vector Machine (SVM)
- Decision Tree Classifier
- Random Forest Classifier

The classification target is:

`PCOS_Diagnosis`

### 4. Model Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report
- ROC Curve

The notebook also identifies the best classifier based on F1-score among the evaluated classification models.

### 5. Regression Analysis

Regression algorithms are explored to estimate BMI using available dataset features.

Algorithms implemented:

- Linear Regression
- Ridge Regression
- Lasso Regression
- ElasticNet Regression
- RANSAC Regression
- Polynomial Regression

Evaluation metrics include:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

### 6. Feature Importance

Random Forest and Logistic Regression are used to explore the contribution of different features.

Feature importance visualizations help identify which input variables contribute more strongly to the model.

### 7. Dimensionality Reduction

Principal Component Analysis (PCA) is used to reduce the feature space into two principal components for visualization and exploratory analysis.

### 8. Clustering Analysis

The project explores unsupervised learning techniques to identify patterns and groups in the dataset.

Algorithms implemented:

- K-Means Clustering
- Hierarchical Clustering
- Agglomerative Clustering
- DBSCAN

Clustering evaluation includes:

- Elbow Method
- Silhouette Score
- Davies-Bouldin Score
- Dendrogram Visualization

### 9. Additional Statistical Analysis

- Correlation heatmap.
- Clustered correlation heatmap.
- Pairplot with KDE visualization.
- Outlier detection using IQR.
- Outlier detection using Z-score.
- Isolation Forest for anomaly detection.
- Feature selection using Variance Threshold.
- SelectKBest for selecting important features.
- Mean and mode comparison by PCOS diagnosis.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Model development and experimentation |
| Google Colab | Notebook execution environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning algorithms |
| SciPy | Statistical analysis and hierarchical clustering |

## Machine Learning Workflow

```text
       PCOS Dataset
             |
             v
   Data Loading and Inspection
             |
             v
 Exploratory Data Analysis
             |
             v
    Data Preprocessing
             |
             v
  Feature and Target Selection
             |
             v
       Data Scaling
             |
             v
       Train-Test Split
             |
             v
    Machine Learning Models
             |
       +-----+------+
       |            |
       v            v
 Classification  Regression
       |            |
       v            v
 Model Evaluation Model Evaluation
       |            |
       +-----+------+
             |
             v
 Feature Importance and
 Dimensionality Reduction
             |
             v
     Clustering Analysis
             |
             v
      Result Visualization
```

## Dataset Information

The project uses a CSV dataset named:

`pcos_dataset.csv`

The notebook expects the following main columns:

| Column | Description |
|---|---|
| `PCOS_Diagnosis` | Target variable for PCOS classification |
| `Age` | Age-related attribute |
| `BMI` | Body Mass Index |
| `Antral_Follicle_Count` | Antral follicle count |

The dataset also contains additional numerical and health-related attributes used for analysis and model development.

**Dataset requirements:**
- The dataset must be in CSV format.
- The target column should be named `PCOS_Diagnosis`.
- The regression target is configured as `BMI`.
- Input features should be available in numerical or convertible formats.

Note: The complete dataset was not included with the uploaded notebook. The exact dataset size, source, and full list of columns should be documented once confirmed.

## Project Structure

```text
PCOS-Prediction-ML/
│
├── PCOS_ML.ipynb
│
├── pcos_dataset.csv
│
├── outputs/
│   ├── classification_summary.csv
│   ├── regression_summary.csv
│   └── pcos_with_clusters.csv
│
├── visualizations/
│   ├── correlation_heatmap.png
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   ├── roc_curve.png
│   └── clustering_visualization.png
│
├── requirements.txt
│
└── README.md
```

*Note: The outputs and visualizations folders are suggested organizational folders for saving generated results. They are not included as existing folders in the uploaded notebook.*

## Installation and Setup

### Prerequisites

- Python 3.9 or above.
- Jupyter Notebook or Google Colab.
- Basic understanding of Python and Machine Learning.

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to the Project Directory

```bash
cd PCOS-Prediction-ML
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
```

### Step 4: Add the Dataset

Place `pcos_dataset.csv` in the project directory.

In the notebook, update the dataset path:

```python
DATA_PATH = "pcos_dataset.csv"
```

The uploaded notebook currently contains a path configured for `/pcos_dataset.csv`, so update it according to your local environment.

### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
PCOS_ML.ipynb
```

### Step 6: Execute the Notebook

Run the notebook cells sequentially to perform:

1. Data loading and inspection.
2. Exploratory data analysis.
3. Data preprocessing.
4. Classification model training.
5. Regression model training.
6. Model evaluation.
7. Feature importance analysis.
8. Clustering and dimensionality reduction.
9. Visualization and result generation.

## Model Evaluation

The project evaluates classification models using multiple metrics.

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall correct predictions |
| Precision | Measures how many positive predictions are correct |
| Recall | Measures how many actual positive cases are identified |
| F1-Score | Balances precision and recall |
| ROC-AUC | Measures the model's ability to distinguish between classes |

Regression models are evaluated using MSE, RMSE, MAE, and R².

The notebook generates a classification summary and regression summary for comparing the evaluated models.

**Note:** Actual performance scores are intentionally not listed here because they should be taken from a successfully executed notebook using the final dataset and validation procedure.

## Results and Visualizations

The notebook generates visualizations to understand dataset characteristics and model performance.

Expected visualization outputs include:

- PCOS diagnosis distribution.
- Age and BMI distributions.
- Correlation heatmap.
- Boxplots and histograms.
- Confusion matrices.
- ROC curves.
- Classification performance comparison.
- Regression actual-versus-predicted plots.
- Feature importance charts.
- PCA visualization.
- K-Means elbow curve.
- Hierarchical clustering dendrogram.
- DBSCAN clustering visualization.
- Pairplots and KDE distributions.

## Generated Output Files

The notebook includes code to export the following CSV files:

| File | Description |
|---|---|
| `classification_summary.csv` | Classification model evaluation results |
| `regression_summary.csv` | Regression model evaluation results |
| `pcos_with_clusters.csv` | Dataset with clustering labels |

The notebook currently saves these files to `/content/`, which is commonly used in Google Colab. Update the output paths if running locally.

## Advantages

- Explores multiple machine learning algorithms.
- Combines classification and regression techniques.
- Includes comprehensive exploratory data analysis.
- Uses multiple model evaluation metrics.
- Identifies important features.
- Applies dimensionality reduction techniques.
- Explores different clustering algorithms.
- Generates visualizations for interpreting results.

## Limitations

- Model performance depends on dataset quality and representativeness.
- The project is based on an experimental notebook rather than a deployed prediction application.
- The notebook does not currently provide a standalone prediction interface.
- Model results require further validation on independent datasets.
- Medical data may contain missing values, measurement variations, and class imbalance.
- Feature importance does not establish medical causation.
- Preprocessing and scaling should be fitted only on training data to avoid data leakage; the notebook's preprocessing workflow should be improved before treating its reported scores as reliable.

## Future Enhancements

- Develop a web-based PCOS prediction application.
- Integrate a trained machine learning model with a user interface.
- Improve preprocessing using pipelines and cross-validation.
- Perform hyperparameter tuning.
- Apply feature selection and model optimization.
- Handle class imbalance using suitable techniques.
- Use explainable AI techniques such as SHAP.
- Evaluate models on independent and clinically relevant datasets.
- Deploy the application using Flask or FastAPI.
- Add secure data handling and user privacy measures.

## Learning Outcomes

Through this project, we gained practical experience in:

- Python programming for data science.
- Exploratory data analysis.
- Data cleaning and preprocessing.
- Feature scaling and selection.
- Supervised machine learning.
- Classification and regression algorithms.
- Unsupervised machine learning.
- Model evaluation and comparison.
- Dimensionality reduction.
- Statistical analysis and visualization.

## Important Medical Disclaimer

This project is developed for educational and research purposes only.

The machine learning models are experimental and must not be used as a substitute for professional medical advice, clinical diagnosis, or treatment.

A prediction generated by this project does not confirm whether an individual has PCOS. Medical assessment and diagnosis must be performed by qualified healthcare professionals.

## Conclusion

The PCOS Prediction Using Machine Learning project explores how machine learning and statistical techniques can be applied to PCOS-related health data.

By implementing classification, regression, feature importance, dimensionality reduction, and clustering techniques, the project provides practical experience in developing and evaluating machine learning workflows for healthcare-related datasets.

---

**Project Name:** PCOS Prediction Using Machine Learning  
**Domain:** Healthcare Analytics  
**Programming Language:** Python  
**Machine Learning:** Scikit-learn  
**Environment:** Jupyter Notebook / Google Colab  
**Primary Target:** PCOS_Diagnosis  
**Regression Target:** BMI
