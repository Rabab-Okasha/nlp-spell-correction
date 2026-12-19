# Context-Aware Spell Checker Using NLP

## Overview

This project implements an intelligent spell correction system using Natural Language Processing (NLP) techniques.

The system identifies misspelled words and suggests the most suitable corrections by considering spelling similarity, word frequency, and surrounding context.

Unlike basic spell checkers that rely only on edit distance, this system uses both unigram and bigram language statistics to improve correction accuracy.

## Features

- **Text preprocessing:** Cleans and tokenizes text, removes stop words, and builds a vocabulary.
- **Unigram and bigram frequency analysis:** Uses word frequencies and consecutive word pairs to understand language patterns.
- **Damerau-Levenshtein distance:** Detects spelling differences caused by insertion, deletion, replacement, and adjacent character swapping.
- **Delete-based candidate generation:** Efficiently retrieves possible correction candidates.
- **Context-aware ranking:** Ranks candidates using word frequency, edit distance, and surrounding word context.
- **Parameter tuning:** Experiments with different weights to improve correction accuracy.
- **Evaluation and failure analysis:** Measures performance and analyzes common correction errors.

## Methodology

The project follows these main steps:

1. Load and preprocess the text dataset.
2. Split the data into training and testing sets.
3. Build a vocabulary using word frequencies.
4. Generate artificial spelling errors:
   - Deletion
   - Insertion
   - Replacement
   - Character swapping
5. Generate candidate corrections using a delete-based index.
6. Calculate Damerau-Levenshtein edit distance.
7. Rank candidate words using:
   - Word frequency
   - Edit distance penalty
   - Bigram context probability
8. Tune model parameters and evaluate the final system.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Dataset

The project uses an articles dataset containing article IDs, titles, and abstracts.

The abstracts are used to build the vocabulary and language statistics.

**Note:** The original dataset (`Articles.csv`) should be placed in the appropriate location before running the notebook.

## Results

The final evaluation produced the following results:

| Evaluation Metric | Accuracy |
|---|---:|
| Overall accuracy | 88.77% |
| Accuracy excluding real-word errors | 89.74% |
| In-vocabulary accuracy | 95.36% |

### Accuracy by Error Type

| Error Type | Accuracy |
|---|---:|
| Deletion | 85.33% |
| Insertion | 92.62% |
| Replacement | 90.22% |
| Character swapping | 90.54% |

The results show that insertion errors were the easiest to correct, while deletion errors were the most challenging.

## Example

**Input:**

```text
We study the dynamcs of complex netwrks.
```

**Corrected Output:**

```text
We study the dynamics of complex networks.
```


## Contributers

- [Malak Hassan](https://github.com/Malakhassan8)
