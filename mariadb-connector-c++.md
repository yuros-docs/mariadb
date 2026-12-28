---
date: 2026-12-27T09:00:00+07:00
title: "Koneksi MariaDB dengan C++"
group: "MariaDB"
sorts: 1
terms: "programming"
owner: Laras Kinanthi Annanto
description: "Menghubungkan aplikasi C++ ke basis data MariaDB"
---

## General
MariaDB Connector/C++ memungkinkan aplikasi C++ terhubung ke basis data MariaDB, termasuk dukungan untuk enkripsi TLS. Desain perangkat ini beriorientasi objek dan memanfaatkan pointer cerdas untuk manajemen memori yang efisien.  

Why Choose Connector/C++?
| Fitur | Connector/C++ | Connector/C |
| --- | --- | --- |
| Menjalankan SQL | Ya | Ya |
| Berorientasi Objek | Ya | Tidak |
| Pointer Pintar | Ya | Tidak |
| Mengimplementasikan API JDBC | Ya | Tidak |

Jadi, kita bisa menggunakan MariaDB Connector/C untuk aplikasi c++ dan menawarkan keunggulan untuk pengembangan C++.

Langkah Selanjutnya 
1. Unduh library Connector/C++ sesuai sistem operasi pengembangan.
2. Integrasikan library ke dalam proyek C++ sertakan file header dan hubungkan ke library saat kompilasi.
3. Tulis code C++ untuk membangun koneksi, menjalankan query SQL, dan proses hasilnya.

## Attribute
`mariadb/conncpp.hpp` 
`get_driver_instance()` 
`connect()`
`prepareStatement` 
`executeQuery()` 
`close()`

## Example

###  code snipet 1
```cpp
#include <iostream>
#include <memory>
#include <mariadb/concpp.hpp>

sql::Driver* driver = sql::mariadb::get_driver_instance();
sql::SQLString url("jdbc:mariadb://localhost:3306/perpus");
sql::Properties props({{"user", "root"}, {"password", "isi_paddword"}});
std::unique_ptr<sql::Connection> conn(driver->connect(url, props));
```
###  code snipet 2
```cpp
std::unique_ptr<sql::PreparedStatement> add (
  conn->prepareStatement("INSERT INTO buku (judul) VALUES (?)"));
add->setString(1, "Atlas");
add->executeQuery()
```
###  code snipet 3
```cpp
std::unique_ptr<sql::Statement> stmt(conn->createStatement());
std::unique_ptr<sql::ResultsSet> res(stmt->executeQuery("SELECT * FROM buku"));
while (res->next()) {
  std::cout << res->getInt(1) << " " << res->getString(2) << std::endl;
}
```
###  code snipet 4
```cpp
std::unique_ptr<sql::PreparedStatement> edit(
  conn->prepareStatement("UPDATE buku SET judul = ? WHERE id = ?"));
edit->setString(1, "Kamus");
edit->setInt(2, 1);
edit->executeQuery();
```
###  code snipet 5
```cpp
std::unique_ptr<sql::PreparedStatement> del(
  conn->prepareStatement("DELETE FROM buku WHERE id = ?"));
del->setInt(1, 1);
del->executeQuery();
conn->close();
```
## Security and Privacy

Aplikasi nyatanya, sebaiknya menggunakan akun khusus, bukan `root`. Dan penggunaan *prepared statement* membantu cegah *SQL injection*.

## Technical Summary
Aplikasi c++ terhubung ke MariaDB lewat connector/c++, kemudian menjalankan perintah SQL. Kompilasi linux dilakukan dengan perintah `g++ -o main main.cpp -std=c++11 -1mariadbcpp`

## Spesifications
C++11, MariaDB Connector/C++ 1.1.6

## Compability
- Server MariaDB lokal
- MariaDB Cloud
- Enkripsi TLs

## Reference
- ref 1 : MariaDB. (2026). *MariaDB Connector/C++ quickstart guide*. MariaDB. https://mariadb.com/docs/connectors/connectors-quickstart-guides/mariadb-connector-c++-guide
  
- ref 2 : Hedgpeth, R. (2021, March 18). *How to connect C++ programs to MariaDB. https://mariadb.com/resources/blog/how-to-connect-c-programs-to-mariadb

