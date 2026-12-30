---
date: 2026-12-29T06:25:00+07:00
title: MariaDB Troubleshooting Guide
group: MariaDB
sorts: 6
terms: "database"
owner: Raihan Ahmad Priyono
description: Panduan singkat dan sederhana untuk mengatasi masalah koneksi pada MariaDB Server
---

## General
Panduan ini membantu mendiagnosis dan menyelesaikan masalah umum yang ditemui saat terhubung ke server MariaDB. Identifikasi penyebab kesalahan seperti 'Tidak dapat terhubung ke server lokal' atau mengakses pesan yang ditolak, dan pelajari langkah-langkah untuk memecahkan masalah koneksi ini secara efektif

Masalah koneksi yang paling sering terjadi beserta solusinya:
Server Belum Berjalan / Parameter Salah: Biasanya muncul ERROR 2002 atau ERROR 2003. Pastikan layanan server MariaDB aktif dan parameter host, port, atau file socket sudah sesuai

Gagal Koneksi Jarak Jauh (Remote): Secara default, MariaDB hanya menerima koneksi lokal (127.0.0.1). Sesuaikan bind-address, periksa firewall, dan pastikan akun pengguna mengizinkan host jarak jauh

Masalah Autentikasi: Muncul pesan Access denied. Pastikan kombinasi username@host benar dan periksa apakah server menggunakan plugin autentikasi unix_socket untuk user lokal

Akses Database Ditolak: Terjadi saat user tidak memiliki hak akses (privileges) ke database tertentu atau izin FILE untuk ekspor/impor data

Konflik localhost vs %: User anonim (''@'localhost') memiliki prioritas lebih tinggi daripada wildcard ('user'@'%') saat login dari lokal

## Attribute
Utilitas Klien: mariadb (koneksi database), mariadb-admin (cek status server), perror (menerjemahkan kode error OS), dan telnet (tes konektivitas port)

File Konfigurasi (Option Files): my.cnf atau .my.ini yang menyimpan parameter default koneksi

Variabel Lingkungan: Contohnya MYSQL_HOST yang dapat memengaruhi atau menimpa parameter koneksi

File Socket (Unix): Jalur komunikasi lokal antar proses, misalnya /var/run/mysqld/mysqld.sock

Autentikasi unix_socket: Plugin default di Linux yang mencocokkan akun root MariaDB dengan akun sistem operasi (sudo)

Tabel Hak Akses: mysql.global_priv (menggantikan mysql.user pada versi modern untuk menyimpan informasi hak akses)

## Example
 
###  code snipet 1
Memeriksa apakah server MariaDB sedang berjalan
```
mariadb-admin status
```
###  code snipet 2
Menghubungkan ke MariaDB sebagai root di Linux yang menggunakan autentikasi unix_socket
```
sudo mariadb
```
###  code snipet 3
Menguji koneksi jaringan TCP ke port MariaDB (default 3306)
```
telnet myhost 3306
```
###  code snipet 4
Menerjemahkan arti kode error sistem operasi (contoh kode 115)
```
perror 115
```
###  code snipet 5
Membuat akun admin baru agar tidak perlu selalu memakai sudo saat login
```
GRANT ALL ON *.* TO 'myadmin'@'localhost' IDENTIFIED BY 'password_anda' WITH GRANT OPTION;
```
## Security and Privacy
Hindari Penggunaan --skip-grant-tables Permanen: Opsi ini menonaktifkan sistem hak akses dan membuka penuh server. Gunakan hanya sementara saat lupa password root, lalu segera restart server secara normal

Jangan Andalkan sudo mariadb Terus-menerus: Gunakan sudo hanya satu kali untuk masuk pertama kali, lalu buat akun admin khusus dengan password yang kuat

Prinsip Hak Akses Minimum: Berikan privileges (seperti SELECT, INSERT, atau FILE) hanya sesuai kebutuhan masing-masing pengguna dan database

Keamanan Akun Anonim: Menghapus akun anonim (DROP USER ''@'localhost';) dapat meningkatkan keamanan sekaligus mencegah konflik login lokal

Keamanan Password: Gunakan fungsi PASSWORD() saat mengatur sandi melalui SET PASSWORD agar tersimpan dalam bentuk hash, bukan teks biasa

## Technical Summary
Kode Error Klien Umum: ERROR 2002 (masalah socket / koneksi lokal), ERROR 2003 (connection refused pada TCP/IP), dan ERROR 1044 (akses ke database ditolak)

Prioritas Pencocokan Host: MariaDB memprioritaskan host yang paling spesifik (contoh: localhost diprioritaskan di atas wildcard %)

## Spesifications
Protokol Koneksi: TCP/IP (default port 3306), Unix Socket (Linux/Unix), dan Named Pipes (Windows

Plugin Autentikasi Utama: unix_socket dan mysql_native_password

Perintah Diagnostik: mariadb-admin status, netstat -ln | grep mysqld, telnet, dan perro

Format Kueri Hak Akses: Menggunakan perintah SQL standar MariaDB (CREATE USER, GRANT, DROP USER, dan SET PASSWORD)

## Compability
| Teknologi | Status Kompabilitas | Keterangan |
| --- | --- | --- |
| Linux / Unix | didukung penuh| Mendukung Unix Socket, plugin unix_socket, dan utilitas netstat/sudo |
| Windows | didukung | Mendukung file opsi .my.ini dan koneksi TCP/IP atau named pipes |
| MariaDB CLI Tools | didukung penuh | Berjalan dengan mariadb, mariadb-admin, dan perror |
| MySQL Environment Variables | didukung | Mendukung variabel lingkungan lama seperti MYSQL_HOST |
| Jaringan TCP/IP & Telnet |didukung | Digunakan untuk koneksi jarak jauh (remote) dan pengujian port 3306 |

## Reference
MariaDB. (n.d.). MariaDB connection troubleshooting guide. Diakses pada 29 Desember 2026, dari https://mariadb.com/docs/server/mariadb-quickstart-guides/mariadb-connection-troubleshooting-guide
