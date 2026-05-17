# Part 3: NLP and Sequence Modeling Mini Project

## 📌 Project Overview

This project focuses on building a complete Natural Language Processing (NLP) pipeline and comparing traditional text vectorization techniques with sequence-based deep learning models.

The objective is to understand how raw text is converted into numerical representations and how sequence models like LSTM improve performance by capturing contextual relationships in text.

---

## 📂 Repository Structure
part-3-nlp-sequence-modeling/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── results/
├── model_evaluation.csv
└── sample_predictions.csv

---

## 📊 Dataset Description

The dataset consists of labeled text data used for classification.

### Key Features:
- Text input column containing raw messages/sentences
- Target label column representing classes/categories

---

## 🔍 Task 1: Dataset Understanding

- Loaded and explored dataset structure
- Identified number of records and classes
- Checked sample text entries
- Analyzed class distribution
- Computed average text length

---

## 🧹 Task 2: Text Preprocessing

Text data was cleaned using:

- Lowercasing
- Removal of special characters and symbols
- Tokenization
- Stopword removal (where required)
- Padding/truncation for sequence modeling

---

## 🔢 Task 3: Text Vectorization

Two approaches were used:

### TF-IDF (Traditional ML)
- Converts text into weighted numerical vectors
- Captures word importance across documents

### Tokenizer-based Sequences (Deep Learning)
- Converts words into integer sequences
- Used for LSTM input

### Why vectorization is required:
Machine learning models cannot process raw text directly. Text must be converted into numerical form so mathematical computations can be performed.

---

## 📈 Task 4: Baseline Model

A Logistic Regression model was trained using TF-IDF features.

### Details:
- Model: Logistic Regression
- Input: TF-IDF vectors
- Output: Class labels

### Evaluation:
- Accuracy
- Precision
- Recall
- F1-score

---

## 🧠 Task 5: Sequence Model (LSTM)

An LSTM-based deep learning model was built for sequence learning.

### Architecture:

- Input: Tokenized and padded sequences
- Embedding Layer: Converts words into dense vectors
- LSTM Layer: Captures sequential dependencies
- Dropout Layer: Prevents overfitting
- Dense Output Layer: Final classification

### Training Details:
- Loss Function: Binary Crossentropy
- Optimizer: Adam
- Metric: Accuracy
- Epochs: 5
- Batch Size: 32

### Insight:
LSTM improves performance by learning word order and contextual meaning.

---

## 📊 Results Comparison

| Model | Approach | Strength | Limitation |
|------|--------|----------|-------------|
| Logistic Regression | TF-IDF | Fast and simple | Ignores sequence/context |
| LSTM | Sequence-based | Captures context | Higher computation cost |

---

## 🔁 Task 6: Attention & Transformers

### RNN Limitations:
- Poor long-term memory
- Vanishing gradient problem

### LSTM Improvements:
- Uses gates to control memory flow
- Better at handling longer sequences

### Attention Mechanism:
- Focuses on important parts of input
- Improves sequence-to-sequence tasks

### Transformers:
- Use self-attention instead of recurrence
- Process all tokens in parallel
- Highly scalable and efficient
- Foundation of modern models like GPT and BERT

---

## 📦 Requirements

Install dependencies:
