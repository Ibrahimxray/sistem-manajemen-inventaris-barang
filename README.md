# StokKu — Sistem Manajemen Inventaris Barang

Aplikasi web **Sistem Manajemen Inventaris Barang** berbasis **HTML5 Semantik, CSS3 Native (Vanilla), PHP Native, dan MySQL (`mysqli`)** untuk tugas proyek mata kuliah **Pemrograman Web Dasar**.

Aplikasi ini mencatat master data barang, kategori barang, mutasi **stok masuk / keluar**, dan status ketersediaan barang (**Tersedia**, **Menipis**, **Habis**) secara otomatis.

## Fitur Utama

- **Antarmuka HTML5 Semantik & CSS3 Native**: Menggunakan `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, dan `<footer>`. Tata letak responsif dengan CSS Flexbox, CSS Grid, dan Media Queries tanpa Bootstrap/Tailwind.
- **Autentikasi & Hak Akses**: Register, Login, dan Logout berbasis `$_SESSION` dengan enkripsi `password_hash()` dan `password_verify()`, `session_regenerate_id(true)`, serta pembagian peran:
  - **Admin Gudang (`admin`)**: Akses penuh CRUD barang, kategori, catat & batalkan transaksi stok.
  - **Staf Gudang (`user`)**: Melihat stok barang, kategori, riwayat transaksi, dan mencatat stok masuk/keluar.
- **CRUD Lengkap pada 4 Tabel Berelasi**:
  - `kategori`: Kode unik, nama, deskripsi (dilindungi agar kategori yang masih dipakai barang tidak terhapus).
  - `barang`: Kode unik barang, relasi ke `kategori`, satuan, stok, batas stok minimum, lokasi rak, foto barang, dan status ketersediaan otomatis (`Tersedia` / `Menipis` / `Habis`).
  - `transaksi_stok`: Pencatatan stok **masuk** dan **keluar** lengkap dengan `stok_sebelum`, `stok_sesudah`, tanggal transaksi, petugas pencatat, dan transaksi database (`FOR UPDATE`) agar stok tidak pernah minus.
  - `users`: Akun admin dan staf gudang.
- **Pencarian, Filter & Pengurutan**: Query SQL `LIKE` (kode, nama, spesifikasi, lokasi rak, keterangan transaksi), filter kategori, filter status ketersediaan, filter jenis transaksi (`masuk`/`keluar`), dan pengurutan stok/nama/terbaru.
- **Upload Foto Barang**: Validasi ekstensi (`jpg`, `jpeg`, `png`, `webp`), validasi MIME type asli (`finfo`), batas ukuran maks. 2 MB, penamaan file acak aman, pratinjau langsung di form, serta penghapusan otomatis foto lama saat diganti atau barang dihapus.
- **Keamanan Dasar**: Prepared Statements (`mysqli`) di seluruh query dinamis, `htmlspecialchars()` melalui helper `e()` untuk mencegah XSS, proteksi CSRF token pada seluruh form `POST`, dan penghapusan khusus metode `POST`.

## Struktur Direktori

```text
inventaris-barang/
├── assets/
│   ├── css/
│   │   └── style.css          # Styling CSS3 native responsif (Grid, Flexbox, Media Queries)
│   └── uploads/               # Folder penyimpanan foto barang yang diunggah
├── config/
│   └── koneksi.php            # Koneksi mysqli & helper keamanan/status/upload
├── auth/
│   ├── login.php              # Halaman login
│   ├── register.php           # Halaman registrasi staf
│   └── logout.php             # Proses logout & pembersihan session
├── pages/
│   ├── dashboard.php          # Dashboard (Barang, Kategori, Riwayat Stok)
│   ├── tambah.php             # Tambah Barang, Kategori, atau Catat Stok Masuk/Keluar
│   ├── edit.php               # Edit Data Barang atau Kategori
│   └── hapus.php              # Hapus Barang, Kategori, atau Batalkan Transaksi (POST + CSRF)
├── database.sql               # Skema database & data awal (seed)
├── index.php                  # Halaman daftar barang publik & filter stok
└── README.md                  # Dokumentasi proyek
```

## Cara Instalasi di Localhost

### Menggunakan XAMPP

1. Salin folder `inventaris-barang` ke `C:\xampp\htdocs\inventaris-barang`.
2. Buka **XAMPP Control Panel**, lalu jalankan **Apache** dan **MySQL**.
3. Buka `http://localhost/phpmyadmin`, pilih tab **Import**, unggah file `database.sql`, lalu klik **Go / Kirim**.
   - Database `inventaris_stokku` beserta 4 tabel berelasi dan data awal akan dibuat otomatis.
4. Sesuaikan kredensial database pada `config/koneksi.php` bila diperlukan (secara default proyek ini memakai **port `3307`**):
   ```php
   define('DB_HOST', '127.0.0.1');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_NAME', 'inventaris_stokku');
   define('DB_PORT', 3307); // Ubah ke 3306 jika MySQL Anda memakai port standar
   ```
5. Akses aplikasi di browser:
   - `http://localhost/inventaris-barang/`

### Menggunakan Laragon

1. Salin folder `inventaris-barang` ke `C:\laragon\www\inventaris-barang`.
2. Klik **Start All** pada Laragon.
3. Impor `database.sql` melalui phpMyAdmin / HeidiSQL / TablePlus.
4. Pastikan `DB_PORT` di `config/koneksi.php` sesuai dengan port MySQL Laragon Anda (umumnya `3306` atau `3307`).
5. Akses `http://localhost/inventaris-barang/` atau `http://inventaris-barang.test/`.

## Akun Demo

| Peran | Username | Password | Hak Akses |
| :--- | :--- | :--- | :--- |
| **Admin Gudang** | `admin` | `admin123` | CRUD penuh Barang, Kategori, Catat & Batalkan Transaksi Stok |
| **Staf Gudang** | `budi` | `user123` | Lihat inventaris & kategori, catat transaksi stok masuk/keluar |

> Akun staf baru juga dapat didaftarkan melalui halaman **Daftar** (`auth/register.php`).

## Catatan Foto Contoh

Dua foto contoh (`monitor-ips.jpg` dan `tinta-printer.jpg`) sudah disertakan di `assets/uploads/`. Barang lainnya menampilkan placeholder kategori bersih dan dapat diunggah fotonya langsung melalui tombol **Edit** di panel admin untuk menguji fitur upload gambar.

## Skema Database

- `users`: Akun pengguna (`admin` & `user`) dengan password bcrypt.
- `kategori`: Master kategori barang (`kode_kategori` & `nama_kategori` unik).
- `barang`: Master barang berelasi ke `kategori.id` (`ON DELETE RESTRICT`).
- `transaksi_stok`: Riwayat stok masuk/keluar berelasi ke `barang.id` (`ON DELETE CASCADE`) dan `users.id` (`ON DELETE SET NULL`).
