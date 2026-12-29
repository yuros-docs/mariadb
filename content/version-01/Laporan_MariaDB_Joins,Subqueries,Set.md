---
date: 2026-12-29
title: MariaDB, Joins, Subqueries, Set
group: MariaDB
sorts: 15
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi MariaDB bagian Joins, Subqueries, Set. Berisi fitur-fitur/properti yang dimilikinya beserta penjelasan dan juga contoh.
---

## General
- Multiple Join : Join merupakan hal mendasar dalam SQL, karena memungkinkan kita untuk menggabungkan baris dari dua atau lebih tabel berdasarkan kolom yang terkait. Terdapat beberapa jenis join, termasuk INNER JOIN, CROSS JOIN, LEFT JOIN, dan RIGHT JOIN. MariaDB tidak mendukung FULL OUTER JOIN.

- Subquery : Subkueri, juga dikenal sebagai kueri bersarang atau kueri dalam, adalah kueri yang disematkan di dalam kueri SQL lain. Hasil subkueri dapat digunakan dalam kueri luar. Subkueri dapat digunakan dalam pernyataan SELECT, INSERT, UPDATE, DELETE, dan juga bersamaan dengan klausa WHERE dan HAVING.

- Set : SQL juga menyediakan beberapa operasi himpunan untuk menggabungkan baris dari dua tabel atau lebih, termasuk UNION, UNION ALL, INTERSECT, dan EXCEPT. Operasi-operasi ini sangat penting ketika berurusan dengan basis data besar di mana data tersebar di beberapa tabel dan kita perlu melakukan operasi berbasis himpunan.

## Attribute
Contain attribute of documentation

## Example
Contain of example of code

###  Code Snipet 1
Contoh Kode Bagian Joins:

SELECT Books.title, Authors.name, Publishers.name
FROM Books
INNER JOIN Authors ON Books.author_id = Authors.id
INNER JOIN Publishers ON Books.publisher_id = Publishers.id;

###  Code Snipet 2
Contoh Kode Subkueri:

SELECT title, price
FROM Books
WHERE price > (SELECT AVG(price) FROM Books);

###  Code Snipet 3
Contoh Kode Bagian Set:

SELECT title FROM Books_2019
INTERSECT
SELECT title FROM Books_2020;

###  Code Snipet 4
Contoh Kode Right Join:

SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
FROM Orders
RIGHT JOIN Employees
ON Orders.EmployeeID = Employees.EmployeeID
ORDER BY Orders.OrderID;

###  Code Snipet 5
Contoh Kode Bagian Left Join:

SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID=Orders.CustomerID
ORDER BY Customers.CustomerName;

## Technical Summary
Contain of information about tecnical things
-
## Spesifications
Contain of information about technology spesification
-
## Compability
Contain of compability of subject to another technology, using table for this kind of informtion.
Tidak ditemukan kompatibilitas.
## Reference
list of reference for documentation compilation, Use APA Style of citation
- MariaDB Joins, Subqueries, and Set Operations : https://mariadb.com/docs/server/reference/sql-structure/joins-subqueries-set

