---
date: 2026-12-28T12:00:00+07:00
title: "MariaDB Connecting Node.js"
group: "MariaDB"
sorts: 3
terms: "programming"
owner: Shalwa Hilma
description: "Penggunaan MariaDB Connector/Node.js untuk menghubungkan aplikasi Node.js dengan database MariaDB dan MySQL."
---

## General

MariaDB Connector/Node.js adalah library resmi yang digunakan untuk menghubungkan aplikasi Node.js dengan database MariaDB dan MySQL. Library ini ditulis menggunakan JavaScript dan memiliki lisensi LGPL.

Terdapat dua jenis API yang dapat digunakan, yaitu:

1. **Promise API**  
   API bawaan yang dipanggil menggunakan `require('mariadb')`. API ini dapat digunakan dengan `async/await`.

2. **Callback API**  
   API yang dipanggil menggunakan `require('mariadb/callback')`. API ini disediakan agar sesuai dengan gaya penggunaan library `mysql` dan `mysql2`.

Sebelum digunakan, MariaDB Connector/Node.js perlu dipasang terlebih dahulu melalui npm. Setelah terpasang, aplikasi dapat mengatur koneksi ke database menggunakan beberapa pilihan konfigurasi, seperti alamat server, nama pengguna, kata sandi, dan nama database.

## Attribute

Beberapa atribut atau pengaturan yang digunakan dalam MariaDB Connector/Node.js antara lain:

| Atribut | Fungsi |
|---|---|
| `host` | Menentukan alamat server database. |
| `port` | Menentukan port server database. |
| `user` | Menentukan nama pengguna database. |
| `password` | Menentukan kata sandi untuk mengakses database. |
| `database` | Menentukan nama database yang digunakan. |
| `connectTimeout` | Menentukan batas waktu untuk menyambungkan koneksi dalam milidetik. |
| `rowsAsArray` | Mengatur hasil query agar berbentuk array. |
| `ssl` | Mengatur koneksi terenkripsi, digunakan ketika terhubung ke MariaDB Cloud. |

MariaDB Connector/Node.js juga menyediakan dua cara untuk membuat koneksi:

- `createConnection()` digunakan untuk membuat satu koneksi ke database.
- `createPool()` digunakan untuk membuat kumpulan koneksi yang dapat digunakan secara bergantian. Jumlah koneksi yang tersedia dapat diatur melalui `connectionLimit`.

## Example

Berikut lima contoh penggunaan MariaDB Connector/Node.js dengan Node.js.

### code snipet 1: Instalasi MariaDB Connector

Untuk menggunakan MariaDB Connector/Node.js, library perlu dipasang terlebih dahulu melalui terminal menggunakan perintah npm.

```bash
npm install mariadb
```

**Output:**

```text
added packages
```

Keterangan: Output tersebut merupakan gambaran bahwa package MariaDB berhasil dipasang. Pesan sebenarnya dapat berbeda tergantung kondisi instalasi.

Untuk memeriksa versi MariaDB yang telah terpasang, gunakan perintah:

```bash
npm list mariadb
```

**Contoh output:**

```text
└── mariadb@3.5.3
```

### code snipet 2: Mengatur Koneksi Database

Pengaturan koneksi digunakan untuk menentukan informasi database yang akan dihubungkan dengan aplikasi Node.js.

```js
const mariadb = require('mariadb');

const pool = mariadb.createPool({
  host: 'localhost',
  user: 'nama_user',
  password: process.env.DB_PASSWORD,
  database: 'sekolah',
  connectionLimit: 5
});
```

**Output:**

```text
Konfigurasi koneksi database berhasil dibuat.
```

Keterangan: Kode tersebut membuat pool dengan alamat server lokal, nama pengguna, kata sandi dari environment variable, database `sekolah`, dan batas maksimal lima koneksi. Pesan output di atas merupakan keterangan ilustratif, bukan keluaran otomatis dari kode.

### code snipet 3: Membuat Koneksi Database

Fungsi `createConnection()` digunakan untuk membuat satu koneksi ke database. Berikut contoh penggunaan koneksi menggunakan MariaDB Connector/Node.js.

```js
const mariadb = require('mariadb');

async function main() {
  let conn;

  try {
    conn = await mariadb.createConnection({
      host: 'localhost',
      user: 'nama_user',
      password: process.env.DB_PASSWORD,
      database: 'sekolah'
    });

    console.log('Berhasil terhubung ke database.');
  } catch (err) {
    console.error('Terjadi kesalahan:', err.message);
  } finally {
    if (conn) await conn.end();
  }
}

main();
```

**Output jika koneksi berhasil:**

```text
Berhasil terhubung ke database.
```

Keterangan: Program mencoba membuat satu koneksi ke database. Jika terjadi kesalahan, pesan kesalahan akan ditampilkan melalui blok `catch`. Koneksi ditutup melalui `conn.end()` pada blok `finally`.

### code snipet 4: Menggunakan Connection Pool

`createPool()` digunakan untuk membuat kumpulan koneksi yang dapat dipakai secara bergantian. Dengan cara ini, aplikasi tidak perlu membuka koneksi baru untuk setiap query.

```js
const mariadb = require('mariadb');

const pool = mariadb.createPool({
  host: 'localhost',
  user: 'nama_user',
  password: process.env.DB_PASSWORD,
  database: 'sekolah',
  connectionLimit: 5
});

async function main() {
  let conn;

  try {
    conn = await pool.getConnection();
    console.log('Koneksi berhasil diambil dari pool.');
  } catch (err) {
    console.error('Terjadi kesalahan:', err.message);
  } finally {
    if (conn) await conn.end();
    await pool.end();
  }
}

main();
```

**Output jika koneksi berhasil:**

```text
Koneksi berhasil diambil dari pool.
```

Keterangan: Program mengambil satu koneksi dari pool menggunakan `pool.getConnection()`. Setelah selesai digunakan, koneksi ditutup dan pool diakhiri.

### code snipet 5: Menjalankan Query SQL

Perintah `conn.query()` digunakan untuk menjalankan perintah SQL. Tanda `?` berfungsi sebagai placeholder, sedangkan nilai yang akan dimasukkan dikirim secara terpisah melalui array.

```js
const mariadb = require('mariadb');

const pool = mariadb.createPool({
  host: 'localhost',
  user: 'nama_user',
  password: process.env.DB_PASSWORD,
  database: 'sekolah',
  connectionLimit: 5
});

async function main() {
  let conn;

  try {
    conn = await pool.getConnection();

    await conn.query(
      'INSERT INTO siswa (nama) VALUES (?)',
      ['Andi']
    );

    const rows = await conn.query(
      'SELECT * FROM siswa'
    );

    console.log(rows);
  } catch (err) {
    console.error('Terjadi kesalahan:', err.message);
  } finally {
    if (conn) await conn.end();
    await pool.end();
  }
}

main();
```

**Contoh output:**

```text
[
  { id: 1, nama: 'Andi' }
]
```

Keterangan: Program memasukkan data siswa bernama Andi ke tabel `siswa`, kemudian mengambil seluruh data menggunakan perintah `SELECT`. Hasil `SELECT` berupa array yang berisi objek. Data dan bentuk output di atas merupakan ilustrasi jika tabel memiliki kolom `id` dan `nama`, serta data tersebut berhasil dimasukkan.

## Security and Privacy

Penggunaan MariaDB Connector/Node.js perlu memperhatikan keamanan data, terutama ketika mengelola informasi koneksi dan menjalankan query SQL.

Beberapa hal yang perlu diperhatikan:

1. **Penggunaan Placeholder**  
   Tanda `?` digunakan sebagai placeholder dalam query SQL. Nilai dikirim secara terpisah melalui array sehingga lebih aman dari SQL injection dibandingkan menyambungkan teks secara manual.

2. **Penyimpanan Kata Sandi**  
   Kata sandi database sebaiknya disimpan menggunakan environment variable, bukan ditulis langsung di dalam kode program yang diunggah ke GitHub.

3. **Koneksi Terenkripsi**  
   Pengaturan `ssl` dapat digunakan untuk koneksi terenkripsi ketika terhubung ke MariaDB Cloud.

## Technical Summary

MariaDB Connector/Node.js memiliki beberapa fungsi utama dalam proses penghubungan aplikasi Node.js dengan database.

- `require('mariadb')` digunakan untuk memanggil Promise API.
- `require('mariadb/callback')` digunakan untuk memanggil Callback API.
- `createConnection()` digunakan untuk membuat satu koneksi database.
- `createPool()` digunakan untuk membuat kumpulan koneksi.
- `pool.getConnection()` digunakan untuk mengambil koneksi dari pool.
- `conn.query()` digunakan untuk menjalankan query SQL.
- `conn.end()` digunakan untuk mengakhiri koneksi.
- `pool.end()` digunakan untuk menutup pool.

Dalam penggunaannya, program dapat menggunakan blok `try`, `catch`, dan `finally` untuk menangani kesalahan serta memastikan koneksi ditutup setelah selesai digunakan.

## Spesifications

Spesifikasi penggunaan MariaDB Connector/Node.js berdasarkan materi:

| Spesifikasi | Keterangan |
|---|---|
| Nama library | MariaDB Connector/Node.js |
| Bahasa pemrograman | JavaScript |
| Lisensi | LGPL |
| Instalasi | `npm install mariadb` |
| Versi 3.5 | Membutuhkan Node.js 20 ke atas, mulai versi 3.5.3 |
| API | Promise dan Callback |
| Pengaturan koneksi | `host`, `port`, `user`, `password`, `database`, `connectTimeout`, `rowsAsArray`, dan `ssl` |
| Pengelolaan koneksi | `createConnection()` dan `createPool()` |

## Compability

MariaDB Connector/Node.js dapat digunakan untuk menghubungkan aplikasi Node.js dengan database MariaDB dan MySQL.

| Komponen | Keterangan |
|---|---|
| Node.js | Digunakan untuk menjalankan aplikasi JavaScript di sisi server. |
| MariaDB | Database yang dapat dihubungkan menggunakan connector. |
| MySQL | Database yang juga didukung oleh connector. |
| Promise API | Mendukung penggunaan `async/await`. |
| Callback API | Disediakan agar sesuai dengan gaya library `mysql` dan `mysql2`. |
| MariaDB Cloud | Mendukung pengaturan koneksi terenkripsi melalui opsi `ssl`. |

## Reference

- MariaDB Foundation. (n.d.). *MariaDB Connector/Node.js*. MariaDB Documentation. https://mariadb.com/docs/connectors/mariadb-connector-nodejs

- MariaDB Foundation. (n.d.). *Getting started with the Node.js connector*. MariaDB Documentation. https://mariadb.com/docs/connectors/mariadb-connector-nodejs/getting-started-with-the-node-js-connector

- MariaDB Foundation. (n.d.). *Connect from Node.js app*. MariaDB Documentation. https://mariadb.com/docs/mariadb-cloud/connecting-to-mariadb-cloud-dbs/connect-from-node-js-app
