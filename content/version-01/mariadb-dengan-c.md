---
date: 2026-12-28T23:51:00+07:00
title: "Koneksi MariaDB dengan C# dan .NET"
group: "MariaDB"
sorts: ""
terms: "programming"
owner: Muhamad Rayhan Athallah
description: "Panduan dan dokumentasi teknis mengenai cara menghubungkan aplikasi C# dan .NET ke basis data MariaDB menggunakan MySqlConnector, lengkap dengan contoh operasi CRUD dasar, keamanan, spesifikasi, kompatibilitas, dan referensi."
---

## General

MariaDB merupakan sistem manajemen basis data relasional (*Relational Database Management System* / RDBMS) sumber terbuka yang dikembangkan sebagai turunan dari MySQL. Dalam ekosistem C# dan .NET, aplikasi dapat terhubung ke server MariaDB secara efisien menggunakan pustaka konektor pihak ketiga yang direkomendasikan secara resmi, yaitu **MySqlConnector**.

**MySqlConnector** adalah pustaka ADO.NET sumber terbuka berkinerja tinggi yang sepenuhnya mendukung operasi asinkron (`async`/`await`), *connection pooling*, serta kompatibilitas penuh dengan berbagai versi .NET modern (seperti .NET 6, .NET 8, dan .NET 9). Pustaka ini dapat dipasang dengan mudah melalui manajer paket NuGet dan memungkinkan pengembang mengeksekusi kueri SQL, mengelola transaksi, serta memproses hasil basis data secara aman menggunakan *prepared statements* (parameterisasi kueri).

## Attribute

Berikut adalah atribut utama yang digunakan dalam koneksi MariaDB pada C# dan .NET menggunakan `MySqlConnector`:

- **Namespace:** `MySqlConnector`
- **Paket NuGet:** `MySqlConnector`
- **Kelas Koneksi:** `MySqlConnection` (mengelola sesi dan koneksi fisik/pool ke server MariaDB)
- **Kelas Perintah:** `MySqlCommand` (menjalankan pernyataan SQL seperti `SELECT`, `INSERT`, `UPDATE`, `DELETE`, dan DDL)
- **Kelas Pembaca Data:** `MySqlDataReader` (membaca aliran baris data hasil kueri `SELECT` secara *forward-only*)
- **Parameterisasi:** `MySqlParameter` melalui `cmd.Parameters.AddWithValue()` atau `cmd.Parameters.Add()` dengan tipe eksplisit untuk mencegah serangan *SQL Injection*
- **Connection String Keys:**
  - `Server`: Alamat host atau IP server MariaDB (contoh: `localhost` atau `127.0.0.1`)
  - `Port`: Port jaringan MariaDB (bawaan: `3306`)
  - `Database`: Nama skema basis data tujuan
  - `User ID` / `Uid`: Nama pengguna basis data
  - `Password` / `Pwd`: Kata sandi pengguna basis data
  - `SslMode`: Pengaturan enkripsi SSL/TLS (contoh: `Preferred`, `Required`, `VerifyCA`, `VerifyFull`, `None`)

## Example

Berikut adalah lima potongan kode (*code snippet*) yang menunjukkan alur lengkap penggunaan MariaDB di C# dan .NET:

### code snipet 1

Instalasi paket `MySqlConnector` melalui .NET CLI dan membuka koneksi dasar ke server MariaDB secara asinkron.

```bash
dotnet add package MySqlConnector
```

```csharp
using System;
using System.Threading.Tasks;
using MySqlConnector;

class Program
{
    static async Task Main()
    {
        string connectionString = "Server=localhost;Port=3306;Database=kampus_db;User ID=root;Password=password_anda;SslMode=Preferred;";

        await using var connection = new MySqlConnection(connectionString);
        await connection.OpenAsync();

        Console.WriteLine($"Berhasil terhubung ke MariaDB versi: {connection.ServerVersion}");
    }
}
```

### code snipet 2

Membuat tabel baru (`CREATE TABLE`) di dalam basis data MariaDB menggunakan `ExecuteNonQueryAsync`.

```csharp
using System;
using System.Threading.Tasks;
using MySqlConnector;

static async Task CreateTableAsync(MySqlConnection connection)
{
    string query = @"
        CREATE TABLE IF NOT EXISTS mahasiswa (
            id INT AUTO_INCREMENT PRIMARY KEY,
            nim VARCHAR(20) NOT NULL UNIQUE,
            nama VARCHAR(100) NOT NULL,
            jurusan VARCHAR(100) NOT NULL
        );";

    await using var command = new MySqlCommand(query, connection);
    await command.ExecuteNonQueryAsync();
    Console.WriteLine("Tabel 'mahasiswa' siap digunakan.");
}
```

### code snipet 3

Menyisipkan data baru (`INSERT`) menggunakan parameterisasi kueri untuk keamanan dan efisiensi.

```csharp
using System;
using System.Threading.Tasks;
using MySqlConnector;

static async Task InsertDataAsync(MySqlConnection connection, string nim, string nama, string jurusan)
{
    string query = "INSERT INTO mahasiswa (nim, nama, jurusan) VALUES (@nim, @nama, @jurusan);";

    await using var command = new MySqlCommand(query, connection);
    command.Parameters.Add("@nim", MySqlDbType.VarChar, 20).Value = nim;
    command.Parameters.Add("@nama", MySqlDbType.VarChar, 100).Value = nama;
    command.Parameters.Add("@jurusan", MySqlDbType.VarChar, 100).Value = jurusan;

    int rowsAffected = await command.ExecuteNonQueryAsync();
    Console.WriteLine($"{rowsAffected} baris data berhasil ditambahkan.");
}
```

### code snipet 4

Membaca dan menampilkan seluruh baris data (`SELECT`) menggunakan `MySqlDataReader`.

```csharp
using System;
using System.Threading.Tasks;
using MySqlConnector;

static async Task ReadDataAsync(MySqlConnection connection)
{
    string query = "SELECT id, nim, nama, jurusan FROM mahasiswa;";

    await using var command = new MySqlCommand(query, connection);
    await using var reader = await command.ExecuteReaderAsync();

    while (await reader.ReadAsync())
    {
        int id = reader.GetInt32("id");
        string nim = reader.GetString("nim");
        string nama = reader.GetString("nama");
        string jurusan = reader.GetString("jurusan");

        Console.WriteLine($"[{id}] {nim} - {nama} ({jurusan})");
    }
}
```

### code snipet 5

Memperbarui (`UPDATE`) dan menghapus (`DELETE`) data berdasarkan kriteria tertentu menggunakan parameter.

```csharp
using System;
using System.Threading.Tasks;
using MySqlConnector;

static async Task UpdateAndDeleteAsync(MySqlConnection connection)
{
    // Memperbarui data
    string updateQuery = "UPDATE mahasiswa SET jurusan = @jurusan WHERE nim = @nim;";
    await using (var updateCmd = new MySqlCommand(updateQuery, connection))
    {
        updateCmd.Parameters.Add("@jurusan", MySqlDbType.VarChar, 100).Value = "Sistem Informasi";
        updateCmd.Parameters.Add("@nim", MySqlDbType.VarChar, 20).Value = "2026001";
        int updatedRows = await updateCmd.ExecuteNonQueryAsync();
        Console.WriteLine($"{updatedRows} baris berhasil diperbarui.");
    }

    // Menghapus data
    string deleteQuery = "DELETE FROM mahasiswa WHERE nim = @nim;";
    await using (var deleteCmd = new MySqlCommand(deleteQuery, connection))
    {
        deleteCmd.Parameters.Add("@nim", MySqlDbType.VarChar, 20).Value = "2026001";
        int deletedRows = await deleteCmd.ExecuteNonQueryAsync();
        Console.WriteLine($"{deletedRows} baris berhasil dihapus.");
    }
}
```

## Security and Privacy

Penerapan koneksi basis data pada aplikasi C# dan .NET harus memperhatikan aspek keamanan serta privasi data berikut:

- **Pencegahan SQL Injection:** Selalu gunakan parameterisasi kueri (`MySqlParameter` dengan tipe data eksplisit) alih-alih menggabungkan string SQL secara langsung.
- **Enkripsi Transport (TLS/SSL):** Aktifkan `SslMode=Required`, `VerifyCA`, atau `VerifyFull` untuk koneksi lintas jaringan agar kredensial dan muatan data tidak terekspos saat transmisi.
- **Manajemen Kredensial & Rahasia:** Jangan menyimpan *connection string* berisi kata sandi di dalam kode sumber atau repositori Git. Gunakan *User Secrets* saat pengembangan, *Environment Variables*, atau *vault* terkelola di produksi.
- **Prinsip Hak Akses Minimum (*Least Privilege*):** Hindari penggunaan akun `root` untuk aplikasi produksi; buat pengguna basis data khusus dengan izin terbatas sesuai kebutuhan (misalnya hanya `SELECT`, `INSERT`, `UPDATE`).
- **Privasi & Audit Data:** Terapkan penyamaran/masking pada log aplikasi agar data sensitif (seperti identitas mahasiswa atau token) tidak tercatat, serta batasi akses baca ke tabel PII.

## Technical Summary

`MySqlConnector` mengimplementasikan antarmuka standar ADO.NET (`DbConnection`, `DbCommand`, `DbDataReader`) dengan arsitektur asinkron native tanpa bergantung pada pustaka C/C++ pihak ketiga. Setiap pemanggilan `OpenAsync()` mengambil atau membuat koneksi dari *connection pool* internal berdasarkan kombinasi *connection string* yang identik, sehingga mengurangi latensi *handshake* TCP/TLS.

Penggunaan `await using` memastikan pelepasan sumber daya deterministik (mengembalikan koneksi ke *pool* dan menutup *reader*/*command* secara aman). Untuk operasi multi-pernyataan yang harus bersifat atomik, transaksi dapat dikelola menggunakan `BeginTransactionAsync()`, `CommitAsync()`, dan `RollbackAsync()`.

## Spesifications

| Aspek Spesifikasi | Detail |
| :--- | :--- |
| **Nama Pustaka** | `MySqlConnector` (NuGet Package) |
| **Antarmuka Inti** | ADO.NET (`IDbConnection`, `DbConnection`, `DbCommand`, `DbDataReader`) |
| **Model Eksekusi** | Asinkron (`async`/`await`) & sinkron, *forward-only streaming reader* |
| **Manajemen Koneksi** | Built-in *Connection Pooling* berbasis *connection string* |
| **Keamanan Kueri** | *Parameterized queries* / *prepared statements* |
| **Protokol & Port Bawaan** | Protokol klien-server MariaDB/MySQL, port TCP `3306` |
| **Enkripsi Koneksi** | TLS/SSL melalui opsi `SslMode` |

## Compability

Berikut adalah tabel kompatibilitas penggunaan `MySqlConnector` pada C# dan .NET dengan teknologi terkait:

| Teknologi / Komponen | Versi yang Didukung | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- | :--- |
| **MariaDB Server** | 10.3, 10.6, 10.11, 11.x | Penuh | Mendukung protokol biner & teks MariaDB terbaru |
| **.NET (Core / Modern)** | .NET 6.0, .NET 8.0, .NET 9.0 | Penuh | Mendukung penuh operasi `async`/`await` |
| **.NET Framework** | 4.6.2, 4.7.2, 4.8 | Penuh | Tersedia melalui target *framework* `.NET Standard` |
| **Entity Framework Core** | EF Core 6 / 7 / 8 / 9 | Penuh | Dapat dipadukan melalui *provider* `Pomelo.EntityFrameworkCore.MySql` |
| **Dapper (Micro-ORM)** | 2.x | Penuh | Bekerja langsung di atas antarmuka `IDbConnection` |
| **Sistem Operasi** | Windows, Linux, macOS | Penuh | Lintas platform mengikuti runtime .NET |

## Reference

- MariaDB Foundation. (n.d.). *Connect with .NET / C# (MySqlConnector)*. MariaDB Documentation. https://mariadb.com/docs/
- MySqlConnector Authors. (n.d.). *MySqlConnector documentation*. https://mysqlconnector.net/ 
