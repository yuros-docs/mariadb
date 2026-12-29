---
date: 2026-12-28T23:51:00+07:00
title: "Koneksi MariaDB dengan C# dan .NET"
group: "MariaDB"
sorts: ""
terms: "database"
owner: Muhamad Rayhan Athallah
description: "Panduan dan dokumentasi teknis mengenai cara menghubungkan aplikasi C# dan .NET ke basis data MariaDB menggunakan MySqlConnector, lengkap dengan contoh operasi CRUD dasar."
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
- **Parameterisasi:** `MySqlParameter` melalui `cmd.Parameters.AddWithValue()` untuk mencegah serangan *SQL Injection*
- **Connection String Keys:**
  - `Server`: Alamat host atau IP server MariaDB (contoh: `localhost` atau `127.0.0.1`)
  - `Port`: Port jaringan MariaDB (bawaan: `3306`)
  - `Database`: Nama skema basis data tujuan
  - `User ID` / `Uid`: Nama pengguna basis data
  - `Password` / `Pwd`: Kata sandi pengguna basis data
  - `SslMode`: Pengaturan enkripsi SSL/TLS (contoh: `Preferred`, `Required`, `None`)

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
        string connectionString = "Server=localhost;Port=3306;Database=kampus_db;User ID=root;Password=password_anda;";

        await using var connection = new MySqlConnection(connectionString);
        await connection.OpenAsync();

        Console.WriteLine($"Berhasil terhubung ke MariaDB versi: {connection.ServerVersion}");
    }
}
```

### code snipet 2

Membuat tabel baru (`CREATE TABLE`) di dalam basis data MariaDB menggunakan `ExecuteNonQueryAsync`.

```csharp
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
using MySqlConnector;

static async Task InsertDataAsync(MySqlConnection connection, string nim, string nama, string jurusan)
{
    string query = "INSERT INTO mahasiswa (nim, nama, jurusan) VALUES (@nim, @nama, @jurusan);";

    await using var command = new MySqlCommand(query, connection);
    command.Parameters.AddWithValue("@nim", nim);
    command.Parameters.AddWithValue("@nama", nama);
    command.Parameters.AddWithValue("@jurusan", jurusan);

    int rowsAffected = await command.ExecuteNonQueryAsync();
    Console.WriteLine($"{rowsAffected} baris data berhasil ditambahkan.");
}
```

### code snipet 4

Membaca dan menampilkan seluruh baris data (`SELECT`) menggunakan `MySqlDataReader`.

```csharp
using System;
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
using MySqlConnector;

static async Task UpdateAndDeleteAsync(MySqlConnection connection)
{
    // Memperbarui data
    string updateQuery = "UPDATE mahasiswa SET jurusan = @jurusan WHERE nim = @nim;";
    await using (var updateCmd = new MySqlCommand(updateQuery, connection))
    {
        updateCmd.Parameters.AddWithValue("@jurusan", "Sistem Informasi");
        updateCmd.Parameters.AddWithValue("@nim", "2026001");
        int updatedRows = await updateCmd.ExecuteNonQueryAsync();
        Console.WriteLine($"{updatedRows} baris berhasil diperbarui.");
    }

    // Menghapus data
    string deleteQuery = "DELETE FROM mahasiswa WHERE nim = @nim;";
    await using (var deleteCmd = new MySqlCommand(deleteQuery, connection))
    {
        deleteCmd.Parameters.AddWithValue("@nim", "2026001");
        int deletedRows = await deleteCmd.ExecuteNonQueryAsync();
        Console.WriteLine($"{deletedRows} baris berhasil dihapus.");
    }
}
```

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
