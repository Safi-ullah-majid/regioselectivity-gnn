# Regioselectivity Prediction with Graph Neural Networks

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red.svg)](https://pytorch.org/)

## Overview

This repository contains a **proof-of-concept** pipeline for predicting electrophilic aromatic substitution (EAS) regioselectivity using Graph Neural Networks (GNNs) with quantum chemical descriptors from xTB calculations.

**Key features:**
- End-to-end pipeline: SMILES → xTB → GNN → Prediction
- Automatic Fukui sign calibration (handles xTB version differences)
- Enhanced features: Hammett constants + molecular descriptors
- 5-fold cross-validation for robust evaluation

## Results

| Model | Accuracy | Dataset |
|-------|----------|---------|
| **GNN (enhanced)** | **69.7% ± 5.9%** (5-fold CV) | 158 synthetic molecules |
| **Fukui baseline** | 63.3% | 158 synthetic molecules |
| **Improvement** | **+6.4%** | - |

## Installation

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/regioselectivity-gnn.git
cd regioselectivity-gnn

# Install dependencies
pip install -r requirements.txt

# Install xTB (automatic in notebook)
# The notebook will download xTB binary on first run