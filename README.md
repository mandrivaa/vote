# Aplikasi E-Voting

Aplikasi pemilihan berbasis PHP dan MySQL/MariaDB. Pemilih dapat melihat profil kontestan dan memberikan satu suara untuk setiap kategori selama periode pemungutan suara aktif. Admin dapat memantau hasil dan mengelola periode.

## Teknologi

- PHP dengan PDO
- MySQL atau MariaDB
- Apache (disarankan menggunakan XAMPP)
- Bootstrap 5 dan Bootstrap Icons dari CDN

Aplikasi ini tidak memakai API key. Font, CSS Bootstrap, dan ikon dimuat dari CDN sehingga koneksi internet diperlukan untuk menampilkan aset tersebut.

## Menjalankan aplikasi

1. Pasang dan jalankan **Apache** serta **MySQL** melalui XAMPP.
2. Letakkan folder proyek di `D:\xampp\htdocs\vote-main`.
3. Buat database bernama `db_voting`, lalu impor file `database/db_voting.sql` melalui phpMyAdmin.
4. Sesuaikan host, nama pengguna, kata sandi, dan nama database di `config/koneksi.php` dengan pengaturan MySQL lokal.
5. Buka `http://localhost/vote-main/`.

Dump SQL menyertakan contoh data kontestan, pemilih, suara, dan periode. Periode contoh mungkin sudah berakhir; admin harus membuat atau mengaktifkan periode dengan tanggal yang berlaku agar pemilih dapat memberikan suara.

## Panduan pemilih

1. Dari halaman utama, buka **Masuk**. Pemilih baru dapat memilih **Daftar di sini** untuk membuat akun. Akun yang didaftarkan memiliki peran pemilih.
2. Masuk dengan alamat email dan kata sandi terdaftar.
3. Buka menu **Bilik Suara**.
4. Periksa foto, nomor, kategori, nama, dan instansi kontestan. Buka detail profil bila ingin membaca visi dan misi.
5. Klik **Pilih Kandidat Ini**, lalu setujui konfirmasi. Suara yang sudah disimpan tidak dapat diubah.
6. Setelah berhasil, aplikasi membuka halaman **Klasemen**.

Pemilih hanya dapat memberikan satu suara pada setiap kategori. Tombol voting hanya tersedia saat periode berstatus **Aktif** dan waktu sekarang berada di antara waktu mulai dan selesai. Jika periode belum dibuka atau sudah ditutup, hubungi admin.

## Panduan admin

Masuk menggunakan akun yang memiliki peran `admin`, lalu buka **Panel Admin**. Admin dapat melihat ringkasan hasil dan mengelola periode voting. Untuk memasukkan kontestan, buka halaman **Kontestan** lalu klik **Tambah Kontestan**. Isi nomor peserta, nama, kategori, instansi, foto, deskripsi, visi, dan misi. Pastikan tanggal periode benar sebelum mengaktifkannya.

Data SQL menyediakan akun contoh `admin@voting.com`, tetapi dump hanya menyimpan hash kata sandi, bukan kata sandi teks. Gunakan kredensial admin yang diberikan pengelola proyek. Jika tidak tersedia, reset kata sandi melalui proses administrasi database yang aman; jangan menebak kata sandi atau membagikan hash.

Foto kontestan disimpan di `uploads/`. Form tambah kontestan menerima JPG, JPEG, PNG, atau WEBP hingga 2 MB.

## Struktur folder

```text
admin/       Halaman pengelolaan admin
assets/css/  Tema dan gaya aplikasi
auth/        Login, registrasi, dan logout
config/      Konfigurasi koneksi database
database/    Dump database SQL
pages/       Halaman publik, detail, klasemen, dan voting
proses/      Proses penyimpanan suara
uploads/     Foto kontestan yang diunggah
index.php    Pintu masuk aplikasi
```

## Tabel database

- `users`: akun pemilih dan admin.
- `kontestan`: profil kontestan dan nama file fotonya.
- `periode_voting`: jadwal dan status periode.
- `voting`: suara, pemilih, kontestan, kategori, dan waktu pemberian suara.
