# Chapter 4 — Representing Data and Engineering Features (Summary)

[← Back to Main README](../README.md) · [Open Notebook](Chapter_4_Representing_Data_and_Engineering_Features.ipynb)

## English Summary

This chapter demonstrates that **how data is represented** often matters more than switching between algorithms. It covers encoding **categorical variables** with **One-Hot Encoding** and combining heterogeneous numeric and categorical columns using `ColumnTransformer` / `make_column_transformer`. It then explores continuous **feature engineering** techniques—**binning and discretization**, **polynomial features**, and **nonlinear transformations**—followed by **automatic feature selection** (univariate statistics, **model-based feature selection**, and **Recursive Feature Elimination (RFE)**). Finally, it emphasizes leveraging **expert/domain knowledge** to build features that dramatically improve predictive accuracy.

**Topics Covered in the Notebook:**
- Categorical variables & One-Hot Encoding
- `ColumnTransformer` and `make_column_transformer`
- Binning, discretization, polynomial features, and nonlinear transformations
- Automatic feature selection: univariate, model-based, and RFE
- Utilizing expert/domain knowledge & method comparison

## Ringkasan Bab (Bahasa Indonesia)

Bab ini menegaskan bahwa kualitas **representasi data dan *feature engineering*** sering memberi dampak lebih besar daripada sekadar mengganti algoritma Machine Learning.

**Poin-Poin Utama:**
1. **Variabel Kategorikal:** Data kategori perlu dikodekan dengan tepat menggunakan *One-Hot Encoding* agar model tidak salah mengira adanya urutan numerik.
2. **`ColumnTransformer`:** Mempermudah penerapan transformasi berbeda secara paralel pada kolom numerik dan kategorikal dalam satu alur rapi.
3. **Transformasi & Interaksi Fitur:** *Binning/discretization*, *polynomial features*, dan transformasi nonlinear membantu model linear menangkap pola kompleks.
4. **Feature Selection:** Seleksi berbasis model dan *Recursive Feature Elimination (RFE)* menyederhanakan model dengan membuang fitur yang kurang relevan atau penuh *noise*.
5. **Domain Knowledge:** Pengetahuan pakar domain sangat penting untuk merancang fitur baru yang benar-benar bermakna bagi masalah yang dipecahkan.
