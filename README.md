 Fake News Prediction using Machine Learning
📌 Project Overview

This project focuses on detecting and classifying news articles as Real or Fake using Natural Language Processing (NLP) and Machine Learning techniques. The model analyzes news text, performs preprocessing and feature extraction, and predicts the authenticity of news content.

The goal is to help combat misinformation by building an automated fake news detection system that can classify news articles with high accuracy.

🎯 Objectives
Clean and preprocess textual news data.
Convert text into numerical features using NLP techniques.
Train a machine learning model for fake news classification.
Evaluate model performance using classification metrics.
Predict whether a news article is real or fake.
📂 Dataset Information

Dataset: WELFake Dataset

Feature	Description
title	Headline of the news article
text	News content
label	Target variable (0 = Fake, 1 = Real)
🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
NLP (Text Processing)
Jupyter Notebook / VS Code
🔄 Project Workflow
1. Data Collection
Loaded the WELFake dataset.
Inspected dataset structure and dimensions.
2. Data Cleaning
Removed missing values.
Removed unwanted symbols and special characters.
Converted text to lowercase.
3. Text Preprocessing
Tokenization
Stopword Removal
Text Normalization
Feature Extraction using TF-IDF Vectorization
4. Exploratory Data Analysis
Analyzed class distribution.
Examined dataset statistics.
Visualized important patterns.
5. Model Training
Split dataset into training and testing sets.
Trained machine learning classification model.

Possible algorithms:

Logistic Regression
Naive Bayes
Passive Aggressive Classifier
Random Forest
6. Model Evaluation
Accuracy Score
Precision
Recall
F1 Score
Confusion Matrix
7. Prediction
Classified unseen news articles as Real or Fake.
Generated prediction results for new inputs.
📊 Key Features

✅ News Text Classification

✅ Fake News Detection

✅ Natural Language Processing

✅ TF-IDF Feature Extraction

✅ Machine Learning Classification

✅ Model Evaluation and Performance Analysis

📁 Project Structure
Fake-News-Prediction/
│
├── WELFake_Dataset.csv
├── 15_7_fake_news_prediction.ipynb
├── README.md
└── requirements.txt
🚀 How to Run
Clone Repository
git clone https://github.com/your-username/fake-news-prediction.git
Install Dependencies
pip install -r requirements.txt
Run Notebook
jupyter notebook

Open:

15_7_fake_news_prediction.ipynb
📈 Results

The model successfully learns patterns from news articles and predicts whether a news article is Real or Fake based on textual content. Performance is evaluated using standard classification metrics and visualization techniques.

🔮 Future Improvements
Deploy using Streamlit.
Use Deep Learning models (LSTM, GRU).
Implement Transformer models such as BERT.
Create a web-based fake news detection application.
Integrate real-time news verification APIs.
👨‍💻 Author

Manasvi Pusam

B.Tech Student | AI & Data Science Enthusiast

⭐ Skills Demonstrated

Machine Learning • Natural Language Processing (NLP) • Text Classification • Fake News Detection • TF-IDF Vectorization • Data Preprocessing • Feature Engineering • Scikit-Learn • Python • Model Evaluation
