---
date: 2026-12-24T09:00:00+07:00
title: "MariaDB REPAIR VIEW"
group: "MariaDB"
sorts: 2
terms: "database"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh pernyataan REPAIR VIEW pada MariaDB"
---

## General
REPAIR VIEW memeriksa dan memperbaiki algoritma view, terutama dipakai skrip upgrade. Secara bawaan perintah ini memperbaiki checksum dan, bila perlu, menambahkan field mariadb-version. Pernyataan SQL di MariaDB untuk memperbaiki metadata atau struktur view yang rusak, misalnya setelah upgrade versi.

## Attribute
- `REPAIR VIEW nama_view [, nama_view ...]`
- `NO_WRITE_TO_BINLOG`
- `LOCAL` (alias `NO_WRITE_TO_BINLOG`)
- `FROM MYSQL`

## Example
###  code snipet 1
Memperbaiki satu view
```
REPAIR VIEW v_siswa;
```
###  code snipet 2
Memperbaiki beberapa view sekaligus
```
REPAIR VIEW v_lulus, v_kelas;
```
###  code snipet 3
Tanpa binary log
```
REPAIR NO_WRITE_TO_BINLOG VIEW v_rata;  
```
###  code snipet 4
Memakai alias LOCAL
```
REPAIR LOCAL VIEW v_siswa, v_lulus;
```
###  code snipet 5
View yang berasal dari MySQL
```
REPAIR VIEW v_kelas_x FROM MYSQL;
```
## Security and Privacy
Batasi hak eksekusi `REPAIR VIEW` pada akun administratif dan lakukan backup definisi/skema sebelum perbaikan massal agar tidak memengaruhi replikasi secara tidak sengaja.

## Technical Summary
Memperbarui checksum dan metadata kompatibilitas view (termasuk migrasi definisi dari MySQL dengan `FROM MYSQL`), dengan opsi kontrol replikasi lewat `NO_WRITE_TO_BINLOG` / `LOCAL`.

## Spesifications
- DBMS: MariaDB Server
- Kategori: SQL Table/View Statements

## Compability
| DBMS / Alat | REPAIR VIEW | Catatan |
| :--- | :--- | :--- |
| MariaDB Server | Didukung | Mendukung `FROM MYSQL` & `LOCAL` |
| MySQL | Tidak identik | Perlu penyesuaian definisi/ALTER manual |
| PostgreSQL | Tidak tersedia | Gunakan `CREATE OR REPLACE VIEW` |

## Reference
REPAIR VIEW | Server | MariaDB Documentation. (2026, Desember 26). https://mariadb.com/docs/server/reference/sql-statements/table-statements/repair-view
