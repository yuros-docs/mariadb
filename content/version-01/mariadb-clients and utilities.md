---
date: 2026-12-29T09:00:00+07:00
title: MARIADB CLIENTS AND UTILITIES
group: MariaDB
sorts: 1
terms: database
owner: Fiona Ardelia Syafa
description: Dokumentasi mengenai berbagai client dan utility yang digunakan untuk mengelola, mengakses, memelihara, menguji, serta melakukan backup dan restore database MariaDB.
---

## General

**Administrative Tools**

Administrative Tools adalah kumpulan alat yang disediakan untuk membantu administrator dalam pengelolaan MariaDB Server. Alat-alat ini bisa digunakan melalui command line buat memeriksa kondisi server, melihat informasi database, mengelola plugin, dan melakukan pengaturan lainnya.

Beberapa alat yang termasuk di dalamnya adalah mariadb-admin, mariadb-show, mariadb-plugin, innochecksum, dan perror. Setiap alat mempunyai fungsi yang berbeda sesuai kebutuhan pengelolaan database.

mariadb-admin digunakan buat ngelakuin administrasi server, kalo mariadb-show membantu menampilkan informasi database dan tabel.

## Attribute

- **Administrative Tools:** kumpulan alat administrasi MariaDB
- **mariadb-admin:** mengelola dan memeriksa server
- **mariadb-show:** nampilin informasi database dan tabel
- **mariadb-plugin:** mengelola plugin MariaDB
- **innochecksum:** meriksa checksum file InnoDB
- **perror:** nampilin penjelasan kode kesalahan
- **command line:** buat menjalankan perintah melalui terminal

## Example

### Code Snipet 1: Memeriksa Status Server

```bash
mariadb-admin -u root -p status
```

### Code Snipet 2: Memeriksa Versi Server

```bash
mariadb-admin -u root -p version
```

### Code Snipet 3: Memeriksa Koneksi Server

```bash
mariadb-admin -u root -p ping
```

### Code Snipet 4: Menampilkan Daftar Database

```bash
mariadb-show -u root -p
```

### Code Snipet 5: Menampilkan Isi Database

```bash
mariadb-show -u root -p nama_database
```

## Security and Privacy

Administrative tools bisa digunakan untuk akses dan ngatur informasi database. Penggunaannya perlu memperhatikan hak akses akun.

Akun administrator sebaiknya hanya digunakan oleh pihak yang memiliki izin.

## Technical Summary

Administrative tools membantu proses pengelolaan MariaDB melalui berbagai perintah command line. Setiap alat mempunyai fungsi khusus, mulai dari memeriksa status server hingga menampilkan informasi database dan mengelola plugin.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| MariaDB Server | Digunakan untuk membantu proses administrasi server |
| Linux | Beberapa perintah dapat dijalankan melalui terminal Linux |
| Windows | Beberapa perintah dapat dijalankan melalui terminal Windows sesuai ketersediaan programnya |
| Command Line | Digunakan untuk menjalankan perintah administrasi melalui terminal |

## Reference

MariaDB. (n.d.). *Administrative Tools*. https://mariadb.com/docs/server/clients-and-utilities/administrative-tools

---

## General

**Aria Clients and Utilities**

Aria clients and utilities adalah kumpulan alat buat mengelola tabel pada aria storage engine di MariaDB. Aria adalah storage engine yang dikembangkan untuk MariaDB dan mendukung fitur seperti crash recovery.

Materi ini membahas beberapa alat, yaitu aria_chk, aria_pack, dan aria_read_log.

1. **aria_chk:** buat memeriksa, memperbaiki, dan mengoptimalkan tabel aria
2. **aria_pack:** mengompresi tabel menjadi bentuk read only
3. **aria_read_log:** buat membaca catatan transaksi aria

## Attribute

- **Aria:** storage engine pada MariaDB
- **aria_chk:** meriksa dan memperbaiki tabel aria
- **aria_pack:** ngompres tabel aria jadi read only
- **aria_read_log:** baca catatan transaksi aria
- **Storage engine:** tempat buat ngatur penyimpanan dan pengelolaan data
- **Table repair:** buat memperbaiki tabel yang mengalami masalah
- **Optimization:** buat mengoptimalkan penggunaan tabel

## Example

### Code Snipet 1: Memeriksa Tabel Aria

```bash
aria_chk --check nama_tabel.MAI
```

### Code Snipet 2: Memperbaiki Tabel Aria

```bash
aria_chk --recover nama_tabel.MAI
```

### Code Snipet 3: Mengoptimalkan Tabel

```bash
aria_chk --optimize nama_tabel.MAI
```

### Code Snipet 4: Mengompresi Tabel

```bash
aria_pack nama_tabel
```

### Code Snipet 5: Membaca Log Aria

```bash
aria_read_log --display
```

## Security and Privacy

Penggunaan aria utilities perlu dilakukan dengan hati-hati karena beberapa perintah dapat mengubah kondisi file tabel. Sebelum melakukan perbaikan atau kompresi, sebaiknya buat salinan cadangan terlebih dahulu.

File database juga perlu dilindungi dari akses pihak yang tidak memiliki izin.

## Technical Summary

Aria clients and utilities menyediakan alat buat memelihara tabel yang menggunakan aria storage engine. Alat utamanya adalah aria_chk, aria_pack, dan aria_read_log yang masing-masing digunakan untuk pemeriksaan, kompresi, dan pembacaan log.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| Aria Storage Engine | Digunakan khusus buat mengelola tabel yang menggunakan Aria |
| MariaDB | Aria utilities merupakan bagian dari ekosistem MariaDB |
| Storage Engine Lainnya | Aria utilities tidak ditujukan buat gantiin alat pemeliharaan storage engine lainnya |

## Reference

MariaDB. (n.d.). *Aria Clients and Utilities*. https://mariadb.com/docs/server/clients-and-utilities/aria-clients-and-utilities

---

## General

**Backup, Restore and Import Clients**

Backup, restore and import clients adalah kumpulan alat yang digunakan buat ngejaga dan ngelola data dalam MariaDB. Backup adalah proses membuat salinan data agar informasi tetap tersedia apabila terjadi masalah. Restore merupakan proses mengembalikan data dari salinan cadangan, sedangkan import digunakan untuk memasukkan data dari file ke dalam database.

MariaDB menyediakan beberapa alat untuk kebutuhan tersebut, kaya mariadb dump, mariadb hotcopy, dan mariadb import.

1. **mariadb dump:** itu untuk membuat salinan database dalam bentuk file SQL
2. **mariadb hotcopy:** buat menyalin file tabel MyISAM dan Aria
3. **mariadb import:** buat masukin data dari file teks ke tabel database

## Attribute

- **Backup:** buat salinan data
- **Restore:** mengembalikan data dari cadangan
- **Import:** masukin data dari file ke database
- **mariadb dump:** buat backup dalam bentuk SQL
- **mariadb hotcopy:** nyalin file tabel MyISAM dan Aria
- **mariadb import:** masukin data dari file teks
- **Export:** mengeluarkan data dari database
- **SQL file:** file yang berisi perintah SQL

## Example

### Code Snipet 1: Backup Satu Database

```bash
mariadb-dump -u root -p nama_database > backup.sql
```

### Code Snipet 2: Backup Semua Database

```bash
mariadb-dump -u root -p --all-databases > semua_database.sql
```

### Code Snipet 3: Backup dengan Single Transaction

```bash
mariadb-dump -u root -p --single-transaction nama_database > backup.sql
```

### Code Snipet 4: Restore Database

```bash
mariadb -u root -p nama_database < backup.sql
```

### Code Snippet 5: Import Data

```bash
mariadb-import -u root -p nama_database data.txt
```

## Security and Privacy

File backup bisa berisi seluruh informasi yang tersimpan dalam database. File tersebut harus disimpan di tempat yang aman dan tidak dibagikan kepada orang yang tidak memiliki izin.

## Technical Summary

Backup, restore and import clients membantu menjaga ketersediaan data MariaDB.

mariadb dump buat membuat backup, mariadb hotcopy buat menyalin file tabel tertentu, dan mariadb import buat memasukkan data dari file teks.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| MariaDB Server | Alat-alat ini digunakan bareng MariaDB Server |
| Jenis Tabel | Penggunaan alat bergantung pada jenis tabel |
| Format File | Penggunaan alat bergantung pada format file yang digunakan |
| Sistem Operasi | Penggunaan alat menyesuaikan sistem operasi |
| Versi Alat | Ketersediaan fitur dapat bergantung pada versi alat yang digunakan |

## Reference

MariaDB. (n.d.). *Backup, Restore and Import Clients*. https://mariadb.com/docs/server/clients-and-utilities/backup-restore-and-import-clients

---

## General

**Deployment Tools**

eployment tools adalah alat yang membantu proses pemasangan dan persiapan MariaDB Server agar dapat digunakan. Alat ini juga digunakan untuk melakukan konfigurasi dan pemeliharaan setelah proses instalasi selesai.

Beberapa alat yang dibahas dalam dokumentasi MariaDB adalah mariadb installdb, mariadb upgrade, dan mariadb secure installation.

- **mariadb installdb:** untuk membuat direktori sistem database ketika melakukan inisialisasi
- **mariadbupgrade:** buat memeriksa dan memperbarui tabel sistem setelah peningkatan versi MariaDB
- **mariadb secure installation:** membantu mengatur keamanan awal instalasi

## Attribute

- **Deployment:** proses penerapan aplikasi atau sistem
- **Installation:** proses pemasangan MariaDB
- **Configuration:** pengaturan sistem database
- **mariadb installdb:** menginisialisasi direktori data
- **mariadb upgrade:** meriksa dan memperbarui tabel sistem
- **mariadb secure installation:** membantu pengaturan keamanan instalasi
- **data directory:** lokasi penyimpanan file database
- **System tables:** tabel yang digunakan untuk menyimpan informasi sistem MariaDB

## Example

### Code Snipet 1: Inisialisasi Database

```bash
mariadb-install-db --user=mysql
```

### Code Snipet 2: Menentukan Direktori Data

```bash
mariadb-install-db --datadir=/var/lib/mysql
```

### Code Snipet 3: Menjalankan Upgrade

```bash
mariadb-upgrade -u root -p
```

### Code Snipet 4: Memperbarui Tabel Sistem

```bash
mariadb-upgrade --upgrade-system-tables -u root -p
```

### Code Snipet 5: Menjalankan Pengaturan Keamanan

```bash
mariadb-secure-installation
```

## Security and Privacy

Deployment tools berhubungan dengan proses instalasi dan pengaturan keamanan database. Pengguna perlu memastikan konfigurasi akun dan hak akses sudah sesuai.

Kata sandi administrator harus dijaga kerahasiaannya.

## Technical Summary

Deployment tools membantu menyiapkan MariaDB agar dapat digunakan. Alat yang dibahas meliputi inisialisasi database, pembaruan tabel sistem, dan pengaturan keamanan instalasi.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| MariaDB Server | Digunakan dalam proses pemasangan dan pemeliharaan MariaDB Server |
| Sistem Operasi | Ketersediaan perintah dapat berbeda sesuai sistem operasi |
| Metode Instalasi | Penggunaan alat dapat menyesuaikan cara instalasi MariaDB |

## Reference

MariaDB. (n.d.). *Deployment Tools*. https://mariadb.com/docs/server/clients-and-utilities/deployment-tools

---

## General

**Graphical and Enhanced Clients**

Graphical and enhanced clients adalah kumpulan aplikasi yang menyediakan tampilan grafis untuk membantu pengguna mengelola database MariaDB. Dengan aplikasi ini, pengguna tidak harus selalu mengetikkan perintah melalui terminal karena beberapa aktivitas dapat dilakukan melalui menu dan tombol yang tersedia.

Beberapa aplikasi yang tercantum dalam dokumentasi MariaDB antara lain DBeaver, HeidiSQL, Adminer, phpMyAdmin, dan Beekeeper Studio.

Aplikasi tersebut dapat membantu pengguna melihat database, membuat tabel, menjalankan query SQL, dan mengelola data melalui tampilan yang lebih mudah dipahami.

## Attribute

- **GUI:** Graphical User Interface atau antarmuka grafis
- **DBeaver:** aplikasi untuk mengelola berbagai jenis database
- **HeidiSQL:** aplikasi untuk mengelola database melalui tampilan grafis
- **Adminer:** alat pengelolaan database berbasis web
- **phpMyAdmin:** aplikasi berbasis web untuk administrasi database
- **Beekeeper Studio:** aplikasi untuk mengelola dan menjalankan query database
- **Query:** perintah untuk mengambil atau mengolah data
- **Connection:** hubungan antara aplikasi dan server database

## Example

### Code Snipet 1: Melihat Database

```sql
SHOW DATABASES;
```

### Code Snipet 2: Membuat Database

```sql
CREATE DATABASE perpustakaan;
```

### Code Snipet 3: Membuat Tabel

```sql
CREATE TABLE mahasiswa (
    id INT PRIMARY KEY,
    nama VARCHAR(100)
);
```

### Code Snipet 4: Memasukkan Data

```sql
INSERT INTO mahasiswa (id, nama)
VALUES (1, 'Andi');
```

### Code Snipet 5: Menampilkan Data

```sql
SELECT * FROM mahasiswa;
```

## Security and Privacy

Aplikasi GUI database dapat menampilkan dan mengelola informasi yang tersimpan di server. Jadi, pengguna perlu memperhatikan keamanan akun ketika menghubungkan aplikasi dengan MariaDB.

## Technical Summary

Graphical and enhanced clients membantu pengguna mengelola MariaDB melalui tampilan grafis. Aplikasi ini dapat digunakan untuk menjalankan query, melihat tabel, membuat database, dan mengatur data tanpa harus selalu menggunakan command line.

## Spesifications
tidak ditemukan

## Compatibility

| Aplikasi | Keterangan |
|---|---|
| DBeaver | Aplikasi untuk mengelola berbagai jenis database |
| HeidiSQL | Aplikasi untuk mengelola database melalui tampilan grafis |
| Adminer | Alat pengelolaan database berbasis web |
| phpMyAdmin | Aplikasi berbasis web untuk administrasi database |
| Beekeeper Studio | Aplikasi untuk mengelola dan menjalankan query database |

## Reference

MariaDB. (n.d.). *Graphical and Enhanced Clients*. https://mariadb.com/docs/server/clients-and-utilities/graphical-and-enhanced-clients

---

## General

**Logging Tools**

Logging tools adalah kumpulan alat buat mengelola dan menganalisis catatan aktivitas MariaDB server. Log menyimpan informasi mengenai aktivitas tertentu yang terjadi pada database sehingga dapat membantu administrator mengetahui kondisi server dan mencari penyebab masalah.

MariaDB menyediakan beberapa alat untuk kebutuhan tersebut, di antaranya mariadb binlog dan mariadb dumpslow.

## Attribute

- **Logging:** pencatatan aktivitas sistem
- **Log file:** file yang berisi catatan aktivitas
- **mariadb binlog:** membaca dan memproses binary log
- **mariadb dumpslow:** menganalisis slow query log
- **Binary log:** catatan perubahan database
- **Slow query log:** catatan query yang berjalan lambat
- **Replication:** proses penyalinan perubahan data antarserver
- **Troubleshooting:** proses mencari dan mengatasi masalah

## Example

### Code Snipet 1: Membaca Binary Log

```bash
mariadb-binlog mysql-bin.000001
```

### Code Snipet 2: Menampilkan Log Berdasarkan Waktu

```bash
mariadb-binlog --start-datetime="2026-01-01 00:00:00" mysql-bin.000001
```

### Code Snipet 3: Menentukan Posisi Log

```bash
mariadb-binlog --start-position=100 mysql-bin.000001
```

### Code Snipet 4: Menganalisis Slow Query Log

```bash
mariadb-dumpslow slow.log
```

### Code Snipet 5: Menampilkan Query Paling Lambat

```bash
mariadb-dumpslow -s t slow.log
```

## Security and Privacy

File log dapat menyimpan informasi mengenai aktivitas database dan query yang dijalankan. Oleh karena itu, akses terhadap file log perlu dibatasi agar tidak dapat dilihat oleh pihak yang tidak memiliki izin.

## Technical Summary

Logging tools membantu administrator memantau aktivitas dan menemukan masalah pada MariaDB. mariadb-binlog digunakan untuk membaca binary log, sedangkan mariadb-dumpslow membantu menganalisis query yang berjalan lama.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| MariaDB Server | Digunakan bersama MariaDB Server yang menyediakan fasilitas pencatatan log |
| mariadb-binlog | Digunakan untuk membaca dan memproses binary log |
| mariadb-dumpslow | Digunakan untuk menganalisis slow query log |
| Konfigurasi Logging | Penggunaan alat bergantung pada konfigurasi logging |
| Log File | Penggunaan alat bergantung pada file log yang tersedia |

## Reference

MariaDB. (n.d.). *Logging Tools*. https://mariadb.com/docs/server/clients-and-utilities/logging-tools

---

## General

**MariaDB Client**

MariaDB client adalah program yang digunakan untuk berkomunikasi dengan MariaDB server melalui command line. Dengan program ini, pengguna dapat masuk ke server, memilih database, menjalankan query SQL, dan mengelola data melalui terminal.

Materi ini juga membahas mysql command line client. Nama mysql itu nama lama yang masih tersedia sebagai alternatif atau symlink untuk menjaga kompatibilitas dengan penggunaan sebelumnya.

## Attribute

- **MariaDB Client:** program untuk mengakses MariaDB server
- **Command line:** antarmuka berbasis teks
- **mariadb:** perintah untuk menjalankan client
- **mysql:** nama lama atau alternatif client
- **Host:** alamat server database
- **Port:** nomor port koneksi
- **User:** nama akun database
- **Password:** kata sandi akun
- **SQL Shell:** tempat menjalankan query SQL

## Example

### Code Snipet 1: Menghubungkan ke Server

```bash
mariadb -u root -p
```

### Code Snipet 2: Menghubungkan ke Host Tertentu

```bash
mariadb -h localhost -u root -p
```

### Code Snipet 3: Memilih Database

```bash
mariadb -u root -p nama_database
```

### Code Snipet 4: Menjalankan Query dari Terminal

```bash
mariadb -u root -p -e "SHOW DATABASES;"
```

### Code Snipet 5: Memeriksa Versi Client

```bash
mariadb --version
```

## Security and Privacy

MariaDB Client membutuhkan autentikasi pas mengakses server yang dilindungi. Pengguna harus menjaga kata sandi akun dan tidak membagikannya kepada pihak lain.

Hak akses akun juga harus disesuaikan dengan kebutuhan. Akun biasa sebaiknya tidak diberikan hak administrator apabila tidak diperlukan.

## Technical Summary

MariaDB Client buat menghubungkan pengguna dengan MariaDB Server melalui terminal. Program ini mendukung berbagai pilihan koneksi dan memungkinkan pengguna menjalankan perintah SQL secara langsung.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| MariaDB Server | MariaDB Client digunakan untuk menghubungkan pengguna dengan server |
| Sistem Operasi | Bisa digunakan pada sistem operasi yang mendukung instalasi MariaDB |
| mariadb | Perintah utama untuk menjalankan client |
| mysql | Nama lama atau alternatif yang masih tersedia pada sejumlah instalasi untuk mendukung kompatibilitas |

## Reference

MariaDB. (n.d.). *mariadb Client*. https://mariadb.com/docs/server/clients-and-utilities/mariadb-client

---

## General

**Networking Tools**

Networking Tools adalah alat yang membantu pengguna mengelola dan memeriksa hubungan jaringan yang digunakan oleh MariaDB Server. Koneksi jaringan sangat penting karena memungkinkan client berkomunikasi dengan server database.

Salah satu alat yang dibahas dalam dokumentasi ini adalah resolveip. Alat tersebut digunakan untuk menerjemahkan nama host menjadi alamat IP dan sebaliknya.

## Attribute

- **Networking:** pengelolaan jaringan
- **resolveip:** menerjemahkan nama host dan alamat IP
- **Hostname:** nama yang digunakan untuk mengenali perangkat dalam jaringan
- **IP Address:** alamat identitas perangkat pada jaringan
- **DNS:** sistem penerjemah nama domain menjadi alamat IP
- **Connection:** hubungan antara client dan server
- **Host based privileges:** hak akses yang berkaitan dengan asal host

## Example

### Code Snipet 1: Memeriksa Hostname

```bash
resolveip localhost
```

### Code Snipet 2: Memeriksa Nama Host

```bash
resolveip 127.0.0.1
```

### Code Snipet 3: Memeriksa Alamat IP Server

```bash
resolveip nama-server
```

### Code Snipet 4: Memeriksa Host Lokal

```bash
resolveip -s localhost
```

### Code Snipet 5: Menggunakan Alamat IP dalam Koneksi

```bash
mariadb -h 127.0.0.1 -u root -p
```

## Security and Privacy

Pengaturan jaringan harus diperhatikan karena koneksi database dapat memberikan akses terhadap informasi yang tersimpan di server.

Administrator sebaiknya membatasi koneksi hanya untuk perangkat atau pengguna yang memiliki izin.

## Technical Summary

Networking Tools membantu pemeriksaan informasi jaringan yang digunakan oleh MariaDB. Alat utama yang dibahas pada halaman ini adalah resolveip, yang berfungsi menerjemahkan hostname dan alamat IP.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| MariaDB | Digunakan dalam lingkungan jaringan yang mendukung koneksi MariaDB |
| resolveip | Digunakan untuk menerjemahkan hostname dan alamat IP |
| Konfigurasi Jaringan | Penggunaan alat bergantung pada konfigurasi jaringan |
| Sistem | Bergantung pada kemampuan sistem dalam menerjemahkan hostname serta alamat IP |

## Reference

MariaDB. (n.d.). *Networking Tools*. https://mariadb.com/docs/server/clients-and-utilities/networking-tools

---

## General

**Table Tools**

Table Tools adalah kumpulan alat yang digunakan buat melakukan pemeliharaan tabel pada MariaDB. Tabel merupakan bagian penting dalam database karena digunakan untuk menyimpan data dalam bentuk baris dan kolom.

MariaDB menyediakan beberapa alat untuk membantu pengelolaan tabel, kaya mariadb check, mariadb convert table format, dan mariadb fix extensions.

## Attribute

- **Table:** tempat penyimpanan data dalam database
- **mariadb check:** memeriksa dan memperbaiki tabel
- **Check:** meriksa kondisi tabel
- **Repair:** memperbaiki tabel
- **Analyze:** menganalisis tabel
- **Optimize:** mengoptimalkan tabel
- **Storage engine:** sistem yang mengatur penyimpanan data
- **mariadb convert table format:** mengubah format storage engine
- **mariadb fix extensions:** memperbaiki ekstensi file tabel

## Example

### Code Snipet 1: Memeriksa Tabel

```bash
mariadb-check -u root -p nama_database nama_tabel
```

### Code Snipet 2: Memeriksa Semua Tabel

```bash
mariadb-check -u root -p --check --all-databases
```

### Code Snipet 3: Memperbaiki Tabel

```bash
mariadb-check -u root -p --repair nama_database nama_tabel
```

### Code Snipet 4: Menganalisis Tabel

```bash
mariadb-check -u root -p --analyze nama_database nama_tabel
```

### Code Snipet 5: Mengoptimalkan Tabel

```bash
mariadb-check -u root -p --optimize nama_database nama_tabel
```

## Security and Privacy

Table Tools bisa melakukan perubahan pada struktur atau kondisi tabel. Pengguna perlu memastikan bahwa tabel yang dipilih sudah benar sebelum menjalankan perintah perbaikan atau optimasi.

## Technical Summary

Table Tools membantu proses pemeliharaan tabel MariaDB. Alat yang tersedia dapat digunakan untuk memeriksa, memperbaiki, menganalisis, mengoptimalkan, dan mengubah format tabel.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| MariaDB Server | Table Tools digunakan bersama MariaDB Server |
| Storage Engine | Beberapa operasi pemeliharaan memiliki ketentuan berbeda berdasarkan storage engine yang digunakan tabel |
| Tabel Database | Digunakan untuk melakukan pemeriksaan dan pemeliharaan tabel |

## Reference

MariaDB. (n.d.). *Table Tools*. https://mariadb.com/docs/server/clients-and-utilities/table-tools

---

## General

**Testing Tools**

Testing Tools adalah alat yang digunakan untuk menguji MariaDB server. Pengujian dilakukan untuk mengetahui apakah server dapat bekerja sesuai kebutuhan dan apakah terdapat masalah pada konfigurasi atau kinerjanya.

MariaDB menyediakan beberapa alat pengujian, seperti mariadb slap, mariadb stress test, dan mariadb test.

## Attribute

- **Testing:** proses pengujian sistem
- **mariadb slap:** menguji beban server
- **mariadb stress test:** menguji ketahanan server
- **mariadb test:** kerangka pengujian fungsi MariaDB
- **Load testing:** pengujian kemampuan sistem menangani beban
- **Concurrent clients:** beberapa client yang bekerja secara bersamaan
- **Query:** perintah SQL yang dijalankan pada database
- **Regression testing:** pengujian untuk memastikan perubahan tidak merusak fungsi sebelumnya

## Example

### Code Snipet 1: Melihat Bantuan mariadb slap

```bash
mariadb-slap --help
```

### Code Snipet 2: Pengujian dengan Satu Client

```bash
mariadb-slap --concurrency=1 --iterations=1 --query="SELECT 1"
```

### Code Snipet 3: Pengujian dengan Beberapa Client

```bash
mariadb-slap --concurrency=5 --iterations=2 --query="SELECT 1"
```

### Code Snipet 4: Melihat Informasi Pengujian

```bash
mariadb-slap --help
```

### Code Snipet 5: Memeriksa Perintah Testing

```bash
mariadb-test --help
```

## Security and Privacy

Pengujian database perlu dilakukan dengan memperhatikan kondisi server. Pengujian beban yang terlalu tinggi dapat memengaruhi kinerja server dan aplikasi lain yang sedang terhubung.

## Technical Summary

Testing Tools membantu memastikan MariaDB dapat berjalan dengan baik. mariadb-slap digunakan untuk pengujian beban, mariadb-stress-test untuk pengujian ketahanan, dan mariadb-test untuk menguji fungsi serta kesesuaian sistem.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| MariaDB Server | Testing Tools digunakan untuk menguji MariaDB Server |
| mariadb-slap | Digunakan untuk pengujian beban server |
| mariadb-stress-test | Digunakan untuk pengujian ketahanan server |
| mariadb-test | Digunakan untuk menguji fungsi MariaDB |
| Versi MariaDB | Ketersediaan dan pilihan pengujian dapat berbeda sesuai versi MariaDB |
| Konfigurasi Lingkungan | Penggunaan alat menyesuaikan konfigurasi lingkungan yang digunakan |

## Reference

MariaDB. (n.d.). *Testing Tools*. https://mariadb.com/docs/server/clients-and-utilities/testing-tools

---

## General
**MyISAM Clients and Utilities**
MyISAM clients and utilities merupakan alat yang digunakan untuk mengelola tabel dengan MyISAM Storage Engine. MyISAM adalah salah satu storage engine yang tersedia pada MariaDB dan memiliki karakteristik penyimpanan data yang berbeda dengan InnoDB.

MariaDB menyediakan beberapa alat khusus untuk membantu pemeliharaan tabel MyISAM. Contohnya adalah myisamchk, myisampack, myisamlog, dan myisam_ftdump.

## Attribute

- **MyISAM:** storage engine pada MariaDB
- **myisamchk:** meriksa dan memperbaiki tabel MyISAM
- **myisampack:** ngompres tabel MyISAM
- **myisamlog:** membaca file log MyISAM
- **myisam_ftdump:** menampilkan informasi fulltext index
- **fulltext index:** indeks yang digunakan untuk pencarian teks
- **Read only:** kondisi ketika data hanya dapat dibaca
- **Table Maintenance:** pemeliharaan tabel database

## Example

### Code Snipet 1: Memeriksa Tabel MyISAM

```bash
myisamchk --check nama_tabel.MYI
```

### Code Snipet 2: Memperbaiki Tabel MyISAM

```bash
myisamchk --recover nama_tabel.MYI
```

### Code Snipet 3: Mengoptimalkan Tabel MyISAM

```bash
myisamchk --sort-index --analyze nama_tabel.MYI
```

### Code Snipet 4: Mengompresi Tabel MyISAM

```bash
myisampack nama_tabel.MYI
```

### Code Snipet 5: Melihat Informasi Fulltext Index

```bash
myisam_ftdump nama_tabel 1
```

## Security and Privacy

MyISAM Utilities dapat melakukan perubahan terhadap file tabel, sehingga pengguna perlu berhati-hati ketika menjalankan perintah perbaikan dan kompresi.

### Technical Summary

MyISAM Clients and Utilities menyediakan alat untuk mengelola tabel MyISAM. Alat-alat tersebut dapat digunakan untuk memeriksa, memperbaiki, mengompresi, dan menampilkan informasi indeks maupun log tabel.

## Spesifications
tidak ditemukan

## Compatibility

| Komponen | Keterangan |
|---|---|
| MyISAM Storage Engine | Digunakan khusus untuk tabel dengan MyISAM Storage Engine |
| MariaDB | MyISAM Utilities merupakan alat untuk mengelola tabel MyISAM pada MariaDB |
| Versi MariaDB | Penggunaan alat perlu disesuaikan dengan versi MariaDB |
| File Tabel | Penggunaan alat perlu disesuaikan dengan kondisi file tabel yang akan dikelola |

## Reference

MariaDB. (n.d.). *MyISAM Clients and Utilities*. https://mariadb.com/docs/server/clients-and-utilities/myisam-clients-and-utilities
