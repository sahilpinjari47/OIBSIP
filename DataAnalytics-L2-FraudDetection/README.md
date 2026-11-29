# Credit Card Fraud Detection

## Project Overview
This project focuses on detecting fraudulent credit card transactions using Machine Learning. The dataset contains transaction details, and the models classify transactions as normal or fraudulent.

## Dataset
- Source: Kaggle – Credit Card Fraud Detection
- Dataset: `creditcard.csv`
- Target column: `Class`
- 0 = Normal Transaction
- 1 = Fraudulent Transaction

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Jupyter Notebook

## Project Workflow
1. Data loading and exploration
2. Data cleaning and duplicate removal
3. Handling class imbalance using SMOTE
4. Feature scaling using StandardScaler
5. Model training and evaluation
6. Model comparison
7. Saving the best model and predictions

## Machine Learning Models
- Logistic Regression
- Random Forest Classifier
- HistGradientBoosting Classifier

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Random Forest | 0.9995 | 0.8902 | 0.7684 | 0.8249 |
| HistGradientBoosting | 0.9978 | 0.4194 | 0.8211 | 0.5552 |
| Logistic Regression | 0.9912 | 0.1424 | 0.8526 | 0.2440 |

Random Forest achieved the highest F1 Score among the tested models.

## Output Files
- `best_fraud_detection_model.pkl`
- `fraud_detection_scaler.pkl`
- `fraud_detection_predictions.csv`

## How to Run
1. Install the required Python libraries.
2. Place `creditcard.csv` inside the `dataset` folder.
3. Open `Fraud_Detection.ipynb` in Jupyter Notebook.
4. Run all notebook cells.

## Author
Sahil Shakil Pinjari