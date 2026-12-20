# SOLEA — PHP Native + MySQL

Project toko sneakers dengan tampilan cream, dibuat mengikuti struktur tabel dari database yang kamu kirim. Tidak menggunakan Laravel atau Composer.

## Isi data database
`database/solea_db.sql` membuat database `db_ecommerce` dan mengisi data contoh:
- distributor dan akun demo
- warna, ukuran EU 38–44, brand Nike/Adidas/New Balance/Converse/Vans/Puma/ASICS
- kategori dan foto
- 10 produk sneakers beserta harga dan stok
- riwayat stok, contoh pembayaran, dan detail pembayaran

**PENTING:** import SQL ini akan DROP lalu membuat ulang tabel-tabel dalam `db_ecommerce`. Jangan jalankan jika database tersebut sudah berisi data penting yang ingin dipertahankan.

## Cara menjalankan
1. Install/jalankan XAMPP. Start **Apache** dan **MySQL**.
2. Extract folder `SOLEA_PHP` ke `C:\xampp\htdocs\`.
3. Buka `http://localhost/phpmyadmin`.
4. Pilih tab Import, pilih `SOLEA_PHP/database/solea_db.sql`, lalu klik Import/Go.
5. Buka `config/koneksi.php`. Default XAMPP: user `root`, password kosong. Sesuaikan jika MySQL kamu berbeda.
6. Buka `http://localhost/SOLEA_PHP/`.

## Halaman
- Toko: `http://localhost/SOLEA_PHP/`
- Detail produk dan bag/keranjang
- Admin: `http://localhost/SOLEA_PHP/admin/login.php`
- Akun demo admin: **admin** / **password**

## Catatan
- Foto produk memakai URL Unsplash sehingga perlu internet untuk menampilkan gambar.
- Keranjang saat ini menggunakan session PHP.
- Checkout/payment gateway belum dibuat. Tabel pembayaran dan detail_pembayaran sudah berisi contoh data untuk dashboard tahap berikutnya.
- Data user demo memakai password hash untuk `password`.
- Struktur database inti mempertahankan nama tabel/kolom dari file SQL kamu; tidak menambah kolom baru.
