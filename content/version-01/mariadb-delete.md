---
date: 2026-12-27T14:00:00+07:00
title: "Mariadb Delete"
group: "Mariadb"
sorts: 8 (Table Statements)
terms: "programing"
owner: Refa Medina
description: "Dokumentasi 5 contoh Mariadb Delete"
---

## General
MariaDB DELETE adalah perintah SQL yang digunakan untuk menghapus satu atau beberapa baris data dari sebuah tabel.

## Attribute
DELETE: Menghapus data dari tabel.

FROM: Menentukan tabel tempat data akan dihapus.

WHERE: Menentukan kondisi data yang akan dihapus.

ORDER BY: Mengatur urutan data yang menjadi sasaran penghapusan.

LIMIT: Membatasi jumlah baris data yang dihapus.

LOW_PRIORITY: Menunda proses penghapusan sampai tidak ada proses pembacaan tabel yang sedang berlangsung.

QUICK: Mengoptimalkan operasi penghapusan pada kondisi tertentu.

## Example



###  contoh 1: Hapus Data Berdasarkan ID

```
DELETE FROM mahasiswa
WHERE id = 5;
```

###  contoh 2: Hapus Data Berdasarkan Jurusan

```
DELETE FROM mahasiswa
WHERE jurusan = 'Informatika';
```

###  contoh 3: Hapus 2 Baris Pertama

```
DELETE FROM mahasiswa
LIMIT 2;
```

###  contoh 4: Hapus Data Terakhir Berdasarkan ID

```
DELETE FROM mahasiswa
ORDER BY id DESC
LIMIT 1;
```

###  contoh 5: Hapus Data dan Kembalikan Hasilnya

```
DELETE FROM mahasiswa
WHERE id = 5
RETURNING *;
```

## Security and Privacy
Perintah DELETE dapat menghapus data secara permanen dari tabel.


## Technical Summary
MariaDB DELETE menggunakan sintaks SQL dengan beberapa klausa tambahan, yaitu LOW_PRIORITY, QUICK, IGNORE, WHERE, ORDER BY, LIMIT, dan RETURNING.


## Spesifications

MariaDB DELETE merupakan perintah SQL yang termasuk dalam Data Manipulation Language (DML).

## Compability

| Platform | Keterangan |
| :--- | :--- |
| **MariaDB Server** | Mendukung penuh perintah `DELETE` beserta seluruh klausa tambahannya (seperti `RETURNING` mulai versi 10.0.5). |
| **Database Client** | Dapat dijalankan melalui CLI (MariaDB Client) maupun aplikasi GUI (seperti DBeaver, phpMyAdmin, dan HeidiSQL). |

## Reference
MariaDB Foundation. (n.d.). *DELETE*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/changing-deleting-data/delete




