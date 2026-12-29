---
date: 2026-12-28T09:00:00+07:00
title: "mariadb check table-checksum table"
group: "mariadb"
sorts: 26 
terms: "programming"
owner: Susilawati
description: "Perintah CHECK TABLE untuk cek error tabel dan CHECKSUM TABLE untuk cek konsistensi isi tabel di MariaDB"
---
## General
Pemeriksaan integritas adalah proses memeriksa kondisi tabel database untuk mengetahui apakah terdapat kesalahan pada struktur atau data. Dalam dokumentasi **Table Statements** MariaDB, terdapat dua perintah yang berhubungan dengan pemeriksaan ini, yaitu `CHECK TABLE` dan `CHECKSUM TABLE`. Keduanya memiliki fungsi berbeda.
### 1.  CHECK TABLE
`CHECK TABLE` digunakan untuk memeriksa satu atau beberapa tabel, termasuk *view*, untuk menemukan masalah. Perintah ini mendukung beberapa *storage engine*, seperti InnoDB, Aria, MyISAM, CSV, dan Archive. Dukungan untuk engine tertentu serta pilihan pemeriksaannya dapat bergantung pada versi MariaDB.
**Sintaks:**
```sql
CHECK TABLE nama_tabel [, nama_tabel_lain] ... [option] ...;
```

Contoh sederhana:
```sql
CHECK TABLE Buku;
```
Hasilnya berupa informasi nama tabel, operasi pemeriksaan, jenis pesan, dan isi pesan. Pesan dapat menunjukkan status `OK`, peringatan, atau kesalahan. Jika ditemukan masalah, `CHECK TABLE` hanya membantu mendeteksinya, bukan otomatis memperbaiki seluruh kerusakan.

**Pilihan pemeriksaan `CHECK TABLE`:**
- `QUICK`: pemeriksaan cepat. Pada MyISAM dan Aria, sebagian pemeriksaan rantai data yang dihapus dilewati.
- `FAST`: pada MyISAM dan Aria, hanya memeriksa tabel yang tidak ditutup dengan benar atau ditandai rusak. Pada engine lain, pemeriksaan berlangsung seperti biasa.
- `CHANGED`: pada MyISAM dan Aria, memeriksa tabel yang berubah sejak pemeriksaan atau perbaikan terakhir.
- `MEDIUM`: turut memeriksa file data dan hubungan antara data dengan indeks sesuai kemampuan engine.
- `EXTENDED`: pemeriksaan lebih lengkap, termasuk kecocokan kunci dan baris pada engine yang mendukung. Pada tabel besar, prosesnya bisa lama.
- `FOR UPGRADE`: memeriksa apakah format tabel perlu penyesuaian setelah peningkatan versi utama MariaDB atau MySQL.

Contoh:
```sql
CHECK TABLE Buku QUICK;
CHECK TABLE Buku EXTENDED;
```
Pilihan `EXTENDED` untuk InnoDB memiliki ketentuan versi. Pada versi MariaDB yang lebih lama, pilihan tersebut bisa diabaikan. Karena itu, periksa versi server dan engine tabel sebelum memilih opsi.

### 2. CHECKSUM TABLE
`CHECKSUM TABLE` digunakan untuk menghasilkan angka *checksum* berdasarkan isi tabel. Angka tersebut dapat dibandingkan untuk membantu memeriksa konsistensi tabel, misalnya antara server utama dan replika.
**Sintaks:**
```sql
CHECKSUM TABLE nama_tabel [, nama_tabel_lain] ... [QUICK | EXTENDED];
```
Contoh:
```sql
CHECKSUM TABLE Buku;
```
**Pilihan `CHECKSUM TABLE`:**
- `QUICK`: mengambil *live checksum* yang sudah tersedia. Jika tidak tersedia, hasilnya `NULL`. Fitur *live checksum* memerlukan opsi tabel `CHECKSUM=1` dan didukung oleh Aria atau MyISAM.
- `EXTENDED`: membaca seluruh baris tabel untuk menghitung checksum. Hasilnya lebih menyeluruh, tetapi bisa lambat pada tabel besar.
- Tanpa pilihan: MariaDB menggunakan *live checksum* jika tersedia, atau membaca isi tabel untuk menghitungnya.

Contoh:
```sql
CHECKSUM TABLE Buku QUICK;
CHECKSUM TABLE Buku EXTENDED;
```
`CHECKSUM TABLE` memerlukan hak akses `SELECT`. Jika tabel tidak ditemukan, perintah dapat menghasilkan `NULL` disertai peringatan.

### 3. Perbedaan CHECK TABLE dan CHECKSUM TABLE
| Perintah | Tujuan | Hasil utama |
|---|---|---|
| `CHECK TABLE` | Memeriksa kesalahan tabel atau view. | Pesan status, peringatan, atau kesalahan. |
| `CHECKSUM TABLE` | Menghitung nilai pembanding isi tabel. | Nilai checksum atau `NULL` pada kondisi tertentu. |
**Hal yang perlu diperhatikan:** Dua tabel dengan checksum sama belum tentu pasti identik karena kemungkinan *collision* masih ada. Selain itu, nilai checksum dapat berubah jika format baris atau versi database berubah. Jadi, checksum bukan pengganti pemeriksaan isi data secara langsung maupun backup.

## Attributes
| Perintah atau opsi | Fungsi |
|---|---|
| `CHECK TABLE` | Memeriksa kesalahan pada tabel atau view. |
| `QUICK` pada `CHECK TABLE` | Melakukan pemeriksaan cepat sesuai dukungan storage engine. |
| `MEDIUM` | Memeriksa file data serta keterkaitan data dan indeks sesuai engine. |
| `EXTENDED` pada `CHECK TABLE` | Pemeriksaan lebih menyeluruh; bisa memakan waktu lama. |
| `FOR UPGRADE` | Memeriksa kebutuhan penyesuaian format setelah peningkatan versi. |
| `CHECKSUM TABLE` | Menghasilkan nilai checksum tabel. |
| `QUICK` pada `CHECKSUM TABLE` | Menggunakan checksum yang tersedia atau menghasilkan `NULL`. |
| `EXTENDED` pada `CHECKSUM TABLE` | Menghitung checksum dengan membaca seluruh baris. |

##  Example
### Code Snippet 1: Memeriksa Tabel Buku
```sql
CHECK TABLE Buku;
```
**Penjelasan:** Memeriksa apakah tabel `Buku` memiliki masalah yang dapat dideteksi oleh MariaDB.

### Code Snippet 2: Memeriksa Dua Tabel
```sql
CHECK TABLE Anggota, Peminjaman;
```
**Penjelasan:** Memeriksa tabel `Anggota` dan `Peminjaman` dalam satu perintah.

### Code Snippet 3: Pemeriksaan Lebih Menyeluruh
```sql
CHECK TABLE Koleksi EXTENDED;
```
**Penjelasan:** Meminta pemeriksaan lebih lengkap pada tabel `Koleksi`. Pada tabel besar, prosesnya dapat lebih lama.

### Code Snippet 4: Menghitung Checksum Tabel
```sql
CHECKSUM TABLE Buku;
```
**Penjelasan:** Menghasilkan nilai checksum untuk tabel `Buku`. Nilainya dapat dicatat untuk dibandingkan dengan hasil pemeriksaan lain pada lingkungan yang sesuai.

### Code Snippet 5: Menghitung Checksum dengan EXTENDED
```sql
CHECKSUM TABLE Peminjaman EXTENDED;
```
**Penjelasan:** Menghitung checksum dengan membaca seluruh baris tabel `Peminjaman`.

## Security and Privacy
- `CHECKSUM TABLE` memerlukan hak akses `SELECT` pada tabel.
- Nilai checksum bukan enkripsi dan tidak menggantikan perlindungan data anggota.
- Hindari menjalankan pemeriksaan berat pada jam sibuk tanpa mempertimbangkan dampaknya pada kinerja server.
- Jika ada indikasi kerusakan, siapkan cadangan data dan ikuti prosedur pemulihan sesuai *storage engine*. Jangan langsung menjalankan perbaikan tanpa memahami risikonya.

## Technical Summary
`CHECK TABLE` membantu menemukan kesalahan struktur atau data pada tabel yang didukung. `CHECKSUM TABLE` membantu membandingkan isi tabel melalui nilai checksum. Keduanya digunakan untuk pemeriksaan, bukan sebagai pengganti backup, validasi aplikasi, atau sistem keamanan database.

## Spesifications
- Sintaks `CHECK TABLE`: `CHECK TABLE tbl_name [, tbl_name] ... [option] ...`.
- Pilihan `CHECK TABLE`: `FOR UPGRADE`, `QUICK`, `FAST`, `MEDIUM`, `EXTENDED`, `CHANGED`.
- Sintaks `CHECKSUM TABLE`: `CHECKSUM TABLE tbl_name [, tbl_name] ... [QUICK | EXTENDED]`.
- Checksum langsung (*live checksum*) untuk `QUICK` memerlukan dukungan engine dan opsi tabel `CHECKSUM=1`, yang didukung pada Aria dan MyISAM.
- Hasil checksum dapat berubah karena format baris atau perbedaan versi, walaupun data terlihat sama.

## Compability
| Teknologi atau komponen | Keterangan |
|---|---|
| MariaDB InnoDB | Mendukung `CHECK TABLE`; opsi tertentu bergantung pada versi. `CHECKSUM TABLE EXTENDED` dapat digunakan untuk menghitung checksum. |
| MariaDB Aria | Mendukung pemeriksaan tabel dan *live checksum* jika dikonfigurasi. |
| MariaDB MyISAM | Mendukung pemeriksaan tabel dan *live checksum* jika dikonfigurasi. |
| MariaDB CSV | `CHECK TABLE` dapat digunakan untuk memeriksa tabel CSV. |

## Reference
MariaDB. (n.d.). *Table statements*. Retrieved December 28,2026, from https://mariadb.com/docs/server/reference/sql-statements/table-statements
MariaDB. (n.d.). *CHECK TABLE*. Retrieved December 28,2026, from https://mariadb.com/docs/server/reference/sql-statements/table-statements/check-table
MariaDB. (n.d.). *CHECKSUM TABLE*. Retrieved December 28,2026, from https://mariadb.com/docs/server/reference/sql-statements/table-statements/checksum-table


