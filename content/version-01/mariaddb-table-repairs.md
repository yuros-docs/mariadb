---
date: 2026-12-24T09:00:00+07:00
title: "repair tables mariaDB"
group: "3C"
sorts: "27"
terms: "database management system"
owner: "sabrina aulia hafazah"
description: "dokumenasi penjelasan table repair mariaDB"
---

## General
MariaDB, sistem manajemen basis data yang digunakan untuk menyimpan, mengelola, dan mengakses data. Dalam mariaDB tabel dapat mengalami kerusakan yang menyebabkan data sulit dibaca atau diakses 

## Attribute
berikut bagian penting dalam perintah REPAIR TABLE 

-REPAIR TABLE: perintah utama untuk memperbaiki tabel yang mengalami kerusakan.

tbl_name: nama tabel yang ingin diperbaiki.

QUICK: memperbaiki bagian indeks tanpa mengubah file data.

EXTENDED: melakukan pembuatan ulang indeks dengan memproses baris satu per satu.

USE_FRM: digunakan ketika file indeks hilang atau bagian header-nya mengalami kerusakan.

FORCE: memungkinkan proses perbaikan internal sebelum menjalankan ALTER TABLE. Tersedia mulai MariaDB 11.5.

LOCAL / NO_WRITE_TO_BINLOG: mencegah perintah REPAIR TABLE dicatat ke binary log.

## Example
berikut beberapa contoh 

###  code snipet 1 -- memperbaiki satu tabel 
```
    REPAIR TABLE nama_tabel;
```

###  code snipet 2 -- memperbaiki 2 tabel 
```
    REPAIR TABLE tabel_siswa, tabel_dosen;
```

###  code snipet 3 -- memperbaiki dengan QUICK 
```
    REPAIR TABLE nama_tabel QUICK;
```

###  code snipet 4 -- menggunakan EXTENDED 
```
    REPAIR TABLE nama_tabel EXTENDED
```

###  code snipet 5 -- menggunakan USE_FRM 
```
    REPAIR TABLE nama_tabel_USE_FRM;
```

## Security and Privacy
Backup data , sebaiknya lakukan pencadangan database sebelum melakukan perbaikan untuk mengurangi risiko kehilangan data.

## Technical Summary
-Menggunakan bahasa SQL.

-Digunakan untuk memperbaiki tabel yang mengalami kerusakan.

-Mendukung storage engine MyISAM, Aria, Archive, dan CSV.

-Memiliki pilihan QUICK, EXTENDED, USE_FRM, dan FORCE.

-Membutuhkan hak akses SELECT dan INSERT.

-Untuk tabel InnoDB, proses pemulihan menggunakan recovery mode tersendiri.

## Spesifications
Database - mariaDB server 

fitur - REPAIR TABLE 

-Bahasa - SQL

-fungsi memperbaiki tabel yang rusak

-ospi lainnya - QUICK, EXTENDED, USE_FRM, FORCE

## Compability
| Storage Engine | Keterangan |
| :--- | :--- |
| MyISAM | Dapat menggunakan `REPAIR TABLE` untuk memperbaiki tabel. |
| Aria | Mendukung perbaikan tabel dan pelaporan progres. |
| Archive | Dapat memperbaiki tabel sekaligus membantu meningkatkan kompresi. |
| CSV | Mendukung pemeriksaan dan perbaikan tabel. |
| InnoDB | Menggunakan metode recovery khusus InnoDB. |

## Reference
-MariaDB. (n.d.). REPAIR TABLE. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-statements/table-statements/repair-table

