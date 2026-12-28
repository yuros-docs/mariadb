---
date: 2026-12-28 00:02:00 +0700
title: mariadb-logical-operators
group: mariadb
sorts: 11
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi operator logika di MariaDB
---
 
## General
 
Operator logika dipakai buat menggabungkan atau membalik kondisi. Hasilnya `1`, `0`, atau `NULL`.
 
Di MariaDB, angka `0` dianggap salah dan angka selain `0` dianggap benar. `NULL` artinya nilainya tidak diketahui.
 
Ada `AND` (`&&`), `OR` (`||`), `NOT` (`!`), dan `XOR`. `XOR` bernilai benar kalau jumlah nilai yang benar ganjil, dan hasilnya `NULL` kalau salah satu nilainya `NULL`.
 
## Attribute
 
| Operator | Kegunaan |
|---|---|
| `AND`, `&&` | Semua harus benar |
| `OR`, `\|\|` | Cukup salah satu benar |
| `NOT`, `!` | Membalik hasil |
| `XOR` | Benar kalau jumlah nilai yang benar ganjil |
 
## Example
 
### Code snippet 1
 
`AND`.
 
```sql
SELECT 1 AND 1;    -- 1
SELECT 1 AND 0;    -- 0
SELECT 1 AND NULL; -- NULL
```
 
### Code snippet 2
 
`OR`.
 
```sql
SELECT 1 OR 0;    -- 1
SELECT 0 OR NULL; -- NULL
```
 
### Code snippet 3
 
`NOT`.
 
```sql
SELECT NOT 1;    -- 0
SELECT NOT 0;    -- 1
SELECT NOT NULL; -- NULL
```
 
### Code snippet 4
 
`XOR`.
 
```sql
SELECT 1 XOR 0; -- 1
SELECT 1 XOR 1; -- 0
```
 
### Code snippet 5
 
Dipakai di `WHERE`.
 
```sql
SELECT *
FROM products
WHERE (category_id = 1 OR category_id = 2)
  AND price < 20;
```
 
## Security and Privacy
 
Salah menggabungkan `AND` dan `OR` itu bisa membuat data bocor, jadi pakai tanda kurung. Input dari user jangan disambung langsung ke query. Pakai *prepared statement* supaya aman dari SQL injection.
 
## Technical Summary
 
`||` jadi penggabung teks kalau `sql_mode` `PIPES_AS_CONCAT` aktif.
 
## Specifications
 
Aturannya mengikuti dokumentasi MariaDB Server, bagian SQL Structure, Operators.
 
## Compatibility
 
| Database | Mendukung | Catatan |
|---|---|---|
| MariaDB | Ya | Perilaku sesuai penjelasan di atas |
| MySQL | Sebagian | `&&`, `\|\|`, dan `!` sudah *deprecated* di MySQL |
 
## Reference
 
- MariaDB. (n.d.). *Logical Operators*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/logical-operators
 
