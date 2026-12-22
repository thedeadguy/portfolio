---
title: "Neural Face"
date: "April 2024"
summary: "Desktop GUI and CLI application for face detection, recognition, and age/gender estimation built with PyQt5, RetinaFace/MTCNN, FaceNet, PyTorch, and OpenCV."
repoUrl: "https://github.com/thedeadguy/neural_face"
tags:
  - Python
  - PyTorch
  - OpenCV
  - PyQt5
  - RetinaFace
  - MTCNN
  - FaceNet
order: 2
metrics:
  - "Match threshold: 0.90 (L2)"
  - "Detector cutoff: 0.90 / 0.80"
  - "Age buckets: 8 classes"
coverImage: "/images/neural-face.png"
coverAlt: "Neural Face PyQt5 desktop GUI displaying recognized face bounding box and L2 distance score"
---

## Overview

**Neural Face** packages face detection, identity recognition, and age/gender estimation into both a command-line tool (`app.py`) and a **PyQt5** desktop application (`gui.py`). Users can register identities from local images, inspect static photos, or run live webcam and video streams.

## Pipeline & Modules

- **Detection (`detector.py`):** Supports switchable **RetinaFace** (`resnet50_2020-07-20`, `max_size=2048`, `confidence_threshold=0.80`) and **MTCNN** (`facenet-pytorch`, `image_size=224`, `thresholds=[0.4, 0.5, 0.5]`, `prob > 0.90`), plus a single-face MTCNN mode for enrollment.
- **Recognition (`recognizer.py`):** Extracts facial embeddings with **FaceNet** (`InceptionResnetV1`, pretrained on `vggface2`). Registered images under `saved/<name>/` are averaged into per-identity embeddings in `saved/data.pt`. Incoming faces are matched by Euclidean distance (`torch.dist`) against the database, labeling distances above `0.90` as `Unknown`.
- **Attribute Estimation (`attribute.py`):** Uses OpenCV DNN with pretrained Caffe models (`age_net.caffemodel` / `gender_net.caffemodel`, Levi & Hassner Adience architecture), `227×227` input blobs, and `20px` bounding-box padding to predict 8 age buckets (`(0-2)` through `(60-100)`) and binary gender. Switches to OpenCV CUDA backend automatically when available.
- **Interfaces (`app.py`, `gui.py`):**
  - CLI supports `--detect`, `--recognize`, `--attribute`, `--register`, `--save`, `--cpu`, and `--live -l detect|recognize|attribute`.
  - PyQt5 GUI organizes static Image and Video/Webcam controls into tabs, running video capture in a `QThread` worker (`VideoWorkerThread`).

## Technical Review & Lessons Learned

A subsequent codebase audit (`ANALYSIS.md` in the repository) documented several concrete bottlenecks and fixes worth highlighting:

- **Per-frame disk I/O:** `FaceRecognizer.recognize()` calls `torch.load('saved/data.pt')` on every frame during live video rather than caching embeddings in memory.
- **Vector search & normalization:** Identity matching iterates in Python with `torch.dist`, and averaged FaceNet embeddings are not L2 re-normalized before distance comparisons.
- **Color-space mismatch:** `app.py` passes PIL RGB frames into OpenCV's Caffe attribute model configured with `swapRB=False` (expecting BGR).
- **GUI threading & paths:** `VideoWorkerThread` runs detection, attributes, and recognition synchronously per frame, and `os.mkdir("saved/{name}")` assumes `saved/` already exists and the identity folder does not.
- **Modernization path:** Replace the separate PyTorch/Caffe stack with **InsightFace** (`SCRFD` + `ArcFace`) or **OpenCV Zoo** (`YuNet` + `SFace`), migrate `PyQt5` to `PySide6` with an async tracking queue, and adopt `pathlib` + `pyproject.toml` packaging.

## Source Code

Source code, setup instructions, and the full `ANALYSIS.md` review are available at [github.com/thedeadguy/neural_face](https://github.com/thedeadguy/neural_face).
