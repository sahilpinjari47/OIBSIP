# House Price Prediction using Machine Learning

## Project Overview
This project predicts house prices based on different property features using Machine Learning algorithms. The goal is to understand how factors such as area, bedrooms, bathrooms and furnishing status affect house prices.

## Objective
To build and evaluate Machine Learning models that can predict house prices using available housing data.

## Dataset
- Dataset: Housing.csv
- Total Records: 545
- Total Features: 9
- Target Variable: Price

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data Collection
2. Data Loading and Inspection
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Categorical Encoding
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Model Comparison
10. House Price Prediction

## Machine Learning Algorithms
- Linear Regression
- Random Forest Regressor

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Project Structure
```text
DataAnalytics-L2-HousePricePrediction/
├── dataset/
│   └── Housing.csv
├── notebook/
│   └── House_Price_Prediction.ipynb
├── output/
│   ├── best_house_price_model.pkl
│   └── house_price_predictions.csv
└── README.md
```

## Results

Both Linear Regression and Random Forest Regressor models were trained and evaluated.

### Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1103853 | 1482039 | 0.5655 |
| Random Forest | 1068399 | 1461517 | 0.5774 |

Random Forest performed slightly better than Linear Regression, with lower MAE and RMSE and a higher R² score. Therefore, Random Forest was selected as the final model.


## Conclusion
This project demonstrates how Machine Learning can be used to predict house prices based on property features. It also provides practical experience in data analysis, visualization, preprocessing and model evaluation.