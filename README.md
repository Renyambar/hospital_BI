# 🏥 Business Intelligence & Data Warehouse - Rumah Sakit

Repositori ini berisi dokumentasi dan *source code* untuk proyek akhir (Final Project) mata kuliah Business Intelligence. Proyek ini membangun sebuah Data Warehouse dari database operasional (OLTP) rumah sakit, melakukan proses ETL (Extract, Transform, Load) menggunakan Pentaho, dan menyajikannya dalam bentuk *Dashboard* interaktif menggunakan Power BI.

## 👥 Anggota Kelompok
- Mohamat Fauzi Rohman       - 244107020
- M Firman Aditiasmara       - 244107020
- M. Adhitya Yusuf Al-Ayyubi - 244107020
- Mochamad Reza Firdaus      - 244107020
- Reny Ambarwati             - 244107020
- Sileysa Faedatul Nuraini   - 244107020

---

## 🛠️ Teknologi yang Digunakan
- **Database OLTP & DW:** PostgreSQL
- **ETL Tool:** Pentaho Data Integration (Spoon)
- **Business Intelligence Tool:** Power BI

---

## 📊 Arsitektur Data Warehouse
Proyek ini menggunakan **Star Schema** dengan 7 Tabel Dimensi dan 3 Tabel Fakta.

### Tabel Dimensi (Dimensions)
1.  `dim_patient` (Menerapkan SCD Type 0, 1, dan 2)
2.  `dim_provider`
3.  `dim_organization`
4.  `dim_payer`
5.  `dim_encounter_type`
6.  `dim_reason`
7.  `dim_date` (Data master tanggal 1900 - 2030)

### Tabel Fakta (Facts)
1.  `fact_encounter` *(Transactional Fact)*: Menyimpan detail setiap kunjungan pasien.
2.  `fact_claim_lifecycle` *(Accumulating Snapshot Fact)*: Menyimpan siklus hidup klaim dari tanggal penagihan hingga pelunasan.
3.  `fact_organization_monthly` *(Periodic Snapshot Fact)*: Menyimpan agregasi metrik rumah sakit per bulan.

### Implementasi Slowly Changing Dimension (SCD)
Pada tabel `dim_patient`, diterapkan ketiga tipe SCD:
- **Type 0 (Retain):** `patient_id`, `birth_date` (Tidak pernah berubah).
- **Type 1 (Overwrite):** `marital`, `race`, `ethnicity` (Ditimpa jika ada pembaruan).
- **Type 2 (Add Row):** `coverage_payer_name` (Menyimpan riwayat jika pasien berpindah asuransi, dilengkapi kolom `effective_start_date`, `effective_end_date`, dan `is_current`).

---

## 📸 Dokumentasi & Pembuktian (Screenshots)

### 1. Skema Database (Star Schema)
Berikut adalah visualisasi relasi antar tabel (Star Schema) pada Data Warehouse di PostgreSQL:
![Star Schema DW](assets/img/star_schema.png)
*(Keterangan: Gambar ini diambil dari fitur ERD di pgAdmin)*

### 2. Proses ETL (Pentaho Data Integration)
Berikut adalah bukti alur transformasi data menggunakan Pentaho Spoon:
- **ETL Dimensi Pasien (SCD Type 2):**
  ![ETL Dim Patient](assets/img/etl_dim_patient.png)
- **ETL Fact Encounter:**
  ![ETL Fact Encounter](assets/img/etl_fact_encounter.png)
- **ETL Fact Claim Lifestyle**
  ![ETL Fact Claim Lifestyle](images/etl_fact_claim_lifestyle.jpg)
- **ETL Fact Claim Lifestyle**
  ![ETL Fact Organization Monthly](images/etl_fact_organization_monthly.jpeg)

**Bukti Eksekusi Berhasil (Finished):**
![Pentaho Success](assets/img/pentaho_success.png)

### 3. Dashboard Power BI
Berikut adalah tampilan *Dashboard* interaktif yang telah dibuat dengan 7 KPI:
![Dashboard Power BI](assets/img/dashboard_powerbi.png)

### 4. Bukti Verifikasi Data (Query PostgreSQL)
Bukti bahwa data dari OLTP berhasil masuk ke Data Warehouse dengan jumlah yang sesuai:
![Verifikasi Data](assets/img/verifikasi_data.png)

---

## 📈 Key Performance Indicators (KPI) & Dashboard
Dashboard Power BI terdiri dari 7 KPI utama:
- **K1:** Tren Jumlah Kunjungan per Bulan *(Line Chart)*
- **K2:** Total Biaya Klaim per Payer *(Clustered Bar Chart)*
- **K3:** Proporsi Jenis Kunjungan (Encounter Class) *(Donut Chart)*
- **K4:** Top 10 Alasan Kunjungan Terbanyak *(Treemap)*
- **K5:** Tren Bulanan Kunjungan vs Biaya Klaim *(Line and Clustered Column Chart)*
- **K6:** Rasio Cakupan Payer (Target 100%) *(Gauge)*
- **K7:** Rata-rata Hari Pelunasan Klaim & Total Sisa Tagihan *(Card & Column Chart)*

---

## 📂 Struktur Repositori
```text
├── 01_database/
│   ├── 01_buat_database_oltp.sql
│   ├── 02_setup_fdw.sql
│   └── 03_buat_tabel_dw.sql
├── 02_etl_pentaho/
│   ├── etl_dim_patient.ktr
│   ├── etl_dim_provider.ktr
│   ├── etl_fact_encounter.ktr
│   └── ... (file .ktr lainnya)
├── 03_dashboard/
│   └── dashboard_rumah_sakit.pbix
├── assets/
│   └── img/
│       ├── star_schema.png
│       ├── etl_dim_patient.png
│       ├── dashboard_powerbi.png
│       └── ... (gambar lainnya)
└── README.md
