# Business Intelligence dan Data Warehouse Rumah Sakit

Repositori ini berisi dokumentasi proyek Case Method mata kuliah Business Intelligence. Proyek ini mengubah data operasional rumah sakit menjadi Data Warehouse, memproses data dengan Pentaho Data Integration, dan menyiapkan data untuk visualisasi Power BI.

## 1. Identitas Kelompok

| No. | Nama | NIM |
|---:|---|---|
| 1 | Mohamat Fauzi Rohman | 244107020067 |
| 2 | M Firman Aditiasmara | 244107020094 |
| 3 | M. Adhitya Yusuf Al-Ayyubi | 244107020045 |
| 4 | Mochamad Reza Firdaus | 244107020 |
| 5 | Reny Ambarwati | 244107020066 |
| 6 | Sileysa Faedatul Nuraini | 24410702031 |


## 2. Tujuan Proyek

Proyek ini bertujuan untuk:

- menyimpan data rumah sakit dalam bentuk Data Warehouse;
- mengubah data OLTP menjadi dimensi dan fakta melalui proses ETL;
- menyediakan data terstruktur untuk analisis kunjungan, klaim, payer, alasan kunjungan, dan organisasi;
- menyiapkan tujuh KPI untuk dashboard Power BI.

## 3. Teknologi

- **Database:** PostgreSQL 15
- **ETL:** Pentaho Data Integration 10.2 melalui Spoon
- **Visualisasi:** Microsoft Power BI
- **Sumber data:** dataset rumah sakit sintetis dari Synthea

## 4. Arsitektur Data

### 4.1 Alur data

```text
Data sumber Synthea
        |
        v
OLTP PostgreSQL: oltp_rumahsakit
        |
        | postgres_fdw
        v
Pentaho ETL
        |
        v
Data Warehouse PostgreSQL: dw_rumahsakit
        |
        v
Tabel dimensi dan fakta
        |
        v
Power BI
```

ETL membaca tabel sumber OLTP melalui foreign table yang tersedia di `dw_rumahsakit`. Hasil transformasi disimpan ke tabel dimensi dan fakta di Data Warehouse.

### 4.2 Skema OLTP

![ERD OLTP](images/schemaoltp.png)

Gambar 1. ERD database OLTP.

OLTP menyimpan data operasional pasien, kunjungan, organisasi, provider, payer, dan transaksi klaim.

### 4.3 Skema Data Warehouse

![ERD Data Warehouse](images/schemadw.png)

Gambar 2. ERD Data Warehouse.

Model ini terdiri dari beberapa star schema yang berbagi dimensi. Karena beberapa fact table memakai dimensi yang sama, keseluruhan model juga dapat disebut **fact constellation** atau **galaxy schema**.

## 5. Tabel Dimensi

| Tabel | Isi | Jumlah baris |
|---|---|---:|
| `dim_patient` | Data pasien dan riwayat payer | 53.102 |
| `dim_date` | Kalender 1900 sampai 2030 | 47.847 |
| `dim_organization` | Rumah sakit atau organisasi layanan | 1.128 |
| `dim_provider` | Provider atau tenaga medis | 5.057 |
| `dim_payer` | Perusahaan payer atau asuransi | 11 |
| `dim_encounter_type` | Jenis kunjungan | 70 |
| `dim_reason` | Alasan kunjungan | 106 |

Beberapa dimensi memiliki satu baris tambahan `Unknown` dengan key 0. Contohnya, `payers` di OLTP memiliki 10 payer asli, sedangkan `dim_payer` memiliki 11 baris karena terdiri dari 10 payer asli dan 1 baris `Unknown`.

### 5.1 Slowly Changing Dimension

SCD diterapkan pada `dim_patient`:

| Tipe | Kolom | Cara kerja |
|---|---|---|
| Type 0 | `patient_id`, `birth_date` | Nilai dipertahankan dan tidak ditimpa. |
| Type 1 | `marital`, `race`, `ethnicity` | Nilai lama ditimpa ketika ada perubahan. |
| Type 2 | `coverage_payer_name` | Perubahan riwayat payer disimpan sebagai baris baru. |

SCD Type 2 memakai `effective_start_date`, `effective_end_date`, dan `is_current` untuk menunjukkan periode berlaku setiap versi pasien.

## 6. Tabel Fakta

| Tabel fakta | Jenis | Grain | Jumlah baris |
|---|---|---|---:|
| `fact_encounter` | Transactional fact | Satu baris untuk satu kunjungan | 61.459 |
| `fact_claim_lifecycle` | Accumulating snapshot | Satu baris untuk satu klaim | 117.889 |
| `fact_organization_monthly` | Periodic snapshot | Satu baris untuk satu organisasi dalam satu bulan | 39.239 |

### 6.1 `fact_encounter`

Menyimpan detail kunjungan pasien, termasuk biaya dasar, total biaya klaim, payer coverage, biaya pasien, lama kunjungan, dan jumlah kunjungan.

### 6.2 `fact_claim_lifecycle`

Menyimpan siklus klaim dari tagihan sampai pembayaran, termasuk total tagihan, total pembayaran, penyesuaian, sisa tagihan, hari sampai pembayaran pertama, dan hari sampai klaim selesai.

### 6.3 `fact_organization_monthly`

Menyimpan ringkasan kinerja organisasi per bulan, yaitu jumlah kunjungan, pasien unik, total biaya klaim, total payer coverage, dan rata-rata lama kunjungan.

Contoh: jika satu organisasi memiliki 8 kunjungan dari 5 pasien pada November 2021, ETL menyimpan satu baris untuk organisasi dan bulan tersebut. Nilai pasien unik tetap 5 walaupun total kunjungan berjumlah 8.

## 7. Pembagian ETL Kelompok

| No. | Bagian | Tabel |
|---:|---|---|
| 1 | Fact Encounter | `fact_encounter` |
| 2 | Fact Claim Lifecycle | `fact_claim_lifecycle` |
| 3 | Fact Organization Monthly | `fact_organization_monthly` |
| 4 | Dimensi Pasien dan Tanggal | `dim_patient`, `dim_date` |
| 5 | Dimensi Organisasi dan Provider | `dim_organization`, `dim_provider` |
| 6 | Dimensi Payer, Encounter, dan Reason | `dim_payer`, `dim_encounter_type`, `dim_reason` |

`fact_claim_lifestyle` pada pembagian tugas merujuk ke `fact_claim_lifecycle`, sedangkan `dim_prayer` merujuk ke `dim_payer`.

## 8. Dokumentasi ETL

Semua file transformasi Pentaho berada di folder [`etl_pentaho/`](etl_pentaho/).

### 8.1 Dokumentasi seluruh ETL


Bagian ini menampilkan seluruh gambar transformasi ETL untuk bahan presentasi.

#### ETL dimensi

##### `dim_date`

![ETL Dim Date](images/etl_dim_date.png)

Gambar 3. ETL dimensi tanggal.

##### `dim_patient`

![ETL Dim Patient](images/etl_dim_patient.png)

Gambar 4. ETL dimensi pasien.

##### `dim_organization`

![ETL Dim Organization](images/etl_dim_organization.png)

Gambar 5. ETL dimensi organisasi.

##### `dim_provider`

![ETL Dim Provider](images/etl_dim_provider.png)

Gambar 6. ETL dimensi provider.

##### `dim_payer`

![ETL Dim Payer](images/etl_dim_payer.png)

Gambar 7. ETL dimensi payer.

##### `dim_encounter_type`

![ETL Dim Encounter Type](images/etl_dim_encounter.png)

Gambar 8. ETL dimensi encounter type.

##### `dim_reason`

![ETL Dim Reason](images/etl_dim_reason.png)

Gambar 9. ETL dimensi reason.

#### ETL fakta

##### `fact_encounter`

![ETL Fact Encounter](images/etl_fact_encounter.png)

Gambar 10. ETL fact encounter.

##### `fact_claim_lifecycle`

![ETL Fact Claim Lifecycle](images/etl_fact_claim_lifestyle.jpg)

Gambar 11. ETL fact claim lifecycle.

##### `fact_organization_monthly`

![ETL Fact Organization Monthly](images/etl_fact_organization_monthly.jpeg)

Gambar 12. ETL fact organization monthly.

### 8.2 Ringkasan Hasil ETL dan Kolom Data Warehouse

Proses ETL menghasilkan tujuh tabel dimensi dan tiga tabel fakta. Setiap tabel memiliki kolom yang digunakan untuk menyimpan informasi deskriptif maupun data pengukuran untuk kebutuhan analisis Power BI.

#### A. Hasil ETL Tabel Dimensi

| Tabel | Kolom yang Dihasilkan | Keterangan |
|---|---|---|
| `dim_date` | `date_key`, `full_date`, `day_of_month`, `month_no`, `month_name`, `quarter_no`, `year_no`, `day_name`, `is_weekend` | Informasi kalender untuk analisis berdasarkan waktu. |
| `dim_patient` | `patient_key`, `patient_id`, `birth_date`, `marital`, `race`, `ethnicity`, `coverage_payer_name`, `effective_start_date`, `effective_end_date`, `is_current` | Informasi pasien dan riwayat payer dengan penerapan SCD Type 0, Type 1, dan Type 2. |
| `dim_organization` | `organization_key`, `organization_id`, `organization_name` | Informasi organisasi atau fasilitas pelayanan. |
| `dim_provider` | `provider_key`, `provider_id`, `provider_name` | Informasi provider atau tenaga medis. |
| `dim_payer` | `payer_key`, `payer_id`, `payer_name` | Informasi perusahaan payer atau penanggung biaya. |
| `dim_encounter_type` | `encounter_type_key`, `encounter_class`, `encounter_code`, `encounter_description` | Informasi kategori dan jenis kunjungan. |
| `dim_reason` | `reason_key`, `reason_code`, `reason_description` | Informasi kode dan deskripsi alasan kunjungan. |

#### B. Hasil ETL Tabel Fakta

| Tabel | Kolom yang Dihasilkan | Keterangan |
|---|---|---|
| `fact_encounter` | `encounter_id`, `start_date_key`, `stop_date_key`, `patient_key`, `organization_key`, `provider_key`, `payer_key`, `encounter_type_key`, `reason_key`, `base_encounter_cost`, `total_claim_cost`, `payer_coverage`, `patient_out_of_pocket`, `length_of_stay_hours`, `encounter_count` | Menyimpan transaksi kunjungan pasien beserta informasi biaya dan durasi pelayanan. |
| `fact_claim_lifecycle` | `claim_id`, `patient_key`, `provider_key`, `charge_date_key`, `first_payment_date_key`, `settled_date_key`, `total_charged`, `total_paid`, `total_adjusted`, `outstanding_amount`, `days_to_first_payment`, `days_to_settlement` | Menyimpan proses siklus klaim mulai dari penagihan hingga penyelesaian pembayaran. |
| `fact_organization_monthly` | `snapshot_date_key`, `organization_key`, `total_encounters`, `unique_patients`, `total_claim_cost`, `total_payer_coverage`, `avg_length_of_stay_hours` | Menyimpan ringkasan kinerja setiap organisasi berdasarkan periode bulanan. |


## 9. Urutan Eksekusi ETL

Dimensi harus tersedia sebelum fact table menggunakannya. Urutan yang disarankan:

```text
1. dim_date
2. dim_payer
3. dim_organization
4. dim_provider
5. dim_encounter_type
6. dim_reason
7. dim_patient
8. fact_encounter
9. fact_claim_lifecycle
10. fact_organization_monthly
```

`fact_organization_monthly` membutuhkan `dim_organization` dan `dim_date`. `fact_encounter` membutuhkan seluruh dimensi utama. `fact_claim_lifecycle` membutuhkan `dim_patient`, `dim_provider`, dan `dim_date`.

## 10. Verifikasi Data Warehouse

| Tabel | Sumber | Hasil |
|---|---|---:|
| `dim_date` | Kalender 1900 sampai 2030 | 47.847 |
| `dim_patient` | Pasien dan riwayat payer | 53.102 |
| `dim_provider` | Provider | 5.057 |
| `dim_organization` | Organisasi | 1.128 |
| `dim_payer` | Payer | 11 |
| `dim_encounter_type` | Kombinasi jenis kunjungan | 70 |
| `dim_reason` | Kombinasi alasan kunjungan | 106 |
| `fact_encounter` | Kunjungan | 61.459 |
| `fact_claim_lifecycle` | Klaim | 117.889 |
| `fact_organization_monthly` | Organisasi per bulan | 39.239 |

Query contoh untuk melihat hasil `fact_organization_monthly`:

```sql
SELECT o.organization_name,
       d.full_date AS snapshot_date,
       f.total_encounters,
       f.unique_patients,
       f.total_claim_cost,
       f.total_payer_coverage,
       f.avg_length_of_stay_hours
FROM fact_organization_monthly f
JOIN dim_organization o
  ON o.organization_key = f.organization_key
JOIN dim_date d
  ON d.date_key = f.snapshot_date_key
ORDER BY f.snapshot_date_key DESC, f.total_encounters DESC
LIMIT 20;
```

## 11. KPI Power BI

Dashboard menggunakan tujuh KPI untuk mengevaluasi kunjungan, jangkauan pasien, efisiensi pelayanan, biaya klaim, dan kondisi pembayaran klaim.

| KPI | Tujuan dan rumus singkat | Target | Sumber data |
|---|---|---|---|
| **KPI 1. Monthly Patient Visit Performance** | Memantau perkembangan kunjungan pasien per bulan. `Visit Growth (%) = ((kunjungan bulan ini - bulan sebelumnya) / kunjungan bulan sebelumnya) x 100%` | Kunjungan bulanan berada dalam rentang ±5% dari target operasional rumah sakit. | `fact_encounter.encounter_count`, `start_date_key`; `dim_date` |
| **KPI 2. Unique Patient Performance** | Mengukur jangkauan layanan. `Unique Patients = DISTINCTCOUNT(patient_key)` | Jumlah pasien meningkat minimal 5% dibandingkan periode yang sama tahun sebelumnya. | `fact_encounter.patient_key`, `start_date_key`; `dim_date` |
| **KPI 3. Average Length of Stay (ALOS)** | Mengukur rata-rata lama rawat inap. `ALOS = total length of stay hours / total inpatient encounters` | Rata-rata lama rawat inap turun 5% dalam satu tahun tanpa mengurangi kualitas layanan. | `fact_encounter.length_of_stay_hours`, `encounter_type_key`; `dim_encounter_type` |
| **KPI 4. Average Claim Cost per Encounter** | Mengukur biaya klaim rata-rata per kunjungan. `Average Claim Cost = SUM(total_claim_cost) / SUM(encounter_count)` | Biaya klaim rata-rata turun 3% dalam satu tahun dengan kualitas layanan tetap terjaga. | `fact_encounter.total_claim_cost`, `encounter_count`, `payer_key`; `dim_payer` |
| **KPI 5. Payer Coverage Rate** | Mengukur porsi biaya klaim yang ditanggung payer. `Coverage Rate (%) = SUM(payer_coverage) / SUM(total_claim_cost) x 100%` | Coverage meningkat minimal 5 poin persentase dalam satu tahun. | `fact_encounter.payer_coverage`, `total_claim_cost`, `payer_key`; `dim_payer` |
| **KPI 6. Average Claim Settlement Days** | Mengukur rata-rata waktu penyelesaian klaim. `Average Settlement Days = SUM(days_to_settlement) / total settled claims` | Waktu penyelesaian klaim turun minimal 10% dalam satu tahun. | `fact_claim_lifecycle.days_to_settlement`, `claim_id`, `settled_date_key`; `dim_date` |
| **KPI 7. Outstanding Claim Amount** | Memantau total klaim yang belum dibayarkan. `Outstanding Amount = SUM(outstanding_amount)` | Nilai klaim yang belum dibayarkan turun minimal 10% dalam satu tahun. | `fact_claim_lifecycle.outstanding_amount`, `claim_id`, `charge_date_key`; `dim_date` |

### Visualisasi yang digunakan

![Contoh visualisasi KPI](images/visualisasi.png)

Gambar 13. Contoh visualisasi KPI Power BI.

## 12. Visualisasi Dashboard Power BI

### 12.1 Dokumentasi Visualisasi

| Visual | Tipe | Field yang Digunakan | Fungsi dan Cara Membaca |
|---|---|---|---|
| **Daily Patient Visit Trend** | Line Chart | Kategori: `dim_date[full_date]`<br>Nilai: `_Measures[Total Visits]` | Menunjukkan jumlah kunjungan pasien per tanggal. Garis naik dan turun memperlihatkan pola kunjungan harian berdasarkan filter aktif. Dengan default Year 2021, data berakhir pada 19 November 2021 sehingga data bulan November masih bersifat parsial. |
| **Visits by Encounter Class** | Horizontal Bar Chart | Kategori: `dim_encounter_type[encounter_class]`<br>Nilai: `_Measures[Total Visits]` | Membandingkan volume kunjungan berdasarkan kelas encounter, yaitu `ambulatory`, `inpatient`, `emergency`, `outpatient`, `wellness`, `urgentcare`, dan `Unknown`. Batang diurutkan dari jumlah kunjungan terbanyak. Visual ini menunjukkan volume pelayanan, bukan biaya atau tingkat keparahan. |
| **Claim Cost by Payer** | Horizontal Bar Chart | Kategori: `dim_payer[payer_name]`<br>Nilai: `_Measures[Total Claim Cost]` | Menampilkan total biaya klaim berdasarkan payer. Label menggunakan satuan juta USD dengan satu angka desimal. Visual ini membantu mengidentifikasi payer dengan beban biaya terbesar, tetapi tidak menunjukkan persentase coverage. Payer `Unknown` dan `NO_INSURANCE` tetap dapat muncul. |
| **Top 10 Known Visit Reasons** | Horizontal Bar Chart | Kategori: `dim_reason[reason_description]`<br>Nilai: `_Measures[Total Visits]` | Menampilkan sepuluh alasan kunjungan dengan jumlah terbanyak. Visual mengecualikan kategori `Unknown`, kemudian mengambil Top 10 berdasarkan jumlah kunjungan. Dengan demikian, grafik menunjukkan alasan kunjungan yang diketahui, bukan proporsi dari seluruh kunjungan. |
| **Monthly Claim Cost vs Payer Coverage** | Line Chart (2 Series) | Kategori: `dim_date[month_no]`<br>Nilai: `_Measures[Total Claim Cost]` dan `_Measures[Total Payer Coverage]` | Membandingkan total biaya klaim dan total biaya yang ditanggung payer setiap bulan. Sumbu X menggunakan nomor bulan 1–12 agar urutannya kronologis. Selisih antara kedua garis menunjukkan bagian biaya klaim yang tidak ditanggung payer. |


