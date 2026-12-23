# Introduction to Machine Learning with Python

Code reproduction, structured theoretical explanations, and per-chapter summaries based on ***Introduction to Machine Learning with Python: A Guide for Data Scientists*** by **Andreas C. Müller** and **Sarah Guido** (O'Reilly Media).

> **EN:** All 8 chapters of the book are covered with runnable Jupyter notebooks, theoretical explanations, per-chapter bilingual summaries (`SUMMARY.md`), and high-level diagrams. Chapters 1–6 preserve the original iterative coursework notebooks committed on September 24, 2026; Chapter 7 was cleaned up, executed end-to-end with a coefficient visualization, and summarized; and Chapter 8 was added with executed production-ML demonstrations.
>
> **ID:** Seluruh **8 bab** buku dicakup melalui Jupyter notebook yang dapat dijalankan, penjelasan teori, ringkasan bilingual (`SUMMARY.md`) di setiap folder bab, serta diagram alur utama. Bab 1–6 mempertahankan notebook asli hasil pengerjaan bertahap (24 September 2026); Bab 7 diperbaiki formatnya, dieksekusi penuh beserta grafik koefisien TF-IDF, dan dilengkapi ringkasan; Bab 8 ditambahkan lengkap dengan eksperimen *production ML* yang telah dijalankan.

---

## Book Roadmap & Machine Learning Workflow

![Book Roadmap](assets/book_roadmap.png)

![End-to-End Machine Learning Workflow](assets/ml_workflow.png)

---

## Chapters & Navigation

| Chapter | Topic | Notebook | Summary | Status |
| :---: | --- | --- | --- | --- |
| **Ch 1** | Introduction | [Chapter_1_Introduction.ipynb](Chapter%201%20-%20Introduction/Chapter_1_Introduction.ipynb) | [SUMMARY.md](Chapter%201%20-%20Introduction/SUMMARY.md) | Complete |
| **Ch 2** | Supervised Learning | [Chapter_2_Supervised_Learning.ipynb](Chapter%202%20-%20Supervised%20Learning/Chapter_2_Supervised_Learning.ipynb) | [SUMMARY.md](Chapter%202%20-%20Supervised%20Learning/SUMMARY.md) | Complete |
| **Ch 3** | Unsupervised Learning and Preprocessing | [Chapter_3_Unsupervised_Learning_and_Preprocessing.ipynb](Chapter%203%20-%20Unsupervised%20Learning%20and%20Preprocessing/Chapter_3_Unsupervised_Learning_and_Preprocessing.ipynb) | [SUMMARY.md](Chapter%203%20-%20Unsupervised%20Learning%20and%20Preprocessing/SUMMARY.md) | Complete |
| **Ch 4** | Representing Data and Engineering Features | [Chapter_4_Representing_Data_and_Engineering_Features.ipynb](Chapter%204%20-%20Representing%20Data%20and%20Engineering%20Features/Chapter_4_Representing_Data_and_Engineering_Features.ipynb) | [SUMMARY.md](Chapter%204%20-%20Representing%20Data%20and%20Engineering%20Features/SUMMARY.md) | Complete |
| **Ch 5** | Model Evaluation and Improvement | [Chapter_5_Model_Evaluation_and_Improvement.ipynb](Chapter%205%20-%20Model%20Evaluation%20and%20Improvement/Chapter_5_Model_Evaluation_and_Improvement.ipynb) | [SUMMARY.md](Chapter%205%20-%20Model%20Evaluation%20and%20Improvement/SUMMARY.md) | Complete |
| **Ch 6** | Algorithm Chains and Pipelines | [Chapter_6_Algorithm_Chains_and_Pipelines.ipynb](Chapter%206%20-%20Algorithm%20Chains%20and%20Pipelines/Chapter_6_Algorithm_Chains_and_Pipelines.ipynb) | [SUMMARY.md](Chapter%206%20-%20Algorithm%20Chains%20and%20Pipelines/SUMMARY.md) | Complete |
| **Ch 7** | Working with Text Data | [Chapter_7_Working_with_Text_Data.ipynb](Chapter%207%20-%20Working%20with%20Text%20Data/Chapter_7_Working_with_Text_Data.ipynb) | [SUMMARY.md](Chapter%207%20-%20Working%20with%20Text%20Data/SUMMARY.md) | Fixed & Executed |
| **Ch 8** | Wrapping Up | [Chapter_8_Wrapping_Up.ipynb](Chapter%208%20-%20Wrapping%20Up/Chapter_8_Wrapping_Up.ipynb) | [SUMMARY.md](Chapter%208%20-%20Wrapping%20Up/SUMMARY.md) | Added & Executed |

---

## Chapter-by-Chapter General Summary (Ringkasan Umum Setiap Bab)

### Chapter 1 — Introduction
- **EN:** Introduces Machine Learning vs. traditional rule-based programming, supervised vs. unsupervised tasks, the Python scientific stack (`scikit-learn`, `numpy`, `scipy`, `pandas`, `matplotlib`), and walks through a full first classification workflow on the Iris dataset with `train_test_split` and K-Nearest Neighbors (KNN).
- **ID:** Memperkenalkan konsep dasar Machine Learning vs. pemrograman tradisional, perbedaan *supervised* dan *unsupervised learning*, ekosistem Python, serta contoh klasifikasi pertama menggunakan dataset Iris, pembagian *train–test*, dan algoritma KNN.

### Chapter 2 — Supervised Learning
- **EN:** Explores core classification and regression algorithms alongside generalization, overfitting, and underfitting: KNN, linear models (Ridge & Logistic Regression), Naive Bayes, Decision Trees, ensembles (Random Forest & Gradient Boosting), Kernelized SVMs (`C`, `gamma`), Neural Networks (MLP), and classifier uncertainty estimates (`decision_function`, `predict_proba`).
- **ID:** Membahas algoritma inti *supervised learning* beserta *trade-off* generalisasi, *overfitting*, dan *underfitting*: KNN, model linear (*Ridge* & *Logistic Regression*), *Naive Bayes*, *Decision Tree*, *ensemble* (*Random Forest* & *Gradient Boosting*), *Kernel SVM* (`C`, `gamma`), jaringan saraf (*MLP*), serta estimasi ketidakpastian (`decision_function`, `predict_proba`).

### Chapter 3 — Unsupervised Learning and Preprocessing
- **EN:** Covers preprocessing and feature scaling (and their impact on supervised accuracy), dimensionality reduction and manifold learning (**PCA**, **NMF**, **t-SNE**), and clustering (**K-Means**, **Agglomerative Clustering**, **DBSCAN**), plus the unique challenge of evaluating unlabeled learning.
- **ID:** Membahas *preprocessing* dan *scaling* (serta pengaruhnya pada model *supervised*), reduksi dimensi (**PCA**, **NMF**, **t-SNE**), dan *clustering* (**K-Means**, **Agglomerative Clustering**, **DBSCAN**), lengkap dengan tantangan evaluasi tanpa label.

### Chapter 4 — Representing Data and Engineering Features
- **EN:** Shows how data representation drives model quality: One-Hot Encoding for categorical variables, `ColumnTransformer` / `make_column_transformer`, binning/discretization, polynomial features, nonlinear transformations, feature selection (univariate, model-based, RFE), and domain/expert knowledge.
- **ID:** Menjelaskan mengapa representasi data sangat menentukan performa model: *One-Hot Encoding*, `ColumnTransformer`, *binning/discretization*, fitur polinomial, transformasi nonlinear, *feature selection* (univariat, berbasis model, RFE), dan peran *domain knowledge*.

### Chapter 5 — Model Evaluation and Improvement
- **EN:** Moves beyond a single split to **Cross-Validation** (K-Fold, Stratified K-Fold, LOOCV, Shuffle-Split), hyperparameter tuning (**Grid Search** & **Randomized Search**), classification metrics (confusion matrix, precision, recall, F1, ROC–AUC, Precision–Recall curve), regression metrics, and imbalanced-class evaluation.
- **ID:** Membahas evaluasi model yang lebih teoretis dan stabil melalui *cross-validation* (*Stratified K-Fold*, *LOOCV*, *Shuffle-Split*), *tuning* hyperparameter (*Grid Search* & *Randomized Search*), metrik klasifikasi (*confusion matrix*, *precision*, *recall*, *F1*, *ROC–AUC*, *PR curve*), metrik regresi, serta penanganan *imbalanced datasets*.

### Chapter 6 — Algorithm Chains and Pipelines
- **EN:** Uses `Pipeline` and `ColumnTransformer` to chain preprocessing, feature selection, and estimators into a single leak-free workflow compatible with cross-validation and `GridSearchCV` for both classification and regression tasks.
- **ID:** Menggunakan `Pipeline` dan `ColumnTransformer` untuk merangkai *preprocessing*, *feature selection*, dan model dalam satu alur rapi guna mencegah *data leakage* saat *cross-validation* dan *Grid Search*.

### Chapter 7 — Working with Text Data
- **EN:** Converts raw text into sparse numerical matrices via Bag-of-Words (`CountVectorizer`), stopword removal, word and character n-grams, and TF-IDF (`TfidfVectorizer`); trains `MultinomialNB` and `LogisticRegression` inside `Pipeline` + `GridSearchCV`; visualizes top positive/negative TF-IDF coefficients; and extracts latent topics using **LDA** (*Latent Dirichlet Allocation*).
- **ID:** Mengubah teks menjadi representasi numerik (*Bag-of-Words*, penghapusan *stopwords*, *word & character n-grams*, *TF-IDF*), melatih *Multinomial Naive Bayes* dan *Logistic Regression* melalui `Pipeline` + `GridSearchCV`, memvisualisasikan bobot koefisien kata paling positif/negatif, serta melakukan *topic modeling* menggunakan **LDA**.

### Chapter 8 — Wrapping Up
- **EN:** Connects research notebooks to production ML systems: framing problems around business metrics and simple baselines, full-pipeline serialization with **`joblib`**, writing a `scikit-learn`-compatible custom transformer (`IQRClipper` with `BaseEstimator`, `TransformerMixin`, `check_is_fitted`) tuned in `GridSearchCV`, monitoring **data drift** via KS tests and **PSI**, out-of-core streaming with `SGDClassifier.partial_fit`, and next-step learning resources.
- **ID:** Menjembatani eksperimen menuju sistem produksi: perumusan masalah berbasis metrik bisnis & baseline sederhana, serialisasi `Pipeline` dengan **`joblib`**, pembuatan *custom estimator* (`IQRClipper`) terintegrasi `GridSearchCV`, pemantauan *data drift* (uji KS & **PSI**), *out-of-core learning* (`SGDClassifier.partial_fit`), serta rekomendasi arah belajar selanjutnya.

---

## Repository Structure

```text
Introduction-to-Machine-Learning-with-Python/
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
├── assets/
│   ├── book_roadmap.png
│   └── ml_workflow.png
├── Chapter 1 - Introduction/
│   ├── Chapter_1_Introduction.ipynb
│   └── SUMMARY.md
├── Chapter 2 - Supervised Learning/
│   ├── Chapter_2_Supervised_Learning.ipynb
│   └── SUMMARY.md
├── Chapter 3 - Unsupervised Learning and Preprocessing/
│   ├── Chapter_3_Unsupervised_Learning_and_Preprocessing.ipynb
│   └── SUMMARY.md
├── Chapter 4 - Representing Data and Engineering Features/
│   ├── Chapter_4_Representing_Data_and_Engineering_Features.ipynb
│   └── SUMMARY.md
├── Chapter 5 - Model Evaluation and Improvement/
│   ├── Chapter_5_Model_Evaluation_and_Improvement.ipynb
│   └── SUMMARY.md
├── Chapter 6 - Algorithm Chains and Pipelines/
│   ├── Chapter_6_Algorithm_Chains_and_Pipelines.ipynb
│   └── SUMMARY.md
├── Chapter 7 - Working with Text Data/
│   ├── Chapter_7_Working_with_Text_Data.ipynb
│   └── SUMMARY.md
└── Chapter 8 - Wrapping Up/
    ├── Chapter_8_Wrapping_Up.ipynb
    └── SUMMARY.md
```

---

## Quick Start (How to Run Locally)

```bash
git clone https://github.com/cheyzaamanda/Introduction-to-Machine-Learning-with-Python.git
cd Introduction-to-Machine-Learning-with-Python

python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1
# macOS / Linux:        source .venv/bin/activate

pip install -r requirements.txt
jupyter lab
```

> All Chapter 7 and Chapter 8 notebooks execute **100% offline** using built-in `scikit-learn` datasets and self-contained synthetic corpora (no API keys or external downloads required). Optional extras (`mglearn`, `seaborn`, `graphviz`, `nltk`, `spacy`) are noted as comments in [`requirements.txt`](requirements.txt).

---

## References & License

- **Primary Book:** Müller, A. C., & Guido, S. (2016/2017). *Introduction to Machine Learning with Python: A Guide for Data Scientists*. O'Reilly Media.
- **Official Book Companion Code:** https://github.com/amueller/introduction_to_ml_with_python
- **Documentation:** https://scikit-learn.org/
- **License:** [MIT License](LICENSE) — Copyright (c) 2026 Cheyza Amanda.
