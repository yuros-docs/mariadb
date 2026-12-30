---
date: 2026-12-25T09:00:00+07:00
title: "MariaDB (Update)"
group: "MariaDB"
sorts: 10
terms: "query language"
owner: Shanaya Maudy Ayunda
description: "Dokumentasi perintah UPDATE pada MariaDB untuk mengubah data dalam tabel database."
---

## General

Perintah `UPDATE` digunakan untuk mengubah data yang sudah tersimpan di dalam tabel database MariaDB. Perintah ini tidak digunakan untuk menambahkan data baru, tetapi untuk memperbarui data yang sudah ada.

Bagian utama dari perintah `UPDATE` adalah:

- `SET`: menentukan kolom yang akan diubah beserta nilai barunya.
- `WHERE`: menentukan baris yang akan diperbarui berdasarkan kondisi tertentu.

**Catatan:** Jika `WHERE` tidak digunakan, perubahan akan diterapkan ke seluruh baris pada tabel yang dituju. Karena itu, kondisi `WHERE` perlu diperiksa sebelum menjalankan perintah `UPDATE`.

Secara umum, bentuk penulisannya adalah:

```sql
UPDATE nama_tabel
SET nama_kolom = nilai_baru
WHERE kondisi;
```

MariaDB mendukung beberapa bentuk penggunaan `UPDATE`, yaitu pembaruan pada satu tabel (*single-table UPDATE*), beberapa tabel (*multiple-table UPDATE*), dan penggunaan Common Table Expression (CTE) dengan `WITH ... UPDATE`.

## Attribute

### 1. Bentuk penggunaan UPDATE

| Bentuk | Penjelasan |
| --- | --- |
| Single-table UPDATE | Mengubah data pada satu tabel. Dapat menggunakan opsi seperti `PARTITION`, `ORDER BY`, `LIMIT`, dan pada versi yang mendukung dapat menggunakan `RETURNING`. |
| Multiple-table UPDATE | Mengubah data pada beberapa tabel dalam satu perintah berdasarkan kondisi atau hubungan antartabel. |
| CTE dengan WITH ... UPDATE | Menggunakan hasil sementara dari perintah `SELECT` melalui CTE sebelum memperbarui tabel tujuan. CTE digunakan sebagai sumber data dan bersifat *read-only*. |

### 2. Opsi dan aturan penting

| Opsi/aturan | Keterangan |
| --- | --- |
| `DEFAULT` | Mengatur kolom kembali ke nilai bawaan (*default*) yang telah ditentukan. |
| `LOW_PRIORITY` | Menunda pelaksanaan perintah sampai tidak ada proses pembacaan tabel. Berlaku pada *storage engine* yang menggunakan *table-level locking*, seperti MyISAM, MEMORY, dan MERGE. |
| `IGNORE` | Membuat proses pembaruan tetap berjalan ketika terjadi kondisi kesalahan tertentu. Konflik nilai duplikat dapat dilewati dan nilai yang tidak sesuai tipe dapat disesuaikan. |
| `OLD_VALUE()` | Digunakan pada `RETURNING` untuk menampilkan nilai sebelum diperbarui, berdampingan dengan nilai sesudah pembaruan. |
| Urutan pembaruan | Pada pembaruan satu tabel, nilai kolom diproses dari kiri ke kanan. Pada pembaruan beberapa tabel, urutan pembaruan tidak dijamin, kecuali pengaturan `SIMULTANEOUS_ASSIGNMENT` digunakan. |
| Hak akses | Pengguna memerlukan hak `UPDATE` untuk kolom yang diubah dan hak `SELECT` untuk kolom yang hanya dibaca dalam perintah. |


## Example

Contoh berikut menggunakan database perpustakaan dengan dua tabel, yaitu `buku` dan `peminjaman`.

### Data awal tabel buku

| id_buku | judul | stok | harga |
| --- | --- | ---: | ---: |
| 1 | Laskar Pelangi | 10 | 75000 |
| 2 | Bumi | 8 | 85000 |
| 3 | Laut Bercerita | 5 | 90000 |
| 4 | Negeri 5 Menara | 12 | 80000 |

### Data awal tabel peminjaman

Pada contoh kelima, status buku Bumi dibuat `Dipinjam` agar perubahan status dapat terlihat setelah perintah `UPDATE` dijalankan.

| id_peminjaman | id_buku | status |
| --- | ---: | --- |
| 1 | 1 | Dipinjam |
| 2 | 2 | Dipinjam |
| 3 | 3 | Dikembalikan |

**Catatan pengerjaan:** Setiap contoh perubahan data di bawah ini diasumsikan dijalankan secara terpisah menggunakan data awal di atas. Dengan begitu, hasil masing-masing contoh tidak dipengaruhi oleh contoh sebelumnya.

### Code 1 Mengubah satu data

Contoh ini mengubah jumlah stok buku yang memiliki `id_buku` 1.

**Source code**

```sql
UPDATE buku
SET stok = 15
WHERE id_buku = 1;
```

**Melihat hasil**

```sql
SELECT *
FROM buku
WHERE id_buku = 1;
```

**Hasil**

| id_buku | judul | stok | harga |
| --- | --- | ---: | ---: |
| 1 | Laskar Pelangi | 15 | 75000 |

**Penjelasan:** `SET stok = 15` berarti jumlah stok diubah menjadi 15. Sementara itu, `WHERE id_buku = 1` memastikan hanya data buku dengan ID 1 yang diperbarui.

### Code 2  Mengubah beberapa kolom sekaligus

Contoh ini mengubah stok dan harga buku Bumi dalam satu perintah.

**Source code**

```sql
UPDATE buku
SET stok = 20,
    harga = 95000
WHERE id_buku = 2;
```

**Melihat hasil**

```sql
SELECT *
FROM buku
WHERE id_buku = 2;
```

**Hasil**

| id_buku | judul | stok | harga |
| --- | --- | ---: | ---: |
| 2 | Bumi | 20 | 95000 |

**Penjelasan:** Perintah `SET` berisi dua kolom yang akan diperbarui, yaitu `stok` dan `harga`. Keduanya dapat diubah sekaligus dalam satu perintah `UPDATE`. Kondisi `WHERE id_buku = 2` membatasi perubahan hanya pada buku dengan ID 2.

### Code 3  Mengubah data berdasarkan kondisi WHERE

Contoh ini mengubah harga semua buku yang memiliki stok kurang dari 10.

**Source code**

```sql
UPDATE buku
SET harga = 100000
WHERE stok < 10;
```

**Melihat hasil**

```sql
SELECT *
FROM buku
WHERE stok < 10;
```

**Hasil**

| id_buku | judul | stok | harga |
| --- | --- | ---: | ---: |
| 2 | Bumi | 8 | 100000 |
| 3 | Laut Bercerita | 5 | 100000 |

**Penjelasan:** Kondisi `WHERE stok < 10` memilih buku yang jumlah stoknya kurang dari 10. Semua baris yang memenuhi kondisi tersebut akan mengalami perubahan harga menjadi 100000. Jadi, satu perintah `UPDATE` dapat memperbarui beberapa baris sekaligus.

### Code 4  Menggunakan ORDER BY dan LIMIT

Contoh ini menambah stok sebanyak 5 pada satu buku yang memiliki stok paling sedikit.

**Source code**

```sql
UPDATE buku
SET stok = stok + 5
ORDER BY stok ASC
LIMIT 1;
```

**Melihat hasil**

```sql
SELECT *
FROM buku;
```

**Hasil**

| id_buku | judul | stok | harga |
| --- | --- | ---: | ---: |
| 1 | Laskar Pelangi | 10 | 75000 |
| 2 | Bumi | 8 | 85000 |
| 3 | Laut Bercerita | 10 | 90000 |
| 4 | Negeri 5 Menara | 12 | 80000 |

**Penjelasan:** `ORDER BY stok ASC` mengurutkan data dari stok paling sedikit ke paling banyak. `LIMIT 1` membatasi pembaruan hanya pada satu baris pertama. Sementara itu, `stok = stok + 5` berarti jumlah stok ditambah 5. Pada data awal, buku Laut Bercerita memiliki stok paling sedikit, yaitu 5, sehingga stoknya menjadi 10.

### Code 5  Mengubah data pada dua tabel (Multiple-table UPDATE)

Contoh ini mengubah status peminjaman berdasarkan judul buku yang dipinjam. Tabel `buku` dan `peminjaman` dihubungkan menggunakan kolom `id_buku`.

**Source code**

```sql
UPDATE buku, peminjaman
SET peminjaman.status = 'Dikembalikan'
WHERE buku.id_buku = peminjaman.id_buku
  AND buku.judul = 'Bumi';
```

**Melihat hasil**

```sql
SELECT buku.judul, peminjaman.status
FROM buku
JOIN peminjaman
  ON buku.id_buku = peminjaman.id_buku;
```

**Hasil**

| judul | status |
| --- | --- |
| Laskar Pelangi | Dipinjam |
| Bumi | Dikembalikan |
| Laut Bercerita | Dikembalikan |

**Penjelasan:** Perintah ini melibatkan dua tabel, yaitu `buku` dan `peminjaman`. Kondisi `buku.id_buku = peminjaman.id_buku` menghubungkan kedua tabel berdasarkan ID buku. Kondisi berikutnya, `buku.judul = 'Bumi'`, memilih peminjaman untuk buku Bumi. Setelah perintah dijalankan, status peminjaman buku Bumi berubah menjadi `Dikembalikan`.

## Security and Privacy

Hal yang perlu diperhatikan:

1. Periksa kembali kondisi `WHERE` sebelum menjalankan perintah. Jika `WHERE` tidak ditulis, seluruh baris pada tabel dapat berubah.
2. Pastikan pengguna database memiliki hak akses yang sesuai. Hak `UPDATE` diperlukan untuk mengubah kolom, sedangkan hak `SELECT` diperlukan untuk membaca kolom yang digunakan dalam perintah.
3. Periksa hasil perubahan menggunakan perintah `SELECT` agar data yang diperbarui sesuai dengan tujuan.

## Technical Summary
- `UPDATE` merupakan perintah SQL untuk memperbarui data yang sudah ada.
- `SET` menentukan kolom dan nilai baru.
- `WHERE` menentukan baris yang akan diperbarui.
- `ORDER BY` dapat mengatur urutan baris yang diproses pada bentuk pembaruan satu tabel.
- `LIMIT` dapat membatasi jumlah baris yang diperbarui pada bentuk pembaruan satu tabel.
- *Multiple-table UPDATE* memungkinkan pembaruan data yang melibatkan lebih dari satu tabel.
- CTE dapat digunakan bersama `UPDATE` untuk menyediakan hasil sementara dari `SELECT`.
- `RETURNING` dapat menampilkan hasil pembaruan; `OLD_VALUE()` dapat digunakan untuk melihat nilai sebelum perubahan pada versi yang mendukungnya.

## Spesifications

| Aspek | Keterangan |
| --- | --- |
| Teknologi | MariaDB |
| Bahasa perintah | SQL (*Structured Query Language*) |
| Fungsi | Memperbarui data yang sudah ada di dalam tabel |
| Klausa utama | `UPDATE`, `SET`, dan `WHERE` |
| Bentuk penggunaan | Single-table UPDATE, multiple-table UPDATE, dan CTE dengan `WITH ... UPDATE` |
| Opsi yang dibahas | `DEFAULT`, `LOW_PRIORITY`, `IGNORE`, `ORDER BY`, `LIMIT`, dan `RETURNING` |
| Hak akses | `UPDATE` dan `SELECT`, sesuai kebutuhan perintah |

## Compability

Perintah `UPDATE` digunakan pada tabel database MariaDB. Dalam penerapannya, perintah ini dapat digunakan bersama klausa dan fitur SQL lain untuk memperbarui data.

| Fitur/klausa | Hubungan dengan UPDATE |
| --- | --- |
| `SET` | Menentukan kolom dan nilai baru yang akan disimpan. |
| `WHERE` | Menentukan baris yang memenuhi syarat untuk diperbarui. |
| `ORDER BY` | Mengatur urutan pemrosesan baris pada single-table UPDATE. |
| `LIMIT` | Membatasi jumlah baris yang diperbarui pada single-table UPDATE. |
| `JOIN` | Dapat digunakan pada perintah `SELECT` untuk menampilkan data dari tabel yang saling berhubungan; hubungan tabel juga menjadi dasar kondisi pada contoh multiple-table UPDATE. |
| CTE (`WITH`) | Menyediakan hasil sementara dari `SELECT` untuk digunakan dalam perintah pembaruan. |
| `RETURNING` | Menampilkan nilai hasil pembaruan pada versi MariaDB yang mendukungnya. |


## Reference

list of reference for documentation compilation, Use APA Style of citation
- MariaDB. (2026, August 6). *UPDATE | Server | MariaDB Documentation*. https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/changing-deleting-data/update


