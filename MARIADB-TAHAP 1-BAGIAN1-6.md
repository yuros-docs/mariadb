

|date: |2026-12-24T09:00:00+07:00|
|---------|---------|
|title: |"MariaDB"|
|group:| "Database Programming"|
|sorts:| 1|
|terms:| "database"|
|owner:| Ideta Aicida Nurhaliza|
|description:| "Dokumentasi mengenai pengenalan MariaDB, fitur dan kegunaannya, proses pengunduhan, instalasi, cara menghubungkan ke database, serta contoh penggunaan perintah SQL untuk mengelola database."|

## MARIADB
### Bagian 1 - Pengenalan MariaDB
MariaDB adalah sistem manajemen database relasional (Relational Database Management System/RDBMS) yang bersifat open source. MariaDB digunakan untuk menyimpan, mengelola, dan mengambil data menggunakan bahasa SQL.

MariaDB merupakan pengembangan dari MySQL dan dirancang agar kompatibel dengan berbagai aplikasi yang menggunakan MySQL.

MariaDB dapat digunakan untuk berbagai kebutuhan, seperti pengelolaan data mahasiswa, perpustakaan, transaksi, dan informasi lainnya.

### 5 Contoh MariaDB
1. Menampilkan versi MariaDB yang sedang digunakan

SELECT VERSION();

2. Menampilkan tanggal saat ini dari sistem database

SELECT CURDATE();

3. Menampilkan tanggal dan waktu saat ini

SELECT NOW();

4. Menampilkan database yang sedang digunakan

SELECT DATABASE();

5. Menampilkan informasi pengguna yang sedang terhubung

SELECT USER();

### Bagian 2 - Fitur dan Kegunaan MariaDB
MariaDB memiliki berbagai fitur yang membantu pengguna dalam mengelola database. MariaDB mendukung penggunaan SQL, penyimpanan data dalam tabel, pengelolaan hubungan antartabel, serta pengaturan hak akses pengguna.

MariaDB juga dapat digunakan untuk aplikasi berbasis web dan dihubungkan dengan berbagai bahasa pemrograman, seperti Java, Python, C, C++, dan Node.js.

### 5 Contoh MariaDB

1. Membuat database  untuk menyimpan data perpustakaan

CREATE DATABASE Perpustakaan;

2. Memilih database Perpustakaan untuk digunakan

USE Perpustakaan;

3. Membuat tabel Mahasiswa dengan kolom id dan nama

CREATE TABLE Mahasiswa (

  id INT,
  
  nama VARCHAR(100)
  
);

4. Menampilkan daftar tabel dalam database yang aktif

SHOW TABLES;

5. Menampilkan struktur kolom pada tabel Mahasiswa

DESCRIBE Mahasiswa;

### Bagian 3- Mengunduh MariaDB
Untuk menggunakan MariaDB, pengguna perlu mengunduh perangkat lunak melalui website resmi MariaDB. Pengguna dapat memilih versi MariaDB yang sesuai dengan kebutuhan dan sistem operasi yang digunakan.

MariaDB menyediakan pilihan instalasi untuk beberapa sistem operasi, seperti Windows, Linux, dan macOS. Selain itu, MariaDB juga dapat digunakan melalui Docker.

Sebelum mengunduh, pengguna perlu memastikan bahwa perangkat yang digunakan memenuhi kebutuhan instalasi.

### 5 Contoh Perintah Persiapan MariaDB
1. Menampilkan informasi sistem operasi dan kernel

uname -a

2. Menampilkan informasi distribusi dan versi Ubuntu

lsb_release -a

3. Mencari paket MariaDB Server pada sistem berbasis Debian/Ubuntu

apt search mariadb-server

4. Memperbarui daftar paket yang tersedia sebelum instalasi

sudo apt update

5. Mengunduh MariaDB melalui terminal Server pada Ubuntu atau Debian

sudo apt install mariadb-server

### Bagian 4 - Instalasi MariaDB
Instalasi MariaDB dapat dilakukan sesuai sistem operasi yang digunakan. Pada Windows, pengguna dapat menggunakan file installer yang tersedia di website resmi MariaDB.

Pada Linux berbasis Debian atau Ubuntu, instalasi dapat dilakukan melalui pengelola paket menggunakan terminal. Sementara itu, pada macOS, instalasi dapat dilakukan menggunakan Homebrew.

Setelah instalasi selesai, pengguna perlu memastikan bahwa MariaDB Server telah terpasang dengan benar.

### 5 Contoh Perintah Instalasi MariaDB

1. Memasang MariaDB Server pada Ubuntu

sudo apt install mariadb-server

2. Memasang MariaDB Server pada sistem Debian

sudo apt install mariadb-server

3. Memasang MariaDB pada macOS menggunakan Homebrew

brew install mariadb

4. Menjalankan layanan MariaDB pada sistem Linux yang menggunakan systemd

sudo systemctl start mariadb

5. Memeriksa status layanan MariaDB sedang berjalan

sudo systemctl status mariadb

### Bagian 5 - Menghubungkan ke MariaDB
Setelah MariaDB berhasil diinstal, pengguna dapat menghubungkan diri ke server database menggunakan MariaDB Client.

Pengguna biasanya perlu memasukkan informasi akun, seperti nama pengguna dan kata sandi. Setelah berhasil terhubung, pengguna dapat menjalankan perintah SQL untuk mengelola database.

Koneksi ke MariaDB dapat dilakukan melalui terminal maupun aplikasi pengelola database.

### 5 Contoh Perintah Koneksi MariaDB
1. Menghubungkan pengguna root ke MariaDB dengan memasukkan kata sandi

mariadb -u root -p

2. Menghubungkan pengguna bernama admin ke MariaDB

mariadb -u admin -p

3. Masuk ke MariaDB sekaligus memilih database Perpustakaan

mariadb -u root -p Perpustakaan

4. Menjalankan query sederhana untuk memastikan koneksi database berfungsi

SELECT 1;

5. Mengakhiri sesi penggunaan MariaDB Client

EXIT;

### Bagian 6 - Memulai Penggunaan MariaDB
Setelah berhasil terhubung ke MariaDB, pengguna dapat mulai membuat database, tabel, dan memasukkan data.

Pengelolaan database dilakukan menggunakan perintah SQL. Pengguna dapat menambahkan, menampilkan, mengubah, dan menghapus data sesuai kebutuhan.

Tahapan ini merupakan dasar penggunaan MariaDB sebelum mempelajari pengelolaan database yang lebih kompleks.

### 5 Contoh Penggunaan MariaDB

1. Membuat database baru bernama DataPerpustakaan

CREATE DATABASE DataPerpustakaan;

2. Membuat tabel buku dengan tiga kolom dan id sebagai primary key

CREATE TABLE Buku (

  id INT PRIMARY KEY,
  
  judul VARCHAR(100),
  
  penulis VARCHAR(100)
  
);

3.  Menambahkan satu data buku ke dalam tabel
   
INSERT INTO Buku

VALUES (1, 'Laskar Pelangi', 'Andrea Hirata');

4. Menampilkan data buku yang tersimpan

SELECT * FROM Buku;

5. Mengubah judul buku dengan ID 1
6. 
UPDATE Buku

SET judul = 'Sang Pemimpi'

WHERE id = 1;
