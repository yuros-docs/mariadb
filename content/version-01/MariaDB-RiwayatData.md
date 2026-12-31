---
date: 27-12-2026T09:00:00+07:00.
title: "MariaDB Temporal Tables: Riwayat Data"
group: "MariaDB"
sorts: 6
terms: "programing"
owner: Nabila Zahra
description: "Dokumentasi cara membentuk, membaca, dan menghapus riwayat data pada tabel system-versioned di MariaDB."
---

## General

**Riwayat data** adalah versi lama baris yang disimpan secara otomatis saat terjadi `UPDATE` atau `DELETE` pada tabel *system-versioned*. Riwayat dibaca dengan klausul `FOR SYSTEM_TIME` dan dipangkas dengan perintah `DELETE HISTORY`.

Contoh berikut memakai tabel `produk` dari bagian *System-Versioning*. Perintah `SET @@timestamp` hanya digunakan untuk simulasi tanggal.

## Attribute

| Atribut | Deskripsi |
| :--- | :--- |
| **`FOR SYSTEM_TIME ALL`** | Menampilkan seluruh versi baris (baik versi lama maupun aktif) beserta masa berlakunya. |
| **`FOR SYSTEM_TIME AS OF`** | Melihat kondisi data pada satu titik waktu tertentu. |
| **`FOR SYSTEM_TIME BETWEEN`** | Menampilkan semua versi baris yang berlaku di dalam rentang waktu tertentu. |
| **`DELETE HISTORY`** | Menghapus riwayat lama sebelum waktu tertentu tanpa mengganggu data aktif. |
| **`ROW_START` / `ROW_END`** | Kolom *pseudo* tersembunyi untuk menampilkan awal dan akhir masa berlaku setiap versi baris. |

## Example

Berikut adalah contoh kueri untuk mengelola dan membaca **Riwayat Data** di MariaDB.

### code snipet 1

**Membentuk Riwayat** — Harga Kopi diubah dan Teh dihapus, sehingga versi lamanya tersimpan.

```sql
SET @@timestamp = UNIX_TIMESTAMP('2026-01-10 09:00:00');
INSERT INTO produk VALUES (1, 'Kopi', 20000), (2, 'Teh', 15000);
SET @@timestamp = UNIX_TIMESTAMP('2026-03-01 09:00:00');
UPDATE produk SET harga = 25000 WHERE id = 1;
SET @@timestamp = UNIX_TIMESTAMP('2026-06-01 09:00:00');
DELETE FROM produk WHERE id = 2;
SET @@timestamp = DEFAULT;
```

### code snipet 2

**Melihat Seluruh Riwayat** — Menampilkan versi lama dan versi aktif beserta masa berlakunya.

```sql
SELECT *, ROW_START, ROW_END
FROM produk FOR SYSTEM_TIME ALL
ORDER BY id, ROW_START;
```

### code snipet 3

**Kondisi pada Waktu Tertentu** — Per 1 Februari 2026, harga Kopi masih 20000 dan Teh masih ada.

```sql
SELECT * FROM produk
FOR SYSTEM_TIME AS OF TIMESTAMP'2026-02-01 00:00:00';
```

### code snipet 4

**Riwayat dalam Rentang Waktu** — Menampilkan semua versi yang berlaku antara Februari dan April.

```sql
SELECT *, ROW_START, ROW_END FROM produk
FOR SYSTEM_TIME BETWEEN '2026-02-01' AND '2026-04-01';
```

### code snipet 5

**Menghapus Riwayat Lama** — Membuang versi yang sudah berakhir sebelum 1 April. Data aktif tetap aman. Perintah ini memerlukan hak akses `DELETE HISTORY`.

```sql
DELETE HISTORY FROM produk BEFORE SYSTEM_TIME '2026-04-01 00:00:00';
```

## Security and Privacy

* **Hak Akses Khusus:** Perintah `DELETE HISTORY` memerlukan *privilege* khusus `DELETE HISTORY`, sehingga pengguna biasa tidak dapat menghapus jejak audit riwayat.
* **Perlindungan Data Aktif:** Pemangkasan riwayat dengan `DELETE HISTORY` hanya menghapus baris historis yang sudah berakhir dan tidak memengaruhi data yang sedang aktif.

## Technical Summary

* **Pola Kueri Temporal:** Mendukung pengambilan data secara penuh (`ALL`), *point-in-time* (`AS OF`), maupun rentang waktu (`BETWEEN`).
* **Simulasi Pengujian:** Variabel sesi `SET @@timestamp` memudahkan simulasi perubahan waktu saat pengujian, dan harus dikembalikan dengan `SET @@timestamp = DEFAULT`.

## Spesifications

* **Database Engine:** MariaDB (Relational / SQL)
* **Klausul Kueri:** `FOR SYSTEM_TIME` (`ALL`, `AS OF`, `BETWEEN`)
* **Manajemen Penyimpanan:** `DELETE HISTORY FROM ... BEFORE SYSTEM_TIME`

## Compability

| Teknologi / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| **MariaDB Server (10.3+)** | Kompatibel Penuh | Mendukung seluruh klausul `FOR SYSTEM_TIME` dan `DELETE HISTORY`. |
| **MariaDB CLI / DBeaver / HeidiSQL** | Kompatibel Penuh | Dapat langsung dijalankan sebagai kueri DML/DQL standar. |
| **XAMPP / Laragon (MariaDB)** | Kompatibel Penuh | Berjalan langsung pada lingkungan pengembangan lokal. |

## Reference

- MariaDB. (2026). *System-Versioned Tables — MariaDB Knowledge Base*. [https://mariadb.com/kb/en/system-versioned-tables/](https://mariadb.com/kb/en/system-versioned-tables/)
- MariaDB. (2026). *DELETE HISTORY — MariaDB Knowledge Base*. [https://mariadb.com/kb/en/delete/](https://mariadb.com/kb/en/delete/)
