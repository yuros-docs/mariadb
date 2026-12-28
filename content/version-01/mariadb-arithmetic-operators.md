---
date: 2026-12-27 22:23:00 +0700
title: mariadb-arithmetic-operators
group: mariadb
sorts: 11
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi operator aritmetika di MariaDB
---
 
## General
 
jadi Operator aritmetika dipakai buat hitung-hitungan di query, seperti tambah, kurang, kali, bagi, dan sisa bagi.

dan Hitungan bisa dilakukan pada angka langsung maupun pada kolom, misalnya price * quantity untuk mendapat total harga.

Ada + untuk tambah, - untuk kurang atau tanda negatif, * untuk kali, / untuk bagi, dan % untuk sisa bagi. Pembagian dengan nol menghasilkan NULL.
 
## Attribute
 
| Operator | Kegunaan |
|---|---|
| `+` | Penjumlahan |
| `-` | Pengurangan atau tanda negatif |
| `*` | Perkalian |
| `/` | Pembagian |
| `%`, `MOD` | Sisa bagi |
 
## Example
 
### Code snippet 1
 
Penjumlahan.
 
```sql
SELECT 10 + 3; -- 13
```
 
### Code snippet 2
 
Pengurangan dan tanda negatif.
 
```sql
SELECT 10 - 3; -- 7
SELECT -(5);   -- -5
```
 
### Code snippet 3
 
Perkalian.
 
```sql
SELECT 10 * 3; -- 30
```
 
### Code snippet 4
 
Pembagian. Kalau dibagi nol hasilnya `NULL`.
 
```sql
SELECT 10 / 4; -- 2.5000
SELECT 10 / 0; -- NULL
```
 
### Code snippet 5
 
Sisa bagi.
 
```sql
SELECT 10 % 3;    -- 1
SELECT MOD(10, 3); -- 1
```
 
## Security and Privacy
 
Input dari user jangan disambung langsung ke query. Pakai *prepared statement* supaya aman dari SQL injection.
 
## Technical Summary
 
jadi Hitungan bilangan bulat untuk `+`, `-`, dan `*` memakai presisi `BIGINT`. Jumlah angka desimal hasil pembagian diatur oleh `div_precision_increment`.
 
## Specifications
 
Aturannya mengikuti dokumentasi MariaDB Server, bagian SQL Structure, Operators.
 
## Compatibility
 
| Database | Mendukung | Catatan |
|---|---|---|
| MariaDB | Ya | Perilaku sesuai penjelasan di atas |
| MySQL | Ya | Operator dasarnya sama |
 
## Reference
 
- MariaDB. (n.d.). *Arithmetic Operators*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/arithmetic-operators
 
