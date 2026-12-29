---
date: 2026-12-27
title: MariaDB DELETE
Group: MariaDB
sorts: 6
terms: Programming
owner: Refa Medina
description: Dokumentasi 5 contoh dari MariaDB DELETE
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
###  Contoh 1
DELETE FROM mahasiswa

WHERE id = 5;

###  Contoh 2
DELETE FROM mahasiswa

WHERE jurusan = 'Informatika';

###  Contoh 3
DELETE FROM mahasiswa
LIMIT 2;

###  Contoh 4
DELETE FROM mahasiswa

ORDER BY id DESC

LIMIT 1;

###  Contoh 5
DELETE FROM mahasiswa

WHERE id = 5

RETURNING *;

## Security and Privacy
Perintah DELETE dapat menghapus data secara permanen dari tabel.

## Technical Summary
MariaDB DELETE menggunakan sintaks SQL dengan beberapa klausa tambahan, yaitu LOW_PRIORITY, QUICK, IGNORE, WHERE, ORDER BY, LIMIT, dan RETURNING.

## Spesifications
MariaDB DELETE merupakan perintah SQL yang termasuk dalam Data Manipulation Language (DML).

## Compability
MariaDB Server dan Database Client

## Reference
MariaDB Foundation. (n.d.). DELETE. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/changing-deleting-data/delete
