# Longitudinal MRI Temporal Transformer Fusion Model

 

This repository provides the implementation of our study:

 

**"Longitudinal MRI Temporal Transformer Fusion Model for Predicting Induction Chemotherapy Efficacy in Locally Advanced Nasopharyngeal Carcinoma"**

 

## 📌 Overview

 

This project proposes a deep learning framework for early prediction of induction chemotherapy (IC) response in patients with locally advanced nasopharyngeal carcinoma (LA-NPC), based on longitudinal contrast-enhanced MRI (CE-MRI).

 

The model integrates:

\- Pre-treatment (Pre-IC) MRI

\- Early-treatment (Post-IC) MRI 

using a **temporal Transformer-based fusion strategy**, enabling modeling of dynamic tumor evolution during therapy.

 

## 🧠 Pipeline

 

The overall workflow consists of the following steps:

 

1. **Dataset Splitting**
2. **Deep Learning Model Training**
3. **Model Interpretability (Grad-CAM)**
4. **Deep Feature Extraction**
5. **Temporal Transformer-based Fusion**
6. **Outcome Summary and Evaluation**

 

## 📂 Project Structure

 

 

## ⚙️ Detailed Description

 

### 🔹 Step 0: Dataset Splitting

\- Patients were retrospectively collected from two medical centers.

\- Data from Center 1 were randomly split (7:3) into:

 \- Training cohort

 \- Internal validation cohort

\- Data from Center 2 were used as:

 \- External validation cohort

 

\---

 

### 🔹 Step 1: Deep Learning Model Training

\- A convolutional/Transformer-based backbone (Twins-SVT) was used.

\- Separate models were trained for:

 \- Pre-IC MRI

 \- Post-IC MRI

\- Standard training strategies:

 \- Data normalization

 \- Optimization with backpropagation

 \- Binary classification (response vs non-response)

 

### 🔹 Step 2: Model Interpretability (Grad-CAM)

\- Grad-CAM was applied to visualize model attention.

\- Provides insight into:

 \- Tumor regions contributing to prediction

 \- Biological interpretability

 

### 🔹 Step 3: Deep Feature Extraction

\- High-dimensional deep features were extracted from:

 \- Pre-IC images

 \- Post-IC images

\- These features represent latent tumor characteristics.

 

### 🔹 Step 4: Temporal Transformer-based Fusion

\- Features from different time points were fused using a Transformer encoder.

\- Key components:

 \- Positional encoding

 \- Multi-head self-attention

 \- Temporal interaction modeling

\- Enables learning of **longitudinal tumor evolution patterns**

 

### 🔹 Step 5: Outcome Summary

\- Model performance was evaluated using:

 \- AUC

 \- Accuracy

 \- Sensitivity

 \- Specificity

\- Evaluation conducted on:

 \- Internal validation cohort

 \- External validation cohort

 

## 📊 Clinical Significance

 

This framework provides:

\- A **noninvasive imaging-based tool**

\- Early prediction of treatment response

\- Potential support for:

 \- Risk stratification

 \- Personalized treatment decision-making

 

## 📦 Requirements

 

Example environment:

 

\```bash

Python >= 3.8

PyTorch

NumPy

scikit-learn

Matplotlib

 

## Usage

Run notebooks step-by-step:

Step0 → Step1 → Step2 → Step3 → Step4 → Step5

 

## Data Availability

Due to patient privacy and institutional restrictions, the imaging data are not publicly available. Processed data or code-related resources can be shared upon reasonable request.

## Ethics Statement

This study was conducted in accordance with the Declaration of Helsinki and approved by the respective Institutional Review Boards of the participating centers. The requirement for informed consent was waived due to the retrospective design.

## Acknowledgements

We thank all contributors and institutions involved in data collection and analysis.