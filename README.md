
# Animal-Acoustic-DualBranch-Dataset
This repository contains the open-source code, annotation file, and pre-trained model weights for the IEEE paper on animal vocalization recognition.

## 📂 Contents
- `some_animals.tsv`: Sample statistics and emotion annotations (source data for Table II)
- `*.ipynb`: Train/test split code and training script for the dual-branch CNN-Transformer model
- `*.pth`: Trained checkpoints for CNN and Transformer branches

## 🔊 Raw Audio Dataset
The full raw audio dataset is archived on Zenodo:
- DOI: `10.5281/zenodo.20571464`
- URL: https://zenodo.org/records/20571465

## 📊 Data Split Rule
- 20% fixed independent held-out test set for final evaluation
- Remaining 80% training set for 10-fold stratified cross-validation to optimize α_sp/α_emo fusion weights
