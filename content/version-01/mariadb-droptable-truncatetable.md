---
date: 2026-12-28T19:00:00+07:00
title: "DROP TABLE & TRUNCATE TABLE"
group: "Mariadb"
sorts: 30
terms: "database"
owner: puja rahma andini
description: "Dokumentasi pernyataan DROP TABLE dan TRUNCATE TABLE di MariaDB, mencakup opsi TEMPORARY, IF EXISTS, WAIT/NOWAIT, metadata lock, perilaku replikasi, reset AUTO_INCREMENT, dan 5 contoh kode."
---

## General

Drop Table:
Menghapus definisi tabel, seluruh data, partisi/file serta *trigger* terkait; hak istimewa pengguna pada tabel tidak otomatis terhapus.
Mendukung `TEMPORARY` (agar tabel non-sementara tidak ikut terhapus), `IF EXISTS`, komentar log biner (`/\*COMMENT TO SAVE\*/`), kualifikasi `db\_name.tbl\_name`, serta `WAIT n | NOWAIT`. Opsi `RESTRICT` dan `CASCADE` diterima demi kompatibilitas namun tidak melakukan aksi khusus di MariaDB.
Memicu *implicit commit* (kecuali pada `TEMPORARY`), menunggu *metadata lock* (MDL) bila dipakai sesi lain, dan bersifat *atomic* untuk satu tabel mulai MariaDB 10.6.1. Pada replikasi, `DROP TABLE` pada *primary* umumnya diperlakukan sebagai `DROP TABLE IF EXISTS` di *replica* (bisa diubah lewat `slave-ddl-exec-mode`).

TRUNCATE TABLE
Mengosongkan tabel secara cepat dengan menghapus dan membuat ulang struktur/tabel (bukan baris per baris seperti `DELETE`), memicu *implicit commit*, dan me-reset `AUTO\_INCREMENT`.
Gagal pada tabel InnoDB jika masih direferensikan `FOREIGN KEY` dari tabel lain, serta tidak berlaku pada *view* maupun tabel berversi sistem (gunakan `DELETE HISTORY` untuk riwayat).
Tidak memicu *trigger* `ON DELETE` dan pada log biner/replikasi diperlakukan sebagai DDL (`DROP TABLE` lalu `CREATE TABLE`).

## Attribute
Dokumentasi ini disusun pada tingkat dasar hingga menengah dengan fokus pada penataan komponen semantik HTML (`ul`, `ol`, dan `table`) melalui CSS. Cakupan materinya menggabungkan styling daftar, batas dan jarak tabel, perataan sel, efek visual, serta responsivitas melalui 5 contoh kode dari materi acuan.

## Example
### contoh 1: sintaks lengkap drop tabel
```sql
DROP \[TEMPORARY] TABLE \[IF EXISTS] \[/\*COMMENT TO SAVE\*/]
&#x20; tbl\_name \[, tbl\_name] ...
&#x20; \[WAIT n|NOWAIT]
&#x20; \[RESTRICT | CASCADE];
``` 
### contoh 2 Menghasilkan daftar perintah DROP TABLE IF EXISTS
```
SELECT CONCAT('DROP TABLE IF EXISTS `', TABLE\_SCHEMA, '`.`', TABLE\_NAME, '`;')
FROM information\_schema.TABLES
WHERE TABLE\_SCHEMA = 'mydb'; 
```
### Contoh 3: Sintaks TRUNCATE TABLE
```
TRUNCATE \[TABLE] tbl\_name \[WAIT n | NOWAIT];
```
### Contoh 4: TRUNCATE TABLE gagal karena kendala FOREIGN KEY.
```ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint
(`test`.`child`, CONSTRAINT `1` FOREIGN KEY (`id`) REFERENCES `test`.`parent` (`id`))
```
### Contoh 5: TRUNCATE TABLE dijalankan pada tabel berversi sistem.
```
ERROR 4137 (HY000): Tabel versi sistem tidak mendukung TRUNCATE TABLE
```
## Security and Privacy
Penghapusan tabel atau pengosongan data secara permanen berdampak langsung pada ketersediaan dan integritas data, sehingga hak akses DROP harus dibatasi ketat sesuai prinsip least privilege. Pada lingkungan produksi dan replikasi, kesalahan penulisan nama tabel atau query massal berpotensi menghilangkan catatan audit maupun memicu denial of service akibat antrean metadata lock.

## Technical Summary
Kedua pernyataan mengeksekusi perubahan DDL dengan implicit commit (kecuali DROP TEMPORARY TABLE), berkoordinasi dengan metadata lock antar-sesi, dan mencatat operasi ke binary log; DROP TABLE (sejak MariaDB 10.6.1) menjaga atomisitas penghapusan tabel/trigger saat crash, sedangkan TRUNCATE TABLE melakukan recreate tabel dan reset sekuens tanpa memicu trigger ON DELETE.

## Spesifications
Mengacu pada dialek SQL MariaDB (termasuk catatan atomic drop mulai seri 10.6.1, metadata information\_schema.TABLES, opsi WAIT/NOWAIT, serta perilaku mesin InnoDB/MyISAM/Aria/MyRocks).

## Compability

| Lingkungan / Versi | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| MariaDB 10.6 / 11.x (LTS) | Didukung penuh | `DROP` dan `TRUNCATE` mengikuti perilaku standar |
| MySQL 8.x | Sebagian besar sama | Perhatikan *privilege* dan *foreign key constraint* saat `TRUNCATE` |
| Klien CLI / GUI (`mariadb`, phpMyAdmin) | Didukung penuh | Pastikan memilih *database* aktif sebelum eksekusi |

## Reference
MariaDB Foundation. (n.d.). DROP TABLE. MariaDB Knowledge Base.

MariaDB Foundation. (n.d.). TRUNCATE TABLE. MariaDB Knowledge Base.
