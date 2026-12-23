# Chapter 6 — Algorithm Chains and Pipelines (Summary)

[← Back to Main README](../README.md) · [Open Notebook](Chapter_6_Algorithm_Chains_and_Pipelines.ipynb)

## English Summary

This chapter shows how `scikit-learn` **`Pipeline`** objects unify preprocessing, feature selection, and modeling into a single clean, reproducible workflow. Crucially, it explains how **data leakage** silently inflates cross-validation scores when transformations or feature selectors are fitted before splitting folds, and demonstrates how placing every step inside a `Pipeline` prevents leakage automatically. The notebook applies pipelines with **Grid Search (`GridSearchCV`)**, **feature selection**, **regression**, **cross-validation**, and **`ColumnTransformer`** for mixed numeric and categorical datasets.

**Topics Covered in the Notebook:**
- Why use pipelines & preventing data leakage
- Building simple pipelines & chaining preprocessing + estimators
- Pipeline with `GridSearchCV` and feature selection
- Pipelines for regression and cross-validation
- Combining `Pipeline` with `ColumnTransformer` for categorical + numeric data

## Ringkasan Bab (Bahasa Indonesia)

Bab ini membahas cara merangkai beberapa tahap Machine Learning menggunakan **`Pipeline`** agar kode lebih rapi, konsisten, dan aman dari kebocoran informasi.

**Poin-Poin Utama:**
1. **Mencegah Data Leakage:** Memasukkan *preprocessing* dan *feature selection* ke dalam `Pipeline` memastikan proses `fit()` selalu hanya terjadi pada fold data latih saat *cross-validation*.
2. **Integrasi `GridSearchCV`:** Seluruh parameter di setiap langkah rantai (misalnya scaler, selector, dan model) dapat dituning bersamaan secara sistematis.
3. **Fleksibilitas Tugas:** `Pipeline` dapat dipakai untuk klasifikasi maupun regresi serta mudah dievaluasi dengan *cross-validation*.
4. **Data Campuran:** Menggabungkan `Pipeline` dengan `ColumnTransformer` memungkinkan pemrosesan fitur numerik dan kategorikal secara bersamaan tanpa mencampur logika data.
