# 06 — DCGAN, Mode Collapse Mitigation & WGAN-GP

## Overview
This experiment investigates generative adversarial training on **CIFAR-10** using **DCGAN**, evaluating sample quality and diversity (including **FID**), analyzing **mode collapse** and mitigation strategies (**Minibatch Discrimination** and **Feature Matching**), and exploring **WGAN-GP**.

## Key Components
- **DCGAN & Sample Evaluation:** Training DCGAN on CIFAR-10 and evaluating generated images using FID and diversity metrics.
- **Mode Collapse & Stabilizations:** Analyzing mode collapse behavior and testing Minibatch Discrimination and Feature Matching.
- **WGAN-GP:** Exploring Wasserstein GAN with Gradient Penalty for training stability.

## Files
- `notebook.ipynb` — Google Colab implementation of DCGAN, evaluation metrics, mode collapse experiments, and WGAN-GP.

## Notes on Compute & Execution
Experiments were run on Google Colab; any training limits, iteration counts, or checkpointing steps used due to runtime/GPU constraints are documented inside the notebook and report.
