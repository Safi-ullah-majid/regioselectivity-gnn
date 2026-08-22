<div align="center">

# 🧪 Regioselectivity Prediction with Graph Neural Networks

### Predicting where electrophilic aromatic substitution happens — with GNNs, quantum descriptors, and a physics-based baseline that keeps the model honest.

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red.svg)](https://pytorch.org/)
[![Open in Colab](https://img.shields.io/badge/Open%20in-Colab-F9AB00.svg?logo=googlecolab)](https://colab.research.google.com/)
[![xTB](https://img.shields.io/badge/quantum%20engine-xTB-6f42c1.svg)](https://github.com/grimme-lab/xtb)

</div>

---

## Overview

This repository is a **proof-of-concept** pipeline for predicting *where* an electrophilic aromatic substitution (EAS) reaction happens on a molecule — not just what product forms, but which ring position reacts — using a Graph Neural Network trained on quantum-chemical descriptors from xTB.

The core idea: don't trust the GNN blindly. Every result is benchmarked against a **Fukui-index baseline** — the same physics-based descriptor chemists have used for decades — so any claimed improvement is measured against a real, non-trivial reference point, not against nothing.

<div align="center">
  <img src="assets/pipeline_diagram.png" alt="AI/ML pipeline for predicting EAS regioselectivity" width="100%">
  <sub><em>End-to-end pipeline: dataset generation → quantum descriptors → label assignment → graph construction → GNN training → evaluation against the Fukui baseline.</em></sub>
</div>

---

## ✨ Key Features

- 🔗 **End-to-end pipeline** — SMILES → xTB → GNN → prediction, no manual steps in between
- ⚖️ **Automatic Fukui sign calibration** — xTB changed its Fukui index sign convention between versions; this pipeline detects and corrects for it automatically instead of assuming one
- 🧬 **Enhanced feature set** — Hammett substituent constants combined with molecular/quantum descriptors
- 📊 **5-fold cross-validation** — accuracy reported as a distribution, not a single lucky split
- 🧠 **Physics-grounded baseline** — every GNN result is reported alongside the Fukui-only baseline it has to beat

---

## 📈 Results

| Model | Accuracy | Dataset |
|---|---|---|
| **GNN (enhanced)** | **69.7% ± 5.9%** (5-fold CV) | 158 synthetic molecules |
| Fukui baseline | 63.3% | 158 synthetic molecules |
| **Improvement** | **+6.4%** | — |

> **Reading these numbers honestly:** this is a small, synthetic proof-of-concept dataset (158 mono-substituted benzenes), not real patent-scale data — a real, but early, result. The ± 5.9% spread across folds is larger than the +6.4% improvement itself, so treat this as *"promising, not yet conclusive"* rather than a settled win. See [Next Steps](#-next-steps) for what would make this a stronger claim.

---

## 🚀 Installation

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/regioselectivity-gnn.git
cd regioselectivity-gnn

# Install dependencies
pip install -r requirements.txt

# xTB is installed automatically the first time you run the notebook —
# no conda/mamba required, it downloads the official precompiled binary directly.
```

---

## 🧭 How It Works

| Stage | What happens |
|---|---|
| **1. Dataset generation** | Mono-substituted benzene derivatives spanning activating, deactivating, and halogen substituents — ortho/meta/para directing groups all represented |
| **2. Quantum descriptors** | xTB (GFN2) computes Fukui indices, partial charges, and related electronic descriptors per atom |
| **3. Label assignment** | Reactive site labeled from known regiochemistry (major product position) |
| **4. Graph construction** | Each molecule becomes a graph — atoms as nodes (with atom type, hybridization, aromaticity, Fukui indices as features), bonds as edges |
| **5. GNN training** | A graph convolutional network learns to score each atom's likelihood of being the reactive site |
| **6. Evaluation** | GNN accuracy is compared directly against the Fukui-index-only baseline — the bar it has to clear to justify the added complexity |

---

## 🗺️ Next Steps

- [ ] Scale dataset toward 500–1000+ molecules for a statistically stronger comparison
- [ ] Hyperparameter optimization
- [ ] Model interpretability (which features drive each GNN prediction)
- [ ] Extend beyond nitration to other EAS reaction types
- [ ] Package as a simple, user-friendly prediction tool

---

## 🤝 Contributing

Issues and pull requests are welcome — this is an early-stage research pipeline, and feedback on the methodology (especially the evaluation setup) is particularly useful.

## 📄 License

Released under the [MIT License](LICENSE).
