# Buku Tamu Kampus

## Identitas
- Nama: Muhammad Ibnu Ikhsan
- NIM: A12.2025.07376
- Tema: Buku Tamu / Form Kontak

## Tujuan dan Batas
Aplikasi ini menerima tiga input pengguna (nama, email, dan pesan) melalui metode `POST`, melakukan validasi di sisi server menggunakan PHP, serta menampilkan respons sukses atau daftar kesalahan dengan *encoding* aman (`htmlspecialchars`). Aplikasi belum menyimpan data secara permanen ke database dan belum memiliki fitur pengiriman email.

## Cara Menjalankan
- Kebutuhan: XAMPP (Apache 2.4.71, PHP 8.5.13) dengan ekstensi `mbstring` aktif.
- Lokasi Folder: `htdocs/minggu10/bukutamu1`
- URL Proyek: `http://localhost/mingu10/bukutamu1/index.php`

## Berkas Proyek
- `index.php`: Halaman form input Buku Tamu.
- `style.css`: Pengaturan tampilan responsif dan fokus aksesibilitas form.
- `proses.php`: Penerima kiriman `POST`, validasi sisi server, dan tampilan respons sukses/gagal.
- `latihan.php` & `cek-lingkungan.php`: Berkas latihan dasar PHP dan pemeriksaan ketersediaan ekstensi `mbstring`.
- `README.md`: Dokumentasi proyek dan catatan hasil pengujian.

## Aturan Input
Validasi dijalankan di sisi server (`proses.php`) setelah spasi tepi dihapus menggunakan `trim()`:
- Nama: Wajib diisi, maksimal 80 karakter.
- Email: Format email valid (`FILTER_VALIDATE_EMAIL`), maksimal 120 karakter.
- Pesan: Wajib diisi, maksimal 500 karakter.

## Hasil Uji Aktual (Minggu 12)
Pengujian validasi server dilakukan dengan menonaktifkan validasi browser sementara (`novalidate` dan pelepasan `maxlength` pada `index.php`), lalu memulihkannya kembali setelah pengujian selesai.

| ID Uji | Input / Tindakan | Harapan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :---: |
| W12-01 | Nama: `Rani`, Email: `rani@example.com`, Pesan: `Halo kampus` | Sukses, 3 nilai tampil sesuai isian, status `200` | Halaman "Data berhasil diterima" tampil dengan ketiga data sesuai isian, status Network `200` | L |
| W12-02 | Nama hanya spasi, email dan pesan valid | Nama ditolak, status `422` | Nama ditolak setelah `trim()`, tampil "Nama wajib diisi, maksimal 80 karakter.", status Network `422` | L |
| W12-03 | Email: `rani@`, nama dan pesan valid | Email ditolak, status `422` | Email ditolak, tampil "Email belum valid atau terlalu panjang.", status Network `422` | L |
| W12-04 | Pesan kosong/spasi, nama dan email valid | Pesan ditolak, status `422` | Pesan ditolak setelah `trim()`, tampil "Pesan wajib diisi, maksimal 500 karakter.", status Network `422` | L |
| W12-05a | Nama 80 huruf `A`, email dan pesan valid | Lolos batas panjang, status `200` | Data berhasil diterima dan ditampilkan, status Network `200` | L |
| W12-05b | Nama 81 huruf `A`, email dan pesan valid | Ditolak (> 80 karakter), status `422` | Ditolak dengan pesan "Nama wajib diisi, maksimal 80 karakter.", status Network `422` | L |
| W12-06a | Pesan 500 huruf `A`, nama dan email valid | Lolos batas panjang, status `200` | Data berhasil diterima dan ditampilkan, status Network `200` | L |
| W12-06b | Pesan 501 huruf `A`, nama dan email valid | Ditolak (> 500 karakter), status `422` | Ditolak dengan pesan "Pesan wajib diisi, maksimal 500 karakter.", status Network `422` | L |
| W12-07a | Email valid 120 karakter (`60a@55b.com`), lainnya valid | Lolos batas panjang, status `200` | Data berhasil diterima dan ditampilkan, status Network `200` | L |
| W12-07b | Email valid 121 karakter (`60a@56b.com`), lainnya valid | Ditolak (> 120 karakter), status `422` | Ditolak dengan pesan "Email belum valid atau terlalu panjang.", status Network `422` | L |
| W12-08 | Pesan: `<b>Halo</b>`, nama dan email valid | Tag tampil literal (tidak tebal), status `200` | Teks `<b>Halo</b>` tampil apa adanya sebagai teks biasa berkat `htmlspecialchars`, status Network `200` | L |
| W12-09 | Akses langsung `proses.php` via address bar (`GET`) | Metode ditolak, status `405` | Tampil pesan "Gunakan form untuk mengirim data.", status Network `405` | L |
| W12-10 | Gabungan: nama spasi, email `rani@`, pesan `Halo` | Tampil 2 pesan kesalahan sekaligus, status `422` | Tampil daftar 2 kesalahan (Nama dan Email) sekaligus tanpa pesan sukses, status Network `422` | L |

## Perbaikan
- Gejala: Browser menampilkan halaman `404 Not Found` (*The requested URL was not found on this server*) saat mencoba membuka proyek.
- Penyebab: Alamat URL yang dibuka (`buku-tamu`) tidak sesuai dengan nama folder proyek yang sebenarnya di dalam `htdocs` (`bukutamu1`).
- Perubahan: Menyesuaikan alamat URL di browser mengarah ke folder `bukutamu1` (`http://localhost/minggu10/bukutamu1/index.php`).
- Hasil Uji Ulang: Halaman form `index.php` tampil normal dan seluruh skenario pengujian berhasil dijalankan.

## Luaran Akhir
- Tautan Repository:[Isi tautan repository Git]
- Tautan Video Demonstrasi: [Isi tautan video maksimal 3 menit]