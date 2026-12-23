# Chapter 2 — Supervised Learning (Summary)

[← Back to Main README](../README.md) · [Open Notebook](Chapter_2_Supervised_Learning.ipynb)

## English Summary

This chapter provides a comprehensive tour of core **supervised learning** algorithms for both classification and regression, grounded in the central trade-off between **generalization**, **overfitting**, and **underfitting**. Using sample datasets, it explores **K-Nearest Neighbors (KNN)**, **Linear Models** (Ordinary Linear Regression, **Ridge Regression**, and **Logistic Regression**), **Naive Bayes**, **Decision Trees**, **Ensembles of Decision Trees** (Random Forests and **Gradient Boosting**), **Kernelized Support Vector Machines (SVMs)** (`C` and `gamma`), and **Neural Networks (MLPs)**. It concludes by examining **classifier uncertainty estimates** via `decision_function()` and `predict_proba()` for both binary and multiclass settings, alongside a comparative analysis of all supervised models.

**Topics Covered in the Notebook:**
- Classification vs. regression & generalization / overfitting / underfitting
- K-Nearest Neighbors (classification & regression)
- Linear models: Ridge Regression & Logistic Regression
- Naive Bayes classifiers & Decision Trees
- Tree ensembles: Random Forest & Gradient Boosting
- Kernelized SVMs (`C`, `gamma`) & Neural Networks
- Uncertainty estimates (`decision_function`, `predict_proba`, multiclass)
- Comparative analysis of supervised learning algorithms

## Ringkasan Bab (Bahasa Indonesia)

Bab ini membahas spektrum utama algoritma **supervised learning** untuk klasifikasi maupun regresi serta prinsip penting dalam mengendalikan kompleksitas model.

**Poin-Poin Utama:**
1. **Generalization, Overfitting & Underfitting:** Model yang terlalu sederhana gagal menangkap pola (*underfitting*), sedangkan model yang terlalu kompleks menghafal data latih dan buruk di data baru (*overfitting*).
2. **KNN & Linear Models:** KNN mengandalkan jarak antar sampel; model linear seperti *Ridge Regression* dan *Logistic Regression* menggunakan regularisasi agar lebih stabil.
3. **Naive Bayes & Decision Trees:** *Naive Bayes* cepat untuk data berdimensi tinggi; *Decision Tree* mudah diinterpretasi namun rentan *overfitting* tanpa pembatasan kedalaman (*pruning*).
4. **Ensembles:** *Random Forest* dan *Gradient Boosting* menggabungkan banyak pohon keputusan untuk menghasilkan akurasi dan generalisasi jauh lebih kuat.
5. **Kernelized SVM & Neural Networks:** SVM menggunakan parameter `C` dan `gamma` untuk membentuk batas keputusan nonlinear; jaringan saraf (*MLP*) mempelajari representasi nonlinear bertingkat.
6. **Uncertainty Estimates:** Selain label prediksi, classifier menyediakan tingkat keyakinan melalui `decision_function()` dan `predict_proba()` untuk kasus biner maupun multikelas.
