# Predicting Heart Attack and Examining Associated Factors

**CMPT 455 Data Mining, Fall 2026: Final Project Delivery**
Group: Stars
Members: Gurpreet Kaur, Alisha Mahebub Jesani, Beyzanur Kuyuk
SFU GitHub repository: https://github.sfu.ca/bka81/heart-attack-data-mining

Heart attacks are one of the most serious diseases affecting people all over the world. In our project, we aim to
predict increased heart attack risk considering factors such as lifestyle habits, health conditions and physical
characteristics.

## Dataset

Indicators of Heart Disease (2022 UPDATE), Kaggle (by kamilpytlak):
https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease

File used: `heart_2022_with_nans.csv` (in the 2022 folder of the dataset; the 2020 folder is not used).
The dataset is not included in this submission.

## Files

| Notebook | Contents |
|---|---|
| `01_clustering.ipynb` | 4.1 Cluster analysis: K-Means (with k-medoids as a comparison), DBSCAN, Agglomerative clustering |
| `02_outliers_feature_selection.ipynb` | 4.2 Outlier detection: Isolation Forest, LOF, Gaussian Mixture. 4.3 Feature selection: mutual information, RFE, Lasso |
| `03_classification.ipynb` | 4.4 Classification and 4.5 Hyperparameter tuning: Logistic Regression, Random Forest, XGBoost |

Each notebook runs on its own: it loads the data and repeats the same preprocessing (from Part 3) at the top.
The notebooks can be run in any order. All cell outputs are kept in the submitted files.

## How to run

### On Kaggle (recommended)

1. Create a new notebook and import the `.ipynb` file (File → Import Notebook).
2. In the right panel, click **Add Input**, search for **"Indicators of Heart Disease (2022 UPDATE)"** by kamilpytlak, and add it.
3. In **Session options**, turn **Internet on** (the first cell installs packages).
4. Click **Run All**.
5. Check the output of the data-loading cell: it should print `(445132, 40)`.

### On Google Colab or locally

1. Open the notebook and click **Run All** (internet access is needed).
2. The data-loading cell downloads the dataset automatically with `kagglehub`.
   If the CSV is already in the same folder as the notebook, it is used instead.

## Notes for each notebook

| Notebook | Packages installed in the first cell |
|---|---|
| `01_clustering.ipynb` | `kagglehub`, `kmedoids` (needed for the k-medoids section, not preinstalled on Kaggle) |
| `02_outliers_feature_selection.ipynb` | `kagglehub` |
| `03_classification.ipynb` | `kagglehub` |

Other packages used (preinstalled on Kaggle and Colab): pandas, numpy, matplotlib, scikit-learn, scipy, xgboost.

All random steps use `random_state = 42`, so the results match the numbers in the report.
