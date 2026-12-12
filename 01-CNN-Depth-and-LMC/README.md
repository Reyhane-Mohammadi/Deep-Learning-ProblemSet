# 01 — CNN Depth Trade-off & Linear Mode Connectivity (LMC)

## Overview
This experiment investigates the trade-off between network depth, width, parameter count, and classification performance across **ResNet18**, **ResNet34**, and **ResNet50** on **CIFAR-10** and **CIFAR-100**, along with **Linear Mode Connectivity (LMC)** between independently trained models initialized with different random seeds.

## Key Components
- **Architecture & Depth Comparison:** Evaluating ResNet18, ResNet34, and ResNet50 on CIFAR-10 and CIFAR-100 (training accuracy, validation/test accuracy, and parameter/compute trade-offs).
- **Linear Mode Connectivity (LMC):** Interpolating weights linearly along $\theta(\alpha) = (1 - \alpha)\theta_A + \alpha\theta_B$ between two models trained with different seeds and inspecting loss barriers across $\alpha \in [0, 1]$.

## Files
- `notebook.ipynb` — Google Colab implementation, training/evaluation loops, and LMC experiments.

## Notes on Compute & Execution
Experiments were run on Google Colab; any training limits, batch sizes, or checkpointing steps used due to runtime/GPU constraints are documented directly inside the notebook and report.
