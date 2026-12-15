# Assignment 1: Diabetes Prediction using Machine Learning

> **AI assistance disclosure:** this work was prepared with the help of an AI assistant (Claude, by Anthropic). The notebooks were executed and their outputs checked against the written analysis.

End-to-end classification pipeline on the Pima diabetes dataset (768 patients, 8 features, target `Outcome`).

**Files:** `Diabetes_Prediction.ipynb` (solution with outputs), `diabetes.csv` (dataset), `requirements.txt`.

**Approach**
1. **Exploration:** shape, columns, dtypes, missing values, statistical summary, class balance, correlations.
2. **Hidden missing values:** the data has no NaN, but Glucose, BloodPressure, SkinThickness, Insulin and BMI contain impossible zeros. They are converted to NaN and imputed with the training-set median.
3. **Split before preprocessing:** stratified 80/20 split; imputer and scaler live in a scikit-learn `Pipeline` so nothing leaks from the test set.
4. **Model:** Logistic Regression (binary target, probabilistic output, interpretable coefficients, small dataset).
5. **Evaluation:** training accuracy; test accuracy, precision, recall, F1, ROC-AUC, confusion matrix; train-vs-test comparison; 5-fold cross-validation; coefficient interpretation; limitations and next steps.

**Run:** `pip install -r requirements.txt` then open the notebook (Jupyter or Colab, with `diabetes.csv` in the same folder).
