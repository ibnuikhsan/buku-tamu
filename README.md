# Buku Tamu Kampus

## Identitas
- **Nama:** Muhammad Ibnu Ikhsan
- **NIM:** A12.2025.07376
- **Tema:** Buku Tamu / Form Kontak

## Tujuan dan Batas
Aplikasi ini menerima tiga input pengguna (nama, email, dan pesan) melalui metode `POST`, melakukan validasi di sisi server menggunakan PHP, serta menampilkan respons sukses atau daftar kesalahan dengan *encoding* aman (`htmlspecialchars`). Aplikasi belum menyimpan data secara permanen ke database dan belum memiliki fitur pengiriman email.

## Cara Menjalankan
- **Kebutuhan:** XAMPP (Apache 2.4.71, PHP 8.5.13) dengan ekstensi `mbstring` aktif.
- **Lokasi Folder:** `htdocs/minggu10/bukutamu1`
- **URL Proyek:** `http://localhost/minggu10/bukutamu1/index.php`

## Berkas Proyek
- `index.php`: Halaman form input Buku Tamu.
- `style.css`: Pengaturan tampilan responsif dan fokus aksesibilitas form.
- `proses.php`: Penerima kiriman `POST`, validasi sisi server, dan tampilan respons sukses/gagal.
- `latihan.php` & `cek-lingkungan.php`: Berkas latihan dasar PHP dan pemeriksaan ketersediaan ekstensi `mbstring`.
- `README.md`: Dokumentasi proyek dan catatan hasil pengujian.

## Aturan Input
Validasi dijalankan di sisi server (`proses.php`) setelah spasi tepi dihapus menggunakan `trim()`:
- **Nama:** Wajib diisi, maksimal 80 karakter.
- **Email:** Format email valid (`FILTER_VALIDATE_EMAIL`), maksimal 120 karakter.
- **Pesan:** Wajib diisi, maksimal 500 karakter.

## Hasil Uji Aktual (Minggu 9 – Membangun Form)
Pengujian form sisi pengguna menggunakan atribut HTML (`required`, `type="email"`, `for`/`id`) dan tampilan responsif `style.css`.

| ID Uji | Input / Tindakan | Harapan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :---: |
| W9-01 | Kosongkan nama; isi email dan pesan valid; tekan Kirim | Browser menahan submit dan memberi petunjuk pada kolom nama | Submit tertahan oleh browser dengan peringatan bahwa kolom Nama wajib diisi | L |
| W9-02 | Isi nama dan pesan valid; ketik `rani` pada email; tekan Kirim | Browser menahan submit karena format email tidak sesuai | Submit tertahan oleh browser dengan peringatan format alamat email tidak valid | L |
| W9-03 | Klik label Nama, Email, lalu Pesan | Fokus berpindah ke masing-masing kendali input | Setiap klik pada label memindahkan fokus kursor ke kolom input yang sesuai | L |
| W9-04 | Tekan tombol `Tab` secara berurutan sampai tombol Kirim | Urutan fokus wajar dan garis fokus terlihat jelas | Fokus berpindah urut (Nama → Email → Pesan → Kirim) dengan outline oranye terlihat jelas | L |
| W9-05 | Ubah lebar viewport menjadi sekitar 360 piksel | Semua kendali tetap muat tanpa gulir horizontal | Tampilan form menyesuaikan layar sempit dengan rapi tanpa muncul *horizontal scroll* | L |

## Hasil Uji Aktual (Minggu 10 – Menjalankan PHP & Penerima)
Pengujian eksekusi PHP melalui Apache (`localhost`), percabangan variabel di `latihan.php`, halaman tujuan sementara `proses.php`, dan ketersediaan `mbstring`.

| ID Uji | Input / Tindakan | Harapan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :---: |
| W10-01 | Jalankan `latihan.php` dengan `$jumlah = 1` dan `$status = "aktif"` | Tampil "Jumlah pesan: 1" dan "Form siap." | Halaman menampilkan `Jumlah pesan: 1` dan `Form siap.` melalui `localhost` | L |
| W10-02 | Ubah `$jumlah` menjadi `3`, `$status` tetap `"aktif"` | Tampil "Jumlah pesan: 3" dan "Form siap." | Halaman menampilkan `Jumlah pesan: 3` dan `Form siap.` | L |
| W10-03 | Dengan `$jumlah = 3`, ubah `$status` menjadi `"tutup"` | Tampil "Jumlah pesan: 3" dan "Form ditutup." | Cabang `else` berjalan; tampil `Jumlah pesan: 3` dan `Form ditutup.` | L |
| W10-04 | Kirim form `index.php` (Rani, `rani@example.com`, Halo kampus) ke `proses.php` sementara | Browser berpindah ke `proses.php` dan tautan kembali berfungsi | Halaman `proses.php` terbuka menampilkan "Halaman penerima sudah terbuka" dan tautan kembali mengarah ke `index.php` | L |
| W10-05 | Buka `cek-lingkungan.php` melalui `localhost` | Menampilkan versi PHP dan status `mbstring: tersedia` | Tampil `Versi PHP: 8.5.13` dan `mbstring: tersedia` | L |

## Hasil Uji Aktual (Minggu 11 – Membaca POST & Output)

### Uji Versi Satu Kolom (`nama`)
| ID Uji | Input / Tindakan | Harapan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :---: |
| W11-01 | Kirim nama `Rani`, kolom lain valid | Tampil `Nama: Rani` | Halaman respons menampilkan `Nama: Rani` | L |
| W11-02 | Kirim nama dengan spasi tepi (`  Rani  `), kolom lain valid | Spasi tepi hilang; tampil `Nama: Rani` | Fungsi `trim()` menghapus spasi tepi sehingga `$nama` bernilai `Rani` dan tampil `Nama: Rani` | L |
| W11-03 | Buka `proses.php` langsung dari address bar (`GET`) | Permintaan GET ditolak; status `405` | Tampil pesan "Gunakan form untuk mengirim data." dengan status Network `405` | L |
| W11-04 | Ubah sementara `name="nama"` menjadi `name="nama_lengkap"` lalu kirim (setelah dicatat, dipulihkan ke `name="nama"`) | Nilai nama kosong pada versi belajar karena kunci POST tidak cocok | Kunci `$_POST["nama"]` tidak ditemukan sehingga tampil `Nama: ` kosong; setelah dipulihkan ke `name="nama"`, kiriman kembali normal | L |

### Uji Versi Tiga Kolom (`nama`, `email`, `pesan`)
| ID Uji | Input / Tindakan | Harapan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :---: |
| W11-05 | Kirim Nama `Rani`, Email `rani@example.com`, Pesan `Halo kampus` | Nama, email, dan pesan tampil sesuai isian | Ketiga data tampil lengkap di halaman respons dan payload POST terlihat di tab Network | L |
| W11-06 | Kirim pesan `<b>Halo</b>` (nama dan email valid) | Tag terlihat sebagai teks literal; tidak menjadi tebal | Teks `<b>Halo</b>` tampil literal sebagai teks biasa berkat `htmlspecialchars` | L |
| W11-07 | Kirim pesan dua baris (nama dan email valid) | Baris baru tetap terlihat pada respons | Pesan tampil tetap dua baris karena class `.pesan` memakai `white-space: pre-wrap` | L |
| W11-08 | Buka ulang `proses.php` langsung lewat address bar (`GET`) | Permintaan GET tetap ditolak | Akses langsung tetap ditolak dengan pesan "Gunakan form untuk mengirim data." dan status `405` | L |

## Hasil Uji Aktual (Minggu 12 – Validasi Server & Pengujian Batas)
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
- **Gejala:** Browser menampilkan halaman `404 Not Found` (*The requested URL was not found on this server*) saat mencoba membuka proyek.
- **Penyebab:** Alamat URL yang dibuka (`buku-tamu`) tidak sesuai dengan nama folder proyek yang sebenarnya di dalam `htdocs` (`minggu10/bukutamu1`).
- **Perubahan:** Menyesuaikan alamat URL di browser mengarah ke folder `minggu10/bukutamu1` (`http://localhost/minggu10/bukutamu1/index.php`).
- **Hasil Uji Ulang:** Halaman form `index.php` tampil normal dan seluruh skenario pengujian berhasil dijalankan.

## Luaran Akhir
- **Link Repository:** (https://github.com/ibnuikhsan/buku-tamu)
- **Tautan Video Demonstrasi:** [Isi tautan video maksimal 3 menit]