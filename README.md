# NLP Basics: IMDB Movie Review Sentiment Classification

## Project Overview

This project demonstrates the fundamentals of **Natural Language Processing (NLP)** by building a sentiment analysis model using the **IMDB Movie Reviews Dataset**.

The objective is to classify movie reviews as **Positive** or **Negative** by applying text preprocessing techniques such as tokenization and stemming, converting text into numerical features using **TF-IDF (Term Frequency–Inverse Document Frequency)**, and training a **Multinomial Naive Bayes** classifier.

This project provides a practical introduction to text classification and machine learning for NLP applications.

---

## Dataset Information

### Dataset Name

IMDB Movie Reviews Dataset

### Dataset Source

Kaggle – IMDB Dataset of 50K Movie Reviews

### Dataset Size

* Total Reviews: **50,000**
* Target Classes: **2**
* Classification Type: **Binary Classification**

### Features

* **Review** – Movie review text
* **Sentiment** – Positive or Negative

---

## Technologies Used

* Python
* Pandas
* NumPy
* NLTK
* Scikit-Learn
* Google Colab

---

## Project Workflow

### 1. Data Loading

The IMDB Movie Reviews dataset was loaded using Pandas.

### 2. Dataset Exploration

Performed exploratory analysis by:

* Viewing dataset dimensions
* Checking data types
* Understanding sentiment distribution

### 3. Text Preprocessing

The review text was cleaned through several preprocessing steps:

* Removed special characters
* Converted text to lowercase
* Tokenized sentences into words
* Removed English stopwords
* Applied Porter Stemming

The processed text was stored in a new column for feature extraction.

### 4. Tokenization

Tokenization was used to split review sentences into individual words (tokens), making the text suitable for Natural Language Processing tasks.

### 5. Stemming

Applied **Porter Stemmer** to reduce words to their root form.

Examples:

* Running → Run
* Playing → Play
* Loved → Love

This reduces vocabulary size and improves model efficiency.

### 6. TF-IDF Vectorization

The processed text was converted into numerical vectors using **TF-IDF Vectorizer**.

TF-IDF assigns higher importance to meaningful words while reducing the influence of commonly occurring words.

### 7. Train-Test Split

The dataset was divided into:

* Training Data (80%)
* Testing Data (20%)

### 8. Model Training

A **Multinomial Naive Bayes** classifier was trained using the TF-IDF feature vectors.

### 9. Model Evaluation

The model was evaluated using:

* Accuracy Score
* Classification Report
* Confusion Matrix

---

## Deliverables

* NLP Text Classification Model
* Processed Review Dataset
* TF-IDF Feature Representation
* Model Accuracy
* Classification Report
* Confusion Matrix

---

## Results

### Text Processing

Successfully performed:

* Tokenization
* Stopword Removal
* Stemming
* TF-IDF Feature Extraction

### Classification

The Multinomial Naive Bayes classifier successfully classified movie reviews into positive and negative sentiment categories.

### Evaluation

The trained model was evaluated using multiple performance metrics to assess classification quality.

---

## NLP Techniques Used

* Text Cleaning
* Tokenization
* Stopword Removal
* Porter Stemming
* TF-IDF Vectorization
* Sentiment Classification

---

## Key Concepts Learned

* Natural Language Processing (NLP)
* Sentiment Analysis
* Tokenization
* Stemming
* TF-IDF
* Feature Extraction
* Text Classification
* Naive Bayes Classification

---

## Interview Questions

### What is Natural Language Processing (NLP)?

Natural Language Processing (NLP) is a field of Artificial Intelligence that enables computers to understand, process, and analyze human language.

### What is Tokenization?

Tokenization is the process of breaking text into smaller units called tokens, usually words or sentences.

### What is Stemming?

Stemming reduces words to their root form by removing prefixes or suffixes.

Example:

* Playing → Play
* Running → Run

### What is TF-IDF?

TF-IDF (Term Frequency–Inverse Document Frequency) converts text into numerical vectors by measuring the importance of words within a document relative to the entire dataset.

### Stemming vs Lemmatization

**Stemming**

* Faster
* Removes prefixes/suffixes
* May produce non-dictionary words

**Lemmatization**

* More accurate
* Produces valid dictionary words
* Uses vocabulary and grammar rules

### Why is Naive Bayes suitable for Text Classification?

Naive Bayes is simple, computationally efficient, and performs well on high-dimensional sparse data such as TF-IDF vectors commonly used in text classification tasks.

---

## Conclusion

Natural Language Processing techniques were successfully applied to the IMDB Movie Reviews dataset.

The text was preprocessed through tokenization, stopword removal, and stemming before being transformed into TF-IDF feature vectors.

A Multinomial Naive Bayes classifier was trained to classify movie reviews into positive and negative sentiments.

This project demonstrates the complete workflow of text preprocessing, feature extraction, and sentiment classification using machine learning.

---

## Repository Structure

Task15-NLP-IMDB-Text-Classification/

├── Task15_NLP_Text_Classification.ipynb

├── IMDB Dataset.csv

├── README.md

---

## Author

**Ankit Yadav**

MCA Student
