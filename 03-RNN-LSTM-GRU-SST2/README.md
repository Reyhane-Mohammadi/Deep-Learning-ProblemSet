# 03 — Vanilla RNN, LSTM & GRU for Sentiment Analysis (SST-2)

## Overview
This experiment compares **Vanilla RNN**, **LSTM**, and **GRU** architectures for sentiment classification on the **SST-2** dataset using pretrained **GloVe (50d)** word embeddings.

## Key Components
- **Fair Recurrent Comparison:** Evaluating Vanilla RNN, LSTM, and GRU under consistent training/embedding setups on SST-2.
- **Vanishing Gradients vs. Gating:** Analyzing how sequence length and gating mechanisms affect gradient flow and sentiment classification accuracy.

## Files
- `notebook.ipynb` — Google Colab implementation of data preprocessing, GloVe embeddings, and RNN/LSTM/GRU experiments.

## Notes on Compute & Execution
Experiments were run on Google Colab; any training limits, sequence lengths, or runtime adjustments are noted inside the notebook and report.
