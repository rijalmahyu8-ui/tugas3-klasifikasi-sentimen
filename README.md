# Tugas 3 - Klasifikasi Sentimen Ulasan E-Commerce Berbahasa Indonesia

**Nama :** Mahyu Rijal
**NIM  :** 25146025

## Deskripsi
Klasifikasi sentimen ulasan e-commerce berbahasa Indonesia (dataset dan preprocessing sama dengan Tugas 2) menggunakan fitur **TF-IDF** dan tiga model:

1. Naive Bayes (MultinomialNB)
2. Logistic Regression
3. Support Vector Machine (SVM, LinearSVC)

Evaluasi: Accuracy, Precision, Recall, F1-Score, Confusion Matrix, serta perbandingan model. Data dibagi 80% training dan 20% testing (stratified, `random_state=42`).

## Isi Repository
| File | Keterangan |
|---|---|
| `Tugas3_Klasifikasi_Sentimen.ipynb` | Notebook utama (seluruh proses + pembuatan laporan PDF) |
| `hasil_preprocessing_sentimen.csv` | Dataset hasil preprocessing Tugas 2 |
| `requirements.txt` | Daftar library |
| `output/` | Hasil: tabel evaluasi, gambar confusion matrix, grafik perbandingan, laporan PDF |

## Cara Menjalankan
```bash
pip install -r requirements.txt
jupyter notebook Tugas3_Klasifikasi_Sentimen.ipynb
```
Jalankan semua sel (Run All). Pastikan `TEXT_COL` (`review_preprocessed`) dan `LABEL_COL` (`sentimen`; 0 = negatif, 1 = positif) pada sel konfigurasi sesuai dataset.
