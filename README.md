# 📈 Student Performance Predictor (Linear Regression)

> A foundational machine learning model predicting exam outcomes based on study hours using simple linear regression.

## 🚀 Overview
This project demonstrates the core workflow of supervised machine learning for continuous data. Using a synthetic dataset, it models the linear relationship between time invested in studying and the resulting exam scores. The project emphasizes clean data splitting, model fitting, and quantitative evaluation.

## ✨ Methodology
* **Data Simulation:** Utilized a synthetic dataset with added random noise to simulate real-world variance and prevent perfect, unrealistic correlations.
* **Model Training:** Implemented Scikit-Learn's `LinearRegression` model, utilizing an 80/20 train-test split to ensure the model was evaluated on unseen data to prevent over-fitting.
* **Evaluation Metrics:** Assessed model accuracy and error rates using $R^2$ Score (Coefficient of Determination) and Mean Absolute Error (MAE).
* **Data Visualization:** Plotted the regression line against the testing data to visually verify the model's line of best fit.

## 🛠️ Tech Stack
* **Language:** Python
* **Machine Learning:** Scikit-Learn
* **Data Manipulation:** NumPy, Pandas
* **Data Visualization:** Matplotlib

## 📸 Visuals
*(Pro-tip: Include a screenshot of the Matplotlib graph showing the scatter plot of data points with your regression line drawn through it!)*

## 🚀 How to Run Locally
1. Clone the repository:
   ```sh
   git clone https://github.com/biikashsubedi/Predictive-Modeling-Student-Performance-using-Linear-Regression
