# Chapter 8 — Wrapping Up (Summary)

[← Back to Main README](../README.md) · [Open Notebook](Chapter_8_Wrapping_Up.ipynb)

## English Summary

This concluding chapter connects the modeling fundamentals of Chapters 1–7 to real-world **production Machine Learning engineering**. It outlines a disciplined problem-framing workflow (business metrics, simple baselines, human-in-the-loop probability outputs, and iterative error analysis), verifies full-pipeline serialization with **`joblib`** (`dump`/`load` round-trip check), builds a `scikit-learn`-compatible custom transformer (**`IQRClipper`** inheriting `BaseEstimator` and `TransformerMixin` with `check_is_fitted`) tuned inside `Pipeline` + `GridSearchCV`, demonstrates production **data drift monitoring** with the Kolmogorov–Smirnov test and **Population Stability Index (PSI)**, and illustrates **out-of-core streaming learning** via `SGDClassifier.partial_fit()`. It closes with recommended next steps across theory, deep learning, specialized packages, and ML competitions.

| Experiment | Observed Result |
| --- | --- |
| `joblib` pipeline serialization (`load_breast_cancer`) | `2.24 KB`, exact label match `True`, max probability diff `0.00e+00`, Test Acc `98.6%` |
| Custom `IQRClipper` inside `Pipeline` + `GridSearchCV` | Without clipping `98.6%` vs. tuned `IQRClipper` `97.9%` (`C=0.1, factor=2.5`) |
| Data Drift Monitoring (KS test + PSI) | `Stable_A` `0.024` (`STABLE`), `Stable_B` `0.018` (`STABLE`), `Mild_Shift` `0.228` (`WARNING`), `Severe_Drift` `1.253` (`DRIFT ALERT`) |
| Out-of-Core Streaming (`SGDClassifier.partial_fit`) | Digits hold-out accuracy rises `61.8%` (chunk 1) → `89.6%` (`1347` samples) |

## Ringkasan Bab (Bahasa Indonesia)

Bab penutup ini menjembatani eksperimen di notebook menuju sistem Machine Learning produksi yang andal, mudah diuji, dan berkelanjutan.

**Poin-Poin Utama:**
1. **Approaching an ML Problem:** Mulailah dari tujuan bisnis yang terukur, bangun baseline sederhana terlebih dahulu, pertimbangkan *human-in-the-loop*, dan lakukan analisis error secara iteratif.
2. **Prototype to Production (`joblib`):** Simpan seluruh objek `Pipeline` (preprocessing + model) agar prediksi setelah `joblib.load()` identik persis (`diff = 0.00e+00`, ukuran `2.24 KB`, akurasi `98.6%`).
3. **Custom Estimator:** Turunkan kelas dari `BaseEstimator` dan `TransformerMixin` serta gunakan `check_is_fitted()` sehingga transformer kustom (`IQRClipper`) dapat langsung dipakai dalam `Pipeline` dan dituning dengan `GridSearchCV` (`C=0.1, factor=2.5`, akurasi `97.9%`; sebagai catatan jujur, pada data *Breast Cancer* dengan regularisasi L2, model tanpa clipping juga sudah cukup tahan terhadap 14 spike outlier).
4. **Testing & Data Drift Monitoring:** Terapkan *shadow deployment* / *A-B testing* serta pantau pergeseran distribusi data menggunakan uji **Kolmogorov–Smirnov** dan **Population Stability Index (PSI)** (`Stable_A`: `0.024`, `Stable_B`: `0.018`, `Mild_Shift`: `0.228` *WARNING*, `Severe_Drift`: `1.253` *DRIFT ALERT*).
5. **Out-of-Core Learning:** Gunakan `.partial_fit()` pada `SGDClassifier` untuk melatih model secara *mini-batch* ketika data terlalu besar untuk memori (`61.8%` → `89.6%` setelah `1347` sampel Digits).
6. **Where to Go From Here:** Rekomendasi pendalaman ke teori statistik, deep learning, paket khusus (`statsmodels`, `XGBoost`, `LightGBM`, `spaCy`, `MLflow`), dan proyek *end-to-end* / kompetisi.
