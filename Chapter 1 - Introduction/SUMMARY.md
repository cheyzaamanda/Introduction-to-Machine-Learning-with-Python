# Chapter 1 — Introduction (Summary)

[← Back to Main README](../README.md) · [Open Notebook](Chapter_1_Introduction.ipynb)

## English Summary

This chapter introduces the foundations of Machine Learning and the Python data science ecosystem (`numpy`, `scipy`, `pandas`, `matplotlib`, and `scikit-learn`). It contrasts traditional rule-based programming with data-driven learning, distinguishes **supervised learning** (classification and regression) from **unsupervised learning**, and walks through a complete first classification workflow on the **Iris dataset**: splitting data into training and testing sets, training a **K-Nearest Neighbors (KNN)** classifier, generating predictions for unseen samples, and evaluating generalization accuracy on hold-out test data.

**Topics Covered in the Notebook:**
- What is Machine Learning? Traditional programming vs. ML
- Supervised learning (Classification & Regression) vs. Unsupervised learning
- Machine Learning with Python & `scikit-learn` API basics
- Exploring the Iris dataset (features and target labels)
- Train–test splitting (`train_test_split`)
- Building, predicting with, and evaluating a KNN model

## Ringkasan Bab (Bahasa Indonesia)

Bab ini memperkenalkan konsep dasar Machine Learning serta ekosistem Python yang menjadi tulang punggung buku ini (`numpy`, `scipy`, `pandas`, `matplotlib`, dan `scikit-learn`).

**Poin-Poin Utama:**
1. **ML vs. Pemrograman Tradisional:** Alih-alih menulis aturan secara manual, model mempelajari pola langsung dari data dan label.
2. **Supervised vs. Unsupervised Learning:** *Supervised learning* bekerja dengan target yang diketahui (klasifikasi untuk kategori, regresi untuk angka kontinu), sedangkan *unsupervised learning* mencari struktur pada data tanpa label.
3. **Dataset Iris:** Contoh klasik berisi fitur pengukuran bunga untuk memprediksi spesies iris.
4. **Train–Test Split:** Data harus dipisahkan menjadi data latih (*training*) dan data uji (*testing*) untuk mengukur kemampuan generalisasi model.
5. **K-Nearest Neighbors (KNN):** Model klasifikasi sederhana berbasis tetangga terdekat yang dibangun, digunakan untuk prediksi, lalu dievaluasi pada data uji menggunakan `scikit-learn`.
