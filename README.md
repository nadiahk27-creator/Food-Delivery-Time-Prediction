# Food-Delivery-Time-Prediction
Analisis operasional end-to-end pada 1.000 data pengiriman makanan untuk mengidentifikasi faktor keterlambatan, mengevaluasi kepatuhan SLA 60 menit, serta menyusun rekomendasi bisnis strategis menggunakan Python &amp; Tableau.

# Prediksi Waktu Pengiriman Makanan (Food Delivery Time Prediction)

![Status](https://img.shields.io/badge/Status-Selesai-brightgreen)
![Tools](https://img.shields.io/badge/Tools-Python%20%7C%20Tableau%20%7C%20Colab-blue)
![Dataset](https://img.shields.io/badge/Dataset-1.000%20Baris-orange)

Analisis operasional *end-to-end* untuk mengidentifikasi akar masalah keterlambatan pengiriman makanan, mengevaluasi kepatuhan terhadap standar **SLA 60 menit**, dan merumuskan rekomendasi bisnis strategis berbasis data guna meningkatkan akurasi estimasi waktu tiba (*ETA*).

---

## Ringkasan Proyek
| Detail | Keterangan |
| :--- | :--- |
| **Penulis** | Nadiah Khoiroh |
| **Program** | Data Analytics Bootcamp — Dibimbing.id (November 2026) |
| **Sumber Data** | [Food Delivery Time Prediction (Kaggle)](https://www.kaggle.com/) — 1.000 transaksi |
| **Tools** | Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`), Google Colab, Tableau Public, Google Slides |

---

## Latar Belakang & Permasalahan Bisnis
Dengan rata-rata tingkat keterlambatan (*delay rate*) mencapai **41,5% (>60 menit)**, analisis ini difokuskan untuk menjawab tiga pertanyaan utama:
1. Faktor operasional mana yang paling memengaruhi durasi pengiriman (`distance_km`, `preparation_time_min`, atau `courier_experience_yrs`)?
2. Bagaimana dampak kondisi eksternal (`weather`, `traffic_level`, `time_of_day`) dan jenis kendaraan (`vehicle_type`) terhadap waktu tempuh?
3. Segmen pesanan mana yang memiliki risiko keterlambatan tertinggi, serta langkah operasional apa yang paling efektif untuk meningkatkan kepatuhan SLA?

---

## Pembersihan Data & *Feature Engineering*
* **Kondisi Awal:** 1.000 baris × 9 kolom (0 data duplikat).
* **Penanganan *Missing Values*:** Mengisi 3% nilai kosong acak pada 4 kolom menggunakan imputasi **Median** (data numerik) dan **Modus** (data kategorikal).
* **Penanganan *Outliers*:** Mempertahankan 6 *outlier* ekstrem berdasarkan metode IQR (122–153 menit) karena merupakan skenario nyata yang valid (jarak >14 km, kondisi hujan, dan lalu lintas padat).
* **Penambahan 4 Fitur Baru (Total 13 Kolom):**
  * `transit_time_min` — Durasi perjalanan kurir di jalan
  * `avg_speed_kmh` — Efisiensi kecepatan armada (`distance_km` ÷ durasi perjalanan dalam jam)
  * `distance_category` — Kategori jarak: **Pendek** (≤5 km), **Sedang** (5–12 km), **Jauh** (>12 km)
  * `delivery_status` — Status SLA: **Tepat Waktu** (≤60 menit) vs. **Terlambat** (>60 menit)

---

## Temuan Utama (*Key Insights*)

### 1. Performa Operasional Keseluruhan
* Rata-rata durasi pengiriman: **56,73 menit** (jarak rata-rata **10,06 km**, kecepatan armada **15,12 km/jam**).
* **70% dari total waktu pengiriman** dihabiskan di jalan (**39,75 menit** waktu tempuh vs. **16,98 menit** waktu persiapan dapur).

### 2. Jarak sebagai Pemicu Utama Keterlambatan
Durasi pengiriman meningkat signifikan dari sekitar **28 menit (1 km)** menjadi **87 menit (20 km)**:

| Kategori Jarak | Jumlah Pesanan | Tingkat Keterlambatan (>60 menit) | Tingkat Risiko |
| :--- | :---: | :---: | :---: |
| **Pendek (≤5 km)** | 248 | 3,63% | Rendah |
| **Sedang (5–12 km)** | 350 | 21,14% | Sedang |
| **Jauh (>12 km)** | 402 | **82,59%** | **Sangat Tinggi** |

### 3. Dampak Cuaca & Kepadatan Lalu Lintas
* Kombinasi **Hujan + Lalu Lintas Padat** mencatat rata-rata durasi pengiriman terlama, yakni **77,05 menit**.
* Pada kondisi **Bersalju (*Snowy*)**, seluruh tingkat lalu lintas melewati batas SLA 60 menit (**61,93–71,73 menit**).

---

## Rekomendasi Bisnis Strategis

| Inisiatif | Detail Tindakan | Target Keberhasilan | Timeline | Prioritas |
| :--- | :--- | :--- | :---: | :---: |
| **Penyesuaian ETA Dinamis** | Menambahkan jeda waktu (*buffer*) 15–20 menit untuk pesanan >12 km dan saat hujan | Akurasi ETA ≥ 90% | Minggu 1 | **P1** |
| **Pembatasan Radius Cuaca Buruk** | Membatasi radius pengiriman maksimal 12 km saat salju atau hujan deras & macet | Penurunan *Delay Rate* ≥ 25% | Minggu 2 | **P1** |
| ***Just-in-Time* (JIT) Dispatch** | Menyesuaikan penugasan kurir berdasarkan kesiapan pesanan di restoran | Penurunan *Idle Time* ≥ 5 menit | Minggu 3 | **P2** |
| **Optimalisasi Armada & Insentif** | Memberikan insentif jam sibuk dan memprioritaskan kendaraan roda dua | Penurunan *Outlier* (>120 mnt) ≥ 50% | Minggu 2 | **P3** |

---

## Pratinjau Dashboard
![Dashboard Prediksi Waktu Pengiriman Makanan](screenshots/dashboard-preview.png)

*(Ganti tautan gambar di atas dengan nama file tangkapan layar dashboard kamu di dalam folder `screenshots/`)*

---

## Struktur Repositori
```text
├── screenshots/                        # Grafik visualisasi Python & tangkapan layar dashboard
├── Food_Delivery_EDA.ipynb             # Notebook Python (cleaning, feature engineering, EDA)
├── Food_Delivery_Time_Prediction.pdf   # Slide presentasi lengkap proyek
├── Food_Delivery_Dataset.csv           # Dataset yang digunakan
└── README.md                           # Dokumentasi utama proyek
