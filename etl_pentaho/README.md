# 🔄 etl_pentaho/

Berisi file transformasi Pentaho Data Integration (`.ktr`) untuk memindahkan data dari database OLTP ke Data Warehouse.

## Daftar File

| File `.ktr` | Target | Alur Step |
|---|---|---|
| `etl_dim_payer.ktr` | `dim_payer` | Table Input → If Null → Insert/Update |
| `etl_dim_encounter_type.ktr` | `dim_encounter_type` | Table Input → Group By → Insert/Update |
| `etl_dim_reason.ktr` | `dim_reason` | Table Input → Group By → Insert/Update |
| `etl_fact_claim_lifecycle.ktr` | `fact_claim_lifecycle` | Table Input → 5× DB Lookup → Calculator → Insert/Update |
| `etl_fact_organization_monthly.ktr` | `fact_organization_monthly` | Table Input → Filter Rows → Sort Rows → Constant → Calculator → Janino → Group By → 2× DB Lookup → Insert/Update |

## Koneksi

Semua `.ktr` memakai koneksi tunggal bernama **`dw_rumahsakit`** (PostgreSQL, `localhost:5432`, user `postgres`). Data sumber dibaca lewat foreign table FDW yang ada di database tersebut — tidak perlu koneksi terpisah ke OLTP.

## Cara Menjalankan

**Lewat Spoon (GUI):**
1. Buka file `.ktr` di Spoon.
2. Tekan **F5** (Run) → tunggu sampai log menampilkan `The transformation has finished!!`
3. Cek tab **Step Metrics** — kolom `Errors` harus `0`.

**Lewat command line (headless):**
```bat
E:\game\pdi-ce-10.2.0.0-222\data-integration\Pan.bat /file:"etl_dim_payer.ktr" /level:Basic
```

**Urutan menjalankan:** dimensi dulu (`dim_payer`, `dim_encounter_type`, `dim_reason`), baru fakta — karena tabel fakta memiliki *foreign key* ke tabel dimensi.

## Hasil yang Diharapkan

| ETL | Baris masuk | Baris keluar | `Errors` |
|---|---:|---:|---:|
| `etl_dim_payer` | 10 | 11 (10 + `UNK`) | 0 |
| `etl_dim_encounter_type` | 61.459 | 69 (dimensi: 70) | 0 |
| `etl_dim_reason` | 15.957 | 104 (dimensi: 106) | 0 |

## Catatan Teknis

- **Insert/Update (upsert), bukan Truncate + Insert** — `fact_encounter` punya *foreign key* ke ketiga dimensi, jadi tabel tidak bisa dikosongkan.
- Kolom `*_key` pada dimensi bertipe **IDENTITY** → tidak ikut saat INSERT, diisi otomatis database.
- Step **Group By** hanya bekerja benar pada input yang sudah terurut → setiap query sumber memakai `ORDER BY`.
- **If Null** pada `etl_dim_payer` mengganti `NULL` (payer tanpa kota/negara bagian) menjadi `'Unknown'` agar konsisten dengan baris `UNK`.
