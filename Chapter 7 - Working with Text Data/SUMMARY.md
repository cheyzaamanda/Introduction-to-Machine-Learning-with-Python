# Chapter 7 — Working with Text Data (Summary)

[← Back to Main README](../README.md) · [Open Notebook](Chapter_7_Working_with_Text_Data.ipynb)

## English Summary

This chapter shows how unstructured text is transformed into sparse numerical feature matrices that classical `scikit-learn` models can consume. Beginning with **Bag-of-Words** via `CountVectorizer`, it demonstrates vocabulary construction on training data only (`fit_transform` vs. `transform` to prevent data leakage), **stopword removal**, **word n-grams** (`ngram_range=(1, 2)`), **character n-grams** (`analyzer="char"`, `ngram_range=(3, 5)`), and **TF-IDF weighting** (`TfidfVectorizer`). It then builds end-to-end text classifiers with **Multinomial Naive Bayes**, **Logistic Regression**, `Pipeline`, and `GridSearchCV`, visualizes the top negative vs. positive Logistic Regression TF-IDF coefficients, and introduces unsupervised **topic modeling** using **Latent Dirichlet Allocation (LDA)**.

| Concept / Method | Observed Result (Toy Corpus) |
| --- | --- |
| `CountVectorizer` (BoW) | Training `(12, 25)`, Testing `(4, 25)` |
| Stopwords (`stop_words="english"`) | Vocabulary shrinks `(12, 25)` → `(12, 19)` |
| Word n-grams `(1, 2)` | Feature matrix expands to `(12, 61)` |
| Character n-grams `(3, 5)` | Feature matrix expands to `(12, 508)` |
| `TfidfVectorizer` + `MultinomialNB` / `LogReg` | Baseline Test Acc `0.25` (4-sample test split) |
| `Pipeline` + `GridSearchCV` (`cv=3`) | Best params `C=0.1, min_df=2, ngram_range=(1, 1)` → Test Acc `0.50` |
| Coefficient inspection + bar chart | Strongest negative weights: `terrible` (`-0.060`), `bad` (`-0.056`) |
| `LatentDirichletAllocation` (`n_components=3`) | Matrix `(12, 42)`, 3 latent topics extracted (sports/tech/food overlap on 12 short docs) |

> **Note:** The 16-sentence review corpus and 12-sentence topic corpus are intentionally minimal toy examples for learning `scikit-learn` text workflows offline. Because only 12 training reviews are available, `min_df=2` removes unique sentiment words (causing stopwords to appear in positive weights and mixed topics in LDA); larger real-world corpora (e.g., IMDb or 20 Newsgroups) yield far stronger accuracy and cleaner topic separation.

## Ringkasan Bab (Bahasa Indonesia)

Bab ini membahas cara mengubah data teks tidak terstruktur menjadi representasi matriks numerik (*sparse matrix*) agar dapat diproses oleh algoritma Machine Learning di `scikit-learn`.

**Poin-Poin Utama:**
1. **Preventing Data Leakage:** Gunakan `fit_transform()` hanya pada data training dan `transform()` pada data testing agar vocabulary tidak bocor dari test set.
2. **Bag-of-Words & Stopwords:** `CountVectorizer` menghitung kemunculan kata; penghapusan *stopwords* bahasa Inggris memangkas fitur dari `25` menjadi `19` pada data training.
3. **Word & Character n-Grams:** Menangkap konteks lokal dengan kombinasi kata (`ngram_range=(1, 2)` → `61` fitur) maupun karakter (`analyzer="char"`, `ngram_range=(3, 5)` → `508` fitur).
4. **TF-IDF:** `TfidfVectorizer` menurunkan bobot kata yang terlalu sering muncul lintas dokumen dan menonjolkan kata yang lebih informatif.
5. **Klasifikasi & Tuning:** Menggabungkan preprocessing dan model (`MultinomialNB`, `LogisticRegression`) di dalam `Pipeline`, lalu mencari kombinasi hyperparameter terbaik menggunakan `GridSearchCV`.
6. **Interpretasi Koefisien:** Visualisasi *horizontal bar chart* memperlihatkan fitur dengan bobot koefisien paling positif vs. paling negatif (`terrible`: `-0.060`, `bad`: `-0.056`).
7. **Topic Modeling (LDA):** `LatentDirichletAllocation` menemukan topik secara *unsupervised* berdasarkan kelompok kata yang sering muncul bersama tanpa label manual.

**Perbaikan dari versi sebelumnya:** Memperbaiki blok markdown yang terpotong/belum tertutup, mengonversi 3 blok kode *markdown* menjadi *code cell* asli (`Stopwords`, `Word n-Grams`, `Character n-Grams`), menambahkan `zero_division=0` pada `classification_report`, menambahkan grafik visualisasi koefisien TF-IDF, mengeksekusi seluruh 19 sel kode secara berurutan tanpa error, serta melengkapi ringkasan bab ini.
