# Project 3 — NLP Sentiment Analysis

A natural language processing pipeline that analyses the sentiment of text data using TextBlob.

---

## Overview

Customer reviews, feedback forms, and social media posts contain valuable sentiment signals. This tool processes raw text and classifies it as positive, negative, or neutral — useful for automating feedback analysis at scale.

---

## How It Works

1. **NLPCleaner** receives raw text input.
2. TextBlob computes a polarity score between `-1.0` (very negative) and `1.0` (very positive).
3. The score is mapped to a human-readable sentiment label.

---

## Files

| File | Purpose |
|------|---------|
| `main.py` | Entry point — initialises and runs the NLP cleaner |
| `nlp_cleaner.py` | Contains the `NLPCleaner` class using TextBlob |
| `requirements.txt` | Project dependencies |

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Usage

```bash
python main.py
```

---

## Dependencies

- `pandas`
- `textblob`

---

## Status

⚠️ Requires `textblob` to be installed before running.

```bash
pip install textblob
```
