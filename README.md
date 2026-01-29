# 🍷 Wine Variety Classification

## 📝 Overview
This is my first public Machine Learning project. The main objective was to classify wine types using the **Wine recognition dataset** (available in `scikit-learn`). This project serves as a practical introduction to the ML pipeline, covering data analysis, preprocessing, model training, and evaluation.

## 🛠 Technologies Used
*   **Python 3**
*   **Pandas & NumPy:** Data manipulation
*   **Matplotlib & Seaborn:** Data visualization (Correlation matrix, Feature importance)
*   **Scikit-learn:** Model building, preprocessing, and metrics

## 🔍 Methodology
1.  **EDA (Exploratory Data Analysis):** Checked for null values, analyzed class balance, and visualized feature correlations.
2.  **Preprocessing:** Applied `StandardScaler` to normalize features for the KNN algorithm.
3.  **Model 1: K-Nearest Neighbors (KNN):**
    *   Initial accuracy: ~94%
    *   Optimized with `GridSearchCV` (best params: `n_neighbors=6`, `weights='distance'`) -> Accuracy: **96%**
4.  **Model 2: Random Forest:**
    *   Used as an ensemble method comparison.
    *   Achieved **100% accuracy** on the test set due to high class separability.
    *   Analyzed **Feature Importance**, identifying *Flavanoids* and *Color Intensity* as key markers.

## 📊 Results
The Random Forest model outperformed KNN, achieving perfect classification on this dataset. The project demonstrates the importance of model selection and the effectiveness of ensemble methods on structured data.
