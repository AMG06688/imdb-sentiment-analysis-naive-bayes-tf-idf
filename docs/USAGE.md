# Usage Guide

## Prerequisites

- Python 3.11 or compatible Python 3 version
- Jupyter Notebook or JupyterLab
- Internet access for the first dataset download

## Environment Setup

From the project root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

If you prefer Conda:

```bash
conda create -n imdb-sentiment python=3.11
conda activate imdb-sentiment
pip install -r requirements.txt
```

## Running The Notebook

Start Jupyter:

```bash
jupyter notebook "Naive Bayes TF-IDF.ipynb"
```

Then run the notebook cells from top to bottom.

On first run, the notebook downloads the IMDb dataset archive and extracts it into `aclImdb/`.

## Expected Runtime Notes

- The dataset download is about 80 MB.
- TF-IDF and Naive Bayes training should run quickly on most laptops.
- The genetic algorithm section can take longer and converts sparse features into dense arrays, so it may use noticeably more memory.

## Saved Model Files

The notebook saves:

- `best_model.pkl`
- `tfidf_vectorizer.pkl`

These files are generated outputs and are ignored by Git by default. Regenerate them by running the notebook.

## Making Custom Predictions

At the end of the notebook, update the `my_reviews` list with your own review text:

```python
my_reviews = [
    "This movie was absolutely fantastic!",
    "The plot was boring and predictable."
]
```

Then run the prediction cell to print sentiment labels and confidence scores.

## Preparing For GitHub

Before pushing, check the status:

```bash
git status
```

If this folder has not been initialized as a Git repository yet:

```bash
git init
git add README.md requirements.txt .gitignore docs/ "Naive Bayes TF-IDF.ipynb"
git commit -m "Add IMDb sentiment analysis project docs"
```

Then add your remote and push:

```bash
git remote add origin <your-repository-url>
git branch -M main
git push -u origin main
```
