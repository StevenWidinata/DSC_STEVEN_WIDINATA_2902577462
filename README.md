# Prediksi Pembatalan Pemesanan Hotel

Final Project Data Science, AMJS 2027 IT Division BINUS.
Steven Widinata · NIM 2902577462 · Area kerja: Data Science (DS)

**Buka notebook di Colab (bisa diakses siapa saja, tanpa login):**
https://colab.research.google.com/github/StevenWidinata/DSC_STEVEN_WIDINATA_2902577462/blob/main/DS_STEVEN_WIDINATA_2902577462.ipynb

## Ringkasan
Model klasifikasi yang memperkirakan, pada saat pemesanan dibuat, peluang sebuah pemesanan hotel akan dibatalkan. Tim *revenue management* bisa memakai peluang ini untuk mengatur overbooking per tanggal dan memprioritaskan tindakan pada pemesanan berisiko tinggi.

| | |
|---|---|
| Data | 119.390 pemesanan → 87.228 setelah dibersihkan (duplikat, baris tidak valid, kolom leakage dibuang) |
| Model dibandingkan | Dummy baseline, Logistic Regression, Decision Tree, Random Forest, XGBoost, LightGBM (5-fold stratified CV) |
| Tuning | GridSearchCV (Logistic Regression), RandomizedSearchCV (Random Forest, LightGBM), validation curve, tuning threshold |
| Model final | LightGBM hasil tuning |
| Hasil di data test | ROC-AUC 0,915 · PR-AUC 0,804 · threshold 0,35: recall 80%, precision 67%, F1 0,732 |
| Kalibrasi | Total pembatalan yang diperkirakan meleset 0,4% dari kenyataan |
| Faktor utama | Lead time, agen/segmen online, negara, permintaan parkir, special request, riwayat pembatalan, harga |

Notebook juga menguji ketahanan model: dilatih dengan data 2015–2016 dan diuji pada 2017, ROC-AUC turun ke 0,844. Model tanpa tiga fitur yang mungkin tercatat setelah pemesanan juga mendapat 0,844. Keduanya dibahas di notebook sebagai keterbatasan.

## Isi notebook
| Bagian | Rubrik |
|---|---|
| 1. Business problem & tujuan prediksi | Business problem |
| 2. Setup & load data (+ kamus data) | |
| 3. Exploratory Data Analysis | EDA & insight |
| 4. Data cleansing & preparation | Cleansing / preparation & alasannya |
| 5. Strategi cross validation | Cross validation |
| 6. Modelling: membandingkan 5 algoritme + baseline | Modelling, lebih dari 1 algoritme |
| 7. Hyperparameter tuning | Tuning & penjelasannya |
| 8. Model evaluation | Evaluasi & alasan pemilihan metrik |
| 9. Feature importance (gain, permutation, SHAP) | Feature importance & penjelasannya |
| 10. Kesimpulan & rekomendasi bisnis | |

## Isi repository
| File | Keterangan |
|---|---|
| `DS_STEVEN_WIDINATA_2902577462.ipynb` | Laporan lengkap (Google Colab notebook), semua output sudah tersimpan |
| `data/hotel_bookings.csv` | Dataset (salinan dari Kaggle, lihat bagian Dataset) |
| `requirements.txt` | Versi library yang dipakai saat notebook dijalankan lokal |

## Dataset
[Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) di Kaggle (119.390 pemesanan, 32 kolom), berasal dari Antonio, N., de Almeida, A., & Nunes, L. (2019). *Hotel booking demand datasets.* Data in Brief, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126 (lisensi CC BY 4.0).

Salinan file disimpan di `data/` supaya notebook bisa dijalankan tanpa login atau API key Kaggle.

## Menjalankan
- **Colab:** buka link di atas, lalu *Runtime → Run all* (sekitar 40 menit di Colab gratis dengan 2 CPU, sebagian besar untuk tuning; sudah diuji tanpa error pada 6 Desember 2026).
- **Lokal:**
  ```bash
  python -m venv .venv
  .venv/Scripts/activate        # Windows; di macOS/Linux: source .venv/bin/activate
  pip install -r requirements.txt
  jupyter nbconvert --to notebook --execute --inplace DS_STEVEN_WIDINATA_2902577462.ipynb
  ```
  Di laptop 12 core waktu jalannya sekitar 11 menit.
