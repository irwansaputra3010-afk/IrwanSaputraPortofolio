# Project Progress - Personal Portfolio Website

## Tahap 1: Inisialisasi Struktur Proyek
- **Status:** Selesai
- **Detail:**
  - Membuat struktur folder dan file dasar (`index.html`, `css/style.css`, `js/script.js`, `assets/images/`).
  - Membuat kerangka HTML5 sederhana pada `index.html` dengan judul `"Personal Portfolio"`.
  - Menghubungkan file CSS dan JavaScript ke `index.html`.

## Tahap 2: Pembuatan Navbar
- **Status:** Selesai
- **Detail:**
  - Menambahkan navbar pada `index.html` dengan menu `Home`, `About`, `Skills`, `Contact`, dan `Pesan`.
  - Menggunakan tautan anchor (`#home`, `#about`, `#skills`, `#contact`, `#pesan`) menuju `id` bagian yang sesuai.
  - Menambahkan styling navbar pada `css/style.css` menggunakan `display: flex`, `gap`, warna latar, efek `hover`, `position: sticky`, serta penyesuaian responsif untuk layar kecil.

## Tahap 3: Pembuatan Bagian Home
- **Status:** Selesai
- **Detail:**
  - Mengisi bagian `<section id="home">` pada `index.html` dengan nama dan gelar, profesi, ringkasan keahlian, placeholder foto profil, serta tombol menuju `#about` dan `#contact`.
  - Menambahkan styling bagian Home pada `css/style.css` menggunakan Flexbox dan media query agar rapi di layar besar maupun kecil.

## Tahap 4: Pembuatan Bagian About
- **Status:** Selesai
- **Detail:**
  - Mengisi bagian `<section id="about">` pada `index.html` dengan biografi singkat, riwayat pendidikan, pengalaman, minat, dan tujuan.
  - Menambahkan styling bagian About pada `css/style.css` untuk mengatur lebar konten, jarak antar-elemen, serta tipografi yang mudah dibaca.

## Tahap 5: Pembuatan Bagian Skills
- **Status:** Selesai
- **Detail:**
  - Mengisi bagian `<section id="skills">` pada `index.html` dengan 4 kartu kemampuan (HTML5, CSS3, JavaScript, Git & GitHub) beserta tingkat kemampuan dan penjelasan singkat.
  - Menambahkan styling grid responsif (`grid-template-columns: repeat(auto-fit, minmax(210px, 1fr))`) pada `css/style.css` tanpa library ikon eksternal.

## Tahap 6: Pembuatan Bagian Contact
- **Status:** Selesai
- **Detail:**
  - Mengisi bagian `<section id="contact">` pada `index.html` dengan nama, lokasi, nomor telepon (`tel:`), WhatsApp (`https://wa.me/`), email (`mailto:`), serta tautan media sosial (Instagram, Facebook, LinkedIn) menggunakan placeholder yang jelas.
  - Menambahkan styling kartu kontak pada `css/style.css`.

## Tahap 7: Pembuatan Bagian Pesan (WhatsApp)
- **Status:** Selesai
- **Detail:**
  - Mengisi bagian `<section id="pesan">` pada `index.html` dengan formulir berisi input Nama pengirim, Judul pesan, Isi pesan, dan tombol Kirim.
  - Menambahkan styling formulir pada `css/style.css`.
  - Menambahkan validasi input dan pengalihan ke tautan WhatsApp (`https://wa.me/...`) menggunakan `encodeURIComponent` pada `js/script.js` dengan nomor tujuan placeholder.

## Tahap 8: Pemeriksaan Menyeluruh & Status Akhir
- **Status:** Selesai (Tidak ada bug atau error yang ditemukan)
- **Daftar Pengujian:**
  - [x] Semua menu navbar (`Home`, `About`, `Skills`, `Contact`, `Pesan`) terhubung ke `id` bagian yang sesuai.
  - [x] Seluruh bagian (`Home`, `About`, `Skills`, `Contact`, `Pesan`) tampil dengan struktur HTML semantik dan CSS sederhana.
  - [x] Tautan WhatsApp (`https://wa.me/`), telepon (`tel:`), email (`mailto:`), dan media sosial memiliki format yang benar.
  - [x] Validasi formulir Pesan berjalan (kolom wajib diisi) dan menyusun URL WhatsApp dengan `encodeURIComponent`.
  - [x] Path file (`css/style.css` dan `js/script.js`) benar dan tidak ada error sintaks JavaScript.
  - [x] Tata letak responsif pada layar desktop maupun ponsel.
