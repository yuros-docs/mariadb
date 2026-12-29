---
date: 2026-12-27 11:18:00 +0700
title: MariaDB dengan PHP
group:  MariaDB 
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan Koneksi MariaDB dengan PHP
---

## General
PHP bisa terhubung ke MariaDB lewat MySQLi atau PDO.

## Attribute
- Host dan port (bawaan3306)
- Username dan password
- Nama database
  
## Example
### Code Snippet 1
```php
$conn = new mysqli('localhost','app',getenv('DB_PASS'),'perpus');
```

### Code Snippet 2
```php
$conn = new PDO('mysql:host-localhost;dbname=perpus','app',getenv('DB_PASS'));
```

### Code Snippet 3
```php
foreach ($pdo->query('SELECTjudul FROMbuku') as$row){
  echo htmlspecialchars($row['judul']);
}
```

### Code Snippet 4
```php
$stmt = $pdo->prepare('INSERT INTO buku(judul) VALUES(?)');
$stmt->execute(['LaskarPelangi']);
```

### Code Snippet 5
```php
try{
  $pdo = new PDO('mysql:host=localhost;dbname=perpus', 'app', getenv('DB_PASS'));
} catch (PDOException $e) {
    error_log($e->getMessage());
}
```
## Security and Privacy
Jangan tulis password di kode, pakai prepared statement, dan jangan tampilkan error asli ke pengguna.

## Technical Summary
Aplikasi PHP mengirim query ke server MariaDB.

## Specifications
PHP dengan ekstensi mqsqli atau pdo_mysql, dan server MariaDB.

## Compatibility
| Teknologi | Status |
| --- | --- |
| Php MySqLi | Didukung |
| PHP PDO | Didukung |

## Reference
- https://mariadb.com/docs/connectors/other/mariadb-php-connectors-guide
- https://www.php.net/manual/en/mysql.php
