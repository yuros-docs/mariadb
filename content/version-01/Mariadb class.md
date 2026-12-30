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

### Contoh kode 1
```
CREATE DATABASE IF NOT EXISTS sekolah;

USE sekolah;

CREATE TABLE IF NOT EXISTS siswa (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    umur INT,
    alamat VARCHAR(150),
    jurusan VARCHAR(50)
);

DESCRIBE siswa;
```

### contoh kode 2
```
USE sekolah;

INSERT INTO siswa (nama, umur, alamat, jurusan)
VALUES
('Andi', 20, 'Jakarta', 'Informatika'),
('Budi', 21, 'Bandung', 'Sistem Informasi'),
('Citra', 19, 'Surabaya', 'Informatika'),
('Dina', 20, 'Semarang', 'Manajemen'),
('Eko', 22, 'Yogyakarta', 'Informatika');

SELECT * FROM siswa;
```

###contoh kode 3
```
USE sekolah;

SELECT nama, umur, jurusan
FROM siswa
WHERE jurusan = 'Informatika'
AND umur >= 20
ORDER BY nama ASC;
```

### Contoh Kode 4

```
USE sekolah;

UPDATE siswa
SET alamat = 'Tangerang Selatan',
    umur = 21
WHERE id = 1;

SELECT * FROM siswa
WHERE id = 1;
```

### contoh Kode 5
```
USE sekolah;

DELETE FROM siswa
WHERE id = 5;

SELECT * FROM siswa;
```

### Security and Privacy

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
