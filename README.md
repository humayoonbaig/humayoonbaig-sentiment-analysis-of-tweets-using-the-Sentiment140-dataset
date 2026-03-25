<<<<<<< HEAD
# Twitter Sentiment Analysis Using Machine Learning

**Course:** Hardware and Software for Big Data (Mod. A)  
**Professor:** Giancarlo Sperli  
**Author:** Hamayoon Baig  
**Student ID:** D0300190

---

## Overview

This project performs sentiment analysis on tweets using the **Sentiment140** dataset (1.6 million tweets). The goal is to classify tweets as **positive** or **negative** based on their textual content, leveraging both traditional machine learning and big data tools (PySpark + Databricks).

---

## Repository Contents

| File | Description |
|------|-------------|
| `Hamayoon_Baig_Report_D0300190.docx` | Full written project report with methodology, results, and visualizations |
| `Humayoonbigdata_final.dbc` | Databricks notebook archive (`.dbc`) containing all executable code |
| `README.md` | This file |

---

## Dataset

**Sentiment140** — sourced via Kaggle (`kazanova/sentiment140`)

- **Size:** 1,600,000 tweets
- **Columns:** `target`, `id`, `date`, `flag`, `user`, `text`
- **Labels:** `0` = Negative, `4` = Positive (remapped to `0`/`1` in preprocessing)
- **Date Range:** April 7 – June 25, 2009

---

## Pipeline

### 1. Data Loading & Exploration
- Dataset downloaded via `kagglehub` and loaded into both **Pandas** and **PySpark** DataFrames.
- Columns renamed for clarity; date column converted to timestamp format.
- Basic EDA: shape, data types, null check (zero missing values), class distribution visualization.

### 2. Preprocessing
- Target labels remapped (`4 → 1`).
- A balanced subset of **40,000 tweets** (20k positive + 20k negative) used for ML training.
- Text lowercased.
- **Snowball Stemmer** applied; English stopwords removed via NLTK.
- Features extracted using **TF-IDF Vectorization** (`TfidfVectorizer` from scikit-learn).

### 3. Train/Test Split
- 80/20 split with stratification (`random_state=2`).

### 4. Models Trained & Evaluated

| Model | Accuracy | Precision | Recall | F1 Score |
|-------|----------|-----------|--------|----------|
| **Logistic Regression** | 0.7551 | 0.7451 | 0.7755 | 0.7600 |
| **SVM (Linear Kernel)** | 0.7530 | 0.7460 | 0.7673 | 0.7565 |
| **Random Forest** (n=100) | 0.7351 | 0.7412 | 0.7225 | 0.7317 |

### 5. Visualizations
- Sentiment distribution bar chart
- Confusion matrix (Logistic Regression)
- Model comparison bar chart (Accuracy, Precision, Recall, F1)

---

## Tech Stack

- **Platform:** Databricks (PySpark runtime, Python 3.9)
- **Languages:** Python
- **Key Libraries:**
  - `pyspark` — distributed data loading, date parsing, aggregation
  - `pandas`, `numpy` — data manipulation
  - `scikit-learn` — Logistic Regression, SVM, Random Forest, TF-IDF, train/test split, evaluation metrics
  - `nltk` — tokenization, stopword removal, stemming
  - `matplotlib`, `seaborn` — visualization
  - `kagglehub` — dataset download

---

## How to Run

### Option A — Databricks
1. Import `Humayoonbigdata_final.dbc` into a Databricks workspace.
2. Attach to a cluster with Python 3.9+ and the libraries listed above.
3. Run all cells sequentially.

### Option B — Local / Other Spark Environment
1. Extract the notebook from the `.dbc` archive (it is a ZIP containing a JSON-formatted Python notebook).
2. Convert to `.py` or `.ipynb` as needed.
3. Ensure a Spark session is available and all dependencies are installed:
   ```bash
   pip install kagglehub nltk scikit-learn matplotlib seaborn numpy pandas
   ```
4. Run the script.

---

## Results Summary

All three classifiers achieve roughly **73–76% accuracy** on the test set. Logistic Regression slightly outperforms the others overall, with the best balance of precision, recall, and F1 score. The project demonstrates the full end-to-end NLP pipeline: data acquisition, preprocessing, feature engineering (TF-IDF), model training, evaluation, and visualization.

---

## License

This project was completed for academic purposes as part of coursework at the university level.
=======
# sentiment-analysis-of-tweets-using-the-Sentiment140-dataset
>>>>>>> 7346cd45b1e9e04b05882dfb27dba74d363d591e
