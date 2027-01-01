---
date: 2026-12-29T09:00:00+07:00
title: "Koneksi MariaDB dengan Python "
group: "MariaDB"
sorts: 1
terms: "databases"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari Mariadb ."
---

## General

**MariaDB Connector/Python** adalah pustaka (*driver*) resmi yang memungkinkan program Python terhubung dan berinteraksi secara langsung dengan basis data **MariaDB** maupun **MySQL**. Pustaka ini dirancang mengikuti standar **Python DB API 2.0 (PEP-249)**, sehingga pola pemrogramannya konsisten dan mudah dipahami oleh pengembang Python.

Melalui konektor ini, aplikasi dapat membuka koneksi, menjalankan kueri SQL (baik sinkron maupun asinkron pada versi 2.0), mengelola transaksi (*commit* dan *rollback*), serta memanfaatkan *connection pooling* untuk meningkatkan efisiensi akses basis data. Pemasangannya pun sangat praktis melalui manajer paket `pip` (`pip install mariadb`).

## Attribute

Beberapa fitur utama dan karakteristik penting dari **MariaDB Connector/Python** meliputi:

* **Kepatuhan DB API 2.0 (PEP-249):** Menyediakan objek standar seperti `Connection` dan `Cursor` beserta metode `execute()`, `executemany()`, `fetchone()`, `fetchall()`, `commit()`, dan `rollback()`.
* **Dukungan Parameterized Queries:** Menggunakan tanda tanya (`?`) sebagai *placeholder* untuk memisahkan perintah SQL dari data input pengguna.
* **Transaksi Manual Secara Bawaan:** Secara default, *autocommit* dinonaktifkan sehingga perubahan data (`INSERT`, `UPDATE`, `DELETE`) baru akan tersimpan secara permanen setelah memanggil `conn.commit()`.
* **Connection Pooling:** Mendukung pengelolaan kumpulan koneksi yang dapat digunakan ulang guna mengurangi beban pembuatan koneksi baru secara berulang.
* **Pilihan Distribusi Fleksibel:** Tersedia dalam bentuk ekstensi C (*C extension*) untuk performa maksimal (berbasis MariaDB Connector/C), *pre-compiled binary wheels*, maupun *Pure Python* (pada versi 2.0) yang juga mendukung operasi asinkron (`async`/`await`).

## Example

Berikut adalah lima contoh implementasi **MariaDB Connector/Python** yang sederhana dengan skenario yang berbeda-beda.

### code snipet 1

**Membuka Koneksi Sederhana ke MariaDB**

```python
import mariadb
import sys

try:
    conn = mariadb.connect(
        user="admin",
        password="password123",
        host="localhost",
        port=3306,
        database="toko_buku"
    )
    print("Berhasil terhubung ke MariaDB!")
    conn.close()
except mariadb.Error as e:
    print(f"Gagal terhubung ke MariaDB: {e}")
    sys.exit(1)
```

### code snipet 2

**Mengambil Data dengan Kueri Berparameter (`SELECT`)**

```python
import mariadb

conn = mariadb.connect(
    user="admin",
    password="password123",
    host="localhost",
    database="toko_buku"
)
cur = conn.cursor()

cur.execute("SELECT judul, harga FROM buku WHERE kategori = ?", ("Pemrograman",))

for judul, harga in cur:
    print(f"Judul: {judul} | Harga: Rp{harga}")

conn.close()
```

### code snipet 3

**Menambahkan Data Baru dengan Transaksi (`INSERT` dan `commit`)**

```python
import mariadb

conn = mariadb.connect(
    user="admin",
    password="password123",
    host="localhost",
    database="toko_buku"
)
cur = conn.cursor()

cur.execute(
    "INSERT INTO buku (judul, kategori, harga) VALUES (?, ?, ?)",
    ("Belajar Python Dasar", "Pemrograman", 75000)
)

conn.commit()
print(f"Data berhasil ditambahkan dengan ID: {cur.lastrowid}")
conn.close()
```

### code snipet 4

**Menyisipkan Banyak Data Sekaligus (`executemany`)**

```python
import mariadb

conn = mariadb.connect(
    user="admin",
    password="password123",
    host="localhost",
    database="toko_buku"
)
cur = conn.cursor()

daftar_buku = [
    ("Dasar SQL", "Basis Data", 65000),
    ("Panduan MariaDB", "Basis Data", 80000),
    ("Algoritma Sederhana", "Pemrograman", 70000)
]

cur.executemany(
    "INSERT INTO buku (judul, kategori, harga) VALUES (?, ?, ?)",
    daftar_buku
)

conn.commit()
print(f"{cur.rowcount} baris data berhasil ditambahkan.")
conn.close()
```

### code snipet 5

**Menangani Kesalahan Transaksi dengan `rollback()`**

```python
import mariadb

conn = mariadb.connect(
    user="admin",
    password="password123",
    host="localhost",
    database="toko_buku"
)
cur = conn.cursor()

try:
    cur.execute("UPDATE buku SET harga = ? WHERE id = ?", (90000, 1))
    conn.commit()
    print("Harga buku berhasil diperbarui.")
except mariadb.Error as e:
    conn.rollback()
    print(f"Terjadi kesalahan, perubahan dibatalkan: {e}")
finally:
    conn.close()
```

## Security and Privacy

Penggunaan **MariaDB Connector/Python** menyediakan beberapa mekanisme penting untuk menjaga keamanan dan privasi data:

* **Pencegahan SQL Injection:** Selalu gunakan *parameterized queries* (`?`) saat memasukkan data pengguna ke dalam `execute()` atau `executemany()`. Hindari penggabungan string manual (seperti *f-string* atau operator `+`) pada perintah SQL.
* **Enkripsi Koneksi TLS/SSL:** Konektor mendukung parameter enkripsi TLS (`ssl`, `ssl_ca`, `ssl_cert`, `ssl_key`) serta properti pemeriksaan sertifikat agar data yang dikirim melalui jaringan tetap aman dari penyadapan.
* **Perlindungan Kredensial:** Simpan informasi sensitif seperti `user` dan `password` di dalam variabel lingkungan (*environment variables*), bukan ditulis langsung (*hardcoded*) di dalam kode sumber.

## Technical Summary

Secara teknis, **MariaDB Connector/Python** (versi stabil 1.1) ditulis dalam bahasa C dan memanfaatkan pustaka klien **MariaDB Connector/C** sebagai lapisan transportasi komunikasi klien-server:

1. **Protokol Biner & Teks:** Kueri yang menggunakan parameter (`?`) secara bawaan memanfaatkan protokol biner (*server-side prepared statements*), sehingga eksekusi berulang dan operasi massal (*bulk insert* dengan `executemany`) berjalan jauh lebih cepat.
2. **Manajemen Sumber Daya:** Setiap objek `Cursor` dan `Connection` mengelola alokasi memori secara efisien, dan disarankan untuk selalu ditutup (`close()`) atau dibungkus dengan blok `try...finally` maupun *context manager* (`with`) agar tidak terjadi kebocoran koneksi.

## Spesifications

* **Kategori Teknologi:** Driver Basis Data Relasional (*Database Connector*) untuk Python.
* **Standar API:** Python DB API 2.0 (**PEP-249**).
* **Lisensi:** GNU Lesser General Public License (LGPL) v2.1.
* **Prasyarat:** Python 3.9 atau lebih baru; MariaDB Connector/C 3.3.1+ (jika membangun ekstensi C dari kode sumber).
* **Perintah Instalasi:** `pip install mariadb` (versi stabil 1.1) atau `pip install --pre mariadb` (versi 2.0 dengan opsi *Pure Python* dan dukungan `async`/`await`).

## Compability

Tabel berikut merangkum kompatibilitas **MariaDB Connector/Python** dengan berbagai teknologi dan lingkungan pengembangan:

| Komponen / Lingkungan | Tingkat Dukungan | Keterangan |
| :--- | :--- | :--- |
| **MariaDB Server** | Penuh | Mendukung penuh fitur modern MariaDB termasuk protokol biner dan tipe data `VECTOR`. |
| **MySQL Server** | Penuh | Kompatibel dengan protokol klien-server MySQL. |
| **Python 3.9 – 3.14** | Penuh | Tersedia paket *binary wheels* siap pakai untuk berbagai versi Python modern. |
| **Sistem Operasi (Linux, Windows, macOS)** | Penuh | Dapat diinstal melalui `pip` di seluruh sistem operasi utama. |
| **Asyncio (`async`/`await`)** | Didukung (v2.0+) | Tersedia melalui `asyncConnect` dan `AsyncCursor` pada Connector/Python versi 2.0. |

## Reference

- MariaDB. (2026). *MariaDB Connector/Python*. MariaDB Documentation. https://mariadb.com/docs/connectors/mariadb-connector-python
- MariaDB. (2026). *Quickstart Guide: MariaDB Connector/Python*. MariaDB Documentation. https://mariadb.com/docs/connectors/connectors-quickstart-guides/connector-python-guide
