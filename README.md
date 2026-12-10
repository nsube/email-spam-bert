# SMS Spam Classification Using BERT and Naive Bayes

A comparison of fine-tuned BERT with two Naive Bayes baselines for SMS spam classification.

Authors: Nischal Subedi (first author), Kalam Uddin, Abhigya Malla, Ronik Karki. Supervised by Prof. Md Moinuddin Bhuiyan, University of New Haven.

Preprint: [10.5281/zenodo.25063470](https://doi.org/10.5281/zenodo.25063470)

## Method

- Dataset: SMS Spam Collection, 5,572 messages. We removed 415 exact duplicates before splitting, leaving 5,157 unique messages.
- One stratified 80/20 train/test split (seed 42), shared by all three models. The test set has 1,032 messages, including 128 spam.
- Multinomial and Gaussian Naive Bayes use TF-IDF features (3,000 terms) fit on the training split only.
- BERT is `bert-base-uncased`, fine-tuned on the full training split for 3 epochs (learning rate 2e-5, batch size 16, maximum sequence length 128).

## Results (held-out test set)

| Model | Accuracy | ROC-AUC | Spam precision | Spam recall | Spam F1 | False positives | Missed spam |
|---|---:|---:|---:|---:|---:|---:|---:|
| Multinomial Naive Bayes | 97.48% | 0.980 | 1.000 | 0.797 | 0.887 | 0 | 26 |
| Gaussian Naive Bayes | 85.85% | 0.856 | 0.462 | 0.852 | 0.599 | 127 | 19 |
| BERT | 98.84% | 0.996 | 0.975 | 0.930 | 0.952 | 3 | 9 |

Multinomial Naive Bayes made no false positives but missed 26 of 128 spam messages. BERT missed 9 spam messages and flagged 3 legitimate messages.

We also tested leetspeak obfuscation of every spam message in the test set. Multinomial Naive Bayes spam recall fell from 79.7% to 52.3%. BERT spam recall was 100% on the obfuscated messages. This is one simple evasion test, not proof that BERT is robust to evasion in general.

## Files

- `SMS_Spam_BERT_NaiveBayes_clean.ipynb` — the executed notebook behind the preprint.
- `SMS_Spam_Classification_Using_BERT_and_Naive_Bayes.pdf` — the preprint.

## Limitations

The results come from one train/test split on one English SMS dataset. The Naive Bayes baselines and TF-IDF vocabulary were not tuned, and BERT was fine-tuned with one standard set of hyperparameters.
