---
date: 2026-12-25T16:22:00+07:00
title: "MariaDB Data Spasial & Geometri (Geometry)"
group: "MariaDB"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh penggunaan tipe data spasial dan geometri (Geometry) pada MariaDB"
---

## General

Tipe data spasial dan geometri (`GEOMETRY`) di MariaDB dipakai untuk menyimpan serta mengolah data lokasi atau bentuk geografis, seperti titik koordinat, garis rute, maupun area poligon. Data ini sangat berguna untuk aplikasi berbasis peta, pelacakan pengiriman, atau pemetaan wilayah.

Di MariaDB, **`GEOMETRY`** merupakan tipe data induk yang dapat menampung berbagai jenis objek spasial sekaligus, sedangkan tipe turunannya (seperti `POINT`, `LINESTRING`, dan `POLYGON`) dipakai jika kolom tersebut hanya boleh menyimpan satu bentuk tertentu.

## Attribute

Berikut tipe data spasial utama dan fungsi yang sering dipakai di MariaDB:

- **`GEOMETRY`** — tipe data umum yang dapat menyimpan semua jenis objek geometri.
- **`POINT`** — menyimpan satu titik koordinat `(X, Y)`, misalnya lokasi gedung atau toko.
- **`LINESTRING`** — menyimpan rangkaian titik yang membentuk garis/rute.
- **`POLYGON`** — menyimpan area tertutup (seperti batas wilayah atau zona parkir).
- **`ST_GeomFromText()` / `ST_AsText()`** — fungsi untuk mengubah format teks WKT (*Well-Known Text*) ke objek geometri dan sebaliknya.

## Example

### code snipet 1

Membuat tabel `lokasi_toko` dengan kolom bertipe `POINT` dan memasukkan satu titik koordinat:

```sql
CREATE TABLE lokasi_toko (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(100),
  koordinat POINT NOT NULL
);

INSERT INTO lokasi_toko (nama, koordinat)
VALUES ('Cabang Depok', ST_GeomFromText('POINT(106.8227 -6.4025)'));
```

### code snipet 2

Menampilkan data koordinat dalam format teks yang mudah dibaca menggunakan `ST_AsText()`:

```sql
SELECT nama, ST_AsText(koordinat) AS posisi
FROM lokasi_toko;
```

### code snipet 3

Menyimpan berbagai jenis bentuk dalam satu kolom bertipe `GEOMETRY` (titik, garis, dan poligon):

```sql
CREATE TABLE peta_wilayah (
  id INT AUTO_INCREMENT PRIMARY KEY,
  label VARCHAR(100),
  bentuk GEOMETRY NOT NULL
);

INSERT INTO peta_wilayah (label, bentuk) VALUES
('Titik Kumpul', ST_GeomFromText('POINT(1 1)')),
('Jalur Utama', ST_GeomFromText('LINESTRING(0 0, 1 1, 2 2)')),
('Area Taman', ST_GeomFromText('POLYGON((0 0, 4 0, 4 4, 0 4, 0 0))'));
```

### code snipet 4

Menghitung jarak antara dua titik koordinat menggunakan `ST_Distance()`:

```sql
SELECT ST_Distance(
  ST_GeomFromText('POINT(0 0)'),
  ST_GeomFromText('POINT(3 4)')
) AS jarak;
```

### code snipet 5

Menambahkan `SPATIAL INDEX` agar pencarian data lokasi menjadi lebih cepat (khusus tabel InnoDB/MyISAM dengan kolom `NOT NULL`):

```sql
CREATE TABLE zona_pengiriman (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama_zona VARCHAR(100),
  area POLYGON NOT NULL,
  SPATIAL INDEX(area)
);
```

## Security and Privacy

- **Validasi Input Koordinat:** Pastikan format WKT yang dimasukkan oleh pengguna divalidasi terlebih dahulu di sisi aplikasi (atau memakai *prepared statement*) agar tidak memicu *SQL Injection* atau *error* geometri tidak valid.
- **Privasi Data Lokasi:** Koordinat presisi milik pengguna merupakan data sensitif; batasi akses ke kolom spasial dan pertimbangkan pembulatan koordinat jika data tersebut ditampilkan ke publik.

## Technical Summary

- MariaDB mengikuti standar **OpenGIS (OGC)** untuk representasi dan fungsi data spasial (awalan `ST_`).
- Kolom spasial yang diberi **`SPATIAL INDEX`** wajib memiliki constraint **`NOT NULL`**.
- Pada `POLYGON`, titik pertama dan titik terakhir harus sama persis agar membentuk area tertutup yang valid.

## Spesifications

- Kategori: SQL Data Types — Spatial / Geometry.
- Sistem Basis Data: MariaDB Server.
- Format teks standar: WKT (*Well-Known Text*).
- Tipe turunan: `POINT`, `LINESTRING`, `POLYGON`, `MULTIPOINT`, `MULTILINESTRING`, `MULTIPOLYGON`, `GEOMETRYCOLLECTION`.

## Compability

| Tipe / Fitur | MariaDB | MySQL | PostgreSQL (PostGIS) | SQLite (SpatiaLite) |
| :--- | :--- | :--- | :--- | :--- |
| Tipe `GEOMETRY` / `POINT` | Ya | Ya | Ya (via PostGIS) | Ya (via SpatiaLite) |
| `ST_GeomFromText()` / `ST_AsText()` | Ya | Ya | Ya | Ya |
| `SPATIAL INDEX` | Ya | Ya | Ya (GiST index) | Ya (R-Tree index) |

## Reference

- MariaDB Documentation. (2026). *Geometry / SQL Structure*. Diambil 25 Desember 2026, dari https://mariadb.com/docs/server/reference/sql-structure
