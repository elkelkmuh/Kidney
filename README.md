# Artificial Intelligence in Renal Imaging: HMPA-CNN

This repository provides the MATLAB implementation of the Hybrid Multi-Path Attention Convolutional Neural Network (HMPA-CNN) proposed for kidney disease classification across heterogeneous institutional datasets and imaging modalities.

The proposed HMPA-CNN employs dual parallel pathways to disentangle spatial and textural representations, followed by attention-based feature recalibration and gated fusion. The framework was designed to evaluate renal imaging performance across different institutions, diagnostic granularities, and imaging modalities.

## Overview

HMPA-CNN was developed to capture both spatial and textural features through a dual-path design, followed by attention-based refinement and feature fusion. The aim is not only to achieve high accuracy, but also to test whether one architecture can maintain stable performance under diverse and clinically relevant conditions.

The architecture includes:

- spatial pathway using 3 × 3 convolutional layers
- texture pathway using 5 × 5 convolutional layers
- Attention-Inspired Feature Recalibration Modules
- learnable gated feature fusion
- Multi-Branch Feature Aggregation Module
- adaptive feature recalibration before classification

## Repository Structure

```text
Kidney/
├── HMPA_CNN.m
├── README.md
├── LICENSE
└── .gitignore
