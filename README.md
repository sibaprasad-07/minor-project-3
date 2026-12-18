# Diabetes Prediction — AIML Minor Project 3

This educational project trains a balanced logistic regression model on the Pima Indians Diabetes Database. The notebook includes executed outputs, a confusion matrix, ROC curve and coefficient plot.

## Files

- `Diabetes_Prediction.ipynb` — executed notebook
- `diabetes.csv` — dataset
- `Project_Report.pdf` — one-page project report
- `results.json` — held-out evaluation results

## Run locally

Install Python 3.12 and Jupyter, then install the dependencies with `python -m pip install -r requirements.txt`. Open the notebook in Jupyter and run all cells from this folder.

## Results

Accuracy 0.734, precision 0.603, recall 0.704, F1 0.650 and ROC-AUC 0.813 on a stratified 20% test split with seed 42.

## Sources and limitations

- [Kaggle dataset](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
- [CSV mirror](https://github.com/Zue77/Pima-Indians-Diabetes-Dataset/blob/main/diabetes.csv)

This historical, population-specific dataset is suitable for learning. The model must not be used for medical diagnosis.
