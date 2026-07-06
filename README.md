# OSCC Histopathology Classification Pipeline

This repository contains a research pipeline for oral squamous cell carcinoma (OSCC) histopathology classification. It includes the main notebook, model checkpoint, training history, and several evaluation figures.

---

## Repository Contents

- `OSCC_T4_Pipeline.ipynb` — main research notebook with the full OSCC classification pipeline
- `best_model.pt` — trained PyTorch model checkpoint
- `history.json` — training history and metrics log
- `ablation_bars.png` — ablation study results visualization
- `calibration_curve.png` — reliability / calibration curve visualization
- `confidence_histogram.png` — confidence distribution histogram
- `confusion_matrix.png` — confusion matrix visualization
- `det_curve_steps.png` — detection curve / operating point visualization
- `pr_curve.png` — precision-recall curve visualization
- `roc_curve.png` — ROC curve visualization
- `training_history.png` — training and validation loss/metric history

---

## Overview

The notebook demonstrates a complete experimental workflow for OSCC histopathology classification, including:

- dataset loading and preprocessing
- model definition and training
- evaluation with ROC, PR, confusion matrix, and calibration analysis
- visualization of performance and training history

> Note: The dataset is not included in this repository and should be provided separately.

---

## Reported Evaluation Metrics

These are the reported final classification metrics from `OSCC_T4_Pipeline.ipynb`:

- AUC-ROC : 0.973
- PR-AUC : 0.969
- Accuracy : 0.941
- Sensitivity : 0.941
- Specificity : 0.942
- F1 score : 0.939
- ECE : 0.058
- MCE : 0.018

---

## Getting Started

### Recommended Python environment

Use a virtual environment and install required packages:

```bash
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install torch torchvision timm albumentations opencv-python scikit-learn matplotlib seaborn numpy
```

### Running the notebook

1. Open `OSCC_T4_Pipeline.ipynb` in Jupyter Notebook, JupyterLab, or another notebook viewer.
2. Verify that the required data paths are set correctly in the notebook.
3. Execute cells in order to reproduce preprocessing, training, and evaluation.

---

## Evaluation Artefacts

The repository includes evaluation plots generated during the project:

- `roc_curve.png` — receiver operating characteristic curve
- `pr_curve.png` — precision-recall curve
- `confusion_matrix.png` — confusion matrix for classification results
- `calibration_curve.png` — model calibration performance
- `confidence_histogram.png` — score confidence distribution
- `ablation_bars.png` — ablation study comparison bars
- `det_curve_steps.png` — detection/step curve analysis
- `training_history.png` — training and validation history plot

---

## Notes

- `best_model.pt` is the saved PyTorch checkpoint and can be used for inference or further evaluation.
- `history.json` stores training metrics, loss curves, and performance summaries used to regenerate plots.
- The notebook may include GPU optimization settings; verify compatibility with your hardware before running.

---

## License

This repository is provided for research and reproducibility. Check the project documentation or contact the author for licensing details.

