# 02 — Adversarial Attacks (FGSM) & Adversarial Training

## Overview
This experiment studies adversarial vulnerability and robustness on **CIFAR-10** using **ResNet34**, focusing on the **Fast Gradient Sign Method (FGSM)** and **Adversarial Training**.

## Key Components
- **FGSM Attack & Minimum Perturbation ($\epsilon$):** Generating adversarial examples along the gradient sign of the loss and finding the smallest $\epsilon$ values that flip model predictions.
- **Class Vulnerability Analysis:** Inspecting which CIFAR-10 classes are more or less susceptible to adversarial perturbations.
- **Adversarial Training:** Training with adversarial examples to evaluate the trade-off between clean test accuracy and adversarial robustness.

## Files
- `notebook.ipynb` — Google Colab implementation of FGSM attacks, perturbation sweeps, and adversarial training.

## Notes on Compute & Execution
Experiments were executed on Google Colab; any training limits, sample subsets, or checkpointing steps used due to runtime/GPU constraints are documented inside the notebook and report.
