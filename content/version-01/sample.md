# 6. Materi MariaDB

Tahap 1: Pengenalan & Persiapan Awal — Bagian 1–6.

**Sumber:** [MariaDB Documentation](https://mariadb.com/docs)


## Bagian 1 — Pengenalan MariaDB

Pengenalan MariaDB & Instalasi Awal — [mariadb.com/docs](https://mariadb.com/docs)

MariaDB adalah RDBMS open-source hasil fork MySQL yang menekankan kompatibilitas, performa, dan pengembangan terbuka.


## Bagian 2 — Kasus Penggunaan

Aplikasi dan data

MariaDB dapat dipakai untuk aplikasi web, transaksi, CMS, toko online, server aplikasi, dan pelaporan. Contoh tabel latihan:

```sql
CREATE DATABASE IF NOT EXISTS belajar;
USE belajar;
CREATE TABLE produk (id INT PRIMARY KEY AUTO_INCREMENT, nama VARCHAR(100), harga DECIMAL(10,2));
```

> Penjelasan: CREATE DATABASE membuat database latihan jika belum tersedia. USE memilih database aktif, sedangkan CREATE TABLE membuat tabel produk beserta kolom dan tipe datanya.


## Bagian 3 — Instalasi Awal (Get Started)

Mengunduh atau memasang server dan client sesuai OS

Pasang server dan client MariaDB sesuai sistem operasi menggunakan Docker atau package manager.

```docker
docker run -d --name mariadb -p 3306:3306 -e MARIADB_ROOT_PASSWORD=changeme mariadb:lts
```

> Penjelasan: Perintah ini menjalankan MariaDB di dalam container Docker pada port 3306. Opsi -e menetapkan kata sandi root untuk container.

```linux
sudo apt update
sudo apt install mariadb-server
sudo systemctl enable --now mariadb
```

> Penjelasan: Perintah Linux ini memperbarui daftar paket, memasang server MariaDB, lalu mengaktifkan servicenya agar berjalan otomatis.

```powershell
mariadb --version
mariadb -u root -p
```

> Penjelasan: Perintah pertama memeriksa versi client MariaDB. Perintah kedua membuka koneksi ke server menggunakan akun root dan meminta kata sandi.

Pada Windows, unduh MariaDB Community Server melalui dokumentasi resmi atau MariaDB Installer. Ikuti wizard, buat kata sandi root, dan aktifkan opsi service agar server berjalan sebagai layanan Windows.


### Instalasi Windows — MariaDB Installer


## Bagian 4 — Manajemen Layanan

Menjalankan, memeriksa status, dan menghentikan service daemon MariaDB

Service daemon harus aktif sebelum client membuat koneksi.

```bash
sudo systemctl start mariadb
sudo systemctl status mariadb
sudo systemctl restart mariadb
sudo systemctl stop mariadb
```

> Penjelasan: start menjalankan service MariaDB, status memeriksa kondisinya, restart memuat ulang service, dan stop menghentikannya.


## Bagian 5 — Konfigurasi Keamanan Dasar

Mengamankan root dan membuat user aplikasi

Gunakan secure installation dan user aplikasi dengan hak akses terbatas.

```bash/sql
sudo mariadb-secure-installation

CREATE USER 'belajar_app'@'localhost' IDENTIFIED BY 'PasswordKuat!';
GRANT SELECT, INSERT, UPDATE, DELETE ON belajar.* TO 'belajar_app'@'localhost';
FLUSH PRIVILEGES;
```

> Penjelasan: Skrip ini membantu menghapus konfigurasi bawaan yang tidak aman. CREATE USER membuat akun aplikasi, GRANT memberi hak akses terbatas, dan FLUSH PRIVILEGES menerapkan perubahan hak akses.


## Bagian 6 — Koneksi & Verifikasi Awal

Masuk ke client, mengecek versi/database, dan membuat database latihan

Verifikasi server dengan client MariaDB, kemudian buat database dan data latihan.

```sql
mariadb -u root -p

SELECT VERSION();
SHOW DATABASES;
CREATE DATABASE IF NOT EXISTS belajar;
USE belajar;
INSERT INTO produk (nama, harga) VALUES ('Buku', 25000);
SELECT * FROM produk;
```

> Penjelasan: Perintah tersebut masuk ke client MariaDB, menampilkan versi server, melihat daftar database, memilih database belajar, menambah data produk, lalu menampilkan isinya.




