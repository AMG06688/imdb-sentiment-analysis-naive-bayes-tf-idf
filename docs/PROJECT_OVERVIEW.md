# Project Overview

## Objective

This project classifies IMDb movie reviews as positive or negative using classic natural language processing and machine learning techniques.

The goal is to demonstrate a complete text-classification workflow in a Jupyter notebook:

- dataset download and loading
- exploratory data analysis
- text preprocessing
- TF-IDF feature extraction
- Naive Bayes model training
- model evaluation
- custom review prediction

## Dataset

The notebook uses the Stanford IMDb Large Movie Review Dataset. It contains balanced positive and negative movie reviews split into training and test sets.

In the saved notebook output:

- training reviews: 25,000
- test reviews: 25,000
- positive training reviews: 12,500
- negative training reviews: 12,500

The dataset is downloaded automatically into an `aclImdb/` directory if that folder is not already present.

## Pipeline

### 1. Text Loading

Reviews are loaded from the dataset's `pos` and `neg` folders. HTML markup is removed with BeautifulSoup, and labels are assigned as:

- `1` for positive reviews
- `0` for negative reviews

### 2. Preprocessing

The notebook applies these cleaning steps:

- convert text to lowercase
- remove punctuation and numeric characters
- tokenize on whitespace
- remove English stopwords
- remove very short tokens
- stem tokens with NLTK's PorterStemmer

### 3. Feature Extraction

TF-IDF converts cleaned text into sparse numeric vectors. The notebook tests:

- unigrams only
- unigrams plus bigrams

The saved workflow caps TF-IDF features at 1,000 terms for speed and simplicity.

### 4. Modeling

The notebook compares:

- Multinomial Naive Bayes
- Complement Naive Bayes
- Complement Naive Bayes with unigram and bigram features
- an experimental genetic algorithm feature-selection variant

### 5. Evaluation

Evaluation includes:

- cross-validation on the training set
- test accuracy
- classification reports
- confusion matrices
- top feature visualizations
- model comparison chart

## Current Findings

The saved notebook results show that the standard Naive Bayes models perform around 83 percent accuracy on the test set. The genetic algorithm feature-selection experiment reduces feature count but does not improve accuracy in the recorded run.

## Generated Artifacts

When run end to end, the notebook can generate:

- `aclImdb/` - downloaded dataset directory
- `best_model.pkl` - saved classifier
- `tfidf_vectorizer.pkl` - saved TF-IDF vectorizer

These are ignored by Git because they are generated or external artifacts.
