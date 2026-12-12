# 04 — LSTM vs. Transformer for Time-Series Forecasting (ETTh1)

## Overview
This experiment studies multi-step time-series forecasting on the **ETTh1** dataset using sliding windows across combinations of **lookback** and **horizon** lengths, comparing **LSTM** and **Transformer** models (including positional encoding).

## Key Components
- **Sliding-Window Grid:** Evaluating multiple `lookback` and `horizon` settings on ETTh1.
- **Model & Parameter Trade-offs:** Comparing forecasting accuracy, parameter counts, and sequence modeling behavior between LSTM and Transformer architectures.

## Files
- `notebook.ipynb` — Google Colab implementation of sliding-window datasets, LSTM, and Transformer models.

## Notes on Compute & Execution
Experiments were executed on Google Colab; any window combinations, epoch counts, or checkpointing steps used due to runtime/GPU constraints are documented inside the notebook and report.
