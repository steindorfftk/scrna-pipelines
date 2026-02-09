Read Me

This repository contains a collection of Jupyter notebooks developed for the construction, integration, and analysis of a glioblastoma single-cell RNA-sequencing (scRNA-seq) atlas.

Notebook Overview

01_Quality_control.ipynb
Performs initial gene and cell filtering, including mitochondrial, ribosomal, and hemoglobin-based quality control metrics, as well as doublet detection and estimation.

02_Integration.ipynb
Covers data preprocessing steps such as highly variable gene selection, normalization, and log transformation, followed by scVI-based batch correction and dataset integration using the finalized model parameters.

03_Broad-Annotation.ipynb
Implements marker gene–based cell type annotation and visualizes clusters across three different clustering resolutions.

04_TAM-annotation.ipynb
Demonstrates CellTypist model training on an independent glioblastoma dataset and transfer learning to distinguish microglia from monocyte-derived macrophages within the atlas.

05_Differential-expression.ipynb
Contains Wilcoxon rank-sum–based differential expression analyses performed between annotated cell types in the atlas.
