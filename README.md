# Prediksi Waktu Pengiriman Makanan (Food Delivery Time Prediction)

![Status](https://img.shields.io/badge/Status-Selesai-brightgreen)
![Tools](https://img.shields.io/badge/Tools-Python%20%7C%20Tableau%20%7C%20Colab-blue)
![Dataset](https://img.shields.io/badge/Dataset-1.000%20Baris-orange)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1HW5VDznfc7Pgo0oWQdmv_c1v0aGyp7S6#scrollTo=PyMMoCnHcfSJ)
[![Tableau Dashboard](https://img.shields.io/badge/Dashboard-Tableau%20Public-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/views/Takehometest_17957478830260/Dashboard12?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

Analisis operasional *end-to-end* untuk mengidentifikasi akar masalah keterlambatan pengiriman makanan, mengevaluasi kepatuhan terhadap standar **SLA 60 menit**, dan merumuskan rekomendasi bisnis strategis berbasis data guna meningkatkan akurasi estimasi waktu tiba (*ETA*).

---

## Ringkasan Proyek
| Detail | Keterangan |
| :--- | :--- |
| **Penulis** | Nadiah Khoiroh |
| **Program** | Data Analytics Bootcamp — Dibimbing.id (November 2026) |
| **Sumber Data** | [Food Delivery Time Prediction (Kaggle)]([https://www.kaggle.com/](https://www.kaggle.com/datasets/denkuznetz/food-delivery-time-prediction)) — 1.000 transaksi |
| **Tools** | Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`), Google Colab, Tableau Public, Google Slides |

---

## Latar Belakang & Permasalahan Bisnis
Dengan rata-rata tingkat keterlambatan (*delay rate*) mencapai **41,5% (>60 menit)**, analisis ini difokuskan untuk menjawab tiga pertanyaan utama:
1. Faktor operasional mana yang paling memengaruhi durasi pengiriman (`distance_km`, `preparation_time_min`, atau `courier_experience_yrs`)?
2. Bagaimana dampak kondisi eksternal (`weather`, `traffic_level`, `time_of_day`) dan jenis kendaraan (`vehicle_type`) terhadap waktu tempuh?
3. Segmen pesanan mana yang memiliki risiko keterlambatan tertinggi, serta langkah operasional apa yang paling efektif untuk meningkatkan kepatuhan SLA?

---

## Alur Kerja & Metodologi Analisis (*Step-by-Step Process*)
Seluruh proses pengolahan data dan kode Python dapat dilihat secara langsung melalui [Google Colab Notebook di sini](https://colab.research.google.com/drive/1HW5VDznfc7Pgo0oWQdmv_c1v0aGyp7S6?usp=sharing).

### 1. Data Loading & Initial Inspection
* Mengambil dataset langsung melalui `kagglehub` (1.000 baris × 9 kolom).
* Memeriksa tipe data, statistik deskriptif, duplikasi (0 duplikat), serta distribusi awal variabel numerik dan kategorikal untuk memahami konteks bisnis data.

### 2. Data Cleaning & Keputusan Penanganan Anomali
* **Imputasi *Missing Values* (bukan *drop*):** Ditemukan 3% nilai kosong acak pada 4 fitur (`Weather`, `Traffic_Level`, `Time_of_Day`, dan `Courier_Experience_yrs`) yang tersebar di baris yang berbeda. Alih-alih menghapus baris (yang berisiko menghilangkan banyak informasi dari total 1.000 data), nilai kosong diisi menggunakan **Median** untuk numerik (lebih tahan terhadap *skewness*/ekstrem) dan **Modus** untuk kategorikal.
* **Mempertahankan *Outliers* (IQR):** Terdeteksi 6 *outlier* ekstrem pada `delivery_time_min` (122–153 menit). Setelah ditelusuri, seluruhnya adalah **kasus operasional yang valid** (jarak >14 km, kondisi hujan, dan lalu lintas padat), sehingga dipertahankan agar model dan evaluasi risiko SLA tetap mencerminkan realitas di lapangan.

### 3. *Feature Engineering* (9 → 13 Kolom)
Untuk memperkaya sudut pandang bisnis, ditambahkan 4 fitur turunan baru:
* `transit_time_min` — Memisahkan waktu tempuh kurir di jalan dari waktu persiapan dapur agar *bottleneck* terlihat jelas.
* `avg_speed_kmh` — Mengukur efisiensi kecepatan armada (`distance_km` ÷ waktu tempuh dalam jam).
* `distance_category` — Segmentasi jarak: **Pendek** (≤5 km), **Sedang** (5–12 km), dan **Jauh** (>12 km).
* `delivery_status` — Label kepatuhan SLA: **Tepat Waktu** (≤60 menit) vs. **Terlambat** (>60 menit).

### 4. Exploratory Data Analysis (EDA) & Validasi Hipotesis
* **Analisis Korelasi:** Mengukur kekuatan hubungan antar fitur numerik terhadap `delivery_time_min` untuk memisahkan faktor dominan dan faktor minor.
* **Analisis Segmentasi & Kombinasi Faktor:** Menggabungkan variabel `distance_category`, `weather`, dan `traffic_level` untuk memetakan skenario dengan risiko keterlambatan tertinggi.

---

## Temuan Utama (*Key Insights*)

### 1. Performa Operasional Keseluruhan
* Rata-rata durasi pengiriman: **56,73 menit** (jarak rata-rata **10,06 km**, kecepatan armada **15,12 km/jam**).
* **70% dari total waktu pengiriman** dihabiskan di jalan (**39,75 menit** waktu tempuh vs. **16,98 menit** waktu persiapan dapur).

### 2. Jarak sebagai Pemicu Utama Keterlambatan
Terdapat korelasi kuat (**0,78**) antara jarak (`distance_km`) dan durasi pengiriman (`delivery_time_min`), yang meningkat dari sekitar **28 menit (1 km)** menjadi **87 menit (20 km)**:

| Kategori Jarak | Jumlah Pesanan | Tingkat Keterlambatan (>60 menit) | Tingkat Risiko |
| :--- | :---: | :---: | :---: |
| **Pendek (≤5 km)** | 248 | 3,63% | Rendah |
| **Sedang (5–12 km)** | 350 | 21,14% | Sedang |
| **Jauh (>12 km)** | 402 | **82,59%** | **Sangat Tinggi** |

<img width="679" height="386" alt="image" src="https://github.com/user-attachments/assets/b7d3ce89-fe67-4e5d-8487-7af5fece8c0b" />

### 3. Dampak Cuaca & Kepadatan Lalu Lintas
* Kombinasi **Hujan + Lalu Lintas Padat** mencatat rata-rata durasi pengiriman terlama, yakni **77,05 menit**.
* Pada kondisi **Bersalju (*Snowy*)**, seluruh tingkat lalu lintas melewati batas SLA 60 menit (**61,93–71,73 menit**).

<img width="680" height="388" alt="image" src="https://github.com/user-attachments/assets/da818d70-d079-458f-a313-3009428fad42" />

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
Visualisasi interaktif dan dashboard lengkap dapat dieksplorasi secara langsung melalui [Tableau Public di sini](https://public.tableau.com/views/Takehometest_17957478830260/Dashboard12?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link).

[Dashboard Prediksi Waktu Pengiriman Makanan] <img width="776" height="422" alt="image" src="https://github.com/user-attachments/assets/d297596b-1f7c-4d05-8144-2ddbf128773b" />


---

## Struktur Repositori
```text
├── Food_Delivery_EDA.ipynb             # Notebook Python (cleaning, feature engineering, EDA)
├── Food_Delivery_Time_Prediction.pdf   # Slide presentasi lengkap proyek
├── Food_Delivery_Dataset.csv           # Dataset yang digunakan
└── README.md                           # Dokumentasi utama proyek
