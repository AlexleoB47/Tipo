# Tipo (versi database) – Panduan Pemasangan

Cukup dilakukan SEKALI oleh pemilik aplikasi. Setelah ini, setiap toko hanya perlu daftar di aplikasi, tanpa memasang apa pun.

## 1. Buat database (Supabase, gratis untuk mulai)
1. Daftar di supabase.com, klik **New project**. Pilih region **Singapore**. Simpan kata sandi database.
2. Buka **SQL Editor** > **New query**. Buka file `schema.sql`, salin SELURUH isinya, tempel, klik **Run**. Harus muncul "Success". (Jalankan sekali saja.)
3. Buka **Authentication > Providers > Email**. Untuk mulai mudah, matikan **Confirm email** (pengguna bisa langsung masuk). Bila dibiarkan nyala, pengguna harus klik tautan di email dulu.
4. Buka **Project Settings > API**. Catat **Project URL** dan **anon / publishable key**.

## 2. Hubungkan aplikasi
Buka `config.js` di folder aplikasi, isi:
```
window.TBJP = { supabaseUrl: "https://xxxx.supabase.co", anonKey: "kunci-anon-anda" };
```
(Kunci anon memang boleh terlihat; data tetap aman karena tabel tertutup dan hanya bisa diakses lewat fungsi yang memeriksa keanggotaan toko.)

## 3. Pasang aplikasi di internet
Unggah seluruh isi folder aplikasi ke hosting statis gratis: Cloudflare Pages, Netlify, atau GitHub Pages. Buka alamatnya di HP, lalu "Tambah ke Layar Utama".
Di Supabase, **Authentication > URL Configuration**, isi Site URL dengan alamat aplikasi (dipakai tautan reset kata sandi).

## 4. Cara pakai
- **Pemilik**: Daftar dengan email > Buat Toko Baru. Satu akun bisa punya banyak toko (menu Akun > Toko Saya).
- **Staf / pemilik tambahan**: Akun > Anggota Toko > Buat Kode Undangan > kirim lewat WhatsApp. Orangnya daftar di aplikasi, pilih Gabung, masukkan kode (sekali pakai, 7 hari).
- Cabut akses: Akun > Anggota Toko > Atur > Nonaktifkan.
- Toko wajib punya minimal satu pemilik aktif.

## Catatan penting
- Data toko lama di Google Sheets BELUM bisa diimpor otomatis. Mulai toko baru dengan Master Barang dan stok awal dari menu Gudang.
- Paket gratis Supabase "tidur" bila 1 minggu tidak dipakai; untuk toko sungguhan gunakan paket berbayar dan aktifkan backup.
- Aturan yang dipakai: barang mati = tidak bergerak 60 hari; nilai stok memakai harga pokok rata-rata; belum ada tutup buku.
