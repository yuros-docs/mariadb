---
date: 2026-12-24T09:00:00+07:00
title: "architecture"
group: "mariadb"
sorts: 37
terms: "programing"
owner: Aston Kelana Untara
description: "content description"
---

## General

MariaDB Server memakai arsitektur yang dapat disusun sesuai kebutuhan aplikasi. Administrator dapat memilih storage engine untuk setiap tabel dan mengatur beberapa server dalam topologi replikasi, cluster, analitik, atau federasi.

KOMPONEN DAN FUNGSI

1. MariaDB Server
   Menjalankan SQL, menerima koneksi aplikasi, mengelola database, dan meneruskan operasi tabel ke storage engine yang dipakai tabel tersebut.

2. Storage Engine
   Mengatur cara MariaDB menyimpan, membaca, mengindeks, dan mengelola data tabel. MariaDB mendukung beberapa storage engine dalam satu server. Tabel yang berbeda dapat memakai engine yang berbeda.

3. InnoDB
   Storage engine serbaguna untuk operasi transaksi (OLTP). InnoDB mendukung transaksi dan kepatuhan ACID. Dokumentasi MariaDB merekomendasikannya untuk beban kerja transaksional.

4. ColumnStore
   Storage engine berbasis kolom untuk analitik (OLAP) dan pemrosesan data berukuran besar. Dalam topologi HTAP, ColumnStore menangani query analitik.

5. Aria, MyISAM, Memory, MyRocks, S3, dan Spider
   - Aria: digunakan untuk kebutuhan baca dan beberapa tabel internal.
   - MyISAM: storage engine yang berorientasi pada pembacaan.
   - Memory: menyimpan data sementara di memori.
   - MyRocks: ditujukan untuk beban tulis dan pengurangan I/O.
   - S3: mengakses penyimpanan objek yang kompatibel dengan S3.
   - Spider: menghubungkan tabel virtual dengan data pada server lain dan mendukung sharding/federasi.

6. Primary/Replica Replication
   Primary menerima operasi tulis dan mencatat perubahan ke Binary Log. Replica menerima perubahan tersebut melalui replikasi asinkron atau semi-sinkron. MaxScale dapat memantau server, mengarahkan query, dan membantu failover.

7. Galera Cluster
   Menyediakan replikasi multi-primary berbasis write-set dengan pendekatan virtually synchronous dan certification-based. Node cluster dapat menerima operasi baca dan tulis. Topologi Enterprise Cluster menggunakan InnoDB.

8. MariaDB MaxScale
   Bertindak sebagai database proxy. Listener menerima koneksi, Monitor memeriksa kondisi server, dan Router mengarahkan koneksi atau query ke node yang sesuai.

9. HTAP (Hybrid Transactional/Analytical Processing)
   Menggabungkan InnoDB untuk transaksi dan ColumnStore untuk analitik. Cross-engine JOIN memungkinkan query menggabungkan tabel dari kedua engine.

10. Spider
    Spider Federated menyediakan akses baca/tulis ke tabel pada server jarak jauh. Spider Sharded membagi tabel secara horizontal ke beberapa node untuk meningkatkan skalabilitas.

11. Server Constraints
    MariaDB menyediakan constraint melalui DDL untuk mengatur aturan data. Kelompok yang dicakup dokumentasi Architecture adalah AUTO_INCREMENT, FOREIGN KEY, NOT NULL, PRIMARY KEY, dan UNIQUE.

## Attribute

```
storage_engine
    Menentukan engine untuk tabel, misalnya InnoDB, Aria, MyISAM, Memory, MyRocks, ColumnStore, atau Spider.

default_storage_engine
    Menentukan engine default untuk pembuatan tabel. Dapat diperiksa melalui SHOW VARIABLES dan diubah melalui konfigurasi atau SET sesuai cakupan variabel.

topology
    Menentukan susunan node, misalnya Single Node, Primary/Replica, Galera Cluster, ColumnStore, HTAP, atau Spider.

replication_mode
    Pada Primary/Replica, replikasi dapat menggunakan mode asynchronous atau semi-synchronous. Galera menggunakan replikasi write-set yang virtually synchronous dan berbasis sertifikasi.

node_count
    Menentukan jumlah server dalam topologi. Contoh dokumentasi Galera menggunakan sedikitnya tiga Enterprise Cluster nodes dan satu atau lebih MaxScale nodes. Dokumentasi menganjurkan jumlah node cluster ganjil untuk membantu menjaga quorum.

router
    MaxScale menyediakan Read Connection Router dan Read/Write Split Router. Router menentukan node tujuan koneksi atau query.

monitor
    MaxScale Monitor atau Galera Monitor memantau status dan ketersediaan node.

storage_location
    ColumnStore dapat memakai S3-compatible object storage untuk data dan shared local storage untuk direktori metadata/Storage Manager, sesuai topologi.

constraint
    Aturan integritas data yang didukung oleh kelompok constraint dalam dokumentasi, yaitu AUTO_INCREMENT, FOREIGN KEY, NOT NULL, PRIMARY KEY, dan UNIQUE.

configuration_method
    Konfigurasi Enterprise Server dapat dilakukan melalui file konfigurasi, opsi command-line, atau SQL SET untuk system variable yang mendukung perubahan dinamis.
```

## Example

1. melihat storage engine tersedia
```
SHOW ENGINES;
```

2. memeriksa storage engine default
```
SHOW GLOBAL VARIABLES LIKE 'default_storage_engine';
```

3. mengatur storage default untuk sesi
```
SET SESSION default_storage_engine = 'InnoDB';
```

4. memilih engine tabel
```
CREATE DATABASE IF NOT EXISTS toko;

CREATE TABLE toko.pesanan (
    id INT NOT NULL AUTO_INCREMENT,
    pelanggan_id INT NOT NULL,
    total DECIMAL(12,2) NOT NULL,
    PRIMARY KEY (id)
) ENGINE = InnoDB;
```

5. konfigurasi layanan MariaDB dan MaxScale
```
sudo systemctl status mariadb
sudo systemctl status maxscale

sudo systemctl enable mariadb
sudo systemctl enable maxscale
```


## Security and Privacy

- Batasi hak akses database berdasarkan kebutuhan aplikasi. Akun aplikasi sebaiknya tidak memakai akun administrator.
- Lindungi koneksi antar-aplikasi, MaxScale, Primary, Replica, dan node cluster dengan konfigurasi jaringan serta enkripsi transport yang sesuai.
- Replikasi mengirim perubahan data ke server lain. Lindungi Binary Log, kredensial replikasi, dan akses ke node Replica.
- MaxScale menjadi titik perantara koneksi. Batasi akses ke listener dan antarmuka administrasinya, lalu lindungi kredensial server yang disimpan dalam konfigurasinya.
- ColumnStore yang memakai S3-compatible object storage membutuhkan pengamanan kredensial dan kebijakan akses pada penyedia object storage.
- Dokumentasi Galera menyebut dukungan enkripsi data-at-rest untuk write-set cache. Dukungan ini tidak berarti seluruh data cluster otomatis terenkripsi.
- Aktifkan dan kelola audit log jika lingkungan membutuhkan pencatatan aktivitas. Batasi akses ke file log karena log dapat memuat informasi query atau aktivitas pengguna.
- Error log, General Query Log, Slow Query Log, dan Binary Log dapat berisi informasi operasional atau data sensitif. Atur izin file, retensi, dan lokasi penyimpanan.
- Gunakan backup dan uji pemulihan. Backup harus mendapat perlindungan akses dan enkripsi sesuai klasifikasi data.
- Untuk Galera, rencanakan jumlah node dan jaringan dengan benar. Dokumentasi menganjurkan jumlah node ganjil untuk mengurangi masalah quorum saat terjadi gangguan jaringan.
- Jangan menganggap penggunaan beberapa node sebagai pengganti kontrol akses, backup, enkripsi, atau pemantauan.

## Technical Summary

```
Komponen       | Fungsi utama                    | Pola penggunaan
---------------|---------------------------------|------------------------------
InnoDB         | Transaksi dan penyimpanan baris  | OLTP, operasi baca/tulis
ColumnStore    | Penyimpanan kolom untuk analitik | OLAP, data warehouse
Aria           | Engine untuk kebutuhan baca dan tabel internal | Tabel internal/read-heavy
MyISAM         | Storage engine berorientasi baca | Beban baca
Memory         | Data sementara di memori        | Cache dan tabel sementara
MyRocks        | Beban tulis dan pengurangan I/O | Write-heavy
S3             | Penyimpanan berbasis objek       | Data pada object storage
Spider         | Federasi dan sharding            | Data lintas node
Primary        | Menerima operasi tulis           | Replikasi single-primary
Replica        | Menerima salinan perubahan       | Skalabilitas baca/failover
Galera         | Replikasi multi-primary          | Cluster transaksional
MaxScale       | Proxy, monitor, dan routing      | Pengelolaan koneksi/query
```
Pola arsitektur:
Aplikasi -> MariaDB/MaxScale -> Router atau server tujuan -> Storage Engine -> Penyimpanan.

Pola pemilihan:
- Gunakan InnoDB untuk kebutuhan transaksi dan konsistensi ACID.
- Gunakan ColumnStore untuk query analitik.
- Gunakan HTAP saat aplikasi membutuhkan transaksi dan analitik dalam satu lingkungan.
- Gunakan Primary/Replica untuk replikasi single-primary dan skalabilitas baca.
- Gunakan Galera untuk kebutuhan cluster multi-primary dan ketersediaan tinggi.
- Gunakan Spider untuk akses federasi atau sharding antar-node.


## Spesifications
```
Produk inti       : MariaDB Server (Community Server dan Enterprise Server).
Model database    : Relational Database Management System (RDBMS).
Bahasa query      : SQL.
Bahasa definisi   : DDL, termasuk CREATE, ALTER, dan DROP untuk objek serta constraint.
Storage engine    : Pluggable; engine dipilih pada tingkat tabel.
Engine transaksi  : InnoDB.
Engine analitik   : ColumnStore.
Replikasi         : MariaDB Replication (asynchronous/semi-synchronous) dan Galera write-set replication.
Proxy/routing     : MariaDB MaxScale.
Federasi/sharding : Spider Storage Engine / Enterprise Spider.
Object storage    : S3-compatible object storage untuk topologi ColumnStore yang mendukungnya.
Konfigurasi       : File konfigurasi, command-line options, dan SQL SET untuk variabel dinamis.
Administrasi Linux: systemctl untuk layanan MariaDB dan MaxScale pada sistem yang menggunakan systemd.
API pengelolaan   : REST API pada MaxScale; CMAPI untuk administrasi cluster ColumnStore.
Constraint        : AUTO_INCREMENT, FOREIGN KEY, NOT NULL, PRIMARY KEY, dan UNIQUE.
Sistem operasi    : Bergantung pada produk, versi, dan topologi yang dipilih.
Skalabilitas      : Vertical melalui sumber daya server dan horizontal melalui replica, cluster, ColumnStore, atau Spider sesuai desain.
Ketersediaan      : Dapat ditingkatkan melalui replikasi, cluster, monitoring, dan failover yang dikonfigurasi.
```
## Compability

Primary/Replica:
- Enterprise Server 10.3+ dan MaxScale 2.5+.
- Halaman prosedur Primary/Replica mencantumkan Enterprise Server 10.4, 10.5, 10.6, dan 11.4 sebagai versi yang dibahas.
- Replikasi mendukung asynchronous atau semi-synchronous.

Galera Cluster:
- Enterprise Server 10.3+ dan MaxScale 2.5+ pada ringkasan topologi.
- Halaman prosedur Galera mencantumkan Enterprise Server 10.4, 10.5, 10.6, dan 11.4 dalam daftar versi yang dibahas.
- Menggunakan InnoDB dan Galera/wsrep.

ColumnStore Object Storage:
- Enterprise Server 10.5 + Enterprise ColumnStore 5 + MaxScale 2.5.
- Enterprise Server 10.6 + Enterprise ColumnStore 23.02 + MaxScale 22.08.

HTAP:
- Enterprise Server 10.5 + Enterprise ColumnStore 5 + MaxScale 2.5.
- Enterprise Server 10.6 + Enterprise ColumnStore 23.02 + MaxScale 22.08.
- InnoDB menangani transaksi dan ColumnStore menangani analitik.

Spider:
- Enterprise Server 10.3+ dan Enterprise Spider untuk topologi federated/sharded yang dijelaskan pada ringkasan arsitektur.

B. Sistem operasi

Dukungan sistem operasi berbeda menurut produk dan versi. Halaman Compatibility pada dokumentasi Architecture merujuk ke MariaDB plc Engineering Policies untuk daftar resmi. Karena itu, jangan menganggap satu daftar OS berlaku bagi semua topologi.

Sebagai contoh, halaman Galera Cluster dengan Enterprise Server dan MaxScale 25.01 mencantumkan:
- AlmaLinux 8 dan 9.
- Debian 11 dan 12.
- Red Hat Enterprise Linux 8 dan 9.
- Red Hat UBI 8.
- Rocky Linux 8 dan 9.
- SUSE Linux Enterprise Server 15.
- Ubuntu 20.04 LTS, 22.04 LTS, dan 24.04 LTS.
- Arsitektur CPU yang dicantumkan berbeda menurut distribusi, termasuk x86_64, ARM64, dan pada beberapa distribusi PPC64LE.

C. Batas kompatibilitas yang perlu diperiksa

- Pastikan versi Enterprise Server cocok dengan versi ColumnStore dan MaxScale yang dipilih.
- Pastikan sistem operasi dan arsitektur CPU masuk daftar dukungan untuk kombinasi produk tersebut.
- Galera memerlukan InnoDB untuk Enterprise Cluster.
- HTAP memerlukan konfigurasi cross-engine JOIN agar query dapat menggabungkan tabel InnoDB dan ColumnStore.
- ColumnStore Object Storage membutuhkan layanan object storage yang kompatibel dengan S3 serta shared local storage untuk direktori Storage Manager sesuai rancangan topologi.
- Spider memerlukan komponen Enterprise Spider dan konfigurasi node data yang sesuai.
- Jumlah node cluster memengaruhi quorum dan ketersediaan. Ikuti persyaratan jumlah node pada dokumentasi topologi yang digunakan.

## Reference

1. MariaDB Server - Architecture
   https://mariadb.com/docs/server/architecture

2. Topologies
   https://mariadb.com/docs/server/architecture/topologies

3. Topologies Overview
   https://mariadb.com/docs/server/architecture/topologies/topologies-overview

4. Compatibility
   https://mariadb.com/docs/server/architecture/topologies/compatibility

5. Server Constraints
   https://mariadb.com/docs/server/architecture/server-constraints

6. Server Constraints Overview
   https://mariadb.com/docs/server/architecture/server-constraints/server-constraints-overview

7. Storage Engines Overview
   https://mariadb.com/docs/server/server-usage/storage-engines/storage-engines-storage-engines-overview

8. Installing Primary/Replica
   https://mariadb.com/docs/server/architecture/topologies/primary-replica

9. Galera Cluster
   https://mariadb.com/docs/server/architecture/topologies/galera-cluster

10. HTAP
    https://mariadb.com/docs/server/architecture/topologies/htap

11. ColumnStore Object Storage
    https://mariadb.com/docs/server/architecture/topologies/columnstore-object-storage

12. Spider Storage Engine
    https://mariadb.com/docs/server/architecture/topologies/spider-storage-engine

13. Single Node Topologies
    https://mariadb.com/docs/server/architecture/topologies/single-node-topologies
