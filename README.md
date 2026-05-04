# 🛰 Satellite Image Classification (CNN)

A deep learning project for classifying satellite images using Convolutional Neural Networks (CNN) and the EuroSAT dataset.

---

## 🚀 Overview

This project demonstrates how to build an end-to-end image classification pipeline:

- Load satellite image dataset (EuroSAT)
- Preprocess and organize data
- Train a CNN model using PyTorch
- Evaluate classification performance

---

## 📂 Dataset

- EuroSAT dataset
- Contains labeled satellite images such as:
  - Forest
  - Sea/Lake
  - Residential
  - Industrial
  - Highway
  - etc.

⚠️ Dataset is **not included in this repository** (to keep it lightweight)

---

## 🧠 Model

- Convolutional Neural Network (CNN)
- Implemented using PyTorch
- Learns spatial features from satellite imagery

---

## ⚙️ Project Structure

- `satellite_project_step1.ipynb` → main notebook (training + experiments)
- `start_satellite.sh` → script to run project
- `requirements.txt` → dependencies
- `.gitignore` → excludes large files and data

---

## 🛠 Setup

### 1. Create environment

```bash
python3 -m venv venv
source venv/bin/activate
