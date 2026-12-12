# Deep Learning Problem Set — IASBS (Spring 1405)

This repository contains six structured deep learning experiments implemented in Google Colab, covering convolutional architectures, linear mode connectivity, adversarial robustness, recurrent networks, time-series forecasting with Transformers, autoencoders/VAEs, and generative adversarial networks.

## Repository Structure

1. **`01-CNN-Depth-and-LMC/`** — *CNN Depth Trade-off & Linear Mode Connectivity*
   - Evaluates **ResNet18**, **ResNet34**, and **ResNet50** across **CIFAR-10** and **CIFAR-100**, analyzing depth, parameter count, and accuracy trade-offs.
   - Studies **Linear Mode Connectivity (LMC)** between independently trained models initialized with different random seeds.

2. **`02-Adversarial-FGSM-and-Defense/`** — *Adversarial Attacks (FGSM) & Adversarial Training*
   - Applies **FGSM** perturbations on a **ResNet34** model trained on **CIFAR-10**, finding minimum $\epsilon$ values required to misclassify samples and analyzing class-level vulnerability.
   - Evaluates **Adversarial Training** and the trade-off between clean accuracy and adversarial robustness.

3. **`03-RNN-LSTM-GRU-SST2/`** — *Vanilla RNN, LSTM & GRU for Sentiment Analysis (SST-2)*
   - Compares **Vanilla RNN**, **LSTM**, and **GRU** models on **SST-2** using pretrained **GloVe (50d)** embeddings.
   - Examines vanishing gradient effects versus gating mechanisms across sequence lengths.

4. **`04-LSTM-vs-Transformer-ETTh1/`** — *LSTM vs. Transformer for Time-Series Forecasting (ETTh1)*
   - Performs multi-step forecasting on **ETTh1** with sliding windows across multiple `lookback` and `horizon` settings.
   - Compares **LSTM** and **Transformer** models in terms of accuracy, parameter count, and sequence modeling behavior.

5. **`05-Autoencoders-and-VAE/`** — *Autoencoders & Variational Autoencoders (VAE)*
   - Compares **SVD**, **Linear Autoencoders**, and **Non-linear Autoencoders** with **t-SNE** visualizations on **CIFAR-10**.
   - Explores Base, Deeper, and Wider **VAE** architectures on **Fashion-MNIST** and compares VAEs with deterministic autoencoders on reconstruction, generation, and latent space continuity.

6. **`06-DCGAN-ModeCollapse-WGAN/`** — *DCGAN, Mode Collapse Mitigation & WGAN-GP*
   - Trains **DCGAN** on **CIFAR-10** and evaluates sample quality and diversity using **FID** and diversity metrics.
   - Investigates **mode collapse** using **Minibatch Discrimination** and **Feature Matching**, along with **WGAN-GP**.

## Setup & Execution Notes
- Install dependencies listed in `requirements.txt`.
- Heavy artifacts such as model weights (`.pth`/`.pt`), raw datasets, and temporary checkpoints are excluded via `.gitignore`.
- All notebooks were executed in Google Colab; practical runtime, memory, or training budget adjustments are noted within the individual folders and report.
