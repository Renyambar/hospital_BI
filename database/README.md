# 📁 database/

Folder ini berisi *placeholder* file dump SQL untuk menjaga struktur repo tetap utuh di GitHub.

| File | Keterangan |
|---|---|
| `oltp_rumahsakit.sql` | Placeholder (kosong) — dump aslinya terlalu besar untuk GitHub |
| `dw_rumahsakit.sql` | Placeholder (kosong) — dump aslinya terlalu besar untuk GitHub |
| `README.md` | File ini |

Dump asli (`oltp_rumahsakit.sql` ± 81 MB dan `dw_rumahsakit.sql` ± 35 MB) berada di **root repo** dan **diabaikan git** melalui `.gitignore` karena ukurannya.

## Restore Database

Dump menggunakan format custom `pg_dump`, jadi direstore dengan `pg_restore` (bukan `psql`):

```bash
createdb --locale=C --template=template0 oltp_rumahsakit
createdb --locale=C --template=template0 dw_rumahsakit
pg_restore -U postgres -d oltp_rumahsakit oltp_rumahsakit.sql
pg_restore -U postgres -d dw_rumahsakit dw_rumahsakit.sql
```

> `--template=template0 --locale=C` diperlukan karena dump dibuat dengan locale `English_Indonesia.1252` yang tidak tersedia di mesin lain.

## Foreign Data Wrapper (FDW)

Database `dw_rumahsakit` tidak menyalin ulang data OLTP, tetapi membacanya langsung lewat foreign table:

- Server: `oltp_server` → `host=localhost, port=5432, dbname=oltp_rumahsakit`
- Foreign table: `payers`, `encounters`, `patients`, `providers`, `organizations`, `claims_transactions`, `patient_payer_history`

Karena itu semua proses ETL cukup memakai **satu koneksi Pentaho** ke `dw_rumahsakit`.

## Koneksi

- Host: `localhost:5432`
- User: `postgres`
- Database: `oltp_rumahsakit` (sumber) dan `dw_rumahsakit` (target)

Password mengikuti instalasi PostgreSQL masing-masing mesin — jangan pernah dicatat di repo ini.
