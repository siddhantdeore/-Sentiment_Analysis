Sentiment Analysis using NLP Pipeline and Machine Learning

Project Overview
This project implements an end-to-end Sentiment Analysis system using Natural Language Processing (NLP) techniques and Machine Learning models. The objective is to transform raw textual data into structured numerical features and use them to train classification models for predicting sentiment.

Objective
- To build a complete NLP pipeline
- To convert raw text into numerical representations
- To train multiple machine learning models
- To evaluate and compare model performance

Dataset
Source: Kaggle (Amazon Reviews Dataset)

The dataset contains:
- Review Text
- Score (ratings from 1 to 5)

Label Conversion
- Score less than or equal to 2 is considered Negative
- Score equal to 3 is considered Neutral
- Score greater than or equal to 4 is considered Positive

NLP Pipeline

1. Data Understanding
- Loaded dataset using Pandas
- Explored dataset structure and sample records
- Analyzed class distribution

2. Text Preprocessing
The following preprocessing steps were applied:
- Conversion to lowercase
- Removal of punctuation
- Removal of stopwords
- Tokenization
- Lemmatization
- Removal of URLs and special characters

3. Feature Engineering

Bag of Words (BoW)
- Converts text into word frequency vectors

TF-IDF (Term Frequency–Inverse Document Frequency)
- Assigns importance to words based on frequency and uniqueness

4. Model Building
The following machine learning models were trained:
- Logistic Regression
- Naive Bayes
- Decision Tree

Each model was trained using:
- Bag of Words features
- TF-IDF features

5. Model Evaluation
The models were evaluated using the following metrics:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

Results and Insights
- Logistic Regression with TF-IDF achieved the best overall performance
- Naive Bayes provided fast and reliable results for text classification
- Decision Tree showed signs of overfitting due to sparse data
- TF-IDF performed better than Bag of Words in most cases

Key Learnings
- Importance of preprocessing in NLP tasks
- Differences between Bag of Words and TF-IDF
- Impact of feature engineering on model performance
- Trade-offs between different machine learning models

Technologies Used
- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn

Conclusion
This project demonstrates how raw text data can be processed and transformed into meaningful insights using NLP techniques and machine learning models. Proper preprocessing and feature engineering significantly improve classification performance.

