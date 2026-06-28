# 🧠 Brain Tumor Analysis

![Python](https://img.shields.io/badge/Python-3.12-blue?style=flat-square&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=flat-square&logo=tensorflow)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red?style=flat-square&logo=pytorch)
![Kaggle](https://img.shields.io/badge/Platform-Kaggle-20BEFF?style=flat-square&logo=kaggle)
![Dataset](https://img.shields.io/badge/Dataset-BraTS%202020-green?style=flat-square)

> **Deep Learning based Brain Tumor Segmentation and Glioma Grading using BraTS Dataset**

---

## 📌 Overview

This repository contains **3 notebooks** for complete brain tumor analysis pipeline:
- **Segmentation** — Identifying tumor regions in MRI scans
- **Grading** — Classifying tumor severity (LGG vs HGG)

---

## 📂 Notebooks

| # | Notebook | Task | Model | Framework |
|---|----------|------|-------|-----------|
| 1 | `attention-unet-segmentation` | 2D Tumor Segmentation | Attention U-Net | TensorFlow/Keras |
| 2 | `feature-selection-and-grading` | Glioma Grading | RF, SVM, GB, LR | Scikit-Learn |
| 3 | `unet-segmentation` | 3D Tumor Segmentation | 3D U-Net | PyTorch |

---

## 🗂️ Dataset

**BraTS 2020** — Multimodal Brain Tumor Segmentation Benchmark

| Modality | Description |
|----------|-------------|
| FLAIR | Tumor edema (swelling) |
| T1 | Brain anatomy |
| T1CE | Active tumor core |
| T2 | Tumor boundaries |
| SEG | Ground truth mask |

**Tumor Classes:**
- `Label 0` — Background
- `Label 1` — Necrotic Core (NCR)
- `Label 2` — Edema (ED)
- `Label 4` — Enhancing Tumor (ET)

---

## 🏆 Results

### Notebook 1 — Attention U-Net Segmentation
| Metric | Score |
|--------|-------|
| Validation Dice Score | **0.85** |
| Train Dice Score | 0.81 |
| Validation Loss | ~0.01 |

### Notebook 2 — Glioma Grading (Subregion Features)
| Model | Accuracy | AUC |
|-------|----------|-----|
| Random Forest | 93.7% | 0.984 |
| SVM | 90.3% | 0.912 |
| Logistic Regression | 89.3% | 0.899 |
| **Gradient Boosting** | **96.1%** | **1.000** |

---

## 🛠️ Tech Stack

- **Deep Learning:** TensorFlow, Keras, PyTorch
- **ML Models:** Scikit-Learn
- **Medical Imaging:** NiBabel, SimpleITK
- **Data Processing:** NumPy, Pandas, Albumentations
- **Visualization:** Matplotlib, Seaborn

---

## 👨‍💻 Author

**Sajjad Khan** — BS Artificial Intelligence, PAF-IAST
