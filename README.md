# SDN Traffic Classification — Replication Study

> **Replication and Comparative Analysis of SDN-Based Network Traffic Classification Using Machine Learning**

A full replication of:
> *"Software Defined Networking based network traffic classification using machine learning techniques"*
> — Scientific Reports, 2024 | https://doi.org/10.1038/s41598-024-70983-6

---

## Overview

This project replicates and extends the above study by:
- Reconstructing the complete ML pipeline from raw traffic data
- Training and evaluating 6 algorithms: LR, DT, RF, AdaBoost, SVM and K-means
- Comparing results side-by-side with the original paper via figures and metrics
- Analysing discrepancies and discussing their causes

---

## Results

| Algorithm | Type | Paper Accuracy | Replication Accuracy |
|-----------|------|---------------|---------------------|
| Logistic Regression | Supervised | 99.68% | ≈ 99.92% |
| Decision Tree | Supervised | 99.81% | ≈ 99.92% |
| Random Forest | Supervised | ≈ 99.74% | ≈ 99.9% |
| AdaBoost | Supervised | ≈ 99.77% | ≈ 99% |
| SVM (RBF) | Supervised | 83.51% | ≈ 98% |
| K-means (k=4) | Unsupervised | ≈ 30% | ≈ 30% |

---

## Dataset

- **Traffic types:** Ping, Telnet, Voice (G.711), DNS
- **Original:** 5,628 flow records | **Replication:** 6,553 flow records
- **Features:** 12 numerical flow-level statistics (rate-based and delta-based)
- **Split:** 80% train / 20% test (stratified)
---

## How to Run

```bash
# Clone the repo
git clone https://github.com/USERNAME/SDN-Traffic-Classification-Replication.git

# Install dependencies
pip install scikit-learn pandas numpy matplotlib seaborn

# Open the notebook
jupyter notebook "Network Traffic Classification/index.ipynb"
```
## Academic Context

| Field | Value |
|---|---|
| University | Amirkabir University of Technology (Tehran Polytechnic) [web:86] |
| Department | Computer Engineering |
| Course | Advanced Computer Networks |
| Student | Hossein Rastami Rahmataan |
| Supervisor | Dr. Khorsandi |
| Year | 2025 |

## Reference

```bibtex
@article{salau2024sdn,
  title   = {Software defined networking based network traffic classification using machine learning techniques},
  author  = {Salau, Ayodeji Olalekan and Mossie Beyene, Melesew},
  journal = {Scientific Reports},
  year    = {2024},
  doi     = {10.1038/s41598-024-70983-6}
}
