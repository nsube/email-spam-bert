# Email Spam Classification Using BERT and Naive Bayes

A comparison of a fine-tuned BERT model with two Naive Bayes baselines on email spam classification.

Authors: Nischal Subedi (first author), Kalam Uddin, Abhigya Malla, Ronik Karki. Supervised by Prof. Md Moinuddin Bhuiyan, University of New Haven.

Status: unpublished manuscript (PDF in this repo). A revised version is being prepared as an arXiv preprint.

## Method

- Dataset: 5,172 emails from a public Kaggle spam dataset, label-encoded (spam = 1, non-spam = 0).
- Single 80/20 train–test split, the same split for all three models.
- Models: BERT-base-uncased fine-tuned for classification; Multinomial Naive Bayes; Gaussian Naive Bayes on hand-built features (character, word, and sentence counts).

## Results (held-out test set)

| Model | Accuracy | F1 |
|---|---|---|
| BERT | 99.0% | 97.14% |
| Multinomial Naive Bayes | 96.77% | — |
| Gaussian Naive Bayes | 88.79% | — |

BERT's AUC was 1.00 on this split. The dataset is small and the task is close to saturated at these numbers; the manuscript discusses a few of the ambiguous emails the best model still classified wrong.

## Files

- `Email_Spam_Classification_Using_BERT_and_Naive_Bayes.pdf` — the full manuscript.

## Before the preprint version

- Deduplicate the dataset and check for near-duplicate emails across the split.
- Replace the single split with cross-validation or repeated seeds and report intervals.
