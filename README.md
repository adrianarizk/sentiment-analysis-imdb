# Sentiment Analysis on IMDb Movie Reviews

## Project Overview
This project focuses on binary sentiment analysis (positive vs negative) of movie reviews
using both classical machine learning methods and transformer-based models.

The objective is to compare a strong baseline approach (TF-IDF + Logistic Regression)
with modern deep learning approaches based on pre-trained language models.

## Dataset
We use the IMDb Large Movie Review Dataset, which contains 50,000 labeled reviews,
balanced between positive and negative sentiment.

The dataset is accessed via the Hugging Face `datasets` library.

## Project Structure
sentiment-analysis-imdb/
├── notebooks/ # Jupyter notebooks for experiments
├── data/ # Raw and processed data (ignored by git)
├── models/ # Saved models (ignored by git)
├── results/ # Figures and evaluation results
├── report/ # Final report and figures
├── README.md
├── requirements.txt
└── .gitignore


## Methodology
1. Exploratory Data Analysis (EDA)
2. Baseline model using TF-IDF and Logistic Regression
3. Transformer-based model (BERT)
4. Evaluation and comparison

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score

## Tools
- Python
- scikit-learn
- Hugging Face (datasets, transformers)
- PyTorch

## Author
Adriana Rizk

