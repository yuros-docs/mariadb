---
date: 2026-12-29
title: Arsitektur Dasar MariaDB server
group: 3
sorts: 3
terms: mariadb
owner: SITI NUR HANIFAH 
description: DOKUMENTASI MARIADB
---

## General
MariaDB Server memakai model Client-Server yang dibagi ke beberapa lapisan (layered architecture). Bagian koneksi, pemrosesan perintah SQL, dan penyimpanan data fisik dipisah lewat antarmuka tersendiri supaya tiap bagian bisa dikembangkan atau diganti tanpa mengganggu bagian lain.

## Attribute
1. Client dan Connection Layer berfungsi sebagai alat pengecekan username, password, dan autentikasi 
2. Thread Handling berfungsi sebagai satu koneksi klien ditangani oleh satu thread OS sendiri. 
3. SQL Layer berfungsi sebagai menyimpan hasil query SELECT yang identik di memori agar bisa langsung dikembalikan jika tabel belum berubah (pada konfigurasi modern umumnya dinonaktifkan demi menghindari perebutan lock saat trafik tulis tinggi)

## Example

Conain of example of code

###  Cek versi MariaDB Server
SELECT VERSION() AS versi_mariadb;

###  SHOW ENGINES;

SHOW VARIABLES LIKE 'default_storage_engine';


###  DROP TABLE IF EXISTS produk;

CREATE TABLE produk (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    kategori VARCHAR(50) NOT NULL,
    harga INT NOT NULL,
    INDEX idx_kategori (kategori)
) ENGINE=InnoDB;

INSERT INTO produk (nama, kategori, harga) VALUES
('Mouse Wireless', 'Elektronik', 150000),
('Keyboard Mechanical', 'Elektronik', 450000),
('Buku Algoritma', 'Buku', 85000),
('Botol Minum', 'Aksesoris', 60000);

-- Lihat rencana eksekusi dari Query Optimizer
EXPLAIN SELECT * FROM produk WHERE kategori = 'Elektronik';

###  Cek mode thread handling (one-thread-per-connection atau pool-of-threads)
SHOW VARIABLES LIKE 'thread_handling';


###  InnoDB untuk data transaksi (ACID, bisa rollback)
CREATE TABLE transaksi (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama_pembeli VARCHAR(100) NOT NULL,
    total INT NOT NULL
) ENGINE=InnoDB;

## Security and Privacy

MariaDB menyediakan perlindungan untuk data yang bergerak di jaringan dan data yang tersimpan di disk (dokumen enkripsi). Fitur itu baru bekerja setelah administrator mengonfigurasinya

## Technical Summary

MariaDB sangat cocok digunakan untuk web yang ber tema perbelanjaan karena memiliki sistem baris data irasional dan terbuka 

## Spesifications

tidak ada spesifikasi tertentu 

## Compability

tidak ditemukan 

## Reference

list of reference for documentation compilation, Use APA Style of citation
- MariaDB Server Architecture
https://mariadb.com/docs/server/architecture
