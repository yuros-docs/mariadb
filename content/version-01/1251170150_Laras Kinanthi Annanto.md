---
date: 2026-12-27T09:00:00+07:00
title: "Koneksi MariaDB dengan C++"
group: ""
sorts: 1
terms: "programming"
owner: Laras Kinantho Annanto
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

###  code snipet 2

###  code snipet 3

###  code snipet 4

###  code snipet 5

## Security and Privacy

Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1 https://mariadb.com/docs/connectors/connectors-quickstart-guides/mariadb-connector-c++-guide
- ref 2 https://mariadb.com/resources/blog/how-to-connect-c-programs-to-mariadb

