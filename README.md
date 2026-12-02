# Movie Rating Prediction with Python

## Project Overview
This project predicts movie ratings using Machine Learning regression techniques. It uses historical IMDb movie data containing information about movie year, duration, genre, votes, directors, and actors.

## Dataset
- Dataset: IMDb Movies India
- Original records: 15,509
- Records after cleaning: 7,919
- Features: 8 input features
- Target variable: Rating

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow
1. Data collection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Feature engineering
5. Train-test splitting
6. Random Forest Regression
7. Extra Trees Regression
8. Model evaluation and comparison
9. Feature importance analysis

## Model Performance

| Metric | Random Forest |
|---|---:|
| MAE | 0.850 |
| MSE | 1.262 |
| RMSE | 1.123 |
| R² Score | 0.321 |

Random Forest performed better than Extra Trees on the test dataset and was selected as the final model.

## Conclusion
This project demonstrates how machine learning regression techniques can be used to predict movie ratings. Exploratory data analysis and feature importance analysis helped identify useful patterns in the dataset. Random Forest achieved an R² score of 0.321 on the test dataset.
