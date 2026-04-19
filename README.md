# Keyword Baseline for Illegal Term Detection

## Overview

This project implements a baseline approach for detecting illegal or restricted terms in textual data. The solution is based on keyword matching using a predefined dictionary of terms and their variations.

The primary goal of this baseline is to provide a simple, interpretable reference point for evaluating more advanced approaches.

## Data
### Dictionary

The term dictionary is stored in:

```
../illegal_terms_dictionary_edit.csv
```
It contains:

* canonical forms of terms (`normal_form`)
* known variations and aliases
---
### Datasets

The datasets are stored in Parquet format:

```
../data/processed/train.parquet
../data/processed/val.parquet
../data/processed/test.parquet
```
---

### Detection Approaches

#### Naive Baseline

A simple substring-based approach:

```python
contains_illegal_term_naive(text, terms_set)
```

* Performs direct substring matching
* Fast and easy to implement
* Prone to false positives (e.g., partial matches inside longer words)
---

#### Smart Baseline

An improved approach using regular expressions:

```python
contains_illegal_term_smart(text, terms_set)
```
* Matches terms using word boundaries
* Reduces false positives compared to the naive approach
* May still miss obfuscated or morphologically altered terms
---

### Prediction Logic
A sample is classified as `illegal` if at least one prohibited term is detected in either:
* `question`, or
* `answer`
---

## Evaluation

Model performance is evaluated using standard classification metrics:

* Accuracy
* Precision
* Recall
* F1-score

Additionally:

* Classification report
* Confusion matrix

Both baseline methods (Naive and Smart) are evaluated and compared.

---

## Usage

### Requirements

```bash
pip install pandas scikit-learn pyarrow
```

### Running the Notebook

```bash
jupyter notebook
```

Ensure that all dataset and dictionary paths are correctly configured before execution.

---

## Limitations

* No contextual understanding of text
* Sensitive to:

  * spelling variations
  * slang
  * obfuscation techniques (e.g., altered characters)
* May produce:
  * false positives
  * false negatives
