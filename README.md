# ml-tb-xray

Machine learning models for tuberculosis detection and activity classification in chest X-rays (AI 201 Mini Project).

## Contents

| Path | Description |
|---|---|
| [`paper/Mini Project Paper.pdf`](paper/Mini%20Project%20Paper.pdf) | Final paper (PDF) |
| [`paper/Mini Project Paper.tex`](paper/Mini%20Project%20Paper.tex) | LaTeX source, with its figures in the same folder |
| [`notebooks/Mini-Project Code.ipynb`](notebooks/Mini-Project%20Code.ipynb) | Jupyter notebook: preprocessing, feature extraction, training and evaluation |

## Summary

Deep learning CAD systems for TB screening are costly to run and often confuse active TB with healed (obsolete) lesions. This project tests lightweight classical ML models on the [TBX11K](https://mmcheng.net/tb/) dataset (8,600 chest X-rays: healthy, sick non-TB, active TB, obsolete TB) using SVM, Random Forest and MLP classifiers.

- **Layer 1 (TB vs. non-TB):** Random Forest on intensity histograms reached ROC AUC 0.9808 and 95.80% specificity at 90% sensitivity, above the WHO target (90% sensitivity, 70% specificity).
- **Layer 2 (active vs. obsolete TB):** Histogram features failed (MLP specificity 12.99%). Lung symmetry + HOG + PCA features improved this to 25.24% specificity at 90% sensitivity, still below the WHO target.

## Running the notebook

The notebook expects the TBX11K dataset locally. Set `DATASET_ROOT` in the configuration cell to your dataset path before running.
