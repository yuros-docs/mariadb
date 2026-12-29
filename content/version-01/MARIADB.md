---
tanggal: 27 Desember 2026
judul: MARIADB Analisis Distribusi Key & Statistik Indeks (ANALYZE TABLE)
kelompok: ""
jenis: 6
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan MARIADB Analisis Distribusi Key & Statistik Indeks (ANALYZE TABLE) beserta contoh kode
---

#### General ####
`ANALYZE TABLE` adalah perintah SQL pada MariaDB yang digunakan untuk menganalisis dan memperbarui informasi statistik distribusi key serta indeks pada satu atau beberapa tabel. *Query optimizer* MariaDB memanfaatkan statistik ini untuk memperkirakan jumlah baris yang terlibat, menentukan urutan *join* antartabel, dan memilih jalur akses data yang paling efisien (seperti penggunaan indeks atau pemindaian tabel) tanpa mengubah isi baris data pada tabel.

Di MariaDB, statistik dapat dikelola melalui mekanisme *storage engine* (seperti statistik bawaan InnoDB yang berbasis sampel) maupun melalui **EITS (*Engine-Independent Table Statistics*)** yang disimpan pada tabel sistem (`mysql.table_stats`, `mysql.column_stats`, dan `mysql.index_stats`), termasuk dukungan *histogram* untuk sebaran data yang tidak merata.

#### Attribute ####

* **Topik:** MariaDB `ANALYZE TABLE` (Analisis Distribusi Key & Statistik Indeks)
* **Jenis Perintah:** Pemeliharaan Data / Statistik *Query Optimizer*
* **Storage Engine yang Didukung:** InnoDB, MyISAM, Aria (serta tabel berpartisi melalui `ANALYZE TABLE` atau `ALTER TABLE ... ANALYZE PARTITION`)
* **Hak Akses (`Privilege`):** Memerlukan *privilege* `SELECT` dan `INSERT` pada tabel target
* **Perilaku Replikasi:** Dicatat ke *binary log* secara bawaan kecuali menggunakan opsi `NO_WRITE_TO_BINLOG` / `LOCAL` atau server berjalan dalam mode `read_only`
* **Mode Statistik:** Statistik *storage engine* atau EITS (`PERSISTENT FOR ALL`, `PERSISTENT FOR COLUMNS (...) INDEXES (...)`)

#### Example ####
Persiapan data awal sebelum menjalankan contoh perintah:

```
CREATE TABLE prodi (
    id_prodi INT PRIMARY KEY,
    nama_prodi VARCHAR(50)
);

CREATE TABLE mahasiswa (
    nim INT PRIMARY KEY,
    nama VARCHAR(50),
    kota VARCHAR(30),
    angkatan INT,
    id_prodi INT,
    INDEX idx_kota (kota)
);

INSERT INTO prodi VALUES (1, 'Informatika'), (2, 'Sistem Informasi');

INSERT INTO mahasiswa VALUES
(101, 'Andi',  'Depok',   2024, 1),
(102, 'Budi',  'Depok',   2025, 1),
(103, 'Citra', 'Bogor',   2025, 2),
(104, 'Dewi',  'Jakarta', 2026, 2),
(105, 'Eka',   'Depok',   2026, 1);
```

##### code snipet 1 #####
Analisis satu tabel untuk memperbarui statistik yang digunakan optimizer:
```
ANALYZE TABLE mahasiswa;
```

##### code snipet 2 #####
Analisis beberapa tabel sekaligus yang sering digunakan bersama dalam operasi join:
```
ANALYZE TABLE mahasiswa, prodi;
```

##### code snipet 3 #####
Menjalankan ANALYZE TABLE tanpa mencatat perintah ke binary log agar tidak direplikasi ke server replika:
```
ANALYZE LOCAL TABLE mahasiswa;
```

##### code snipet 4 #####
Mengumpulkan statistik persisten EITS untuk seluruh kolom dan indeks pada tabel:
```
ANALYZE TABLE mahasiswa PERSISTENT FOR ALL;
```

##### code snipet 5 #####
Mengumpulkan statistik persisten EITS secara selektif untuk kolom dan indeks tertentu, lalu memeriksa rencana eksekusi query dengan EXPLAIN:
```
ANALYZE TABLE mahasiswa
PERSISTENT FOR COLUMNS (angkatan) INDEXES (idx_kota);
EXPLAIN SELECT m.nim, m.nama, m.kota, m.angkatan, p.nama_prodi
FROM mahasiswa m
JOIN prodi p ON m.id_prodi = p.id_prodi
WHERE m.kota = 'Depok' AND m.angkatan >= 2025;
```

#### Security and Privacy ####
* Prinsip Hak Akses Terbatas (Least Privilege): Eksekusi ANALYZE TABLE membutuhkan privilege SELECT dan INSERT karena pembaruan statistik menulis metadata ke tabel sistem. Batasi hak akses ini agar akun aplikasi umum tidak menjalankan operasi analisis berat secara sembarangan.
* Eksposur Pola Data pada Statistik: Statistik kolom dan histogram (seperti JSON_HB, kardinalitas, dan batas bucket) merangkum distribusi nilai alih-alih menyalin baris mentah, namun nilai unik tinggi atau rentang data yang timpang tetap dapat mengindikasikan karakteristik domain data. Batasi akses baca tabel mysql.*_stats hanya kepada DBA dan peran diagnostik yang berwenang.
* Ketersediaan Layanan & Beban Sumber Daya: Menjalankan ANALYZE TABLE ... PERSISTENT FOR ALL pada tabel berukuran sangat besar dapat mengonsumsi CPU, memori (sort_buffer_size), dan I/O disk. Jadwalkan pada maintenance window dan pantau eksekusi lambat melalui pengaturan slow log (log_slow_filter).

#### Technical Summary ####
* Peran Optimizer: ANALYZE TABLE memperbarui perkiraan kardinalitas, selektivitas kondisi, dan distribusi nilai agar optimizer MariaDB dapat memilih urutan join serta penggunaan indeks secara lebih akurat.
* Perbandingan EITS dan Statistik InnoDB: Statistik InnoDB dikelola otomatis berbasis sampel (innodb_stats_persistent), sedangkan EITS dikelola di tingkat server dan mendukung statistik kolom/indeks serta histogram yang lebih rinci ketika diaktifkan melalui variabel seperti use_stat_tables dan optimizer_use_condition_selectivity.
* Perilaku Non-Blocking: Mulai MariaDB 10.6.16, perintah ANALYZE TABLE berjalan secara non-blocking (sebelumnya bersifat memblokir), sehingga operasi baca dan tulis pada InnoDB tetap dapat berjalan.
* Bukan Alat Kompaksi Ruang Penyimpanan: ANALYZE TABLE tidak merapikan fragmentasi fisik atau mengembalikan ruang kosong pada tabel; gunakan OPTIMIZE TABLE apabila diperlukan reorganisasi struktur penyimpanan.

#### Spesifications ####
##### * Sintaks Dasar: #####
```
ANALYZE [NO_WRITE_TO_BINLOG | LOCAL] TABLE tbl_name [, tbl_name ...]
  [PERSISTENT FOR
    { ALL
      | COLUMNS ([col_name [, col_name ...]]) INDEXES ([index_name [, index_name ...]])
    }
  ]
  ```
  
##### * Variabel Server & Optimizer Terkait: #####
* use_stat_tables (NEVER, COMPLEMENTARY, PREFERABLY)
* optimizer_use_condition_selectivity
* innodb_stats_persistent
* analyze_max_length
* analyze_sample_percentage
* histogram_type (misalnya JSON_HB) dan histogram_size
* sort_buffer_size dan log_slow_filter

#### Compability ####
|Teknologi / Komponen|Kompatibilitas & Perilaku|Catatan|
|--------------------|-------------------------|-------|
|MariaDB 10.6.16+|Eksekusi ANALYZE TABLE bersifat non-blocking|Versi sebelumnya bersifat memblokir|
|InnoDB Storage Engine|Didukung; tetap mengizinkan operasi baca dan tulis|Dapat dipadukan dengan innodb_stats_persistent dan EITS|
|MyISAM & Aria Storage Engines|Didukung; mengizinkan operasi baca dan insert saat analisis|Aria dapat menampilkan progres; aturan locking mengikuti engine|
|Tabel Berpartisi (Partitioned Tables)|Didukung melalui ANALYZE TABLE dan ALTER TABLE ... ANALYZE PARTITION|Memungkinkan pembaruan statistik pada partisi tertentu|
|Binary Log & Replikasi|Dicatat secara bawaan; dapat ditekan dengan NO_WRITE_TO_BINLOG atau LOCAL|Juga tidak dicatat jika server berada pada mode read_only|

#### Reference ####
MariaDB. (t.t.). ANALYZE TABLE. Diakses 27 Desember 2026, dari https://mariadb.com/docs/server/reference/sql-statements/table-statements/analyze-table
