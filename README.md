# Student Performance Prediction

## Project Overview

A beginner machine learning project that predicts whether a student will Pass or Fail based on study hours and attendance.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Joblib
- Jupyter Notebook

## Dataset

The dataset contains 100 synthetically generated student records with:

- `study_hours`: Daily study hours.
- `attendance`: Attendance percentage.
- `result`: Pass or Fail.

For this learning project, a student is labelled Pass if study hours are at least 5 OR attendance is at least 70%. Otherwise, the label is Fail.

**Note:** These are artificial labels based on a demonstration rule, not actual academic outcomes.

## Machine Learning Workflow

1. Generated and prepared the dataset.
2. Separated features and target.
3. Split the data into 80% training and 20% testing.
4. Trained a Logistic Regression classifier.
5. Evaluated the model using accuracy, confusion matrix, precision, recall and F1-score.
6. Saved and reloaded the trained model using Joblib.
7. Tested predictions on new student records.

## Model Performance

- Algorithm: Logistic Regression
- Test accuracy: 90%
- Training records: 80
- Testing records: 20

The score is based on synthetic data and should not be interpreted as real-world predictive performance.

## Project Files

- `student_performance_prediction.ipynb` — ML implementation and experiments.
- `student_performance_final.csv` — Final dataset.
- `student_model.pkl` — Saved trained model.

## Learning Outcome

Learned the basic supervised machine learning workflow, including dataset preparation, classification, model evaluation, prediction and model persistence.
