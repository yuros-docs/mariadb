---
date: 2026-12-29T09:00:00+07:00
title: MariaDB, Joins, Subqueries, Set
group: MariaDB
sorts: 15
terms: Database
owner: Muhammad Taqy Asyam 
description: Dokumentasi MariaDB bagian Joins, Subqueries, Set. Berisi fitur-fitur/properti yang dimilikinya beserta penjelasan dan juga contoh.
---

## General
- Multiple Join : Join merupakan hal mendasar dalam SQL, karena memungkinkan kita untuk menggabungkan baris dari dua atau lebih tabel berdasarkan kolom yang terkait. Terdapat beberapa jenis join, termasuk INNER JOIN, CROSS JOIN, LEFT JOIN, dan RIGHT JOIN. MariaDB tidak mendukung FULL OUTER JOIN.

- Subquery : Subkueri, juga dikenal sebagai kueri bersarang atau kueri dalam, adalah kueri yang disematkan di dalam kueri SQL lain. Hasil subkueri dapat digunakan dalam kueri luar. Subkueri dapat digunakan dalam pernyataan SELECT, INSERT, UPDATE, DELETE, dan juga bersamaan dengan klausa WHERE dan HAVING.

- Set : SQL juga menyediakan beberapa operasi himpunan untuk menggabungkan baris dari dua tabel atau lebih, termasuk UNION, UNION ALL, INTERSECT, dan EXCEPT. Operasi-operasi ini sangat penting ketika berurusan dengan basis data besar di mana data tersebar di beberapa tabel dan kita perlu melakukan operasi berbasis himpunan.

## Attribute
UNION : Atribut yang menggabungkan baris dari dua kueri atau lebih dan menghapus duplikat.
UNION ALL : Atribut yang lebih besar jangkauan nya dibanding Union,karena menggabungkan semua baris termasuk duplikat.
EXCEPT : Atribut yang mengambil baris dari kueri pertama yang tidak ada di kueri kedua.
SELECT : Atribut yang berfungsi untuk membaca data.
DELETE : Atribut yang berfungsi untuk menghapus baris.

## Example

###  Code Snipet 1 : Kode Bagian Joins
```
SELECT Books.title, Authors.name, Publishers.name
FROM Books
INNER JOIN Authors ON Books.author_id = Authors.id
INNER JOIN Publishers ON Books.publisher_id = Publishers.id;
```
###  Code Snipet 2 : Kode Subkueri
```
SELECT title, price
FROM Books
WHERE price > (SELECT AVG(price) FROM Books);
```
###  Code Snipet 3 : Kode Bagian Set
```
SELECT title FROM Books_2019
INTERSECT
SELECT title FROM Books_2020;
```
###  Code Snipet 4 : Kode Right Join:
```
SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
FROM Orders
RIGHT JOIN Employees
ON Orders.EmployeeID = Employees.EmployeeID
ORDER BY Orders.OrderID;
```
###  Code Snipet 5 : Kode Bagian Left Join
```
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID=Orders.CustomerID
ORDER BY Customers.CustomerName;
```
## Security and Privacy 
Kebocoran Privasi via SELECT pada Joins: Melakukan JOIN antar-tabel dengan wildcard sering kali secara tidak sengaja mengekspos kolom sensitif (misalnya token sesi, alamat, atau metadata internal) ke API atau log aplikasi.
## Technical Summary
-
## Spesifications
-
## Compability
| Teknologi lain | Dukungan | Keterangan|
| -----------|-----------|-----------|
| MySQL| Didukung  | Inner Join,Left Join,Right Join sangat didukung oleh SQL|

## Reference
- MariaDB. (2026). Joins,Subqueries, and Set Operations. https://mariadb.com/docs/server/reference/sql-structure/joins-subqueries-set

