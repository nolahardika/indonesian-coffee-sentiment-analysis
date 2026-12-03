# Indonesian Coffee Review Sentiment Analysis

## Overview

This project evaluates the performance of an Indonesian sentiment analysis model on specialty coffee reviews.

## Model

- w11wo/indonesian-roberta-base-sentiment-classifier
- Hugging Face Transformers

## Results

- Accuracy: 45%
- The model failed to classify neutral reviews.
- Several specialty coffee terms were misclassified.

## Technologies

- Python
- Hugging Face
- Scikit-learn
- Pandas
- Matplotlib

## Results

Classification Report

| Metric | Score |
|---------|---------|
| Accuracy | 45% |
| Macro F1 | 0.37 |
| Weighted F1 | 0.35 |

### Key Findings

- The model failed to identify neutral reviews.
- Neutral sentiment recall was 0%.
- Specialty coffee terminology such as aftertaste, body, and clean cup often led to incorrect predictions.
- Positive reviews achieved the highest recall (86%).

- ## Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

## Error Analysis

Examples of incorrectly classified reviews:

| Review | True Label | Predicted Label |
|----------|----------|----------|
| Aftertaste cukup panjang | Positive | Negative |
| Clean cup yang luar biasa | Positive | Negative |
| Saya tidak tidak suka kopinya | Positive | Negative |

The results suggest that the model struggles with specialty coffee terminology and complex negation structures.
