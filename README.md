# Prediksi Pembatalan Pemesanan Hotel

Final Project Data Science, AMJS 2027 IT Division BINUS.
Steven Widinata · NIM 2902577462 · Area kerja: Data Science (DS)

**Buka notebook di Colab:**
https://colab.research.google.com/github/stevenwidinata-sys/DSC_STEVEN_WIDINATA_2902577462/blob/main/DS_STEVEN_WIDINATA_2902577462.ipynb

## Ringkasan
Model klasifikasi yang memperkirakan, pada saat pemesanan dibuat, peluang sebuah pemesanan hotel akan dibatalkan. Tim *revenue management* bisa memakai peluang ini untuk mengatur overbooking per tanggal dan memprioritaskan tindakan pada pemesanan berisiko tinggi.

## Isi repository
| File | Keterangan |
|---|---|
| `DS_STEVEN_WIDINATA_2902577462.ipynb` | Laporan lengkap (Google Colab notebook) |
| `data/hotel_bookings.csv` | Dataset (salinan dari Kaggle, lihat bagian Dataset) |
| `requirements.txt` | Versi library yang dipakai saat notebook dijalankan lokal |

## Dataset
[Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) di Kaggle (119.390 pemesanan, 32 kolom), berasal dari Antonio, N., de Almeida, A., & Nunes, L. (2019). *Hotel booking demand datasets.* Data in Brief, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126 (lisensi CC BY 4.0).

Salinan file disimpan di `data/` supaya notebook bisa dijalankan tanpa login atau API key Kaggle.

## Menjalankan
- **Colab:** buka link di atas, lalu *Runtime → Run all* (sekitar 10–15 menit).
- **Lokal:**
  ```bash
  python -m venv .venv
  .venv/Scripts/activate        # Windows; di macOS/Linux: source .venv/bin/activate
  pip install -r requirements.txt
  jupyter nbconvert --to notebook --execute --inplace DS_STEVEN_WIDINATA_2902577462.ipynb
  ```
