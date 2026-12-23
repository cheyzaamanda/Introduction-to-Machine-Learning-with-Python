# Chapter 3 — Unsupervised Learning and Preprocessing (Summary)

[← Back to Main README](../README.md) · [Open Notebook](Chapter_3_Unsupervised_Learning_and_Preprocessing.ipynb)

## English Summary

This chapter explores **unsupervised learning**—learning structure from unlabeled data—for both **data transformations** and **clustering**, while explaining why evaluation is inherently harder without ground-truth labels. It examines **preprocessing and feature scaling** and shows directly how scaling affects supervised learning performance. For **dimensionality reduction and manifold learning**, it covers **PCA (Principal Component Analysis)**, **NMF (Non-Negative Matrix Factorization)**, and **t-SNE**. For **clustering**, it implements and compares **K-Means**, **Agglomerative Clustering**, and **DBSCAN**, highlighting when each method succeeds or struggles.

**Topics Covered in the Notebook:**
- Types and challenges of unsupervised learning
- Preprocessing & scaling and its effect on supervised models
- Dimensionality reduction: PCA, NMF, and t-SNE
- Clustering algorithms: K-Means, Agglomerative Clustering, and DBSCAN
- Method comparison, results analysis, and practical guidelines

## Ringkasan Bab (Bahasa Indonesia)

Bab ini membahas **unsupervised learning** (pembelajaran tanpa label target) baik untuk transformasi/reduksi dimensi maupun pengelompokan data (*clustering*).

**Poin-Poin Utama:**
1. **Tantangan Tanpa Label:** Evaluasi *unsupervised learning* lebih subjektif karena tidak ada ground-truth tunggal untuk langsung dihitung akurasinya.
2. **Preprocessing & Scaling:** Menyamakan skala fitur sangat memengaruhi performa model yang sensitif terhadap jarak dan gradien.
3. **Reduksi Dimensi:** **PCA** mencari arah variansi maksimum, **NMF** menghasilkan komponen non-negatif yang mudah diinterpretasi, dan **t-SNE** memetakan struktur lokal ke 2D untuk visualisasi.
4. **Clustering:** **K-Means** membagi data berdasarkan *centroid*, **Agglomerative Clustering** membangun hierarki penggabungan cluster, dan **DBSCAN** menemukan cluster berbasis kepadatan sekaligus mendeteksi *noise/outlier*.
5. **Perbandingan Metode:** Pemilihan algoritma sangat bergantung pada bentuk distribusi data, kebutuhan jumlah cluster, dan tujuan analisis.
