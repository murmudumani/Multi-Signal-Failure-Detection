# Multi-Signal-Failure-Detection

# Multi-Signal Ground-Truth-Free Failure Detection for 3D Medical Image Segmentation Under Distribution Shift

## Project Overview

This project investigates whether unreliable predictions in 3D medical image segmentation can be detected without using ground-truth masks during inference.

The project uses the Medical Segmentation Decathlon (MSD) Task09 Spleen dataset and nnU-Net as the baseline segmentation model.

## Problem Statement

Deep learning models may produce inaccurate segmentation results when medical images differ from the data used during training.

In practical medical applications, ground-truth masks are generally unavailable when a new scan is processed. This project investigates methods to estimate segmentation reliability without requiring reference masks during inference.

## Proposed Methodology

The framework investigates three complementary reliability signals:

1. Predictive Uncertainty (U)
2. Feature-Space Out-of-Distribution Distance (O)
3. Prediction Consistency (C)

These signals will be evaluated individually and in combination to estimate segmentation failure risk.

## Dataset

- Dataset: Medical Segmentation Decathlon
- Task: Task09 Spleen
- Modality: CT
- Target organ: Spleen
- Image format: NIfTI (.nii.gz)

## Baseline Model

nnU-Net 3D Full Resolution.

## Evaluation Metrics

### Segmentation Metrics
- Dice Score
- Intersection over Union (IoU)
- 95th Percentile Hausdorff Distance (HD95)

### Failure Detection Metrics
- AUROC
- AUPRC
- F1-score
- Risk-Coverage Analysis

## Tools and Technologies

- Python
- PyTorch
- nnU-Net
- NumPy
- SciPy
- scikit-learn
- Kaggle Notebooks

## Project Status

Academic dissertation project — currently in progress.

## Documentation

Detailed project documentation is available in the accompanying Word document in this repository.

## Disclaimer

This is an academic research project and is not intended for clinical diagnosis or direct medical decision-making.

