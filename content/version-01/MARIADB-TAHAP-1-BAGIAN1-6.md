---
date: 2026-12-24T09:00:00+07:00
title: "MariaDB"
group: "Database Programming"
sorts: 1
terms: "database"
owner: "Ideta Aicida Nurhaliza"
description: "Dokumentasi mengenai pengenalan MariaDB, fitur dan kegunaannya, proses pengunduhan, instalasi, cara menghubungkan ke database, serta contoh penggunaan perintah SQL untuk mengelola database."
---

## General
MariaDB adalah sistem manajemen basis data relasional (*Relational Database Management System* / RDBMS) yang bersifat *open-source*. MariaDB digunakan untuk menyimpan, mengelola, dan mengambil data menggunakan bahasa SQL, serta merupakan pengembangan dari MySQL yang dirancang agar kompatibel dengan berbagai aplikasi berbasis MySQL.

Dokumentasi ini mencakup enam bagian utama:
1. **Pengenalan MariaDB:** Fungsi dasar, informasi sesi, dan metadata server.
2. **Fitur dan Kegunaan:** Pengelolaan skema, tabel, relasi, dan hak akses.
3. **Mengunduh MariaDB:** Persiapan paket dan pengecekan sistem operasi.
4. **Instalasi MariaDB:** Pemasangan via APT, Homebrew, dan pengelolaan layanan `systemd`.
5. **Menghubungkan ke MariaDB:** Akses klien interaktif dan verifikasi koneksi.
6. **Memulai Penggunaan:** Operasi CRUD dasar pada basis data perpustakaan.

## Attribute
- **Kategori Sistem:** RDBMS *open-source* (kompatibel dengan ekosistem MySQL)
- **Bahasa Kueri:** SQL
- **Klien CLI Utama:** `mariadb`
- **Layanan Sistem (Linux):** `mariadb` (`systemd`)
- **Platform Pendukung:** Windows, Linux, macOS, Docker

## Example

### code snippet 1 — Informasi Versi, Tanggal, Sesi, dan Pengguna

```
SELECT VERSION();
SELECT CURDATE();
SELECT NOW();
SELECT DATABASE();
SELECT USER();
```
### code snippet 2 — DDL Dasar & Pemeriksaan Struktur Tabel

```
CREATE DATABASE Perpustakaan;
USE Perpustakaan;

CREATE TABLE Mahasiswa (
  id INT,
  nama VARCHAR(100)
);

SHOW TABLES;
DESCRIBE Mahasiswa;
```

### code snippet 3 — Persiapan & Pengunduhan Paket (Debian/Ubuntu) 

```
uname -a
lsb_release -a
apt search mariadb-server
sudo apt update
sudo apt install mariadb-server
```

### code snippet 4 — Instalasi & Manajemen Layanan (systemd / Homebrew) 

```
sudo apt install mariadb-server
brew install mariadb
sudo systemctl start mariadb
sudo systemctl status mariadb
```

### code snippet 5 — Koneksi Klien & CRUD Dasar 

```
mariadb -u root -p
mariadb -u admin -p
mariadb -u root -p Perpustakaan
```

```
SELECT 1;
EXIT;

CREATE DATABASE DataPerpustakaan;

CREATE TABLE Buku (
  id INT PRIMARY KEY,
  judul VARCHAR(100),
  penulis VARCHAR(100)
);

INSERT INTO Buku
VALUES (1, 'Laskar Pelangi', 'Andrea Hirata');

SELECT * FROM Buku;

UPDATE Buku
SET judul = 'Sang Pemimpi'
WHERE id = 1;
```

## Security and Privacy ​
- Amankan akun root dan akun administratif dengan kata sandi yang kuat serta terapkan prinsip least privilege untuk setiap pengguna basis data. ​
- Gunakan parameterized queries pada aplikasi (Java, Python, Node.js, C/C++) untuk mencegah SQL injection, serta batasi akses jaringan server MariaDB hanya ke host yang diizinkan. ​

## Technical Summary 
​Alur kerja operasional MariaDB dimulai dari instalasi paket server/klien (apt atau brew), pengaktifan layanan (systemctl start mariadb), autentikasi melalui klien mariadb -u <user> -p, lalu eksekusi pernyataan DDL (CREATE DATABASE, CREATE TABLE) dan DML (INSERT, SELECT, UPDATE).

## Specifications 
|Aspek |Spesifikasi |
|--------|---------|
|Model Basis Data|Relasional (RDBMS)|
|Klien Baris Perintah|mariadb|
|Kunci Utama Contoh|PRIMARY KEY pada Buku.id|
|Tipe Data Contoh|INT, VARCHAR(100)|
|Fungsi Metadata Contoh|VERSION(), CURDATE(), NOW(), DATABASE(), USER()|

## Compatibility 
|Lingkungan/Bahasa|Status|Catatan|
|----------|---------|---------|
|Linux (Debian/Ubuntu/systemd)|Didukung penuh|Instalasi via APT dan kontrol layanan systemctl|
|macOS|Didukung penuh|Instalasi via Homebrew (brew install mariadb)|
|Windows & Docker|Didukung penuh|Installer resmi atau container image|
|Java, Python, C, C++, Node.js|Didukung penuh|Terhubung melalui driver / konektor standar|
|Aplikasi berbasis MySQL|Kompatibel tinggi|Dirancang meneruskan kompatibilitas ekosistem MySQL|

## Reference ​
- MariaDB Foundation. (n.d.). MariaDB documentation. MariaDB. https://mariadb.com/docs 


