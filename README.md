# Credit Card Fraud Detection

A machine learning model built with **XGBoost** to detect fraudulent credit card transactions on an imbalanced dataset (`creditcard.csv`).

## Key Steps
- **Data Cleaning:** Removed duplicates and missing values.
- **Preprocessing:** Stratified 80/20 train-test split and `StandardScaler` on `Time` and `Amount`.
- **Model:** `XGBClassifier` (`n_estimators=100`, `max_depth=4`, `learning_rate=0.1`).

## Results
- **Accuracy:** 99.95% | **Precision:** 92.50% | **Recall:** 80.43% | **F1 Score:** 86.05% | **ROC-AUC:** 95.97%

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn

## Run
Place `creditcard.csv` in the project folder and run `ML_case_study_2.ipynb` in Jupyter Notebook or Google Colab.
