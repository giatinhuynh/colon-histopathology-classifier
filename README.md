# Colon Histopathology Classifier

Machine learning pipeline for **colon cell cancer detection** and **cell-type classification** on 27×27 RGB histopathology image patches from the [CRCHistoPhenotypes](https://ieeexplore.ieee.org/document/7399414) dataset.

Built as an end-to-end research-style workflow: exploratory analysis, rigorous patient-level evaluation, six models per task, and advanced techniques (CNNs, transfer learning, data augmentation, test-time augmentation).

## Results

Evaluation on held-out **unseen patients** (20% patient-level test split):

| Task | Description | Test Macro F1 | Target |
|------|-------------|---------------|--------|
| **Task 1** | Cancerous vs non-cancerous | **0.91** | ≥ 0.90 |
| **Task 2** | 4-class cell-type | **0.75** | ≥ 0.60 |

Final models: **Task 1** — CIFAR-10 pretrained CNN + test-time augmentation; **Task 2** — scratch CNN with per-epoch augmentation + TTA.

## Why this project

Colorectal cancer diagnosis relies on pathologists manually examining stained tissue — slow, costly, and variable. This project explores whether ML can automate cell-level classification at patch resolution, with evaluation designed for **clinical generalisation** (new patients, not just new images from seen patients).

## Pipeline overview

```
Data loading → EDA (PCA, t-SNE, K-Means)
    → Patient-level train/val/test split
    → 6 models × 2 tasks
        • Logistic Regression (baseline)
        • SVM (RBF kernel)
        • Random Forest
        • CNN (PyTorch)
        • + Transfer learning (CIFAR-10)
        • + Data augmentation & TTA
    → Hyperparameter tuning on validation
    → Single held-out test evaluation
```

### Key design decisions

- **Patient-level splitting** — prevents leakage of staining/scanner artefacts across splits
- **Macro F1** as primary metric — equal weight to minority classes (cancerous cells, "others" cell type)
- **Controlled experiments** — augmentation, transfer learning, and ensemble effects isolated and quantified

### Model comparison highlights (validation)

| Task 1 (isCancerous) | Val Macro F1 |
|----------------------|--------------|
| Logistic Regression | 0.83 |
| SVM (RBF) | 0.88 |
| Random Forest | 0.86 |
| **CNN** | **0.91** |

| Task 2 (cell-type) | Val Macro F1 |
|--------------------|--------------|
| Logistic Regression | 0.57 |
| SVM | 0.59 |
| Random Forest | 0.48 (severe overfit) |
| **CNN + augmentation** | **0.73** |

Notable finding: a soft-voting ensemble of classical models **underperformed** the SVM alone (correlated errors in shared PCA space). CIFAR-10 transfer learning helped Task 1 (+0.5 pp) but **hurt** Task 2 (−1.9 pp) — negative transfer from natural-image pretraining.

## Tech stack

- **Python 3.10+**
- **PyTorch** — custom CNN, CIFAR-10 pretraining, cosine LR scheduling
- **scikit-learn** — LR, SVM, RF, PCA, t-SNE, K-Means
- **pandas / numpy / matplotlib / seaborn**

## Quick start

```bash
git clone https://github.com/giatinhuynh/colon-histopathology-classifier.git
cd colon-histopathology-classifier
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

1. Set up the dataset — see [`data/README.md`](data/README.md)
2. Open `histopathology_classification.ipynb` in Jupyter
3. Run all cells (`Kernel → Restart & Run All`)

**GPU recommended** for CNN training (~3–4 hr total). CPU works for classical models only.

## Project structure

```
colon-histopathology-classifier/
├── histopathology_classification.ipynb   # Full pipeline notebook
├── requirements.txt
├── data/
│   └── README.md                         # Dataset setup instructions
└── LICENSE
```

## Ethics & limitations

- **Not a clinical tool** — research/educational project only; not validated for diagnostic use
- **Low resolution (27×27)** caps morphological detail available to any model
- **Small patient pool (99)** limits generalisation claims
- **Class imbalance** — "others" cell type consistently hardest (F1 ~0.22–0.35 across models)

## References

1. Sirinukunwattana, K. et al. (2016). *Locality Sensitive Deep Learning for Detection and Classification of Nuclei in Routine Colon Cancer Histology Images.* IEEE ISBI.

## Author

**Duc Gia Tin Huynh** — Machine Learning portfolio project (RMIT COSC2673, 2025)
