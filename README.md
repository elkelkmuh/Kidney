# Artificial Intelligence in Renal Imaging: HMPA-CNN

This repository provides the MATLAB implementation of the Hybrid Multi-Path Attention Convolutional Neural Network (HMPA-CNN) proposed for kidney disease classification across heterogeneous institutional datasets and imaging modalities.

The proposed HMPA-CNN employs dual parallel pathways to capture complementary spatial and textural representations, followed by attention-based feature recalibration and gated fusion. The framework was designed to evaluate renal imaging performance across different institutions, diagnostic granularities, and imaging modalities.

## Overview

HMPA-CNN was developed to learn spatial and textural features through separate processing streams and to evaluate this design under diverse renal imaging conditions. The aim is not only to achieve high classification accuracy, but also to assess whether a unified architecture can maintain stable performance across different datasets, diagnostic tasks, and imaging modalities.

The architecture includes:

- spatial pathway using 3 × 3 convolutional layers
- texture pathway using 5 × 5 convolutional layers
- Attention-Inspired Feature Recalibration Modules
- learnable gated feature fusion
- Multi-Branch Feature Aggregation Module
- adaptive feature recalibration before classification
