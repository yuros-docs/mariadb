| | |
|---|---|
| **date** | 2026-12-24T09:00:00+07:00 |
| **title** | Koneksi MariaDB dengan Java |
| **group** | MariaDB |
| **sorts** | 6 |
| **terms** | programing |
| **owner** | Selly Chandra Kirana |
| **description** | Ringkasan koneksi database MariaDB dari aplikasi Java menggunakan MariaDB Connector/J beserta 5 contoh kode. |

## General

Untuk menghubungkan aplikasi Java ke database MariaDB atau MySQL, digunakan **MariaDB Connector/J**. Driver ini memakai standar API JDBC bawaan Java dan bersifat *Type 4* (murni Java), sehingga tidak butuh instalasi driver tambahan.

## Attribute

* **Protokol URL:** `jdbc:mariadb://host:3306/nama_database`
* **Default Port:** `3306`
* **Class Utama:** `DriverManager`, `Connection`, `PreparedStatement`, `ResultSet`
* **Connection Pool:** `MariaDbDataSource` dan `MariaDbPoolDataSource`
* **Opsi Koneksi:** `sslMode` (enkripsi TLS/SSL: `trust`, `verify-ca`, `verify-full`, `allow`), `serverSslCert`, `permitMysqlScheme`, dan `useBatchMultiSend`

## Example

### 1. Instalasi Dependency (Gradle)
```gradle
dependencies {
    implementation 'org.mariadb.jdbc:mariadb-java-client:4.0.0'
}
```

### 2. Koneksi Dasar dengan `DriverManager`
```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class KoneksiMariaDB {
    public static void main(String[] args) {
        String url = "jdbc:mariadb://127.0.0.1:3306/shop";
        String user = "root";
        String pass = "password";

        try (Connection conn = DriverManager.getConnection(url, user, pass)) {
            System.out.println("Koneksi berhasil!");
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

### 3. Ambil Data dengan `SELECT` (`PreparedStatement`)
```java
import java.sql.*;

String sql = "SELECT id, name, price FROM products WHERE price < ?";
try (Connection conn = DriverManager.getConnection(url, user, pass);
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setDouble(1, 50.0);
    ResultSet rs = ps.executeQuery();
    while (rs.next()) {
        System.out.println(rs.getString("name") + ": " + rs.getDouble("price"));
    }
}
```

### 4. Tambah Data dengan `INSERT`
```java
String sql = "INSERT INTO orders (product_id, quantity) VALUES (?, ?)";
try (Connection conn = DriverManager.getConnection(url, user, pass);
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setInt(1, 2);
    ps.setInt(2, 1);
    int rows = ps.executeUpdate();
    System.out.println("Data masuk: " + rows + " baris");
}
```

### 5. Koneksi dengan Connection Pool (`MariaDbPoolDataSource`)
```java
import org.mariadb.jdbc.MariaDbPoolDataSource;
import java.sql.Connection;

MariaDbPoolDataSource pool = new MariaDbPoolDataSource();
pool.setUrl("jdbc:mariadb://127.0.0.1:3306/shop");
pool.setUser("shop_app");
pool.setPassword("app-password");

try (Connection conn = pool.getConnection()) {
    System.out.println("Koneksi dari pool aktif!");
}
```

## Security and Privacy

* **Cegah SQL Injection:** Gunakan `PreparedStatement` dengan placeholder `?`, jangan gabung input user langsung ke string query SQL.
* **Enkripsi Koneksi (TLS/SSL):** Di Connector/J 4.0, TLS sudah aktif secara default (`sslMode=verify-full`). Untuk konfigurasi lain, atur opsi `sslMode` (`trust`, `verify-ca`, `verify-full`, atau `allow`) dan `serverSslCert`.
* **Kredensial:** Jangan simpan password database langsung di kode yang diunggah ke GitHub; gunakan environment variable.

## Technical Summary

* **Jenis Driver:** Type 4 JDBC Driver (pure Java).
* **Lisensi:** LGPL 2.1 atau lebih baru (`LGPL-2.1-or-later`).
* **Logging:** Memakai SLF4J jika terpasang di proyek, atau bawaan JDK logger jika tidak.
* **Dependensi:** Connector/J 4.0 tidak punya dependensi wajib (Unix domain socket dan Windows named pipe memakai implementasi bawaan JDK).

## Spesifications

* **Rilis Terbaru:** MariaDB Connector/J 4.0.0 (stabil / GA, rilis 21 Oktober 2026).
* **Perubahan Utama di 4.0:** Minimum runtime Java 17, TLS aktif secara default, dan dukungan streaming untuk kolom LOB (`BLOB`/`TEXT`) besar.
* **Cabang Maintenance:** Untuk aplikasi di Java 8 atau Java 11, gunakan seri 3.5 (terbaru: 3.5.11).

## Compability

| Versi Java | Seri Connector/J | Versi JDBC | Server Database |
|---|---|---|---|
| Java 25, 21, 17 | 4.0 (terbaru: 4.0.0) | JDBC 4.5 | Semua versi MariaDB & MySQL |
| Java 25, 21, 17, 11, 8 | 3.5 (terbaru: 3.5.11), 3.4, 3.3 | JDBC 4.5 | Semua versi MariaDB & MySQL |

## Reference

* MariaDB Corporation. (2026). *About MariaDB Connector/J Guide*. MariaDB Documentation. https://mariadb.com/docs/connectors/mariadb-connector-j/about-mariadb-connector-j
* MariaDB Corporation. (2026). *Connector/J 4.0.0 Release Notes*. MariaDB Documentation. https://mariadb.com/docs/release-notes/connectors/java/4.0/4.0.0
