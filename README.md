# 🚖 Chicago Taxi Data Analytics (BigQuery & Python)

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python)
![Google BigQuery](https://img.shields.io/badge/Google_BigQuery-Enabled-orange?style=for-the-badge&logo=googlecloud)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas)

## 📋 Tentang Proyek
Repositori ini berisi proyek **Exploratory Data Analysis (EDA)** yang mendalam terhadap dataset publik `bigquery-public-data.chicago_taxi_trips.taxi_trips`. 

Tujuan utama dari proyek ini adalah untuk mensimulasikan peran seorang Data Analyst/Engineer dalam mengolah data berskala besar (Big Data) langsung dari *cloud data warehouse* untuk menjawab pertanyaan bisnis strategis terkait mobilitas perkotaan.

## 🛠️ Tech Stack
* **Data Warehouse:** Google BigQuery (SQL Standard)
* **Environment:** Google Colab / Jupyter Notebook
* **Bahasa Pemrograman:** Python
* **Libraries:** `google-cloud-bigquery`, `pandas`, `seaborn`, `matplotlib`

## 📊 Key Insights & Visualisasi

Berikut adalah temuan utama berdasarkan analisis data tahun 2019-2023:

### 1. Durasi Perjalanan: Mitos Kemacetan Senin
> **Insight:** Meskipun rata-rata durasi perjalanan di hari Senin lebih tinggi karena adanya *outliers* (kemacetan parah), nilai median (tengah) durasi perjalanan antara hari Senin dan Sabtu relatif stabil di angka ~10 menit (600 detik).

![Analisis Durasi](images/image_senin_sabtu.png)

### 2. Rute Terpadat (Top Routes 2023)
> **Insight:** Aktivitas taksi sangat terpusat secara lokal. Rute dengan volume tertinggi adalah perjalanan jarak pendek di dalam **Area 8 (Near North Side)** dan koneksi menuju pusat bisnis **Area 32 (The Loop)** serta Bandara.

![Analisis Rute Terpadat](images/image_rute.png)

### 3. Pola Pembayaran & Tips
> **Insight:** Terdapat korelasi kuat antara metode pembayaran dan besaran tip. Penumpang yang menggunakan **Credit Card** atau **Mobile App** cenderung memberikan tip yang signifikan dibandingkan pengguna tunai atau prabayar.

![Analisis Pembayaran](images/image_payment.png)

## 🚀 Cara Menjalankan Proyek

1.  **Clone Repositori**
    ```bash
    git clone [https://github.com/aDJi2003/bigquery-taxi-analytics.git](https://github.com/aDJi2003/bigquery-taxi-analytics.git)
    ```
2.  **Persiapan Google Cloud**
    * Pastikan Anda memiliki akun Google Cloud Platform (GCP).
    * Buat Project baru dan aktifkan BigQuery API.
    * Ganti `project_id` di dalam notebook dengan Project ID milik Anda.
3.  **Jalankan Notebook**
    * Buka file `.ipynb` menggunakan Google Colab atau Jupyter Notebook lokal.
    * Lakukan autentikasi akun Google saat diminta.

## 📂 Struktur File
* `Chicago_Taxi_Insights.ipynb`: Notebook utama berisi query SQL dan visualisasi Python.
* `images/`: Folder berisi hasil visualisasi grafik.
* `README.md`: Dokumentasi proyek.

---
*Dataset provided by City of Chicago via Google BigQuery Public Data.*
