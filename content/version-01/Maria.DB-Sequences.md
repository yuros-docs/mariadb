---
date: 2026-12-24T09:00:00+07:00
title: "Maria.DB Sequences"
group: "Maria.DB"
sorts: 9
terms: "programing"
owner: Muhamad Zulfi Alfa Rhizzi
description: "Penjelasan umum, contoh penerapan, keamanan, dan kompatibilitas Maria.DB Sequences"
---

## General
Sequence di MariaDB itu penghitung angka otomatis yang bisa dipakai buat ngisi primary key atau nomor urut, mirip AUTO_INCREMENT tapi kontrolnya lebih longgar. Kita bikin pakai CREATE SEQUENCE, ubah aturannya pakai ALTER SEQUENCE, hapus pakai DROP SEQUENCE, lalu ambil angkanya lewat fungsi kayak NEXT VALUE FOR/NEXTVAL(), PREVIOUS VALUE FOR/LASTVAL(), dan SETVAL().

## Attribute
| Komponen | Peran dalam dokumentasi | Keterangan |
|---|-----|------|
| `CREATE SEQUENCE` | Bikin penghitung angka baru | Bisa pakai START WITH, INCREMENT BY, CACHE, CYCLE |
| `ALTER SEQUENCE` | Ubah aturan sequence yang udah ada | Bisa pakai RESTART, dan AS tidak bisa digabung opsi lain |
| `DROP SEQUENCE` | Hapus satu atau lebih sequence | Pakai TEMPORARY dan IF EXISTS biar lebih aman |
| `NEXT VALUE FOR`/`NEXTVAL()` | Ambil angka berikutnya | Mengubah state sequence |
| `PREVIOUS VALUE FOR`/`LASTVAL()` | Cek angka terakhir di koneksi ini | Khusus sesi/koneksi aktif, awalnya NULL |
| `SETVAL()` | Geser posisi angka berikutnya | Tidak bisa nurunin nilai di luar arah kenaikan |

## Example
### Code snippet 1
```
CREATE SEQUENCE seq_order
  START WITH 1000
  INCREMENT BY 1
  CACHE 50;

CREATE TABLE orders (
  id INT PRIMARY KEY DEFAULT NEXT VALUE FOR seq_order,
  item VARCHAR(50)
);

INSERT INTO orders (item) VALUES ('Buku Katalog'), ('Map Arsip');
SELECT * FROM orders;
```
Di contoh 1 ini seq_order dibuat sebagai penghitung mandiri yang mulai dari 1000, naik 1, dan nyiapin stok 50 angka di memori (CACHE 50). Terus di tabel orders, kolom id dipasangi DEFAULT NEXT VALUE FOR seq_order, jadi pas kita INSERT cuma nama barangnya aja, MariaDB otomatis ngisi id dengan 1000 dan 1001 tanpa perlu ngurusin nomornya sendiri.
### Code snippet 2
```
CREATE SEQUENCE seq_tiket START WITH 10 INCREMENT BY 5;

SELECT NEXTVAL(seq_tiket) AS nomor_baru;
SELECT PREVIOUS VALUE FOR seq_tiket AS nomor_terakhir_sesi_ini;
```
Contoh 2 ini seq_tiket mulai dari 10 dan tiap dipanggil loncat 5. Baris NEXTVAL(seq_tiket) menarik angka baru pertama (10), lalu PREVIOUS VALUE FOR seq_tiket ngecek ulang kayak tadi dikoneksi ini udh dapet berapa, jawabannya balik 10, dan sifatnya khusus di koneksi aktif kita aja.
### Code snippet 3
```
CREATE SEQUENCE seq_invoice START WITH 1 INCREMENT BY 1;

-- Anggap 500 sudah terpakai (TRUE), jadi NEXTVAL berikutnya keluar 501
SELECT SETVAL(seq_invoice, 500, TRUE);
SELECT NEXTVAL(seq_invoice);

-- Kalau pakai FALSE, angka 500 itu sendiri yang akan keluar di NEXTVAL berikutnya
SELECT SETVAL(seq_invoice, 500, FALSE);
SELECT NEXTVAL(seq_invoice);
```
Contoh 3 ini nunjukin bedanya argumen ketiga SETVAL. Saat SETVAL(seq_invoice, 500, TRUE) dipanggil, 500 dianggap udah kepakai jadi NEXTVAL berikutnya keluar 501. Kebalikannya, kalau pakai FALSE, 500 dianggap belum kepakai jadi NEXTVAL berikutnya langsung ngeluarin 500 itu sendiri.
### Code snippet 4
```
CREATE SEQUENCE seq_harian
  START WITH 1
  MINVALUE 1
  MAXVALUE 999
  INCREMENT BY 1
  NOCYCLE;

-- Ubah jadi CYCLE dan naikkan batas atas
ALTER SEQUENCE seq_harian
  MAXVALUE 1200
  CYCLE;

-- Geser posisi sambil menandai putaran (round = 1)
SELECT SETVAL(seq_harian, 1199, 1, 1);
SELECT NEXTVAL(seq_harian);
```
Contoh 4 ini awalnya seq_harian dibikin mentok di 999 dan berhenti (NOCYCLE). Lewat ALTER SEQUENCE, batas atasnya dinaikkin jadi 1200 dan mode muter ulangnya dinyalain (CYCLE). Terus SETVAL(seq_harian, 1199, 1, 1) geser posisi ke 1199 dimana ini nandain kalau udah kepakai di putaran ke 1 (round = 1), jadi NEXTVAL akhirnya keluar 1200 atau muter sesuai batas siklusnya.
### Code snippet 5
```
DROP TEMPORARY SEQUENCE IF EXISTS seq_uji;
DROP SEQUENCE IF EXISTS seq_uji, seq_cadangan;
```
Conntoh terakhir ini baris pertama nyoba hapus sequence sedangkan (TEMPORARY) kalau mmang ada aja, jadi sequence permanen aman tidak kesentuh. Baris kedua ngehapus sequence biasa yaitu seq_uji dan seq_cadangan sekaligus dan IF EXISTS bikin MariaDB tidak error kalau salah satunya ternyata udah hilang.

## Security and Privacy
- Atur hak akses pengguna (CREATE, ALTER, DROP, INSERT, SELECT) dengan tepat karena sequence ikut mengubah state data.
- Hati-hati pakai sequence yang berurutan kalau angkanya kelihatan publik (misalnya nomor nota/ID), karena orang luar bisa nebak jumlah data.
- Jangan pakai sequence di statement-based replication yang tidak cocok, jadi kalau ada error akses atau cache habis, cek izin dan batas nilainya dulu.  

## Technical Summary
Sequence nyimpan angka urut di tabel satu baris dan nyiapin stoknya di memori biar cepat, sementara catatan angka terakhir cuma diingat di koneksi yang lagi aktif.

## Spesifications
- Perintah utama: CREATE SEQUENCE, ALTER SEQUENCE, dan DROP SEQUENCE.
- Tersedia mulai MariaDB 10.3.
- Opsi pengaturan: START WITH, INCREMENT BY, MINVALUE, MAXVALUE, CACHE, dan CYCLE.
- Nilai diambil lewat NEXTVAL(), LASTVAL(), dan diatur lewat SETVAL().

## Compability
| Sistem/Database | Status | Catatan singkat |
|--- |--- |--- |
| MariaDB Server | Tersedia | Mendukung sintaks ANSI SQL, NEXTVAL(), dan mode Oracle |
| Replikasi/Galera | Terbatas | Perlu hati-hati dengan cache, INCREMENT=0, dan format binary log |
| Alat backup lama (mariadb-dump) | Terbatas | Bisa dibantu pakai tabel sequence, tapi aplikasi baru tetap pakai ALTER SEQUENCE |

## Reference
- ref 1: MariaDB. (n.d.). Sequences. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/sequences
