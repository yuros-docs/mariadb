---
date: 2026-12-29T06:15:00+07:00
title: MariaDB Introduction to Relational Databases
group: MariaDB
sorts: 6
terms: "database"
owner: Raihan Ahmad Priyono
description: Panduan singkat dan sederhana mengenai konsep dasar database relasional, struktur tabel, dan penggunaan SQL
---

## General
Database adalah kumpulan file data yang saling terkait. Perangkat lunak untuk mengelola database disebut DBMS (Database Management System)

Saat ini sebagian besar database adalah database relasional (relational database), yaitu database yang menyimpan data dalam bentuk tabel-tabel yang saling terhubung melalui kolom yang sama (common field). Misalnya, tabel products dan tabel invoices dapat dihubungkan melalui kolom product_code

Untuk mencari, menambahkan, atau mengubah data di dalam database relasional, digunakan bahasa standar bernama SQL (Structured Query Language)

## Attribute
Table (Tabel): Kumpulan data terstruktur yang terdiri dari baris dan kolom

Row / Record (Baris): Satu entitas data tunggal di dalam tabel 

Column / Attribute / Field (Kolom): Satu bagian data spesifik yang menjelaskan record 

Common Field: Kolom yang sama di dua tabel berbeda yang berfungsi untuk menghubungkan (relasi) kedua tabel tersebut

DBMS: Perangkat lunak pengelola database (seperti MariaDB)

SQL: Bahasa standar untuk memanipulasi data di hampir semua database relasional

## Example
 
###  code snipet 1
Membuat tabel products
```
CREATE TABLE products (
  product_code VARCHAR(10) PRIMARY KEY,
  description VARCHAR(100),
  price DECIMAL(10,2)
);
```
###  code snipet 2
Membuat tabel invoices yang terhubung melalui kolom product_code
```
CREATE TABLE invoices (
  invoice_code INT,
  invoice_line INT,
  product_code VARCHAR(10),
  quantity INT
);
```
###  code snipet 3
Menambahkan record (baris data) ke dalam tabel products
```
INSERT INTO products (product_code, description, price)
VALUES ('A416', 'Nails, box', 0.14);
```
###  code snipet 4
Menampilkan semua data dari tabel products
```
SELECT * FROM products;
```
###  code snipet 5
Menggabungkan tabel invoices dan products berdasarkan kolom relasi product_code
```
SELECT i.invoice_code, p.description, i.quantity
FROM invoices i
JOIN products p ON i.product_code = p.product_code;
```
## Security and Privacy
Integritas & Privasi Data: Karena data dibagi ke dalam beberapa tabel yang saling terhubung, pastikan hak akses pengguna diatur agar pengguna hanya bisa melihat tabel yang relevan

Pengelolaan Terpusat: Penggunaan DBMS membantu mengontrol akses dan perubahan data secara terstruktur dibandingkan menyimpan data dalam file terpisah secara manual

## Technical Summary
Struktur Data: Menggunakan model relasional berbasis tabel (baris = record, kolom = attribute/field)

Portabilitas SQL: Sebagian besar perintah SQL yang dipelajari di MariaDB bersifat standar dan dapat digunakan langsung di sistem database relasional lain

## Spesifications
Model Database: Relational Database (RDBMS)

Bahasa Kueri: SQL

## Compability
| Teknologi | Status Kompabilitas | Keterangan |
| --- | --- | --- |
| MariaDB | didukung penuh| Mendukung penuh SQL dan model database relasiona |
| MySQL | didukung penuh | MariaDB awalnya dibuat sebagai pengganti langsung (drop-in replacement) untuk MySQL |
| PostgreSQL | didukung  | Mendukung hampir seluruh sintaks SQL standar |
| Oracle Database |didukung | Mendukung SQL standar dengan beberapa tambahan fitur spesifik |
| SQL Server |didukung | Mendukung SQL standar untuk pengelolaan tabel relasional |

## Reference
MariaDB. (n.d.). Introduction to relational databases. Diakses pada 29 Desember 2026, dari https://mariadb.com/docs/general-resources/database-theory/introduction-to-relational-databases
