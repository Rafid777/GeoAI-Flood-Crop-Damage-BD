# Multi-Sensor GeoAI Framework for Flood Susceptibility and Agricultural Crop Damage Assessment in Northern Bangladesh

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-ee4c2c.svg)](https://pytorch.org/)
[![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-Remote%20Sensing-green.svg)](https://earthengine.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview
This repository contains the official codebase, Google Earth Engine (GEE) data extraction scripts, and Deep Learning / Ensemble ML pipelines for the undergraduate thesis:
> **"Multi-Sensor GeoAI Framework for Flood Susceptibility and Agricultural Crop Damage Assessment in Northern Bangladesh Using Sentinel-1 SAR and Sentinel-2 Imagery"**

The framework targets the **Brahmaputra–Teesta floodplain (Kurigram & Rangpur region)**, integrating dual-polarized **Sentinel-1 SAR (VV, VH)**, cloud-masked **Sentinel-2 multispectral indices (NDWI, mNDWI, NDVI)**, and **18 topographic-hydrological conditioning parameters** to jointly model flood susceptibility and quantify post-flood agricultural crop loss across four severity tiers.

---

## Repository Architecture
```text
GeoAI-Flood-Crop-Damage-BD/
├── 01_gee_scripts/               # JavaScript & Python (geemap) scripts for Sentinel-1/2 & DEM extraction
├── 02_data_preprocessing/        # Speckle filtering, radiometric normalization & VIF multicollinearity checks
├── 03_models/                    # Lightweight Siamese U-Net, Attention U-Net & Stacking Ensemble (XGBoost, RF, DNN)
├── 04_crop_damage_assessment/    # Post-flood NDVI thresholding & 4-tier agricultural loss classification
├── 05_evaluation_and_xai/        # Event-disjoint validation (IoU, AUC) & SHAP feature interpretability
├── requirements.txt              # Python dependencies
└── README.md                     # Project documentation
