# Solving the Hyderabadi Word Soup

A Text Mining and NLP project focused on extracting insights from restaurant reviews in Hyderabad, India.

## Overview

This project analyzes over 10,000 restaurant reviews to uncover customer sentiment, classify cuisine types, identify dish relationships, and discover hidden topics within customer feedback.

The goal was to help the Hyderabad Tourism Board better understand customer experiences beyond traditional restaurant ratings.

## Features

### Cuisine Classification

Predict one or multiple cuisine types from review text using multi-label classification techniques.

### Sentiment Analysis

Estimate restaurant ratings from customer reviews using sentiment analysis models such as VADER and TextBlob.

### Dish Co-occurrence Analysis

Discover dishes that are frequently mentioned together and explore how they relate to different cuisines.

### Topic Modelling

Identify recurring themes in customer reviews, including:

* Food quality
* Service
* Ambiance
* Common complaints
* Popular orders

---

## Dataset

| Dataset     | Records |
| ----------- | ------- |
| Restaurants | 105     |
| Reviews     | 10,000  |

The data contains restaurant information, cuisine labels, ratings, customer reviews, and additional metadata.

---

## Tech Stack

**Languages**

* Python

**Libraries**

* Pandas
* NumPy
* Scikit-learn
* SpaCy
* NLTK
* Gensim
* BERTopic
* Transformers
* TextBlob
* VADER

**Machine Learning & NLP**

* TF-IDF
* Bag of Words
* Naive Bayes
* Logistic Regression
* Decision Trees
* Gradient Boosting
* BERTopic
* RoBERTa
* FoodBaseBERT

---

## Project Pipeline

```text
Raw Reviews
     │
     ▼
Text Cleaning & Preprocessing
     │
     ▼
Feature Engineering
     │
     ├── Cuisine Classification
     ├── Sentiment Analysis
     ├── Co-occurrence Analysis
     └── Topic Modelling
     │
     ▼
Insights & Evaluation
```

---

## Key Results

### Cuisine Classification

Best model:

* Naive Bayes + Classifier Chain

Performance:

* F1 Score: 61%
* Recall: 64%
* Precision: 59%

### Rating Prediction

Best regression model:

* Gradient Boosting Regressor

Performance:

* R² = 0.61
* MSE = 0.054

### Topic Modelling

* 75 topics discovered using BERTopic
* Topics grouped around food, service, ambiance, customer satisfaction, and ordering behavior

---

## Repository Structure

```text
├── data_hyderabad/
├── GridSearches/
│   ├── Decision_Tress.ipynb/
│   ├── Logistics_Regression.ipynb/
│   └── Naive_Bayes.ipynb/
├── Notebooks/
│   ├── MultiLabel_Classification.ipynb/
│   ├── Sentiment_Analysis.ipynb/
│   ├── Targets_of_Opportunity.ipynb/
│   └── project_utils.py/
├── figures/
├── Report_Group4/
└── README.md
```

---

## Authors

* Laura Matias
* Marta Aliende
* Marta Almendra
* Matilde Casimiro
* Teresa Simão

NOVA Information Management School (NOVA IMS)
