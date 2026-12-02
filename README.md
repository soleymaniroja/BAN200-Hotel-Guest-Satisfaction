# BAN200-Hotel-Guest-Satisfaction
Text mining and machine learning analysis of hotel guest reviews and satisfaction
# Understanding Hotel Guest Satisfaction Through Text Mining and Machine Learning

**Course:** BAN200 – Text Mining  
**Student:** Roja Soleymani  
**Institution:** Seneca Polytechnic  
**Date:** December 2026

## Project Overview

This project explores how text mining and machine learning can be used to analyze hotel guest reviews and predict customer satisfaction.

The analysis uses hotel reviews from the 515K Hotel Reviews Data in Europe dataset.

## Dataset

Source: https://www.kaggle.com/datasets/jiashenliu/515k-hotel-reviews-data-in-europe

A random sample of 50,000 reviews was used for the analysis.

## Methods and Technologies

- Python and Google Colab
- Pandas and NumPy
- Natural Language Processing (NLP)
- Text preprocessing and word frequency analysis
- VADER sentiment analysis
- Bag-of-Words text representation
- Multinomial Naive Bayes
- Logistic Regression
- Scikit-learn, Matplotlib and Seaborn

## Main Results

| Method | Accuracy |
|---|---:|
| VADER (excluding neutral reviews) | 84.6% |
| Naive Bayes | 84.72% |
| Logistic Regression | 86.96% |
| Majority-class baseline | 83.02% |

Logistic Regression achieved the highest overall accuracy, while Naive Bayes achieved higher recall for negative reviews.

## Project Files

- `BAN200_Hotel_Guest_Satisfaction_Project.ipynb` – Google Colab analysis notebook.

## How to Use

1. Download the notebook from this repository.
2. Open Google Colab.
3. Upload the notebook.
4. Download the dataset from the Kaggle source listed above.
5. Upload the dataset to Colab and follow the notebook instructions.

## Limitations

The analysis used a sample of 50,000 reviews rather than the complete dataset. Satisfaction was classified using a reviewer score threshold of 7. Model performance may differ with other datasets or satisfaction thresholds.
