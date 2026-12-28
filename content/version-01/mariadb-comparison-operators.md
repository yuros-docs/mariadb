---
date: 2026-12-27 23:33:00 +0700
title: mariadb-comparison-operators
group: mariadb
sorts: 11
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi operator perbandingan di MariaDB
---
 
## General
 
Operator perbandingan dipakai buat membandingkan nilai, biasanya di `WHERE` atau saat menggabungkan tabel. Hasilnya `1` (benar), `0` (salah), atau `NULL`.
 
Misalnya `price > 10` cuma menampilkan barang yang harganya di atas 10. Baris yang hasil perbandingannya `0` atau `NULL` tidak ikut tampil.
 
Operatornya mencakup `=`, `!=`, `<`, `>`, `<=`, `>=`, `<=>`, `BETWEEN`, `IN`, dan `IS`. Ada juga fungsi seperti `COALESCE`, `GREATEST`, dan `LEAST`.
 
## Attribute
 
| Operator | Kegunaan |
|---|---|
| `=`, `!=`, `<>` | Sama atau tidak sama |
| `<`, `>`, `<=`, `>=` | Lebih kecil atau lebih besar |
| `<=>` | Sama dengan yang aman untuk `NULL` |
| `BETWEEN`, `NOT BETWEEN` | Cek rentang |
| `IN`, `NOT IN` | Cek daftar nilai |
| `IS`, `IS NOT`, `IS NULL`, `IS NOT NULL` | Cek nilai tertentu atau `NULL` |
 
Di bagian ini juga ada fungsi `COALESCE`, `GREATEST`, `LEAST`, `INTERVAL`, dan `ISNULL`.
 
## Example
 
### Code snippet 1
 
Sama dan tidak sama.
 
```sql
SELECT 5 = 5;  -- 1
SELECT 5 != 3; -- 1
```
 
### Code snippet 2
 
Lebih besar dan lebih kecil.
 
```sql
SELECT 5 > 3;  -- 1
SELECT 5 <= 3; -- 0
```
 
### Code snippet 3
 
Membandingkan `NULL`.
 
```sql
SELECT NULL = NULL;   -- NULL
SELECT NULL <=> NULL; -- 1
SELECT NULL IS NULL;  -- 1
```
 
### Code snippet 4
 
Rentang dan daftar.
 
```sql
SELECT 5 BETWEEN 1 AND 10; -- 1
SELECT 'b' IN ('a', 'b');  -- 1
```
 
### Code snippet 5
 
Dipakai di `WHERE`.
 
```sql
SELECT product_name
FROM products
WHERE price >= 10 AND price <= 20;
```
 
## Security and Privacy
 
Input dari user jangan disambung langsung ke query. Pakai *prepared statement* supaya aman dari SQL injection.
 
## Technical Summary
 
`= NULL` tidak akan pernah benar, jadi pakai `IS NULL`. Perbandingan teks mengikuti *collation*.
 
## Specifications
 
Aturannya mengikuti dokumentasi MariaDB Server, bagian SQL Structure, Operators.
 
## Compatibility
 
| Database | Mendukung | Catatan |
|---|---|---|
| MariaDB | Ya | Perilaku sesuai penjelasan di atas |
| MySQL | Ya | Operator dasarnya sama |
 
## Reference
 
- MariaDB. (n.d.). *Comparison Operators*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/comparison-operators
 
