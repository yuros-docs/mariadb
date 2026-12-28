---
date: 2026-12-27 19:22:00 +0700
title: mariadb-operator-precedence
group: mariadb
sorts: 11
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi urutan pengerjaan operator di MariaDB
---
 
## General
 
*Operator precedence* itu urutan operator mana yang dikerjakan duluan dalam satu ekspresi. Fungsi selalu lebih dulu daripada operator.
 
Mirip aturan matematika, perkalian dikerjakan sebelum penjumlahan. Kalau urutannya tidak diperhatikan, hasil query bisa beda dari yang dimaksud.
 
Urutan teratas diisi `INTERVAL`, lalu `COLLATE`, operator unary, perkalian dan pembagian, penjumlahan dan pengurangan, perbandingan, baru `NOT`, `AND`, `XOR`, `OR`, dan terakhir *assignment*. Tanda kurung bisa dipakai buat mengubah urutan itu.
 
## Attribute
 
Urutan dari yang paling tinggi ke paling rendah (satu baris berarti setingkat).
 
| Urutan | Operator |
|---|---|
| 1 | `INTERVAL` |
| 2 | `COLLATE` |
| 3 | `BINARY`, `!`, `-` (unary), `~` |
| 4 | `\|\|` (gabung teks) |
| 5 | `^` |
| 6 | `*`, `/`, `DIV`, `%`, `MOD` |
| 7 | `-`, `+` |
| 8 | `<<`, `>>` |
| 9 | `&` |
| 10 | `\|` |
| 11 | `LIKE`, `REGEXP`, `IN` |
| 12 | `BETWEEN` |
| 13 | `=`, `<=>`, `>=`, `>`, `<=`, `<`, `<>`, `!=`, `IS` |
| 14 | `NOT` |
| 15 | `&&`, `AND` |
| 16 | `XOR` |
| 17 | `\|\|` (OR), `OR` |
| 18 | `=` (assignment), `:=` |
 
## Example
 
### Code snippet 1
 
Perkalian dikerjakan sebelum penjumlahan.
 
```sql
SELECT 1 + 2 * 3; -- 7
```
 
### Code snippet 2
 
Tanda kurung mengubah urutan.
 
```sql
SELECT (1 + 2) * 3; -- 9
```
 
### Code snippet 3
 
`AND` dikerjakan sebelum `OR`.
 
```sql
SELECT 1 OR 0 AND 0;   -- 1
SELECT (1 OR 0) AND 0; -- 0
```
 
### Code snippet 4
 
Perbandingan dikerjakan sebelum `AND`.
 
```sql
SELECT 10 > 5 AND 3 < 1; -- 0
```
 
### Code snippet 5
 
*Short-circuit*: fungsi di kanan tidak dijalankan. `log_error()` di sini cuma contoh nama fungsi.
 
```sql
SELECT FALSE AND log_error();
SELECT TRUE OR log_error();
```
 
## Security and Privacy
 
Salah urutan di `WHERE` bisa membuat data yang tidak seharusnya ikut tampil, jadi pakai tanda kurung. Input dari user jangan disambung langsung ke query. Pakai *prepared statement* supaya aman dari SQL injection.
 
## Technical Summary
 
Posisi `||` tergantung `sql_mode` `PIPES_AS_CONCAT`. Kalau `HIGH_NOT_PRECEDENCE` aktif, `NOT` setingkat dengan `!`. *Short-circuit* tidak berlaku untuk `NULL AND x()`.
 
Operator yang setingkat umumnya dikerjakan dari kiri ke kanan. Kalau ragu, pakai tanda kurung supaya jelas.
 
## Specifications
 
Aturannya mengikuti dokumentasi MariaDB Server, bagian SQL Structure, Operators.
 
## Compatibility
 
| Database | Mendukung | Catatan |
|---|---|---|
| MariaDB | Ya | Perilaku sesuai penjelasan di atas |
| MySQL | Sebagian | Urutannya mirip, tapi cek dokumentasi MySQL |
 
## Reference
 
- MariaDB. (n.d.). *Operator Precedence*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/operator-precedence
 
