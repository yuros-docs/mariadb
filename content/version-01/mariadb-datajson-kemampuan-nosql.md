---
date: 2026-12-24T09:00:00+07:00
title: "MariaDB Data JSON dan Kemampuan NoSQL"
group: MariaDB
sorts: 4
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "Menyimpan data fleksibel dengan JSON dan fitur NoSQL di MariaDB"
---

## General
MariaDB bisa menyimpan data yang strukturnya tidak tetap (schemaless), misalnya dengan JSON atau Dynamic Columns. Dengan begitu, setiap baris bisa memiliki atribut yang berbeda.

## Attribute
- `JSON`: tipe data untuk dokumen JSON (di MariaDB merupakan alias LONGTEXT)
- `JSON_VALUE()`: mengambil satu nilai
- `JSON_EXTRACT()`: mengambil bagian dokumen, termasuk objek atau array
- `JSON_SET()`: menambah atau mengubah nilai
Dynamic Columns: `COLUMN_CREATE()` dan `COLUMN_GET()`
`HANDLER`: membaca baris secara langsung dari storage engine
HandlerSocket: plugin untuk akses key-value ke tabel
CONNECT: storage engine untuk mengakses data eksternal

## Example

### Membuat tabel dan mengisi data JSON
Kolom data menyimpan satu dokumen JSON per baris.
```
CREATE TABLE produk (
  id INT PRIMARY KEY,
  data JSON
);

INSERT INTO produk VALUES
  (1, '{"nama":"Laptop","stok":3,"tag":["kampus","elektronik"]}');
  ```

### Mengambil nilai
`$` berarti akar dokumen. `JSON_VALUE` untuk nilai tunggal, `JSON_EXTRACT` untuk array `tag`.
```
SELECT JSON_VALUE(data, '$.nama') AS nama,
       JSON_EXTRACT(data, '$.tag') AS tag
FROM produk;
```

### Mengubah data JSON
Nilai stok berubah menjadi 5.
```
UPDATE produk
SET data = JSON_SET(data, '$.stok', 5)
WHERE id = 1;
```

### Dynamic Columns
Atribut disimpan di dalam satu kolom `BLOB`.
```
CREATE TABLE barang (id INT PRIMARY KEY, detail BLOB);

INSERT INTO barang VALUES (1, COLUMN_CREATE('warna', 'hitam'));

SELECT COLUMN_GET(detail, 'warna' AS CHAR) AS warna FROM barang;
```

### HANDLER
Membaca baris dengan id 1 lewat primary key.
```
HANDLER produk OPEN;
HANDLER produk READ `PRIMARY` = (1);
HANDLER produk CLOSE;
```

## Security and Privacy

- Gunakan parameterized query, termasuk saat menyimpan JSON dari input pengguna.
- Data pribadi di dalam JSON tetap harus dibatasi aksesnya. Hak akses kolom berlaku untuk seluruh dokumen, bukan per atribut JSON.
- Aktifkan HandlerSocket hanya jika perlu, dan batasi akses jaringannya.

## Technical Summary
Fungsi JSON membaca dan mengubah teks JSON memakai path. Dynamic Columns menyimpan sekumpulan atribut dalam bentuk blob. HANDLER melewati optimizer SQL untuk operasi baris tingkat rendah.

## Spesifications

Path JSON diawali `$`. Fitur yang tersedia bergantung pada versi MariaDB Server.

## Compability

| Teknologi | Keterangan |
|-----------|------------|
| MySQL | memiliki tipe JSON biner sedangkan MariaDB menyimpannya sebagai teks |
| `CONNECT` | Bisa membaca file JSON, XML, dan INI |
| HandlerSocket | Memberi akses langsung ke tabel InnoDB |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1: MariaDB. (n.d.-b). NoSQL. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/nosql
- ref 2: MariaDB. (n.d.-c). SQL structure. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure
