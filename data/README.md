# Dataset Setup

This project uses the **CRCHistoPhenotypes** dataset — 27×27 RGB image patches of colon cell nuclei from H&E-stained tissue slides.

> **Note:** The modified dataset used in the original coursework is not redistributable. You must obtain data through your institution or reconstruct the layout below from the public CRCHistoPhenotypes release.

## Required layout

Place files in this directory:

```
data/
├── data_labels_mainData.csv
├── data_labels_extraData.csv
└── images/
    └── *.png
```

## Label files

| File | Contents |
|------|----------|
| `data_labels_mainData.csv` | 60 patients — `isCancerous` and cell-type labels |
| `data_labels_extraData.csv` | 39 additional patients — `isCancerous` labels only |

## Tasks

| Task | Labels used | Patients |
|------|-------------|----------|
| Task 1 — Cancer detection | Both CSV files | ~98 |
| Task 2 — Cell-type (4 classes) | `mainData` only | 60 |

## Reference

Sirinukunwattana, K. et al. (2016). *Locality Sensitive Deep Learning for Detection and Classification of Nuclei in Routine Colon Cancer Histology Images.* IEEE ISBI.

Paper: https://ieeexplore.ieee.org/document/7399414
