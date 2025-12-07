# Gene Biomarker Discovery & Drug Repurposing for Pancreatic Cancer (PDAC)

This repository contains the code and experimental workflow for identifying **robust and interpretable gene biomarkers** in Pancreatic Ductal Adenocarcinoma (PDAC) using **LSTM-based deep learning** combined with **Explainable AI (XAI)** methods.

---

## 🚀 Key Highlights

| Component | Details |
|----------|---------|
| Dataset | Microarray gene expression dataset (NCBI GEO: **GSE183795**) |
| Feature Selection | ANOVA F-test (**SelectKBest**) |
| Model | Long Short-Term Memory (**LSTM**) for gene dependency learning |
| Interpretability | **SHAP** & **LIME** |
| Evaluation | 5-fold stratified CV |
| Identified Biomarkers | **KRT19, CTSE, LAMC2, ANXA2** |

---

### 📊 Best Model Performance (K = 20 Features)

| Metric | Score |
|-------|------|
| Accuracy | **80.47%** |
| Precision | **86.34%** |
| Sensitivity (Recall) | **83.49%** |
| F1-Score | **83.33%** |

These results demonstrate that **a minimal gene signature (20 genes)** can effectively classify PDAC vs. Normal samples.

---

## 🔍 Explainability

Two complementary XAI techniques were applied to ensure model transparency:

| Method | Purpose |
|--------|---------|
| **SHAP** | Global feature importance across all samples |
| **LIME** | Local decision explanation per subject |

Both methods consistently highlighted the same **4 key biomarkers**, reinforcing biological reliability.

---

## 📁 Repository Structure

