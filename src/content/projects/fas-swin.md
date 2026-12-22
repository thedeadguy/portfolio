---
title: "Face Anti-Spoofing System (Swin Transformer + Fourier Loss)"
date: "May 2026"
summary: "Real-time face anti-spoofing system pairing a Swin-Tiny Transformer backbone with a custom Fourier-domain auxiliary loss, evaluated on LCC_FASD with ISO/IEC 30107-3 metrics."
repoUrl: "https://github.com/thedeadguy/fas_swin"
tags:
  - Python
  - PyTorch
  - timm
  - OpenCV
  - Swin Transformer
  - LCC_FASD
order: 1
metrics:
  - "Accuracy: 98.6%"
  - "F1: 97.1%"
  - "AUC: 0.9957"
  - "ACER: 2.70%"
  - "EER: 2.72%"
coverAlt: "Swin-Tiny Transformer face anti-spoofing pipeline with Fourier high-pass auxiliary loss"
---

## Overview

Face recognition pipelines are vulnerable to presentation attacks such as printed photos and screen replays. **fas_swin** pairs a hierarchical vision transformer (**Swin-Tiny**) with a custom **Fourier-domain auxiliary loss** (`FrequencyAwareLoss`) to improve discrimination between live (bona fide) and spoofed faces, then deploys the model in a real-time OpenCV webcam loop.

## Architecture & Loss Design

- **Backbone (`model.py`):** `swin_tiny_patch4_window7_224` loaded via `timm` with pretrained ImageNet weights and a 2-class classification head (`real` vs `spoof`).
- **Custom Loss (`FrequencyAwareLoss`):** Combines standard Cross-Entropy (`ce_weight=1.0`) with a frequency-domain auxiliary MSE term (`ft_weight=0.5`):
  1. Converts each input batch to grayscale float32 and computes the shifted 2D FFT (`torch.fft.fft2` + `torch.fft.fftshift`).
  2. Applies a circular high-pass filter mask (`radius=25`) on the log-magnitude spectrum to measure high-frequency energy per image.
  3. Batch-normalizes that energy to `[0, 1]` and minimizes MSE against the predicted spoof probability (`probs[:, 1]`).

## Training Configuration

- **Strategy (`train.py`):** Freezes the early backbone stages and fine-tunes only `layers.3` and `head`.
- **Optimization:** 4 epochs, `AdamW(lr=1e-4, weight_decay=1e-4)`, `CosineAnnealingLR(eta_min=1e-6)`, mixed precision (`autocast` + `GradScaler`), and gradient clipping (`max_norm=1.0`).
- **Data Pipeline (`dataset.py`):** `LCC_FASD` loaded via `ImageFolder` (`LCC_FASD_training`, `LCC_FASD_development`, `LCC_FASD_evaluation`) at `224×224`, batch size `32`, with `RandomHorizontalFlip` and `ColorJitter(brightness=0.2, contrast=0.2)`.

## Evaluation Results

Metrics reported in the repository README from `evaluate.py` (ROC sweep at the Equal Error Rate threshold on the validation split):

| Metric | Value |
| --- | --- |
| Accuracy | `98.6%` |
| F1 Score (macro) | `97.1%` |
| ROC-AUC | `0.9957` |
| Optimal Probability Threshold | `0.9617` |
| EER (Equal Error Rate) | `2.72%` |
| APCER (Attack Error Rate) | `2.67%` |
| BPCER (Bona Fide Error Rate) | `2.72%` |
| ACER (Average Error Rate) | `2.70%` |

## Real-Time Inference

`main.py` runs webcam capture with OpenCV, detects faces with `MTCNN` (`facenet-pytorch`, `keep_all=True`), expands each bounding box by `10%` padding, classifies each crop with Swin-Tiny using `OPTIMAL_THRESHOLD = 0.9617`, and renders `REAL` / `SPOOF` overlays with the spoof probability.

## Engineering Notes

A few small cleanup items identified during code review of the repository:

- `train.py` saves checkpoints to `best_model.pth` in the working directory, while `main.py` loads `checkpoints/best_model.pth`.
- `IMAGENET_MEAN` is written as `[0.485, 0.467, 0.406]` (standard ImageNet green channel mean is `0.456`). Both training and inference share the same value, so weights remain consistent.
- `evaluate.py` computes ISO/IEC 30107-3 metrics on `val_loader` (`LCC_FASD_development`); running the same script against `test_loader` (`LCC_FASD_evaluation`) would provide a strictly held-out final check.

## Source Code

Implementation and trained configuration live at [github.com/thedeadguy/fas_swin](https://github.com/thedeadguy/fas_swin).
