---
date: 2026-12-27T09:00:00+07:00
title: "Struktur Bahasa SQL di MariaDB"
group: "MariaDB"
sorts: 1
terms: "query language"
owner: Wafa Azizah
description: "Aturan dasar penulisan SQL di MariaDB"
---

## General

SQL Language Structure membahas konsep, aturan sintaks, dan unsur umum yang menjadi dasar penulisan query dan perintah SQL di MariaDB.

## Attribute

- Literal adalah nilai yang ditulis langsung, seperti teks, angka, tanggal dan waktu, boolean, biner, dan heksadesimal.
- Identifier adalah nama objek, seperti database, tabel, dan kolom.
- Identifier qualifier dipakai untuk menunjuk objek secara lengkap, misalnya `db.tabel.kolom`.
- Reserved words adalah kata yang sudah dicadangkan oleh MariaDB.
- User-defined variable adalah variabel buatan pengguna yang diawali `@` dan berlaku selama satu sesi.
- Table value constructor (`VALUES`) menghasilkan sekumpulan baris.

## Example

Contoh dengan tema perpustakaan.

###  code snippet 1

Literal teks dan angka.

```sql
SELECT 'Perpustakaan', 25, -3.5;
```

###  code snippet 2

Literal tanggal dan boolean. `TRUE` bernilai 1 dan `FALSE` bernilai 0.

```sql
SELECT DATE '2026-12-27', TRUE, FALSE;
```

###  code snippet 3

Identifier yang mengandung spasi diapit backtick.

```sql
CREATE TABLE `daftar buku` (
  id INT,
  judul VARCHAR(100)
);
```

###  code snippet 4

Menunjuk kolom secara lengkap.

```sql
CREATE DATABASE perpus;
CREATE TABLE perpus.anggota (nama VARCHAR(100));

SELECT perpus.anggota.nama
FROM perpus.anggota;
```

###  code snippet 5

Membuat dan memakai variabel.

```sql
SET @batas = 3;
SELECT @batas;
```

## Security and Privacy

Input dari pengguna jangan digabungkan langsung ke dalam teks query karena berisiko SQL injection. Gunakan prepared statement, dan batasi hak akses pengguna database.

## Technical Summary

Teks ditulis dengan tanda kutip, sedangkan identifier dapat diapit backtick. Peka tidaknya identifier terhadap huruf besar dan kecil bergantung pada jenis objek dan sistem operasi.

## Spesifications

Materi ini mengikuti dokumentasi MariaDB Server bagian SQL Language Structure.

## Compatibility

| Teknologi | Kesesuaian |
|---|---|
| MySQL | Sebagian besar sintaks dasar serupa, tetapi tidak semua fitur sama |
| PHP | Terhubung lewat PDO atau MySQLi |
| Node.js | Terhubung lewat paket `mariadb` |

## Reference

- MariaDB. (n.d.-a). *SQL language structure*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/sql-language-structure
- MariaDB. (n.d.-b). *SQL structure*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure
