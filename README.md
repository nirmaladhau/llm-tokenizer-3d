# LLM Tokenizer & 3D Semantic Embedding Space Visualizer

> **Interactive Subword Tokenizer (BPE), Upcoming Continuation Token Probability Predictor, and 3D WebGL Vector Manifold Projection.**  
> **Author:** [Nirmal Adhau](https://github.com/nirmaladhau) (B.Tech CSE - AI/ML)

---

## 🌟 Overview

This project provides an interactive geometric tool for understanding how modern Large Language Models (LLMs) represent language under the hood:
1. **Subword Tokenization (BPE):** Decomposes text into byte-pair encoded tokens, token IDs, and vocabulary offsets.
2. **Upcoming Token Prediction:** Computes vocabulary logit distributions and ranks the most probable continuation tokens with confidence scores.
3. **3D Vector Manifold:** Projects high-dimensional embedding representations (768-D) into an interactive 3D Cartesian space $(X, Y, Z)$ using Principal Component Analysis (PCA) and Three.js / WebGL.

---

## 🛠️ Tech Stack

- **Frontend & Rendering:** JavaScript (ES6+), Three.js (r128), WebGL, HTML5 Canvas
- **Mathematical Processing:** Principal Component Analysis (PCA), Log-Softmax, Euclidean Vector Distance
- **Styling:** CSS3 Glassmorphism, CSS Grid, Responsive Design

---

## 🚀 Live Demo

- **Interactive 3D Demo:** [https://nirmaladhau.github.io/llm-tokenizer-3d/](https://nirmaladhau.github.io/llm-tokenizer-3d/)
