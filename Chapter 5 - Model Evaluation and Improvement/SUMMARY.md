# Chapter 5 — Model Evaluation and Improvement (Summary)

[← Back to Main README](../README.md) · [Open Notebook](Chapter_5_Model_Evaluation_and_Improvement.ipynb)

## English Summary

This chapter moves beyond a single train–test split to rigorous **model evaluation**, **hyperparameter tuning**, and **metric selection**. It compares **K-Fold**, **Stratified K-Fold**, **Leave-One-Out (LOOCV)**, and **Shuffle-Split** cross-validation strategies, then tunes model configurations systematically using **Grid Search (`GridSearchCV`)** and **Randomized Search (`RandomizedSearchCV`)**. For model assessment—especially under **imbalanced datasets**—it introduces the **confusion matrix**, **precision**, **recall**, **F1-score**, **ROC curve & AUC**, **Precision–Recall curve**, and core **regression metrics**.

**Topics Covered in the Notebook:**
- Train–test split vs. cross-validation strategies (Stratified K-Fold, LOOCV, Shuffle-Split)
- Hyperparameter tuning with Grid Search and Randomized Search
- Classification metrics: confusion matrix, precision, recall, F1-score
- Threshold analysis: ROC–AUC and Precision–Recall curves
- Regression metrics & handling imbalanced datasets

## Ringkasan Bab (Bahasa Indonesia)

Bab ini membahas metodologi **evaluasi yang ketat** dan **peningkatan performa model** agar hasil pengujian benar-benar mencerminkan kinerja di dunia nyata.

**Poin-Poin Utama:**
1. **Cross-Validation:** Evaluasi lebih stabil dibanding satu kali *train–test split*; *Stratified K-Fold* menjaga proporsi kelas, *LOOCV* memakai satu sampel uji per iterasi, dan *Shuffle-Split* melakukan pembagian acak berulang.
2. **Hyperparameter Tuning:** *Grid Search* mencoba seluruh kombinasi parameter pada kisi, sedangkan *Randomized Search* mencuplik kombinasi secara acak untuk ruang pencarian yang lebih besar.
3. **Metrik Klasifikasi:** *Confusion matrix*, *precision*, *recall*, *F1-score*, *ROC–AUC*, dan kurva *Precision–Recall* memberikan gambaran jauh lebih akurat daripada sekadar *accuracy*—terutama pada **imbalanced datasets**.
4. **Metrik Regresi:** Mengukur besarnya kesalahan prediksi kontinu dari berbagai sudut pandang.
