---
date: 2026-12-24T09:00:00+07:00
title: "MariaDB CHECK VIEW"
group: "MariaDB"
sorts: 1
terms: "database"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh pernyataan CHECK VIEW pada MariaDB"
---

## General
CHECK VIEW memeriksa apakah algoritma view sudah benar. Perintah ini dijalankan oleh mariadb-upgrade dan biasanya tidak diperlukan dalam pemakaian sehari-hari. Pernyataan SQL di MariaDB untuk memverifikasi apakah sebuah view masih valid dan tidak rusak.

## Attribute
- `CHECK VIEW nama_view [, nama_view ...]`
- `db.nama_view` (kualifikasi nama database eksplisit)
- `QUICK`
- `FAST`

## Example
###  code snipet 1  
Memeriksa satu view
```
CHECK VIEW v_laporan_penjualan;
```
###  code snipet 2  
Memeriksa beberapa view sekaligus
```
CHECK VIEW v_pengguna_aktif, v_stok_barang;
```
###  code snipet 3   
Memeriksa view dengan nama database eksplisit
```
CHECK VIEW db_toko.v_transaksi_hari_ini;
```
###  code snipet 4  
Memeriksa view dengan opsi QUICK
```
CHECK VIEW v_rekap_bulanan QUICK;
```
###  code snipet 5  
Memeriksa view dengan opsi FAST
```
CHECK VIEW v_produk_terlaris FAST;
```
## Security and Privacy
Batasi hak akses administrasi dan verifikasi view hanya kepada DBA atau peran tepercaya agar metadata skema tidak bocor maupun dimodifikasi secara tidak sah.

## Technical Summary
Digunakan terutama saat proses pemeriksaan skema/upgrade untuk memastikan definisi algoritma view konsisten dengan tabel dasar.

## Spesifications
- DBMS: MariaDB Server
- Kategori: SQL Table/View Statements

## Compability
| DBMS / Alat | CHECK VIEW | Catatan |
| :--- | :--- | :--- |
| MariaDB Server | Didukung | Dijalankan juga oleh `mariadb-upgrade` |
| MySQL | Tidak identik | Sintaks berbeda; verifikasi manual/dokumentasi |
| PostgreSQL | Tidak tersedia | Gunakan kueri katalog atau re-evaluasi view |

## Reference
CHECK VIEW | Server | MariaDB Documentation. (2026, Desember 26). https://mariadb.com/docs/server/reference/sql-statements/table-statements/check-view
