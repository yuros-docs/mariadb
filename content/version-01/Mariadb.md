---
date: 2026-12-24T09:00:00+07:00
title: "MariaDB: Memasukkan Data (INSERT & REPLACE)"
group: "MariaDB"
sorts: 10
terms: "programing"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi dan 5 contoh penggunaan perintah INSERT dan REPLACE di MariaDB untuk memasukkan serta mengganti data pada tabel berdasarkan dokumentasi resmi MariaDB."
---

## General

**Artinya:** Di MariaDB, `INSERT` dan `REPLACE` adalah perintah DML (*Data Manipulation Language*) yang digunakan untuk menambahkan baris data baru ke dalam tabel.

**Untuk apa:** Digunakan saat kamu perlu menyimpan record baru ke basis data, memasukkan banyak baris sekaligus, menyalin data dari tabel lain, atau memperbarui/mengganti baris yang sudah ada ketika terjadi konflik pada `PRIMARY KEY` atau `UNIQUE` index.

**Fungsinya:**
- **INSERT**: Menyisipkan satu atau lebih baris baru ke dalam tabel. Jika terjadi duplikasi kunci unik, perintah ini akan menghasilkan error kecuali menggunakan opsi seperti `INSERT IGNORE` atau `ON DUPLICATE KEY UPDATE`.
- **REPLACE**: Bekerja seperti `INSERT`, namun jika nilai `PRIMARY KEY` atau `UNIQUE` index yang dimasukkan sudah ada di tabel, MariaDB akan **menghapus baris lama terlebih dahulu** lalu menyisipkan baris baru tersebut.

## Attribute

- **Perintah utama**: `INSERT INTO`, `REPLACE INTO`
- **Opsi penting pada `INSERT`**: `LOW_PRIORITY`, `DELAYED`, `HIGH_PRIORITY`, `IGNORE`, `ON DUPLICATE KEY UPDATE`, `RETURNING`
- **Opsi penting pada `REPLACE`**: `LOW_PRIORITY`, `DELAYED`, `RETURNING`
- **Bentuk input data**: `VALUES (...)`, `SET column = value`, atau `SELECT ...`
- **Mekanisme konflik kunci**:
  - `INSERT` → error duplikat (default) atau update kolom tertentu (`ON DUPLICATE KEY UPDATE`)
  - `REPLACE` → hapus baris lama (`DELETE`), lalu masukkan baris baru (`INSERT`)

## Example

### code snipet 1

```sql
INSERT INTO users (id, username, email)
VALUES (1, 'raka', 'raka@example.com');
```

### code snipet 2

```sql
INSERT INTO users (username, email)
VALUES
    ('sari', 'sari@example.com'),
    ('budi', 'budi@example.com'),
    ('nina', 'nina@example.com');
```

### code snipet 3

```sql
INSERT INTO products (sku, name, stock)
VALUES ('SKU-001', 'Buku Algoritma', 25)
ON DUPLICATE KEY UPDATE
    stock = stock + VALUES(stock);
```

### code snipet 4

```sql
INSERT INTO archive_orders (order_id, customer_name, total_amount)
SELECT order_id, customer_name, total_amount
FROM orders
WHERE order_date < '2026-01-01';
```

### code snipet 5

```sql
REPLACE INTO users (id, username, email)
VALUES (1, 'raka_updated', 'raka.new@example.com');
```

## Security and Privacy

- **SQL Injection**: Selalu gunakan *prepared statement* / *parameterized query* saat nilai pada `VALUES` atau `SET` berasal dari input pengguna.
- **Risiko kehilangan data pada `REPLACE`**: Karena `REPLACE` menghapus baris lama sebelum menyisipkan yang baru, kolom yang tidak disebutkan akan direset ke nilai default (dan dapat memicu trigger `DELETE` + `INSERT` serta `ON DELETE CASCADE` pada foreign key).
- **Prinsip *least privilege***: Berikan hak akses `INSERT` hanya pada tabel yang dibutuhkan; batasi hak `DELETE` karena `REPLACE` membutuhkan hak `INSERT` sekaligus `DELETE`.

## Technical Summary

- `INSERT` merupakan operasi atomik per pernyataan untuk menambahkan tuple baru ke storage engine (seperti InnoDB). Multi-row `INSERT` mengurangi overhead jaringan dan *round-trip* dibanding banyak `INSERT` tunggal.
- `REPLACE` adalah ekstensi MariaDB terhadap standar SQL. Ketika terjadi tabrakan kunci unik, engine mengeksekusi penghapusan baris lama dan penyisipan baris baru (termasuk berpotensi mengubah nilai `AUTO_INCREMENT` jika tidak ditentukan secara eksplisit).
- Pada `INSERT ... ON DUPLICATE KEY UPDATE`, baris lama tidak dihapus sehingga lebih aman untuk relasi foreign key dan mempertahankan kolom yang tidak diubah.


## Spesifications

- **DBMS**: MariaDB Server
- **Kategori Pernyataan**: Data Manipulation Language (DML) / Table Statements
- **Hak Akses Minimum**:
  - `INSERT` membutuhkan privilege `INSERT` (dan `UPDATE` jika memakai `ON DUPLICATE KEY UPDATE`)
  - `REPLACE` membutuhkan privilege `INSERT` dan `DELETE`
- **Nilai Kembali**: Jumlah baris terdampak (*affected rows*); pada `REPLACE`, baris yang diganti dihitung sebagai 2 baris (1 dihapus + 1 disisipkan).

## Compability

| Teknologi / DBMS | Dukungan `INSERT` | Dukungan `REPLACE` | Catatan |
| :--- | :--- | :--- | :--- |
| MariaDB | Didukung penuh | Didukung penuh | Mendukung `SET`, `ON DUPLICATE KEY UPDATE`, dan `RETURNING` |
| MySQL | Didukung penuh | Didukung penuh | Perilaku dasar serupa (tidak memiliki `RETURNING` pada `INSERT`/`REPLACE`) |
| PostgreSQL | Didukung penuh | Tidak langsung | Gunakan `INSERT ... ON CONFLICT DO UPDATE` |
| SQLite | Didukung penuh | Didukung penuh | Mendukung `REPLACE INTO` / `INSERT OR REPLACE` |
| SQL Server | Didukung penuh | Tidak langsung | Gunakan pernyataan `MERGE` untuk perilaku upsert |
```[cite: 4]

## Reference

- MariaDB Foundation. (n.d.). *INSERT*. MariaDB Knowledge Base. https://mariadb.com/docs/server/reference/sql-statements/table-statements
- MariaDB Foundation. (n.d.). *REPLACE*. MariaDB Knowledge Base. https://mariadb.com/docs/server/reference/sql-statements/table-statements
