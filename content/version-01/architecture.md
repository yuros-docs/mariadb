---
date: 2026-12-24T09:00:00+07:00
title: "architecture"
group: "mariadb"
sorts: 37
terms: "database"
owner: Aston Kelana Untara
description: "dokumentasi mariadb architecture"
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

| Topologi | Kombinasi Versi / Komponen | Catatan & Karakteristik |
| --- | --- | --- |
| Primary/Replica | Enterprise Server 10.3+ & MaxScale 2.5+; prosedur membahas 10.4, 10.5, 10.6, dan 11.4 | Replikasi mendukung asynchronous atau semi-synchronous |
| Galera Cluster | Enterprise Server 10.3+ & MaxScale 2.5+ (ringkasan); prosedur membahas 10.4, 10.5, 10.6, dan 11.4 | Menggunakan InnoDB dan Galera/wsrep |
| ColumnStore Object Storage | Enterprise Server 10.5 + ColumnStore 5 + MaxScale 2.5; atau Enterprise Server 10.6 + ColumnStore 23.02 + MaxScale 22.08 | Penyimpanan objek untuk ColumnStore |
| HTAP | Enterprise Server 10.5 + ColumnStore 5 + MaxScale 2.5; atau Enterprise Server 10.6 + ColumnStore 23.02 + MaxScale 22.08 | InnoDB untuk transaksi, ColumnStore untuk analitik |
| Spider | Enterprise Server 10.3+ & Enterprise Spider | Topologi federated/sharded pada ringkasan arsitektur |

| Aspek | Detail |
| --- | --- |
| Kebijakan umum | Dukungan OS berbeda tiap produk/versi; rujukan resmi ada di halaman Compatibility (Architecture) → MariaDB plc Engineering Policies (bukan satu daftar untuk semua topologi) |
| Contoh OS (Galera + Enterprise Server + MaxScale 25.01) | AlmaLinux 8 & 9; Debian 11 & 12; RHEL 8 & 9; Red Hat UBI 8; Rocky Linux 8 & 9; SLES 15; Ubuntu 20.04 LTS, 22.04 LTS, & 24.04 LTS |
| Arsitektur CPU | Berbeda per distribusi, termasuk `x86_64`, `ARM64`, dan pada beberapa distribusi `PPC64LE` |

| Area Pemeriksaan | Batas Kompatibilitas / Persyaratan |
| --- | --- |
| Kesesuaian versi | Pastikan versi Enterprise Server cocok dengan versi ColumnStore dan MaxScale yang dipilih |
| OS & CPU | Pastikan OS dan arsitektur CPU masuk daftar dukungan kombinasi produk |
| Galera | Memerlukan InnoDB untuk Enterprise Cluster |
| HTAP | Memerlukan konfigurasi cross-engine JOIN untuk menggabungkan tabel InnoDB dan ColumnStore |
| ColumnStore Object Storage | Membutuhkan layanan object storage kompatibel S3 serta shared local storage untuk direktori Storage Manager sesuai rancangan |
| Spider | Memerlukan komponen Enterprise Spider dan konfigurasi node data yang sesuai |
| Quorum & ketersediaan | Jumlah node cluster memengaruhi quorum dan ketersediaan; ikuti persyaratan dokumentasi topologi |

## Reference

MariaDB Foundation. (n.d.). *ColumnStore object storage*. https://mariadb.com/docs/server/architecture/topologies/columnstore-object-storage

MariaDB Foundation. (n.d.). *Compatibility*. https://mariadb.com/docs/server/architecture/topologies/compatibility

MariaDB Foundation. (n.d.). *Galera cluster*. https://mariadb.com/docs/server/architecture/topologies/galera-cluster

MariaDB Foundation. (n.d.). *HTAP*. https://mariadb.com/docs/server/architecture/topologies/htap

MariaDB Foundation. (n.d.). *Installing primary/replica*. https://mariadb.com/docs/server/architecture/topologies/primary-replica

MariaDB Foundation. (n.d.). *MariaDB server - architecture*. https://mariadb.com/docs/server/architecture

MariaDB Foundation. (n.d.). *Server constraints*. https://mariadb.com/docs/server/architecture/server-constraints

MariaDB Foundation. (n.d.). *Server constraints overview*. https://mariadb.com/docs/server/architecture/server-constraints/server-constraints-overview

MariaDB Foundation. (n.d.). *Single node topologies*. https://mariadb.com/docs/server/architecture/topologies/single-node-topologies

MariaDB Foundation. (n.d.). *Spider storage engine*. https://mariadb.com/docs/server/architecture/topologies/spider-storage-engine

MariaDB Foundation. (n.d.). *Storage engines overview*. https://mariadb.com/docs/server/server-usage/storage-engines/storage-engines-storage-engines-overview

MariaDB Foundation. (n.d.). *Topologies*. https://mariadb.com/docs/server/architecture/topologies

MariaDB Foundation. (n.d.). *Topologies overview*. https://mariadb.com/docs/server/architecture/topologies/topologies-overview
