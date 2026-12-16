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

## ⚙️ Persiapan Database

1. **Restore dump** (format custom `pg_dump`, gunakan `pg_restore`, bukan `psql`):
   ```bash
   createdb --locale=C --template=template0 oltp_rumahsakit
   createdb --locale=C --template=template0 dw_rumahsakit
   pg_restore -U postgres -d oltp_rumahsakit oltp_rumahsakit.sql
   pg_restore -U postgres -d dw_rumahsakit dw_rumahsakit.sql
   ```
   > File dump besar berada di root repo dan **tidak di-track git** (lihat `.gitignore`) karena ukurannya. File di folder `database/` hanya *placeholder*.

2. **Foreign Data Wrapper (FDW):** database `dw_rumahsakit` membaca tabel OLTP langsung lewat foreign table pada server `oltp_server` (`host=localhost, port=5432, dbname=oltp_rumahsakit`). Tabel yang tersedia: `payers`, `encounters`, `patients`, `providers`, `organizations`, `claims_transactions`, `patient_payer_history`.

3. **Koneksi di Pentaho:** buat *Database Connection* dengan nama **`dw_rumahsakit`** (PostgreSQL, `localhost:5432`, user `postgres`). Semua file `.ktr` memakai satu koneksi ini — untuk membaca sumber sekaligus menulis ke DW.

---

## 🔄 Proses ETL (Pentaho Data Integration)

Semua file `.ktr` berada di folder [`etl_pentaho/`](etl_pentaho/).

| File `.ktr` | Target | Alur Step |
|---|---|---|
| `etl_dim_payer.ktr` | `dim_payer` | Table Input → If Null → Insert/Update |
| `etl_dim_encounter_type.ktr` | `dim_encounter_type` | Table Input → Group By → Insert/Update |
| `etl_dim_reason.ktr` | `dim_reason` | Table Input → Group By → Insert/Update |
| `etl_fact_claim_lifecycle.ktr` | `fact_claim_lifecycle` | Table Input → 5× DB Lookup → Calculator → Insert/Update |
| `etl_fact_organization_monthly.ktr` | `fact_organization_monthly` | Table Input → Filter Rows → Sort Rows → Constant → Calculator → Janino → Group By → 2× DB Lookup → Insert/Update |

### 1. ETL `dim_payer`
- **Extract:** `SELECT payer_id, name, city, state_headquartered FROM payers` (10 baris) melalui foreign table FDW.
- **Transform:** step **If Null** mengganti `NULL` pada `name`, `city`, dan `state_headquartered` menjadi `'Unknown'` (khusus payer `NO_INSURANCE` yang tidak punya kota/negara bagian).
- **Load:** **Insert/Update** dengan key `payer_id`. Hasil akhir **11 baris** (10 payer + 1 baris `UNK` *unknown member*).

### 2. ETL `dim_encounter_type`
- **Extract:** `SELECT encounter_class, code, description FROM encounters ORDER BY ...` (61.459 baris).
- **Transform:** step **Group By** pada 3 kolom tersebut sehingga tersisa **69 kombinasi unik** jenis kunjungan.
- **Load:** **Insert/Update** dengan key `(encounter_class, code, description)`. Hasil akhir **70 baris** (69 + baris `UNK`).

### 3. ETL `dim_reason`
- **Extract:** `SELECT reason_code, reason_description FROM encounters WHERE reason_code IS NOT NULL ORDER BY ...` (15.957 baris; 45.502 baris tanpa alasan kunjungan disaring agar tidak masuk dimensi).
- **Transform:** **Group By** pada `reason_code` + `reason_description` → **104 kombinasi unik**.
- **Load:** **Insert/Update** dengan key `reason_code`. Hasil akhir **106 baris** (104 + baris `UNKNOWN`).

### 4. ETL `fact_claim_lifecycle`
- **Extract & Aggregate:** query SQL mengagregasi `claims_transactions` per `claim_id` (tanggal charge pertama, pembayaran pertama, pelunasan, total biaya/bayar/adjustment).
- **Transform:** 5× **DB Lookup** untuk mengambil `patient_key`, `provider_key`, dan 3 `date_key` dari dimensi; **Calculator** menghitung `days_to_first_payment` dan `days_to_settlement`.
- **Load:** **Insert/Update** ke `fact_claim_lifecycle`.

### 5. ETL `fact_organization_monthly`
- **Extract:** membaca `encounters` (kolom nominal di-*cast* `numeric(18,2)` agar dibaca Pentaho sebagai desimal).
- **Transform:** **Filter Rows** validasi data encounter → **Sort Rows** per organisasi & bulan → **Constant** tanggal snapshot → **Calculator** lama rawat & periode → **Janino** rata-rata lama rawat → **Group By** agregasi per organisasi per bulan → **DB Lookup** `organization_key` & `date_key`.
- **Load:** **Insert/Update** ke `fact_organization_monthly`.

### Catatan Teknis
- Semua ETL memakai **Insert/Update (upsert)**, bukan *Truncate* + *Insert*, karena `fact_encounter` memiliki *foreign key* ke ketiga dimensi tersebut sehingga tabel tidak bisa dikosongkan.
- Kolom `*_key` pada dimensi bertipe **IDENTITY** → tidak disertakan saat INSERT dan diisi otomatis oleh database.
- Step **Group By** membutuhkan input yang sudah terurut, karena itu setiap query sumber dilengkapi `ORDER BY`.

---

## 📸 Dokumentasi & Pembuktian (Screenshots)

### 1. Proses ETL Dimensi (Pentaho Spoon)
- **ETL `dim_payer`:**
  ![ETL Dim Payer](images/etl_dim_payer.png)
- **ETL `dim_encounter_type`:**
  ![ETL Dim Encounter Type](images/etl_dim_encounter.png)
- **ETL `dim_reason`:**
  ![ETL Dim Reason](images/etl_dim_reason.png)

### 2. Proses ETL Fakta (Pentaho Spoon)
- **ETL Fact Claim Lifecycle:**
  ![ETL Fact Claim Lifestyle](images/etl_fact_claim_lifestyle.jpg)
- **ETL Fact Organization Monthly:**
  ![ETL Fact Organization Monthly](images/etl_fact_organization_monthly.jpeg)

### 3. Bukti Verifikasi Data (PostgreSQL)
Jumlah baris setiap tabel di Data Warehouse setelah proses ETL:

| Tabel | Jumlah Baris |
|---|---:|
| `dim_date` | 47.847 |
| `dim_patient` | 53.102 |
| `dim_provider` | 5.057 |
| `dim_organization` | 1.128 |
| `dim_payer` | 11 |
| `dim_encounter_type` | 70 |
| `dim_reason` | 106 |
| `fact_encounter` | 61.459 |
| `fact_claim_lifecycle` | 117.889 |
| `fact_organization_monthly` | 39.239 |

### 4. Belum Diupload
Gambar berikut masih perlu ditambahkan ke folder `images/`:
- Star Schema (ERD dari pgAdmin)
- Screenshot dialog setiap step KTR (Table Input, If Null, Group By, Insert/Update)
- Screenshot log eksekusi sukses (*Finished*, 0 error)
- Dashboard Power BI (tampilan lengkap 7 KPI)

---

## 📈 Key Performance Indicators (KPI) & Dashboard
Dashboard Power BI terdiri dari 7 KPI utama:
- **K1:** Tren Jumlah Kunjungan per Bulan *(Line Chart)*
- **K2:** Total Biaya Klaim per Payer *(Clustered Bar Chart)*
- **K3:** Proporsi Jenis Kunjungan (Encounter Class) *(Donut Chart)*
- **K4:** Top 10 Alasan Kunjungan Terbanyak *(Treemap)*
- **K5:** Tren Bulanan Kunjungan vs Biaya Klaim *(Line and Clustered Column Chart)*
  ![KPI Tren Bulanan Kunjungan vs Biaya Klaim](images/kpi_tren_bulanan_kunjungan_vs_biaya_klaim.png)
- **K6:** Rasio Cakupan Payer (Target 100%) *(Gauge)*
- **K7:** Rata-rata Hari Pelunasan Klaim & Total Sisa Tagihan *(Card & Column Chart)*

---

## 📂 Struktur Repositori
```text
├── database/
│   ├── oltp_rumahsakit.sql      (placeholder)
│   ├── dw_rumahsakit.sql        (placeholder)
│   └── README.md
├── etl_pentaho/
│   ├── etl_dim_payer.ktr
│   ├── etl_dim_encounter_type.ktr
│   ├── etl_dim_reason.ktr
│   ├── etl_fact_claim_lifecycle.ktr
│   ├── etl_fact_organization_monthly.ktr
│   └── README.md
├── images/
│   ├── etl_dim_payer.png
│   ├── etl_dim_encounter.png
│   ├── etl_dim_reason.png
│   ├── etl_fact_claim_lifestyle.jpg
│   ├── etl_fact_organization_monthly.jpeg
│   └── kpi_tren_bulanan_kunjungan_vs_biaya_klaim.png
├── oltp_rumahsakit.sql          (dump besar, diabaikan git)
├── dw_rumahsakit.sql            (dump besar, diabaikan git)
├── .gitignore
└── README.md
```
