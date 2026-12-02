# ☁️ Cloudy Girls — Thrift Fashion Wanita

Cloudy Girls adalah aplikasi toko online untuk jual-beli pakaian thrift (preloved) wanita. Dibangun dengan **PHP native** dan **MySQL**, aplikasi ini punya dua sisi: halaman **pembeli** untuk belanja, dan **dashboard penjual** untuk mengelola toko.

## ✨ Fitur

### Pembeli
- Katalog produk dengan filter kategori dan halaman detail produk
- Registrasi, login, dan **lupa password dengan kode OTP via email**
- **Wishlist** produk favorit
- **Chat** langsung dengan penjual per produk
- **Nego harga**: ajukan penawaran, terima atau tolak counter-offer dari penjual
- **Checkout** dengan dua metode:
  - **Transfer** (BCA / DANA) + upload bukti transfer, ongkir JNE/J&T dihitung otomatis
  - **COD** (diantar atau ambil di toko)
- Riwayat pesanan, **tracking resi** real-time, dan notifikasi
- Memberi **ulasan** dan rating untuk produk yang sudah dibeli
- Edit profil dan foto profil

### Penjual (Admin)
- **Dashboard** ringkasan penjualan (harian, mingguan, bulanan, tahunan)
- Kelola **produk** (tambah, edit, hapus, upload foto)
- Kelola **pesanan**: verifikasi bukti transfer, input resi, ubah status
- Tanggapi **nego harga** (setuju / counter / tolak)
- **Chat** dengan pembeli
- Lihat **ulasan** pelanggan
- **Pengaturan toko**: logo, deskripsi, kontak, Instagram, Google Maps, dan rekening pembayaran

## 🛠️ Teknologi

| Komponen  | Teknologi |
|-----------|-----------|
| Backend   | PHP 8+ (native, `mysqli`) |
| Database  | MySQL / MariaDB |
| Frontend  | HTML, CSS, JavaScript, Bootstrap Icons, Google Fonts |
| API       | [BinderByte](https://binderbyte.com): data wilayah, cek ongkir, dan tracking resi |
| Email     | PHP `mail()` (library PHPMailer 7.1.1 juga disertakan) |
| Server    | Apache dengan `mod_rewrite` |

> Butuh PHP **8.0 atau lebih baru** karena kode memakai `str_starts_with()`.

## 📁 Struktur Folder

```
cloudygrils/
├── index.php            # Landing page / beranda publik
├── .htaccess            # Rewrite rule Apache
├── config/
│   └── koneksi.php      # Koneksi database
├── auth/                # Login, register, logout, lupa password & OTP
├── pages/               # Halaman pembeli (home, detail, wishlist, chat, pesanan, profil, ulasan, notifikasi)
├── transaksi/           # Checkout, proses nego, sukses, tracking
├── penjual/             # Dashboard & manajemen toko untuk penjual
├── ajax/                # Endpoint AJAX (wilayah, ongkir, resi, polling chat)
├── includes/            # Header, footer, sidebar, helper notifikasi
├── asset/               # Gambar statis (logo)
├── uploads/             # File upload (produk, bukti transfer, foto profil, logo toko)
└── PHPMailer/           # Library PHPMailer
```

## 🗄️ Database

Tabel yang dipakai aplikasi:

| Tabel             | Kegunaan |
|-------------------|----------|
| `pembeli`         | Akun pembeli (termasuk `reset_token` & `reset_expired` untuk OTP) |
| `penjual`         | Akun penjual / admin toko |
| `admin`           | Akun admin |
| `produk`          | Data produk (nama, kategori, harga, kondisi, ukuran, foto, status) |
| `pesanan`         | Transaksi, alamat pengiriman, pembayaran, resi, dan status |
| `nego_harga`      | Riwayat penawaran harga |
| `chat`            | Pesan antara pembeli dan penjual per produk |
| `wishlist`        | Produk favorit pembeli |
| `ulasan`          | Rating & ulasan produk |
| `notifikasi`      | Notifikasi untuk pembeli |
| `pengaturan_toko` | Profil toko & info rekening pembayaran |

> ⚠️ File skema SQL belum ada di repo. Disarankan menambahkan `database.sql` (export struktur tabel tanpa data pribadi) supaya proyek mudah dipasang ulang.

### Alur Status Pesanan

```
menunggu → dikonfirmasi / diproses → dikirim → selesai
                    ↘ dibatalkan (mis. bukti transfer ditolak)
```

## 🚀 Instalasi (Lokal)

1. **Clone repo**
   ```bash
   git clone https://github.com/mgrndrabllmypsya/cloudygrils.git
   ```
2. **Pindahkan** folder ke web root, misalnya `htdocs/` (XAMPP) atau `www/` (Laragon).
3. **Buat database** di phpMyAdmin, lalu import skema tabel.
4. **Atur koneksi** di `config/koneksi.php`:
   ```php
   $host = "localhost";
   $user = "root";
   $pass = "";
   $db   = "cloudygirls";
   ```
5. **Atur API key BinderByte**: daftar di [binderbyte.com](https://binderbyte.com), lalu isi `$api_key` di file-file dalam folder `ajax/`.
6. Pastikan **`mod_rewrite`** Apache aktif, dan folder `uploads/` bisa ditulis oleh server.
7. Buka `http://localhost/cloudygrils/` di browser.

> Akun penjual dibuat langsung di tabel `penjual` (password di-hash dengan `password_hash()`). Halaman register hanya membuat akun pembeli.

## 🔐 Catatan Keamanan

- **Jangan commit kredensial.** Simpan password database dan API key di file config terpisah (mis. `config/koneksi.local.php`) yang dimasukkan ke `.gitignore`, atau di environment variable.
- **Jangan commit isi `uploads/`.** Bukti transfer dan foto profil adalah data pribadi pelanggan. Tambahkan ke `.gitignore`:
  ```gitignore
  uploads/*
  !uploads/toko/logo.png
  ```
- Hapus file utilitas debug (`auth/resetpassword.php`, `auth/cek_password.php`) dari server produksi.
- Matikan `display_errors` di server produksi.

## 👥 Tim

Dikembangkan oleh Kelompok **B2** sebagai proyek mata kuliah.

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran. Library PHPMailer menggunakan lisensi LGPL 2.1 (lihat `PHPMailer/LICENSE`).
