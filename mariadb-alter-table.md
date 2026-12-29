---
date: 2026-12-28T20:38:00+07:00
title: "ALTER TABLE"
group: "MariaDB"
sorts: 1
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Changing the structure of an existing table with the ALTER TABLE statement in MariaDB"
---

## General

`ALTER TABLE` digunakan untuk mengubah struktur tabel yang sudah ada, misalnya menambah atau menghapus kolom, membuat atau menghapus indeks, mengubah tipe kolom, mengganti nama kolom atau tabel, serta mengubah komentar dan storage engine tabel.

Jika koneksi lain sedang menggunakan tabel, metadata lock aktif dan statement ini menunggu sampai lock dilepaskan, termasuk pada tabel non-transaksional. Online DDL didukung melalui klausa `ALGORITHM` dan `LOCK`. `ALTER TABLE` bersifat atomik pada sebagian besar storage engine, dan jika koneksi di-kill saat proses berjalan, perubahan akan di-rollback secara terkontrol.

Saat menambahkan indeks `UNIQUE` pada kolom yang memiliki nilai duplikat, muncul error dan statement dihentikan. Opsi `IGNORE` memaksa pembuatan indeks dengan membuang duplikat, tetapi tidak memberi kendali atas baris mana yang dipertahankan.

## Attribute

**Spesifikasi perubahan**
| Klausa | Fungsi |
| --- | --- |
| `ADD COLUMN` | Menambahkan kolom; `FIRST` atau `AFTER` mengatur posisinya |
| `DROP COLUMN` | Menghapus kolom |
| `MODIFY COLUMN` | Mengubah tipe kolom; semua atribut kolom baru harus ditentukan |
| `CHANGE COLUMN` | Seperti `MODIFY COLUMN`, sekaligus dapat mengganti nama kolom |
| `ALTER COLUMN` | Mengubah opsi kolom |
| `RENAME COLUMN` / `RENAME INDEX` | Mengganti nama kolom atau indeks |
| `RENAME TO` | Mengganti nama tabel |
| `ADD` / `DROP PRIMARY KEY` | Menambah atau menghapus primary key |
| `ADD` / `DROP FOREIGN KEY` | Menambah atau menghapus foreign key |
| `ADD` / `DROP INDEX` | Menambah atau menghapus plain index |
| `ADD` / `DROP UNIQUE`, `FULLTEXT`, `SPATIAL INDEX` | Menambah atau menghapus indeks sesuai jenisnya |
| `ADD` / `DROP CONSTRAINT` | Menambah atau menghapus constraint |
| `ENABLE` / `DISABLE KEYS` | Mengaktifkan atau menonaktifkan key non-unik |
| `ADD` / `DROP SYSTEM VERSIONING` | Menambah atau menghapus system versioning |
| `FORCE` | Membangun ulang (rebuild) tabel |
| `DISCARD` / `IMPORT TABLESPACE` | Membuang atau mengimpor tablespace InnoDB |

**IF EXISTS dan IF NOT EXISTS**

Klausa ini membuat query tidak melaporkan error saat kondisinya terpicu. Yang muncul adalah warning, lalu `ALTER` lanjut ke klausa berikutnya.

```sql
CREATE TABLE t (i INT);
ALTER TABLE IF EXISTS t RENAME COLUMN IF EXISTS i TO k;
```

**Perilaku foreign key**

| Opsi `ON DELETE` / `ON UPDATE` | Perilaku |
| --- | --- |
| `RESTRICT` (default) | Operasi tidak dilakukan; error 1451 (SQLSTATE `23000`) |
| `NO ACTION` | Sinonim `RESTRICT` |
| `CASCADE` | Operasi dilakukan di kedua tabel |
| `SET NULL` | Field foreign key di tabel child diatur ke `NULL` |
| `SET DEFAULT` | Hanya diimplementasikan pada storage engine lama PBXT |

**ALGORITHM**

| Nilai | Perilaku |
| --- | --- |
| `DEFAULT` | Perilaku default, sama seperti tanpa klausa `ALGORITHM` |
| `COPY` | Membuat tabel sementara, menyalin data, lalu mengganti tabel asli |
| `INPLACE` | Menghindari penyalinan dan rebuild penuh jika memungkinkan |
| `NOCOPY` | Tidak membangun ulang clustered index; error jika tidak didukung |
| `INSTANT` | Tidak memodifikasi file data; error jika tidak didukung |

**LOCK**

| Nilai | Perilaku |
| --- | --- |
| `DEFAULT` | Lock paling tidak restriktif yang didukung |
| `NONE` | Tanpa lock; semua DML konkuren diizinkan |
| `SHARED` | Read lock; hanya DML konkuren read-only |
| `EXCLUSIVE` | Write lock; DML konkuren tidak diizinkan |

## Example

### code snipet 1

**Menambah kolom.**

```sql
ALTER TABLE siswa ADD COLUMN alamat VARCHAR(100);
```

### code snipet 2

**Mengubah tipe kolom.** Ukuran nama diperbesar dari 50 menjadi 100 karakter.

```sql
ALTER TABLE siswa MODIFY COLUMN nama VARCHAR(100);
```

### code snipet 3

**Mengubah nama kolom.** Kolom `umur` menjadi `usia`.

```sql
ALTER TABLE siswa CHANGE COLUMN umur usia INT;
```

### code snipet 4

**Menghapus kolom.**

```sql
ALTER TABLE siswa DROP COLUMN alamat;
```

### code snipet 5

**Menambah primary key.**

```sql
ALTER TABLE siswa ADD PRIMARY KEY (id);
```

## Security and Privacy

Menjalankan `ALTER TABLE` umumnya memerlukan setidaknya hak akses `ALTER` untuk tabel atau database. Jika sekaligus mengganti nama tabel, diperlukan juga hak akses `DROP`, `CREATE`, dan `INSERT`.

## Technical Summary

`ALTER TABLE` mengubah struktur tabel dengan dukungan online DDL (`ALGORITHM` dan `LOCK`). Kecepatan pembuatan indeks dapat ditingkatkan dengan memperbesar buffer: `aria_sort_buffer_size`, `myisam_sort_buffer_size`, atau `innodb_sort_buffer_size`.

## Spesifications

---

## Compability

- Klausa `MATCH` pada foreign key: Diterima untuk kompatibilitas dengan DBMS lain, tetapi tidak berarti apa pun di MariaDB
- `RESTRICT` dan `CASCADE` pada `DROP COLUMN`: Diizinkan untuk mempermudah porting, tetapi tidak melakukan apa pun
- Replikasi lebih cepat: Mulai MariaDB 10.8
- `ALGORITHM=COPY` dengan `LOCK=NONE`: Sebagian besar operasi, mulai MariaDB 11.2
- `CONVERT PARTITION` dan `EXCHANGE PARTITION`: Mulai MariaDB 11.4
- Variabel `alter_algorithm`: Dihapus di MariaDB 11.5
- Atomic `ALTER TABLE`: Sebagian besar engine, termasuk InnoDB, MyRocks, MyISAM, dan Aria
- `IMPORT TABLESPACE`: Hanya tabel InnoDB

## Reference
Alter table | server | MariaDB documentation. (2026). Mariadb.Com. https://mariadb.com/docs/server/reference/sql-statements/data-definition/alter/alter-table
