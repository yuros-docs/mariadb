---
date: 2026-12-27 22:56:00 +0700
title: mariadb-assignment-operators
group: mariadb
sorts: 11
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi operator assignment di MariaDB
---
 
## General
 
jadi Operator *assignment* dipakai buat memberi nilai ke variabel atau kolom.
 
Variabel user diawali tanda `@` dan berguna buat menyimpan nilai sementara yang dipakai lagi di query berikutnya.
 
Ada dua operatornya, `:=` dan `=`. `:=` selalu berarti memberi nilai, sedangkan `=` baru memberi nilai kalau dipakai di `SET` atau klausa `SET` pada `UPDATE` dan `INSERT`.
 
## Attribute
 
| Operator | Kegunaan |
|---|---|
| `:=` | Memberi nilai ke variabel, bisa di konteks apa saja untuk variabel user |
| `=` | Memberi nilai di `SET` dan klausa `SET` pada `UPDATE` atau `INSERT`; di tempat lain jadi perbandingan |
 
## Example
 
### Code snippet 1
 
Mengisi variabel dengan `SET`.
 
```sql
SET @harga = 5000;
SELECT @harga; -- 5000
```
 
### Code snippet 2
 
Mengisi variabel di dalam `SELECT`.
 
```sql
SELECT @jumlah := 3; -- 3
```
 
### Code snippet 3
 
Di `SELECT`, tanda `=` artinya membandingkan.
 
```sql
SET @x = 1;
SELECT @x = 2; -- 0
```
 
### Code snippet 4
 
Mengubah isi kolom.
 
```sql
UPDATE products
SET price = 20
WHERE product_id = 1;
```
 
### Code snippet 5
 
Mengisi data baru.
 
```sql
INSERT INTO products
SET product_name = 'Buku', price = 15;
```
 
## Security and Privacy
 
`UPDATE` tanpa `WHERE` mengubah semua baris, jadi cek dulu sebelum dijalankan. Input dari user jangan disambung langsung ke query. Pakai *prepared statement* supaya aman dari SQL injection.
 
## Technical Summary
 
jadi harus perhatikan `:=` beda dengan `=` karena selalu berarti memberi nilai.
 
## Specifications
 
Aturannya mengikuti dokumentasi MariaDB Server, bagian SQL Structure, Operators.
 
## Compatibility
 
| Database | Mendukung | Catatan |
|---|---|---|
| MariaDB | Ya | Perilaku sesuai penjelasan di atas |
| MySQL | Ya | Di MySQL, memberi nilai variabel di dalam ekspresi sudah *deprecated* |
 
## Reference
 
- MariaDB. (n.d.). *Assignment Operators*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/assignment-operators
 
