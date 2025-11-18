# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is an SMS spam classification project using machine learning. The classifier uses a Multinomial Naive Bayes model to distinguish spam from legitimate (ham) messages.

## Data

- Dataset: SMS Spam Collection located in `SpamClassifier/smsspamcollection/SMSSpamCollection`
- Format: Tab-separated file with two columns: label (ham/spam) and message text
- The dataset is read and processed directly in the main script

## Architecture

The spam classifier follows a standard NLP pipeline:

1. **Data Loading**: Reads SMS messages from tab-separated file with pandas
2. **Text Preprocessing**:
   - Removes non-alphabetic characters using regex
   - Converts to lowercase
   - Tokenizes into words
   - Removes English stopwords
   - Applies Porter stemming to reduce words to their root form
3. **Feature Extraction**: Uses CountVectorizer with max 2500 features to create bag-of-words representation
4. **Label Encoding**: Converts ham/spam labels to binary (0/1) using one-hot encoding
5. **Model Training**: Multinomial Naive Bayes classifier trained on 80% of data
6. **Evaluation**: Model predictions generated on 20% test split

## Running the Code

```bash
python SpamClassifier/Spamclassifier.py
```

Note: The script will automatically download NLTK stopwords on first run.

## Dependencies

The code requires:
- pandas
- scikit-learn
- nltk

Install with: `pip install pandas scikit-learn nltk`

## Current Limitations

- No model evaluation metrics are currently printed (accuracy, precision, recall, F1-score)
- No model persistence (saving/loading trained model)
- No command-line interface for making predictions on new messages
- Hardcoded file paths relative to script location
