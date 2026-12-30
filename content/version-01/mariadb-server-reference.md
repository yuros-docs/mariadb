---
date: 2026-12-24T09:00:00+07:00.
title: "MariaDB Server Reference"
group: "MariaDB"
sorts: 9
terms: "Database"
owner: Mutia Irzaini Rahma
description: "Gambaran bagian Reference pada dokumentasi MariaDB Server"
---

## General

Bagian Reference pada dokumentasi MariaDB Server berisi rincian teknis, antara lain sintaks SQL, tipe data, fungsi, dan variabel sistem. Bagian ini dipakai sebagai rujukan saat menulis query maupun mengelola server.

## Attribute

| Bagian | Isi |
|---|---|
| SQL Structure | Dasar sintaks, komponen, dan konsep SQL |
| SQL Statements | Perintah definisi data, manipulasi data, dan administrasi |
| SQL Functions | Fungsi dan prosedur |
| Data Types | Tipe angka, teks, tanggal/waktu, spasial, dan JSON |
| Plugins | Tambahan fitur, misalnya autentikasi dan storage engine |
| System Tables | Tabel internal berisi metadata dan konfigurasi |
| Error Codes | Nomor, nama simbolik, dan penyebab error |
| Client/Server Protocol | Cara client dan server berkomunikasi |
| Product Development | Informasi bagi pengembang fitur dan kontributor |

## Example

Jalankan contoh secara berurutan pada database latihan.

### code snipet 1

**Membuat tabel dengan beberapa tipe data**

```sql
CREATE TABLE barang (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(100) NOT NULL,
  harga DECIMAL(10,2) NOT NULL,
  detail JSON,
  dibuat DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### code snipet 2

**Menambah data dan langsung menampilkannya** (MariaDB 10.5 ke atas)

```sql
INSERT INTO barang (nama, harga, detail)
VALUES ('Buku', 25000, '{"warna": "biru"}')
RETURNING id, nama, dibuat;
```

### code snipet 3

**Memakai fungsi bawaan**

```sql
SELECT CONCAT('Barang: ', nama) AS label,
       ROUND(harga * 1.1, 0) AS harga_naik,
       JSON_VALUE(detail, '$.warna') AS warna
FROM barang;
```

### code snipet 4

**Melihat metadata kolom**

```sql
SELECT column_name, column_type
FROM information_schema.columns
WHERE table_schema = DATABASE()
  AND table_name = 'barang';
```

### code snipet 5

**Melihat kode error**

```sql
SELECT * FROM tidak_ada;   -- ERROR 1146 (42S02): tabel tidak ditemukan
SHOW ERRORS;
```

## Security and Privacy

- Berikan hak akses seperlunya melalui `GRANT`, dan hindari memakai akun `root` untuk aplikasi.
- Gunakan prepared statement untuk mencegah SQL injection.
- Batasi akses ke database sistem `mysql` karena berisi informasi akun.
- Aktifkan koneksi TLS jika server diakses melalui jaringan.

## Technical Summary

- Tipe `JSON` di MariaDB merupakan alias dari `LONGTEXT`.
- `information_schema` menyediakan metadata yang dapat dibaca dengan `SELECT`.
- Pesan error memuat nomor error dan SQLSTATE, yang berguna saat mencari di bagian Error Codes.
- Ketersediaan fitur bergantung pada versi, jadi periksa dengan `SELECT VERSION();`.

## Spesifications

| Item | Keterangan |
|---|---|
| Jenis | Sistem manajemen database relasional |
| Bahasa query | SQL |
| Lisensi server | GPL versi 2 |
| Storage engine umum | InnoDB, Aria, MyISAM |
| Port bawaan | 3306 |

## Compability

| Teknologi | Kompatibilitas | Catatan |
|---|---|---|
| MySQL | Sebagian besar kompatibel | Ada perbedaan, misalnya pada tipe JSON dan beberapa fitur |
| PHP | Ya | melalui `mysqli` atau PDO |
| Java | Ya | melalui MariaDB Connector/J |
| Python | Ya | melalui MariaDB Connector/Python |
| Node.js | Ya | melalui MariaDB Connector/Node.js |

## Reference

- MariaDB. (n.d.). *Reference*. MariaDB Server documentation. Retrieved December 29, 2026, from https://mariadb.com/docs/server/reference
