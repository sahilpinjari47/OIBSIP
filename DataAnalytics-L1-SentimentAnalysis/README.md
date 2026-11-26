# Airline Sentiment Analysis

## Project Overview
This project focuses on analyzing customer feedback about US airlines using Natural Language Processing (NLP) and Machine Learning.

The goal is to classify customer tweets into three sentiment categories: Positive, Negative, and Neutral.

## Dataset
- Dataset: Twitter US Airline Sentiment
- Total records after cleaning: 14,604
- Sentiment classes: Positive, Negative, Neutral
- Target column: `airline_sentiment`
- Text column: `text`

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- NLP and TF-IDF
- Jupyter Notebook

## Project Workflow
1. Data loading and inspection
2. Data cleaning and duplicate removal
3. Text preprocessing
4. Exploratory Data Analysis (EDA)
5. Sentiment distribution visualization
6. Airline-wise sentiment analysis
7. Analysis of negative feedback reasons
8. Text vectorization using TF-IDF
9. Training Logistic Regression and Multinomial Naive Bayes
10. Model evaluation and comparison
11. Sentiment prediction on new tweets

## Machine Learning Models
- Logistic Regression
- Multinomial Naive Bayes

The models were evaluated using accuracy, precision, recall, F1-score, and a confusion matrix.

Logistic Regression baseline accuracy: 74.05%.

The final model was selected based on Macro F1-score to consider performance across all three sentiment classes.

## Key Findings
- Negative tweets form the largest sentiment category.
- Negative feedback is more common than positive feedback in this dataset.
- Airline-wise analysis helps identify customer service concerns.
- Text classification can help businesses understand customer opinions.

## Project Structure
```text
DataAnalytics-L1-SentimentAnalysis/
│
├── dataset/
│   └── Tweets.csv
│
├── notebook/
│   └── Sentiment_Analysis.ipynb
│
├── Output/
│   ├── sentiment_distribution.png
│   ├── sentiment_percentage.png
│   ├── airline_sentiment_comparison.png
│   ├── negative_reasons.png
│   ├── confusion_matrix.png
│   ├── model_comparison.png
│   ├── final_model_evaluation.csv
│   ├── best_sentiment_model.pkl
│   └── tfidf_vectorizer.pkl
│
└── README.md
```

## Conclusion
This project helped me understand how NLP and Machine Learning can be used to analyze customer feedback. It also provided practical experience in data cleaning, visualization, text preprocessing, model training, and evaluation.

**Internship:** Oasis Infobyte – Data Analytics Internship
