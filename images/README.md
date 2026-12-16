# 📸 images/

Berisi screenshot dokumentasi untuk README utama. Semua gambar dirujuk dari [`../README.md`](../README.md) dengan pola `images/nama_file`.

## Daftar Gambar

| File | Isi |
|---|---|
| `etl_dim_payer.png` | Alur ETL `dim_payer` di Spoon: Ambil Data Payer → Ganti NULL jadi Unknown → Simpan ke Dim Payer |
| `etl_dim_encounter.png` | Alur ETL `dim_encounter_type`: Ambil Data Encounter → Hapus Duplikat → Simpan ke Dim Encounter Type |
| `etl_dim_reason.png` | Alur ETL `dim_reason`: Ambil Data Reason → Hapus Duplikat → Simpan ke Dim Reason |
| `etl_fact_claim_lifestyle.jpg` | Alur ETL `fact_claim_lifecycle` |
| `etl_fact_organization_monthly.jpeg` | Alur ETL `fact_organization_monthly` |
| `kpi_tren_bulanan_kunjungan_vs_biaya_klaim.png` | Contoh KPI dashboard Power BI (K5) |

## Konvensi Penamaan

- Gunakan huruf kecil, kata dipisah underscore: `etl_dim_payer.png`
- Prefix sesuai jenis: `etl_` untuk alur Pentaho, `kpi_` untuk visualisasi Power BI
- Sisanya ikuti pola `topik_jenis.png` (contoh: `star_schema.png`, `dashboard_powerbi.png`)

## Belum Diupload

Gambar berikut masih perlu ditambahkan ke folder ini:

- [ ] `star_schema.png` — ERD Star Schema dari pgAdmin
- [ ] Screenshot dialog setiap step KTR (Table Input, If Null, Group By, Insert/Update) — 9 gambar
- [ ] Screenshot log eksekusi sukses (`Finished`, 0 error) untuk tiap KTR
- [ ] `dashboard_powerbi.png` — tampilan lengkap 7 KPI
- [ ] `verifikasi_data.png` — hasil query jumlah baris di PostgreSQL

Setelah gambar ditambahkan, jangan lupa menautkannya di README utama.
