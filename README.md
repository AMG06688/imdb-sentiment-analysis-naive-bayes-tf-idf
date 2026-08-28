# Sentiment Analysis on IMDb Reviews

This project is a notebook-based machine learning workflow for binary sentiment analysis on the Stanford IMDb Large Movie Review Dataset. It uses TF-IDF text features with Naive Bayes classifiers, compares baseline model variants, and includes an optional genetic algorithm experiment for feature selection.

## Project Contents

- `Naive Bayes TF-IDF.ipynb` - end-to-end notebook for data loading, exploration, preprocessing, modeling, evaluation, model saving, and custom predictions.
- `docs/PROJECT_OVERVIEW.md` - concise explanation of the pipeline and model choices.
- `docs/USAGE.md` - setup and run instructions.
- `docs/MODEL_CARD.md` - model behavior, metrics, limitations, and intended use.
- `requirements.txt` - Python dependencies used by the notebook.

## What The Notebook Does

1. Downloads the IMDb dataset if it is not already present.
2. Loads positive and negative train/test review files.
3. Cleans text by lowercasing, removing punctuation and digits, removing stopwords, and stemming words.
4. Converts cleaned reviews into TF-IDF vectors.
5. Trains Multinomial Naive Bayes and Complement Naive Bayes classifiers.
6. Evaluates accuracy, classification reports, confusion matrices, and informative features.
7. Tests unigram and bigram TF-IDF features.
8. Runs an optional genetic algorithm feature-selection experiment.
9. Saves the best notebook model artifacts as `best_model.pkl` and `tfidf_vectorizer.pkl`.
10. Predicts sentiment for custom review examples.

## Reported Notebook Results

The saved notebook outputs report these test-set accuracies:

| Model | Accuracy |
| --- | ---: |
| Multinomial Naive Bayes, unigrams | 0.8318 |
| Complement Naive Bayes, unigrams | 0.8318 |
| Complement Naive Bayes, unigrams and bigrams | 0.8313 |
| GA optimized Complement Naive Bayes | 0.8041 |

The genetic algorithm run is experimental and did not improve performance in the saved notebook output.

## Quick Start

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook "Naive Bayes TF-IDF.ipynb"
```

Run the cells from top to bottom. The notebook downloads the IMDb dataset from Stanford on the first run.

## Repository Notes

The `.gitignore` excludes generated data, model artifacts, notebook checkpoints, virtual environments, and local cache files. This keeps the pushed repository small and reproducible.

Generated files that should usually stay out of Git:

- `aclImdb/`
- `*.pkl`
- `.venv/`
- `.ipynb_checkpoints/`

## Dataset

The workflow uses the IMDb Large Movie Review Dataset downloaded from:

<https://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz>

Please review the dataset provider's terms before redistributing dataset files.
