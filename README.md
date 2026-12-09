# 2026-NeurIPS-WiML-ProteinFractalConformity

# Multiscale Fractal Features Detect Controlled Hinge Perturbations in Protein Structures

**Author:** Tia Pope, Ph.D.  
**Affiliation:** ConSEQuence Lab | Department of Computer Science | North Carolina A&T State University  
**Venue:** Women in Machine Learning (WiML) Workshop at NeurIPS 2026

## Overview

This research investigates whether multiscale fractal features can detect structural perturbations in proteins that conventional geometric descriptors overlook. Using 75 experimentally determined protein structures and 450 controlled hinge perturbations, this study introduces an eight-feature representation of protein structural organization and a reference-calibrated metric called Fractal Structural Conformity (FSC).

## Key Results

| Metric | Result |
|---|---:|
| Total structures evaluated | 525 |
| Fractal AUROC | 0.836 |
| Geometry AUROC | 0.590 |
| AUROC improvement | +0.246 |
| Fractal AUPRC | 0.364 |
| Median Spearman correlation | 0.771 |
| Positive within-target correlations | 73/75 |

Multiscale fractal features consistently outperformed conventional geometric descriptors across the evaluated scaling windows. Future work will investigate generalizability to independent protein decoys and AI-predicted structures.

## Supplemental Materials

This repository contains the experimental datasets, Jupyter notebook, research figures, sensitivity analysis, poster, and supporting materials associated with this study.

## Citation

Pope, T. (2026). *Multiscale Fractal Features Detect Controlled Hinge Perturbations in Protein Structures*. Women in Machine Learning Workshop at NeurIPS 2026.

**Paper:** [OpenReview](https://openreview.net/forum?id=vKMYasNRzj)

---

**ConSEQuence Lab**  
*Exploring what's possible. Understanding what matters. Engineering what's next.*
