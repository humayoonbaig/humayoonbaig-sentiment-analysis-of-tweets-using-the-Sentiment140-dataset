# Twitter sentiment analysis

Course: Hardware and Software for Big Data (Mod. A)
Professor: Giancarlo Sperli
Author: Hamayoon Baig
Student ID: D0300190

---

## What this is

Sentiment analysis on the Sentiment140 dataset, which has 1.6 million tweets labeled as positive or negative. I trained three classifiers, compared them, and wrote it all up. The code runs on Databricks with PySpark and scikit-learn.

---

## Files

| File | What it is |
|------|------------|
| `Hamayoon_Baig_Report_D0300190.docx` | The written report with methodology, results, and plots |
| `Humayoonbigdata_final.dbc` | Databricks notebook archive with all the code |
| `README.md` | This file |

---

## Dataset

Sentiment140, from Kaggle (`kazanova/sentiment140`).

1,600,000 tweets. Six columns: `target`, `id`, `date`, `flag`, `user`, `text`. Labels are `0` (negative) and `4` (positive), remapped to `0`/`1` during preprocessing. All tweets date from April 7 to June 25, 2009.

---

## How the pipeline works

The dataset gets downloaded with `kagglehub` and loaded into Pandas and PySpark DataFrames. Columns are renamed, the date column is parsed into a timestamp, and a null check confirms nothing is missing.

For training, I remapped the positive label to `1` and took a balanced subset of 40,000 tweets (20k per class). Text is lowercased, stopwords removed with NLTK, and words stemmed with Snowball Stemmer. TF-IDF vectorization produces the feature matrix. The split is 80/20, stratified.

Three models trained and compared:

| Model | Accuracy | Precision | Recall | F1 Score |
|-------|----------|-----------|--------|----------|
| Logistic Regression | 0.7551 | 0.7451 | 0.7755 | 0.7600 |
| SVM (linear kernel) | 0.7530 | 0.7460 | 0.7673 | 0.7565 |
| Random Forest (n=100) | 0.7351 | 0.7412 | 0.7225 | 0.7317 |

The notebook also has a class distribution bar chart, a confusion matrix for the logistic regression model, and a grouped bar chart comparing all three models on accuracy, precision, recall, and F1.

---

## Tools and libraries

Runs on Databricks with PySpark and Python 3.9.

- `pyspark` for distributed loading and date parsing
- `pandas` and `numpy` for data manipulation
- `scikit-learn` for the classifiers, TF-IDF, train/test splitting, and evaluation
- `nltk` for stopwords and stemming
- `matplotlib` and `seaborn` for plots
- `kagglehub` to download the dataset

---

## Running it

On Databricks: import `Humayoonbigdata_final.dbc`, attach a Python 3.9+ cluster, run all cells top to bottom.

Locally or in another Spark setup: the `.dbc` file is really just a ZIP containing a JSON-formatted Python notebook. Extract it, convert to `.py` or `.ipynb`, make sure you have Spark and the dependencies:

```bash
pip install kagglehub nltk scikit-learn matplotlib seaborn numpy pandas
```

---

## Results

All three models land between 73% and 76% accuracy on the test set. Logistic Regression edges out the other two with an F1 of 0.76. SVM is right behind. Random Forest trails a bit, mostly because its recall is lower (0.72 vs 0.77 for logistic regression). Tweets are short and noisy, and TF-IDF bag of words only captures so much, so these numbers seem reasonable for this approach.

---

## License

Academic coursework.
