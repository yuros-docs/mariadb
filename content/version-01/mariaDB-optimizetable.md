---
date: 2026-12-28T09:00:00+07:00
title: "Optimasi Performa Tabel (OPTIMIZE TABLE)"
group: "mariaDB"
sorts: 1
terms: "framework"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh OPTIMIZE TABLE pada mariaDB"
---

## General
OPTIMIZE TABLE yaitu adalah perintah mariaDB untuk merawat tabel, fungsi utamanya ada dua:
- Defragmentasi, yaitu merapikan file data dan mengambil kembali ruang yang tidak terpakai.
- Memperbarui fulltext index InnoDB.
### Syntax mariaDB:
```
OPTIMIZE [NO_WRITE_TO_BINLOG | LOCAL] TABLE
    nama_tabel [, nama_tabel] ...
    [WAIT n | NOWAIT]
```
## Attribute
- `NO_WRITE_TO_BINLOG / LOCAL`: Perintah tidak dicatat di binary log
- `WAIT n`:	Menunggu lock paling lama n detik
- `NOWAIT`: Tidak menunggu lock
- `innodb_optimize_fulltext_only`:	Jika bernilai 1, hanya fulltext index yang dirapikan
  
## Example

#### Code Snipet 1: Mengoptimalkan satu tabel setelah data dihapus.
```
CREATE TABLE produk (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100),
    deskripsi TEXT,
    FULLTEXT (deskripsi)
) ENGINE=InnoDB;

INSERT INTO produk (nama, deskripsi) VALUES
    ('Buku', 'Buku tulis'), ('Pensil', 'Pensil kayu'), ('Tas', 'Tas sekolah');
DELETE FROM produk WHERE nama = 'Pensil';

OPTIMIZE TABLE produk;
```
#### Code Snipet 2: Mengoptimalkan beberapa tabel sekaligus
```
CREATE TABLE pelanggan (id INT PRIMARY KEY, nama VARCHAR(100)) ENGINE=InnoDB;

OPTIMIZE TABLE produk, pelanggan;
```
#### Code Snipet 3: `spawn()` tidak mencatat ke binary log
```
OPTIMIZE LOCAL TABLE produk;
```
#### Code Snipet 4: Membatasi waktu tunggu lock menjadi 5 detik
```
OPTIMIZE TABLE produk WAIT 5;
```
#### Code Snipet 5: Memperbarui fulltext index saja lalu mengembalikan pengaturan
```
SET GLOBAL innodb_optimize_fulltext_only = 1;
OPTIMIZE TABLE produk;
SET GLOBAL innodb_optimize_fulltext_only = 0;
```

## Security and Privacy
- Perintah ini membutuhkan hak akses SELECT dan INSERT pada tabel.

## Technical Summary
- Untuk tabel berpartisi, bisa memakai ALTER TABLE ... OPTIMIZE PARTITION.

## Spesifications
- DBMS: MariaDB server

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| mariaDB | Mendukung semua contoh | 
| MySQL | Ada optimize table, tapi tidak mendukung | 
| SQL Server | Tidak ada perintah | 


## Reference
- MariaDB. (n.d.). Table statements. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-statements/table-statements
- MariaDB. (n.d.). OPTIMIZE TABLE. MariaDB Documentation. https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/optimizing-tables/optimize-table




