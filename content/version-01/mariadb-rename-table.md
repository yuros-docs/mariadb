---
date: 2026-12-28T20:24:00+07:00
title: "RENAME TABLE"
group: "MariaDB"
sorts: 2
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Renaming one or more tables atomically with the RENAME TABLE statement in MariaDB"
---

## General

`RENAME TABLE` digunakan untuk mengubah nama satu atau beberapa tabel maupun view secara atomik. Perintah ini juga dapat memindahkan tabel antardatabase dengan tetap mempertahankan data dan strukturnya. Selama proses berlangsung, sesi lain tidak dapat mengakses tabel yang terlibat.

Beberapa nama dapat diubah dalam satu pernyataan sesuai urutan yang ditulis. Jika salah satu gagal, seluruh perubahan nama dalam pernyataan tersebut dibatalkan. Hak akses (privileges) yang terkait dengan tabel tidak ikut diubah.

## Attribute

Syntax

```sql
RENAME TABLE[S] [IF EXISTS] tbl_name
  [WAIT n | NOWAIT]
  TO new_tbl_name
  [, tbl_name2 TO new_tbl_name2] ...
```

Huruf `S` pada `TABLES` tidak berpengaruh, baik untuk satu maupun beberapa tabel.

Klausa
`IF EXISTS` : Tidak menampilkan error jika tabel yang akan diubah namanya tidak ada
`WAIT` / `NOWAIT` : Mengatur batas waktu tunggu lock

Mengganti tabel dengan tabel kosong

Dengan asumsi `backup_table` belum ada:

```sql
CREATE TABLE new_table (...);
RENAME TABLE old_table TO backup_table, new_table TO old_table;
```

Batasan memindahkan antardatabase

Kedua database harus berada dalam filesystem yang sama.

| Kondisi | Pesan kesalahan |
| --- | --- |
| Tabel memiliki trigger | `ERROR 1435 (HY000): Trigger in wrong schema` |
| Memindahkan view | `ERROR 1450 (HY000): Changing schema from 'old_db' to 'new_db' is not allowed.` |

Atomic RENAME TABLE

Jika terjadi crash saat proses berlangsung, misalnya server mati atau listrik padam, seluruh tabel kembali ke nama semula dan perubahan pada berkas trigger juga dibatalkan.

## Example

### code snipet 1

**Mengubah nama satu tabel.**

```sql
RENAME TABLE siswa TO murid;
```

### code snipet 2

**Memakai IF EXISTS.** Tabel `guru` tidak ada, tetapi perintah ini tidak menghasilkan error.

```sql
RENAME TABLE IF EXISTS guru TO pengajar;
```

### code snipet 3

**Mengubah beberapa nama sekaligus.**

```sql
RENAME TABLE murid TO data_murid,
  kelas TO data_kelas;
```

### code snipet 4

**Menukar nama dua tabel.** `sementara` dipakai sebagai nama bantuan.

```sql
RENAME TABLE data_murid TO sementara,
  data_kelas TO data_murid,
  sementara TO data_kelas;
```

### code snipet 5

**Memindahkan tabel ke database lain.**

```sql
CREATE DATABASE arsip;
RENAME TABLE buku TO arsip.buku;
```

## Security and Privacy

Menjalankan `RENAME TABLE` memerlukan hak akses `ALTER` dan `DROP` pada tabel asli, serta `CREATE` dan `INSERT` pada tabel baru.

## Technical Summary

`RENAME TABLE` mengganti nama atau memindahkan tabel secara atomik. Untuk tabel InnoDB, perintah ini juga memicu pemuatan ulang statistik InnoDB.

## Spesifications

---

## Compability

Atomic `RENAME TABLE` : Sebagian besar storage engine, termasuk InnoDB, MyRocks, MyISAM, dan Aria |

## Reference

Rename table. (2026, June 11). Mariadb.Com; MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-statements/data-definition/rename-table
