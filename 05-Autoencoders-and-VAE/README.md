# 05 — Autoencoders & Variational Autoencoders (VAE)

## Overview
This experiment explores dimensionality reduction and generative latent representations using **SVD**, **Linear Autoencoders**, **Non-linear Autoencoders**, and **Variational Autoencoders (VAE)** across **CIFAR-10** and **Fashion-MNIST**.

## Key Components
- **Dimensionality Reduction & t-SNE (CIFAR-10):** Comparing SVD, linear autoencoders, and non-linear autoencoders, and visualizing latent representations with t-SNE.
- **VAE Capacity & Comparison to Autoencoders (Fashion-MNIST):** Exploring Base, Deeper, and Wider VAE configurations and comparing VAE against deterministic autoencoders on reconstruction, sample generation, and latent space smoothness.

## Files
- `notebook.ipynb` — Google Colab implementation of autoencoders, VAE variants, t-SNE visualizations, and generative sampling.

## Notes on Compute & Execution
Experiments were run on Google Colab; any training limits, batch sizes, or checkpointing steps used due to runtime/GPU constraints are documented inside the notebook and report.
