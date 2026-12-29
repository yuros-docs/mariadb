- - -
**Date:** 2026-12-28 

**Title:** MariaDB Quickstart Guides

**Group:** 3C

**Sorts:** 6

**Terms:** Programming

**Owner:** Aulia Hersyafira Harahap (1251170020)

**Description:** Penjelasan singkat mengenai panduan cepat (Quickstart guides)
- - -

### **General**
MariaDB Quickstart Guides adalah kumpulan panduan singkat untuk mulai menggunakan MariaDB Server. Panduannya disusun langkah demi langkah, mulai dari instalasi dan konfigurasi sampai pemakaian di dalam proyek. Alur dasar untuk pemula:
1. Memasang MariaDB Server di Linux atau Windows.
2. Mengamankan instalasi dan memastikan layanan berjalan.
3. Terhubung ke server memakai klien baris perintah mariadb.
4. Membuat database dan tabel.
5. Menambah, menampilkan, mengubah, dan menghapus data.

### **Attribute**
| Kelompok | Topik | 
| --- | --- |
| Instalasi dan koneksi | Instalasi server, koneksi ke server, akses jarak jauh, pemecahan masalah koneksi | 
| Dasar SQL | Perintah dasar, SELECT, INSERT, UPDATE, DELETE, ALTER TABLE |
| Query lanjutan | JOIN, fungsi agregat, fungsi string, view, debugging SQL | 
| Tanggal dan waktu | Tipe data DATETIME dan TIMESTAMP, fungsi seperti DATE_ADD dan DATE_SUB |
| Pengelolaan data | impor data, backup dengan mariadb-dump , restore, indeks |
| Lainnya | variabel sistem dan status, pengembangan aplikasi database |

### **Example:**
1. Instalasi MariaDB di Debian atau Ubuntu dan pengamanan awal:

sudo apt update
sudo apt install mariadb-server mariadb-client galera-4
sudo mariadb-secure-installation
sudo systemctl status mariadb

2. Terhubung ke server sebagai pengguna root : 

mariadb -u root -p -h localhost

3. Membuat database dan tabel penulis:

CREATE DATABASE bookstore;
USE bookstore;

CREATE TABLE authors (
    author_id INT AUTO_INCREMENT PRIMARY KEY,
    name_last VARCHAR(50),
    name_first VARCHAR(50),
    country VARCHAR(50)
);

4. Menambah dan menampilkan data:

INSERT INTO authors (name_last, name_first, country)
VALUES ('Kafka', 'Franz', 'Czech Republic');

SELECT name_first, name_last FROM authors LIMIT 5;

5. Mengubah dan menghapus data tertentu: 

UPDATE authors
SET country = 'Czechia'
WHERE author_id = 1;

DELETE FROM authors
WHERE author_id = 1;

### **Security and Privacy**
Keamanan MariaDB dimulai dengan menjalankan mariadb-secure-installation setelah instalasi untuk mengatur kata sandi root yang kuat, menghapus pengguna anonim, dan menonaktifkan login root dari jarak jauh. Port database (bawaan 3306) sebaiknya dibuka di firewall hanya jika akses jarak jauh memang diperlukan, yang juga membutuhkan pengaturan bind-address dan pemberian hak akses kepada pengguna jarak jauh. Dari sisi privasi, view dapat dipakai untuk membatasi data yang bisa diakses. Selain itu, klausa WHERE perlu selalu digunakan pada UPDATE dan DELETE agar hanya baris yang dimaksud yang terpengaruh.

### **Technical Summary**
MariaDB menyediakan mariadb sebagai klien baris perintah bawaan, dengan opsi -u untuk nama pengguna, -p untuk kata sandi, dan -h untuk host. Pernyataan SQL umumnya diakhiri dengan ; atau \G. Kata kunci SQL dan nama kolom tidak membedakan huruf besar dan kecil, sedangkan nama database dan tabel membedakannya di Linux, tetapi umumnya tidak di Windows.

### **Specifications**
| Komponen | Keterangan |
| --- | --- |
| Port bawaan | 3306 |
| File konfigurasi (Linux) | Contohnya my.cnf |
| Paket Debian/Ubuntu | mariadb-server, mariadbd-client, galera-4 |
| Paket Red Hat/CentOS/Fedora | mariadb, mariadb-server |
| Installer Windows | Berkas .msi | 

### **Compability**
MariaDB Server dapat dipasang di Linux maupun Windows. Pada Debian dan Ubuntu, instalasi dilakukan melalui package manager apt. Pada Red Hat, CentOS, dan Fedora, instalasi menggunakan dnf, sementara panduan menyebut yum untuk sistem lama. Di Windows, tersedia installer .msi berbasis grafis yang juga dapat mengonfigurasi MariaDB sebagai service.

### **Reference**

[MariaDB. (n.d.). *Basics guide.* MariaDB Documentation.](https://mariadb.com/docs/server/mariadb-quickstart-guides/basics-guide) 

[MariaDB. (n.d.). *Installing MariaDB Server guide.* MariaDB Documentation.](https://mariadb.com/docs/server/mariadb-quickstart-guides/installing-mariadb-server-guide)

[MariaDB. (n.d.). *Quickstart guides.* MariaDB Documentation.](https://mariadb.com/docs/server/mariadb-quickstart-guides)
