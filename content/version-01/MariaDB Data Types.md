---
date: 2026-12-24T09:00:00+07:00
title: MariaDB Data Types
group: MariaDB
sorts: 14 
terms: programing
owner: Aliffia Fitri Syaqillah
description: Mengenal tipe data yang terdapat di MariaDB
---

## General
### Data Types
Data Types (Tipe Data) adalah jenis data yang digunakan untuk menentukan nilai apa saja yang dapat disimpan dalam suatu kolom tabel di database. Setiap tipe data memiliki fungsi, karakteristik, dan kebutuhan penyimpanan yang berbeda.

MariaDB menyediakan beberapa kelompok tipe data, yaitu:
* Numeric Data Types, untuk menyimpan angka.
* Date and Time Data Types, untuk menyimpan tanggal dan waktu.
* String Data Types, untuk menyimpan teks dan data biner.
* Spatial Data Types, untuk menyimpan data yang berkaitan dengan lokasi dan bentuk geometris.
* JSON, untuk menyimpan data dalam format JSON.

### Data Type Storage Requirements
Data Type Storage Requirements menjelaskan jumlah ruang penyimpanan yang dibutuhkan oleh setiap tipe data di MariaDB. Setiap tipe data memiliki ukuran penyimpanan yang berbeda, bergantung pada jenis dan panjang datanya.

### AUTO_INCREMENT
AUTO_INCREMENT merupakan atribut yang digunakan untuk menghasilkan angka secara otomatis pada setiap data baru yang dimasukkan ke dalam tabel. Biasanya digunakan pada kolom ID untuk memberikan identitas unik pada setiap baris data.

AUTO_INCREMENT dimulai dari angka 1 secara default. Setiap tabel hanya dapat memiliki satu kolom AUTO_INCREMENT dan kolom tersebut harus menjadi bagian dari sebuah key.

### AUTO_INCREMENT FAQ
AUTO_INCREMENT FAQ berisi pertanyaan dan jawaban mengenai penggunaan AUTO_INCREMENT dalam MariaDB.

Beberapa hal penting yang perlu diketahui:
* Melihat ID terakhir: Menggunakan fungsi `LAST_INSERT_ID()` untuk mengetahui nomor AUTO_INCREMENT terakhir yang dibuat pada koneksi saat ini.
* Mendapatkan ID berikutnya: Nilai berikutnya tidak perlu dicari terlebih dahulu. Masukkan data, kemudian gunakan `LAST_INSERT_ID()` untuk mengetahui ID yang dihasilkan.
* Mengubah nomor awal: Menggunakan perintah `ALTER TABLE` untuk menentukan nomor AUTO_INCREMENT berikutnya.
* Menghapus data: Menghapus data di tengah urutan tidak otomatis membuat nomor ID yang kosong digunakan kembali.
* Mengatur ulang nomor: Perintah `TRUNCATE TABLE` dapat menghapus seluruh isi tabel dan biasanya mengatur kembali AUTO_INCREMENT ke angka 1.
* AUTO_INCREMENT berdasarkan kelompok: Dapat diterapkan pada beberapa storage engine seperti MyISAM dan Aria, tetapi tidak didukung oleh InnoDB untuk penggunaan kolom AUTO_INCREMENT sebagai kolom kedua dalam indeks gabungan.

### NULL Values
NULL Values merupakan nilai yang digunakan untuk menunjukkan bahwa suatu data belum diketahui, belum tersedia, atau tidak memiliki nilai yang ditentukan.

NULL berbeda dengan angka 0 maupun teks kosong. Ketiganya memiliki arti yang berbeda dalam database.

Dalam MariaDB terdapat dua ketentuan:

* `NULL`: Kolom diperbolehkan menyimpan nilai NULL.
* `NOT NULL`: Kolom wajib memiliki nilai dan tidak boleh NULL.

Untuk memeriksa nilai NULL, dapat menggunakan `IS NULL` atau `IS NOT NULL`. Perbandingan biasa menggunakan tanda `=` tidak dapat digunakan untuk memeriksa NULL.

### ROW TYPE OF
ROW TYPE OF merupakan fitur yang digunakan untuk mendeklarasikan variabel berdasarkan struktur satu baris dari tabel atau cursor yang sudah ada.

Fitur ini memungkinkan variabel memiliki beberapa kolom sekaligus sesuai dengan struktur baris sumbernya. ROW TYPE OF dapat digunakan dalam stored procedure, function, trigger, event, dan blok `BEGIN NOT ATOMIC`.

### SERIAL
SERIAL merupakan singkatan atau alias dari `BIGINT UNSIGNED NOT NULL AUTO_INCREMENT UNIQUE`. Tipe ini digunakan untuk membuat kolom angka yang bertambah secara otomatis, tidak boleh NULL, dan memiliki nilai unik.

SERIAL sering digunakan untuk membuat kolom ID karena beberapa atribut sudah ditentukan secara otomatis tanpa harus menuliskannya satu per satu.

### TYPE OF
TYPE OF merupakan fitur yang digunakan untuk mendeklarasikan variabel berdasarkan tipe data dari kolom tabel atau variabel lain yang sudah tersedia.

Dengan fitur ini, pengguna tidak perlu menuliskan tipe data secara manual karena tipe data variabel akan mengikuti sumber yang dijadikan acuan.

TYPE OF dapat digunakan dalam stored procedure, function, trigger, event, dan blok `BEGIN NOT ATOMIC`.

### Numeric Data Types
Numeric Data Types merupakan kelompok tipe data yang digunakan untuk menyimpan berbagai jenis angka, baik bilangan bulat maupun bilangan desimal.

Tipe data numerik dibagi menjadi beberapa jenis berdasarkan ukuran penyimpanan, rentang nilai, dan tingkat ketepatan angka.

**Integer Data Types (Bilangan Bulat)**
Integer digunakan untuk menyimpan angka tanpa nilai desimal.

* **TINYINT:** TINYINT merupakan tipe data bilangan bulat berukuran kecil yang menggunakan penyimpanan 1 byte. Tipe ini dapat menyimpan nilai dari -128 sampai 127 untuk signed dan 0 sampai 255 untuk unsigned.
* **SMALLINT:** SMALLINT merupakan tipe data bilangan bulat yang memiliki kapasitas lebih besar daripada TINYINT. Tipe ini menggunakan penyimpanan 2 byte dengan rentang -32.768 sampai 32.767 untuk signed dan 0 sampai 65.535 untuk unsigned.
* **MEDIUMINT:** MEDIUMINT merupakan tipe data bilangan bulat berukuran sedang yang menggunakan penyimpanan 3 byte. Rentang nilainya adalah -8.388.608 sampai 8.388.607 untuk signed dan 0 sampai 16.777.215 untuk unsigned.
* **INT atau INTEGER:** INT merupakan tipe data bilangan bulat berukuran standar yang menggunakan penyimpanan 4 byte. Rentang nilainya adalah -2.147.483.648 sampai 2.147.483.647 untuk signed dan 0 sampai 4.294.967.295 untuk unsigned. INTEGER merupakan nama lain atau sinonim dari INT.
* **BIGINT:** BIGINT merupakan tipe data bilangan bulat yang memiliki kapasitas sangat besar. Tipe ini menggunakan penyimpanan 8 byte dengan rentang -9.223.372.036.854.775.808 sampai 9.223.372.036.854.775.807 untuk signed.

**BIT dan Boolean**
* **BIT:** BIT merupakan tipe data yang digunakan untuk menyimpan nilai dalam bentuk bit atau angka biner. BIT dapat menyimpan nilai dengan panjang 1 sampai 64 bit.
* **BOOL:** BOOL merupakan sinonim dari TINYINT(1) yang digunakan untuk menyimpan nilai logika. Nilai 0 dianggap sebagai FALSE, sedangkan nilai selain 0 dianggap sebagai TRUE.
* **BOOLEAN:** BOOLEAN memiliki fungsi yang sama dengan BOOL, yaitu digunakan untuk menyimpan nilai logika TRUE dan FALSE. Dalam MariaDB, BOOLEAN merupakan sinonim dari TINYINT(1).

**Decimal dan Floating-Point**
* **DECIMAL:** DECIMAL merupakan tipe data yang digunakan untuk menyimpan angka desimal dengan ketepatan yang tetap. Tipe ini cocok digunakan untuk perhitungan yang membutuhkan nilai akurat, seperti harga dan keuangan. Format penulisannya adalah `DECIMAL(M,D)`, dengan M sebagai jumlah seluruh digit dan D sebagai jumlah digit di belakang koma.
* **DOUBLE:** DOUBLE merupakan tipe data untuk menyimpan angka desimal dengan presisi ganda. Tipe ini menggunakan penyimpanan 8 byte dan dapat menampung angka dengan rentang yang lebih besar daripada FLOAT.
* **FLOAT:** FLOAT merupakan tipe data yang digunakan untuk menyimpan angka desimal dengan presisi tunggal. Tipe ini biasanya menggunakan penyimpanan 4 byte dan memiliki ketepatan lebih rendah dibandingkan DOUBLE.

**Floating-Point Accuracy**
Floating-Point Accuracy menjelaskan tingkat ketepatan angka pada tipe data FLOAT dan DOUBLE.

FLOAT dan DOUBLE termasuk tipe data perkiraan (approximate numeric types). Artinya, angka yang disimpan tidak selalu memiliki hasil yang benar-benar sama dengan nilai aslinya karena menggunakan representasi biner.

Oleh karena itu, hasil perhitungan tertentu dapat memiliki perbedaan kecil akibat pembulatan. Untuk angka yang membutuhkan ketepatan tinggi, seperti nilai uang, DECIMAL lebih sesuai digunakan.

### Date and Time Data Types
Date and Time Data Types merupakan kelompok tipe data yang digunakan untuk menyimpan informasi mengenai tanggal, waktu, maupun gabungan keduanya.

MariaDB menyediakan beberapa tipe data yang memiliki fungsi berbeda sesuai kebutuhan penyimpanan.
* **DATE:** DATE merupakan tipe data yang digunakan untuk menyimpan tanggal yang terdiri dari tahun, bulan, dan hari. Format penulisannya adalah `YYYY-MM-DD`. Rentang tanggal yang didukung adalah 0001-01-01 sampai 9999-12-31.
* **DATETIME:** DATETIME merupakan tipe data yang digunakan untuk menyimpan tanggal sekaligus waktu. Format penulisannya adalah `YYYY-MM-DD HH:MM:SS`. Tipe ini juga dapat menyimpan mikrodetik jika menggunakan presisi tambahan.
* **TIME:** TIME merupakan tipe data yang digunakan untuk menyimpan informasi waktu atau durasi. Rentang nilainya mulai dari -838:59:59 sampai 838:59:59.
* **TIMESTAMP:** TIMESTAMP merupakan tipe data yang digunakan untuk menyimpan tanggal dan waktu. Tipe ini sering digunakan untuk mencatat waktu suatu data dibuat atau diperbarui.
* **YEAR:** YEAR merupakan tipe data yang digunakan untuk menyimpan informasi tahun. Tipe ini menggunakan penyimpanan 1 byte dan mendukung nilai tahun dari 1901 sampai 2155 serta 0000.
* **SQL_TSI_YEAR:** SQL_TSI_YEAR merupakan sinonim atau nama lain dari YEAR. Tipe ini digunakan untuk mendeklarasikan kolom yang menyimpan nilai tahun.

### String Data Types
String Data Types merupakan kelompok tipe data yang digunakan untuk menyimpan data berupa teks, karakter, maupun data biner. Tipe data ini memiliki ukuran penyimpanan yang berbeda berdasarkan panjang dan jenis data yang dimasukkan.

Berikut jenis-jenis String Data Types yang terdapat dalam dokumentasi MariaDB.

**Character String**
* **CHAR:** CHAR merupakan tipe data untuk menyimpan teks dengan panjang tetap (fixed-length). Jika data yang dimasukkan lebih pendek daripada ukuran yang ditentukan, MariaDB akan menambahkan spasi di bagian akhir.
* **CHARACTER:** CHARACTER merupakan sinonim dari CHAR yang digunakan untuk menyimpan teks dengan panjang tetap.
* **VARCHAR:** VARCHAR merupakan tipe data untuk menyimpan teks dengan panjang yang berubah-ubah (variable-length). Penyimpanannya menyesuaikan panjang data yang dimasukkan hingga batas maksimal yang ditentukan.
* **CHAR VARYING:** CHAR VARYING merupakan sinonim dari VARCHAR. Tipe ini digunakan untuk menyimpan teks dengan panjang yang dapat berubah sesuai data yang dimasukkan.
* **VARCHARACTER:** VARCHARACTER merupakan tipe data yang digunakan untuk menyimpan teks dengan panjang yang berubah-ubah. Tipe ini memiliki fungsi yang sama dengan VARCHAR.
* **VARCHAR2:** VARCHAR2 merupakan tipe data untuk menyimpan teks dengan panjang yang berubah-ubah hingga batas maksimal yang ditentukan. Tipe ini disediakan untuk mendukung kompatibilitas dengan Oracle.

**Binary String**
* **BINARY:** BINARY merupakan tipe data yang digunakan untuk menyimpan data biner dengan panjang tetap. Jika data yang dimasukkan lebih pendek daripada ukuran kolom, bagian yang tersisa akan diisi dengan byte nol.
* **VARBINARY:** VARBINARY merupakan tipe data yang digunakan untuk menyimpan data biner dengan panjang yang berubah-ubah sesuai ukuran data yang dimasukkan.
* **CHAR BYTE:** CHAR BYTE merupakan tipe data yang digunakan untuk menyimpan data biner dengan panjang tetap. Tipe ini memiliki fungsi yang sama dengan BINARY.

**BLOB and TEXT**
BLOB digunakan untuk menyimpan data biner berukuran besar, sedangkan TEXT digunakan untuk menyimpan data berupa teks berukuran besar.

* **TINYBLOB:** TINYBLOB merupakan tipe data untuk menyimpan data biner berukuran kecil dengan kapasitas maksimal 255 byte.
* **BLOB:** BLOB merupakan tipe data untuk menyimpan data biner dengan kapasitas maksimal 65.535 byte. Tipe ini dapat digunakan untuk menyimpan data seperti gambar atau file nonteks.
* **MEDIUMBLOB:** MEDIUMBLOB merupakan tipe data yang digunakan untuk menyimpan data biner berukuran sedang dengan kapasitas maksimal 16.777.215 byte.
* **LONGBLOB:** LONGBLOB merupakan tipe data yang digunakan untuk menyimpan data biner berukuran sangat besar dengan kapasitas maksimal 4.294.967.295 byte.
* **TINYTEXT:** TINYTEXT merupakan tipe data yang digunakan untuk menyimpan teks berukuran kecil dengan kapasitas maksimal 255 byte.
* **TEXT:** TEXT merupakan tipe data yang digunakan untuk menyimpan teks berukuran sedang dengan kapasitas maksimal 65.535 byte.
* **MEDIUMTEXT:** MEDIUMTEXT merupakan tipe data yang digunakan untuk menyimpan teks berukuran lebih besar dengan kapasitas maksimal 16.777.215 byte.
* **LONGTEXT:** LONGTEXT merupakan tipe data yang digunakan untuk menyimpan teks berukuran sangat besar dengan kapasitas maksimal 4.294.967.295 byte.

**ENUM dan SET**
* **ENUM:** ENUM merupakan tipe data yang digunakan untuk menyimpan satu nilai dari beberapa pilihan yang telah ditentukan sebelumnya. Nilai yang dimasukkan harus sesuai dengan pilihan yang tersedia.
* **SET:** SET merupakan tipe data yang digunakan untuk menyimpan satu atau lebih nilai dari daftar pilihan yang sudah ditentukan. Berbeda dengan ENUM, SET memungkinkan beberapa pilihan disimpan sekaligus.

**Tipe Data Khusus**
* **INET4:** INET4 merupakan tipe data yang digunakan untuk menyimpan alamat IPv4. Tipe ini menyimpan alamat IPv4 dalam bentuk data biner berukuran 4 byte.
* **INET6:** INET6 merupakan tipe data yang digunakan untuk menyimpan alamat IPv6. Tipe ini menggunakan penyimpanan 16 byte dan juga mendukung alamat IPv4 melalui pemetaan alamat.
* **JSON:** JSON merupakan tipe data yang digunakan untuk menyimpan informasi dalam format JavaScript Object Notation (JSON). Format ini menyimpan data dalam bentuk pasangan nama dan nilai sehingga dapat digunakan untuk menyusun informasi secara terstruktur. Dalam MariaDB, JSON merupakan alias dari LONGTEXT dengan validasi format JSON.
* **UUID:** UUID merupakan tipe data yang digunakan untuk menyimpan identitas unik berupa 128 bit. UUID biasanya digunakan sebagai pengenal data yang memiliki kemungkinan sangat kecil untuk mengalami duplikasi.
* **XMLTYPE:** XMLTYPE merupakan tipe data yang diperkenalkan pada MariaDB 12.3 untuk menyimpan data dalam format XML. Tipe ini digunakan ketika database perlu menyimpan informasi yang disusun menggunakan struktur XML.

## Attribute
Berikut kebutuhan penyimpanan beberapa tipe data:

### Numeric Data Types

| Tipe Data | Penyimpanan |
| --- | --- |
| TINYINT | 1 byte |
| SMALLINT | 2 byte |
| MEDIUMINT | 3 byte |
| INT | 4 byte |
| BIGINT | 8 byte |
| FLOAT | 4 byte atau 8 byte |
| DOUBLE | 8 byte |
| DECIMAL | Bergantung pada jumlah digit |
| BIT(M) | (M+7)/8 byte |

### String Data Types

| Tipe Data | Penyimpanan |
| --- | --- |
| ENUM | 1 atau 2 byte |
| CHAR(M) | M × jumlah byte karakter |
| BINARY(M) | M byte |
| VARCHAR(M) | Panjang data + 1 atau 2 byte |
| VARBINARY(M) | Panjang data + 1 atau 2 byte |
| TINYBLOB / TINYTEXT | Panjang data + 1 byte |
| BLOB / TEXT | Panjang data + 2 byte |
| MEDIUMBLOB / MEDIUMTEXT | Panjang data + 3 byte |
| LONGBLOB / LONGTEXT | Panjang data + 4 byte |
| INET6 | 16 byte |
| UUID | 16 byte |

### Date and Time Data Types

| Tipe Data | Penyimpanan |
| --- | --- |
| DATE | 3 byte |
| TIME | 3 byte |
| DATETIME | 5 byte |
| TIMESTAMP | 4 byte |
| YEAR | 1 byte |

Ukuran penyimpanan dapat bertambah apabila tipe data waktu menggunakan presisi mikrodetik. Selain itu, jumlah byte untuk tipe teks juga dipengaruhi oleh character set yang digunakan.

### Sinonim atau Nama Lain Numeric Data Types

Selain tipe data utama di atas, MariaDB juga menyediakan beberapa nama lain yang memiliki fungsi sama dengan tipe data tertentu.

| Tipe Data | Sinonim dari | Penjelasan |
| --- | --- | --- |
| DEC | DECIMAL | Menyimpan angka desimal dengan nilai yang tepat. |
| NUMERIC | DECIMAL | Menyimpan angka desimal dengan presisi tetap. |
| FIXED | DECIMAL | Digunakan untuk menyimpan angka desimal dengan ketepatan tetap. |
| NUMBER | DECIMAL | Sinonim DECIMAL yang mendukung kompatibilitas Oracle. |
| DOUBLE PRECISION | DOUBLE | Menyimpan angka desimal dengan presisi ganda. |
| FLOAT4 | FLOAT | Sinonim FLOAT dengan presisi tunggal. |
| FLOAT8 | DOUBLE | Sinonim DOUBLE dengan presisi ganda. |
| INT1 | TINYINT | Bilangan bulat 1 byte. |
| INT2 | SMALLINT | Bilangan bulat 2 byte. |
| INT3 | MEDIUMINT | Bilangan bulat 3 byte. |
| INT4 | INT | Bilangan bulat 4 byte. |
| INT8 | BIGINT | Bilangan bulat 8 byte. |
| MIDDLEINT | MEDIUMINT | Sinonim bilangan bulat 3 byte. |
| REAL | DOUBLE | Sinonim DOUBLE, kecuali dalam mode SQL REAL_AS_FLOAT yang menjadikannya sinonim FLOAT. |

* Nama seperti INT1, INT2, INT3, INT4, dan INT8 bukan tipe data yang benar-benar berbeda. Semuanya merupakan sinonim dari tipe integer lainnya.
* DEC, NUMERIC, FIXED, dan NUMBER juga merupakan nama alternatif dari DECIMAL.
* FLOAT4, FLOAT8, DOUBLE PRECISION, dan REAL merupakan nama alternatif dari tipe floating-point.

### Sinonim dan Tipe Data Tambahan String

Selain tipe data utama di atas, MariaDB juga menyediakan beberapa nama lain yang memiliki fungsi sama dengan tipe data tertentu.

| Tipe Data | Sinonim dari | Penjelasan |
| --- | --- | --- |
| CLOB | LONGTEXT (Oracle mode) | Menyimpan teks berukuran besar. |
| LONG | MEDIUMTEXT | Nama alternatif untuk menyimpan teks berukuran sedang. |
| LONG VARCHAR | MEDIUMTEXT | Sinonim untuk teks berukuran sedang. |
| LONG CHAR VARYING | MEDIUMTEXT | Sinonim untuk teks berukuran sedang. |
| LONG CHARACTER VARYING | MEDIUMTEXT | Sinonim untuk teks berukuran sedang. |
| LONG VARCHARACTER | MEDIUMTEXT | Sinonim untuk teks berukuran sedang. |
| LONG VARBINARY | MEDIUMBLOB | Sinonim untuk data biner berukuran sedang. |
| NATIONAL CHAR | CHAR | CHAR dengan character set utf8mb3. |
| NATIONAL CHARACTER | CHAR | CHAR dengan character set utf8mb3. |
| NATIONAL CHAR VARYING | VARCHAR | VARCHAR dengan character set utf8. |
| NATIONAL CHARACTER VARYING | VARCHAR | VARCHAR dengan character set utf8mb3. |
| NATIONAL VARCHAR | VARCHAR | VARCHAR dengan character set utf8mb3. |
| NATIONAL VARCHARACTER | VARCHAR | VARCHAR dengan character set utf8mb3. |
| NCHAR | CHAR | CHAR dengan character set utf8mb3. |
| NCHAR VARCHAR | VARCHAR | VARCHAR dengan character set utf8mb3. |
| NCHAR VARCHARACTER | VARCHAR | VARCHAR dengan character set utf8mb3. |
| NCHAR VARYING | VARCHAR | VARCHAR dengan character set utf8mb3. |
| RAW | VARBINARY (Oracle mode) | Menyimpan data biner dengan panjang berubah-ubah. |

ROW juga tercantum dalam kelompok String Data Types pada indeks dokumentasi MariaDB. Namun, ROW bukan tipe string biasa. ROW digunakan dalam stored program untuk menampung satu baris data dari tabel atau cursor, sebagaimana ROW TYPE OF yang sudah dijelaskan sebelumnya.

## Example

### code snipet 1: AUTO_INCREMENT

```sql
CREATE TABLE anggota (
    id_anggota INT NOT NULL AUTO_INCREMENT,
    nama VARCHAR(50),
    PRIMARY KEY (id_anggota)
);

INSERT INTO anggota (nama) VALUES
('Rania'),
('Dimas'),
('Farhan');
```

Penjelasan kode: Perintah `CREATE TABLE` digunakan untuk membuat tabel anggota dengan kolom id_anggota dan nama. Atribut `AUTO_INCREMENT` membuat nomor ID bertambah secara otomatis ketika data baru dimasukkan. Perintah `INSERT INTO` digunakan untuk menambahkan tiga data anggota tanpa harus mengisi ID secara manual. Dengan demikian, ID akan dibuat secara berurutan mulai dari 1.

### code snipet 2: AUTO_INCREMENT FAQ

```sql
CREATE TABLE peminjaman (
    id_pinjam INT NOT NULL AUTO_INCREMENT,
    nama_peminjam VARCHAR(50),
    PRIMARY KEY (id_pinjam)
);

INSERT INTO peminjaman (nama_peminjam)
VALUES ('Nadia');

SELECT LAST_INSERT_ID();

ALTER TABLE peminjaman AUTO_INCREMENT = 10;
```

Penjelasan kode: Perintah pertama membuat tabel peminjaman dengan ID yang bertambah otomatis. Setelah data Nadia dimasukkan, `LAST_INSERT_ID()` digunakan untuk melihat ID terakhir yang dihasilkan. Selanjutnya, `ALTER TABLE` digunakan untuk mengatur agar nomor AUTO_INCREMENT berikutnya dimulai dari 10 atau nilai yang lebih tinggi jika sudah ada ID yang lebih besar.

### code snipet 3: NULL Values

```sql
CREATE TABLE mahasiswa (
    id INT NOT NULL,
    nama VARCHAR(50) NOT NULL,
    email VARCHAR(100) NULL
);

INSERT INTO mahasiswa VALUES
(1, 'Salma', NULL),
(2, 'Rizky', 'rizky@email.com');

SELECT * FROM mahasiswa
WHERE email IS NULL;
```

Penjelasan kode: Perintah `CREATE TABLE` digunakan untuk membuat tabel mahasiswa dengan kolom ID dan nama yang wajib diisi, sedangkan email diperbolehkan memiliki nilai NULL. Pada perintah `INSERT INTO`, data Salma dimasukkan tanpa alamat email sehingga nilainya menjadi NULL. Selanjutnya, `IS NULL` digunakan untuk menampilkan mahasiswa yang belum memiliki alamat email.

### code snipet 4: ROW TYPE OF

```sql
CREATE TABLE data_buku (
    judul VARCHAR(50),
    tahun INT
);

INSERT INTO data_buku VALUES
('Dasar Pemrograman', 2024);

DELIMITER $$

CREATE PROCEDURE tampil_buku()
BEGIN
    DECLARE data ROW TYPE OF data_buku;

    SELECT * INTO data FROM data_buku;

    SELECT data.judul, data.tahun;
END$$

DELIMITER ;

CALL tampil_buku();
```

Penjelasan kode: Perintah `CREATE TABLE` digunakan untuk membuat tabel data_buku yang berisi judul dan tahun. Selanjutnya, `DECLARE data ROW TYPE OF data_buku` digunakan untuk membuat variabel bernama data dengan struktur yang sama seperti satu baris pada tabel data_buku. Perintah `SELECT INTO` memasukkan data tabel ke dalam variabel tersebut, kemudian `SELECT` menampilkan isi kolom judul dan tahun.

### code snipet 5: SERIAL

```sql
CREATE TABLE koleksi (
    id_koleksi SERIAL,
    nama_koleksi VARCHAR(50)
);

INSERT INTO koleksi (nama_koleksi) VALUES
('Ensiklopedia'),
('Kamus Bahasa'),
('Atlas Dunia');
```

Penjelasan kode: Perintah `CREATE TABLE` digunakan untuk membuat tabel koleksi dengan kolom id_koleksi bertipe SERIAL dan nama_koleksi bertipe VARCHAR. SERIAL membuat ID bertambah secara otomatis, menggunakan BIGINT UNSIGNED, tidak menerima NULL, dan memiliki nilai unik. Perintah `INSERT INTO` digunakan untuk memasukkan tiga data koleksi tanpa perlu mengisi ID secara manual.

### code snipet 6: TYPE OF

```sql
CREATE TABLE data_dosen (
    nama VARCHAR(50),
    umur INT
);

INSERT INTO data_dosen VALUES
('Bu Rina', 35);

DELIMITER $$

CREATE PROCEDURE tampil_dosen()
BEGIN
    DECLARE nama_dosen TYPE OF data_dosen.nama;
    DECLARE umur_dosen TYPE OF data_dosen.umur;

    SELECT nama, umur
    INTO nama_dosen, umur_dosen
    FROM data_dosen;

    SELECT nama_dosen, umur_dosen;
END$$

DELIMITER ;

CALL tampil_dosen();
```

Penjelasan kode: Perintah `CREATE TABLE` digunakan untuk membuat tabel data_dosen dengan kolom nama dan umur. Selanjutnya, `DECLARE nama_dosen TYPE OF data_dosen.nama` membuat variabel yang mengikuti tipe data kolom nama, sedangkan variabel umur_dosen mengikuti tipe data kolom umur. Perintah `SELECT INTO` digunakan untuk memasukkan data dari tabel ke dalam kedua variabel tersebut, kemudian `SELECT` menampilkan hasilnya.

## Security and Privacy
MariaDB dapat digunakan untuk menyimpan data pribadi, seperti nama, alamat, email, dan alamat IP, sehingga data tersebut perlu dilindungi. Akses terhadap data tersebut sebaiknya dibatasi hanya untuk pengguna yang berwenang. Pemilihan tipe data yang sesuai dan penggunaan `NOT NULL` membantu menjaga ketepatan data, tetapi tidak melindungi kerahasiaannya. Untuk data yang sensitif, perlindungan tambahan seperti enkripsi dan pencadangan yang aman perlu diterapkan.

## Technical Summary
MariaDB memiliki berbagai tipe data yang digunakan untuk menyimpan informasi sesuai karakteristiknya. Numeric Data Types digunakan untuk menyimpan angka, Date and Time Data Types digunakan untuk menyimpan tanggal dan waktu, sedangkan String Data Types digunakan untuk menyimpan teks dan data biner. Selain itu, terdapat fitur seperti AUTO_INCREMENT, SERIAL, NULL, ROW TYPE OF, dan TYPE OF yang membantu pengelolaan data dalam database. Pemilihan tipe data yang sesuai dapat membantu mengoptimalkan penyimpanan, menjaga ketepatan nilai, dan mempermudah pengelolaan informasi dalam database.

## Spesifications
MariaDB menggunakan perintah SQL untuk mendeklarasikan tipe data dan mengisi data ke dalam tabel. Beberapa fitur khusus, seperti ROW TYPE OF dan TYPE OF, digunakan di dalam stored program, misalnya stored procedure.

## Compability
| Fitur | Versi MariaDB | Keterangan |
|---|---|---|
| Materi ini | MariaDB | Ditujukan untuk database MariaDB |
| Contoh `XMLTYPE` | 12.3 atau lebih baru | Tidak dapat dijalankan di versi sebelumnya |

## Reference
- MariaDB. (n.d.). *Data types*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types
- MariaDB. (n.d.). *Data type storage requirements*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/data-type-storage-requirements
- MariaDB. (n.d.). *AUTO_INCREMENT*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/auto_increment
- MariaDB. (n.d.). *AUTO_INCREMENT FAQ*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/auto_increment-faq
- MariaDB. (n.d.). *NULL values*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/null-values
- MariaDB. (n.d.). *ROW TYPE OF*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/row-type-of
- MariaDB. (n.d.). *SERIAL*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/serial
- MariaDB. (n.d.). *TYPE OF*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/type-of
- MariaDB. (n.d.). *Numeric data types*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/numeric-data-types
- MariaDB. (n.d.). *Date and time data types*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/date-and-time-data-types
- MariaDB. (n.d.). *String data types*. MariaDB Documentation. https://mariadb.com/docs/server/reference/data-types/string-data-types
