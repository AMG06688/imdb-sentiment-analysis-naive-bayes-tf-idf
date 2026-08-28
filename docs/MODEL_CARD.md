# Model Card

## Model Summary

This project trains Naive Bayes classifiers for binary sentiment analysis on IMDb movie reviews. The primary workflow uses TF-IDF features and compares Multinomial Naive Bayes with Complement Naive Bayes.

## Intended Use

This notebook is intended for:

- learning text preprocessing and TF-IDF feature extraction
- demonstrating baseline sentiment classification
- comparing simple Naive Bayes variants
- experimenting with feature selection

It is not intended for production moderation, high-stakes decision-making, or sentiment analysis outside movie-review-style English text without further validation.

## Training Data

The notebook uses the Stanford IMDb Large Movie Review Dataset, which contains balanced positive and negative movie reviews.

Saved notebook output reports:

- 25,000 training reviews
- 25,000 test reviews
- balanced positive and negative labels

## Features

Input reviews are preprocessed with:

- lowercasing
- punctuation and digit removal
- stopword removal
- Porter stemming

The cleaned text is transformed using TF-IDF with a maximum of 1,000 features in the saved notebook configuration.

## Reported Metrics

Saved notebook outputs report:

| Model | Test Accuracy |
| --- | ---: |
| Multinomial Naive Bayes, unigrams | 0.8318 |
| Complement Naive Bayes, unigrams | 0.8318 |
| Complement Naive Bayes, unigrams and bigrams | 0.8313 |
| GA optimized Complement Naive Bayes | 0.8041 |

## Limitations

- The model is trained on movie reviews and may not generalize to product reviews, social media text, news comments, or other domains.
- Preprocessing removes punctuation, numbers, and stopwords, which can discard useful sentiment signals.
- Stemming can reduce readability and occasionally merge words in undesirable ways.
- Naive Bayes assumes feature independence, which is a simplification for natural language.
- The model only predicts positive or negative sentiment and does not handle neutral or mixed sentiment explicitly.

## Ethical Considerations

Sentiment predictions are approximate and can be wrong, especially for sarcasm, cultural references, ambiguous language, and reviews with mixed opinions. Use results as exploratory signals rather than definitive judgments.

## Reproducibility

To reproduce the saved workflow:

1. Install dependencies from `requirements.txt`.
2. Run `Naive Bayes TF-IDF.ipynb` from top to bottom.
3. Allow the notebook to download the IMDb dataset if needed.
4. Compare generated metrics against the reported notebook outputs.
