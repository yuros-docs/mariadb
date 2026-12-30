---
date: 27-12-2026T09:00:00+07:00. 
title: "MariaDB Temporal Tables: System-Versioning"
group: "MariaDB"
sorts: 6
terms: "programing"
owner: Nabila Zahra
description: "Dokumentasi mengenai fitur System-Versioning pada Temporal Tables di MariaDB untuk mencatat masa berlaku setiap versi baris secara otomatis."
---

## General

**Temporal Table** adalah tabel yang memahami dimensi waktu. MariaDB mengenal 3 jenis temporal table:

| Jenis | Fungsi |
| :--- | :--- |
| **System-versioned** | Server otomatis menyimpan riwayat setiap perubahan. |
| **Application-time period** | Mengelola rentang waktu yang ditentukan aplikasi, misalnya masa berlaku kontrak. |
| **Bitemporal** | Gabungan keduanya. |

**System-Versioning** adalah fitur yang membuat server otomatis mencatat masa berlaku setiap versi baris. Fitur ini diaktifkan dengan `WITH SYSTEM VERSIONING` saat membuat tabel baru, atau `ADD SYSTEM VERSIONING` pada tabel yang sudah ada.

## Attribute

| Atribut | Deskripsi |
| :--- | :--- |
| **`WITH SYSTEM VERSIONING`** | Klausul untuk mengaktifkan *system-versioning* saat membuat tabel baru (`CREATE TABLE`). |
| **`ADD SYSTEM VERSIONING`** | Klausul pada `ALTER TABLE` untuk mengaktifkan *versioning* pada tabel yang sudah ada. |
| **`DROP SYSTEM VERSIONING`** | Klausul pada `ALTER TABLE` untuk menonaktifkan *versioning* pada tabel. |
| **`WITHOUT SYSTEM VERSIONING`** | Opsi kolom untuk mengecualikan kolom tertentu dari pencatatan riwayat. |
| **`ROW START` / `ROW END`** | Kolom *timestamp* yang menandai awal dan akhir masa berlaku setiap versi baris. |
| **`PERIOD FOR SYSTEM_TIME`** | Mendefinisikan nama kolom periode awal dan akhir secara eksplisit. |

## Example

Berikut adalah contoh implementasi kode untuk **System-Versioning** di MariaDB.

### code snipet 1

**Tabel Versioned Sederhana** — Kolom waktu dibuat tersembunyi oleh server.

```sql
CREATE TABLE produk (
  id INT PRIMARY KEY,
  nama VARCHAR(50),
  harga INT
) WITH SYSTEM VERSIONING;
```

### code snipet 2

**Kolom Periode Eksplisit** — Kolom awal dan akhir masa berlaku diberi nama sendiri.

```sql
CREATE TABLE karyawan (
  id INT PRIMARY KEY,
  jabatan VARCHAR(50),
  mulai TIMESTAMP(6) GENERATED ALWAYS AS ROW START,
  akhir TIMESTAMP(6) GENERATED ALWAYS AS ROW END,
  PERIOD FOR SYSTEM_TIME (mulai, akhir)
) WITH SYSTEM VERSIONING;
```

### code snipet 3

**Mengecualikan Kolom** — Perubahan pada `jumlah_login` saja tidak dicatat.

```sql
CREATE TABLE pengguna (
  id INT PRIMARY KEY,
  email VARCHAR(100),
  jumlah_login INT WITHOUT SYSTEM VERSIONING
) WITH SYSTEM VERSIONING;
```

### code snipet 4

**Mengaktifkan pada Tabel yang Sudah Ada** — Riwayat mulai dicatat sejak *versioning* diaktifkan.

```sql
CREATE TABLE pelanggan (id INT PRIMARY KEY, kota VARCHAR(50));
ALTER TABLE pelanggan ADD SYSTEM VERSIONING;
```

### code snipet 5

**Menonaktifkan Versioning** — Seluruh riwayat tabel bisa ikut terhapus.

```sql
ALTER TABLE pelanggan DROP SYSTEM VERSIONING;
```

## Security and Privacy

* **Integritas Audit Trail:** Kolom `ROW_START` dan `ROW_END` dikelola otomatis oleh server sehingga mencegah manipulasi waktu perubahan oleh pengguna aplikasi.
* **Hati-hati dengan `DROP SYSTEM VERSIONING`:** Batasi hak akses `ALTER TABLE` karena menonaktifkan *system-versioning* dapat menghapus seluruh riwayat perubahan tabel.

## Technical Summary

* **Cakupan Pencatatan:** Setiap `INSERT`, `UPDATE`, dan `DELETE` otomatis memperbarui masa berlaku baris yang terdampak.
* **Optimasi Penyimpanan:** Gunakan `WITHOUT SYSTEM VERSIONING` pada kolom yang sering berubah namun tidak membutuhkan audit (seperti `jumlah_login`).

## Spesifications

* **Database Engine:** MariaDB (Relational / SQL)
* **Fitur Utama:** SQL:2011 Temporal Tables (`SYSTEM VERSIONING`)
* **Presisi Waktu:** Mendukung `TIMESTAMP(6)` (mikrodetik)

## Compability

| Teknologi / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| **MariaDB Server (10.3+)** | Kompatibel Penuh | Mendukung `WITH SYSTEM VERSIONING` dan `PERIOD FOR SYSTEM_TIME`. |
| **MariaDB CLI / DBeaver / HeidiSQL** | Kompatibel Penuh | Dapat langsung dijalankan sebagai kueri DDL standar. |
| **XAMPP / Laragon (MariaDB)** | Kompatibel Penuh | Berjalan langsung pada lingkungan pengembangan lokal. |

## Reference

- MariaDB. (2026). *System-Versioned Tables — MariaDB Knowledge Base*. [https://mariadb.com/kb/en/system-versioned-tables/](https://mariadb.com/kb/en/system-versioned-tables/)
- MariaDB. (2026). *Temporal Tables — MariaDB Knowledge Base*. [https://mariadb.com/kb/en/temporal-tables/](https://mariadb.com/kb/en/temporal-tables/)
