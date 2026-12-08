# Project 1 — Personal Portfolio Website

Tugas Besar 1 Mata Kuliah **Internet dan Teknologi Web (IF25W0107)**, Tahun Akademik 2026/2027.

- Nama : Rayhan Jhody Ramadhan Juliansah
- NIM : 263040089
- Kelas : B
- Program Studi : Teknik Informatika, Universitas Pasundan
- Live : https://rayhanjhody20-prog.github.io/itw2026_project1_263040089/

## Deskripsi

Website portofolio pribadi berbentuk *single page* yang dibangun dengan HTML5 semantik dan CSS3 murni, tanpa JavaScript maupun framework CSS. Navigasi bersifat sticky dan berubah menjadi hamburger menu di layar kecil (mobile-first).

Struktur section:

1. **Hero:** perkenalan diri, tagline singkat, tombol menuju karya, dan foto profil.
2. **About:** latar belakang pendidikan, minat di pengembangan web, dan tujuan karier.
3. **Skills:** empat keahlian utama beserta penjelasannya.
4. **Projects:** tiga karya praktikum lengkap dengan gambar, deskripsi, dan tautan.
5. **Contact:** formulir pesan (nama, email, pesan) serta email dan tautan media sosial.

## Desain

### Palet warna

Palet dibuat agar menyatu dengan dua aset utama: logo "R" yang bernuansa biru-navy dan foto profil yang didominasi merah. Karena itu tema memakai keluarga biru, dan merah cukup muncul dari foto saja.

| Peran | Warna | Dipakai untuk | Alasan |
| :--- | :--- | :--- | :--- |
| Primary | `#0F172A` | Judul utama, tombol utama, footer | Navy gelap yang senada dengan latar logo dan memberi kontras tinggi pada teks |
| Accent | `#2563EB` | Sorotan teks, tautan, efek hover | Biru yang mengikuti warna logo; kontrasnya terhadap putih sekitar 5:1 sehingga terbaca jelas |
| Highlight | `#22D3EE` | Aksen pada latar gelap (footer, hover tombol) | Cyan dari efek cahaya logo; hanya dipakai di atas latar gelap agar tidak sulit dibaca |
| Background Main | `#F8FAFC` | Latar utama halaman | Putih lembut yang tidak menyilaukan dan memberi ruang napas |
| Background Alt | `#E2E8F0` | Latar section selang-seling (Skills, Contact) | Abu kebiruan netral yang memisahkan section tanpa warna baru |
| Surface | `#FFFFFF` | Kartu dan navbar | Membuat kartu terangkat dari latar |
| Text Body | `#334155` | Paragraf dan menu | Abu gelap kebiruan, nyaman dibaca lama dan kontras baik di latar terang |

Warna sebelumnya (hijau emerald `#10B981`) diganti karena tidak selaras dengan logo biru maupun foto merah, dan kontrasnya terhadap latar putih terlalu rendah untuk teks. Semua warna disimpan sebagai CSS Variables di `:root`, sehingga perubahan palet cukup dilakukan di satu tempat.

### Tipografi (Google Fonts)

- **Outfit** untuk heading dan logo: bentuknya geometris dan tegas, cocok untuk kesan modern dan teknis yang selaras dengan logo.
- **Plus Jakarta Sans** untuk teks isi: mudah dibaca di layar kecil dan terasa ramah untuk paragraf panjang.

## Kredit Aset

- **Foto profil (`hero.webp`):** dokumentasi pribadi.
- **Gambar proyek (`project1.webp`, `project2.webp`, `project3.webp`):** tangkapan layar hasil praktikum sendiri.
- **Logo dan favicon (`favicon.png`):** logo "R" bergaya sirkuit, dibuat dengan bantuan Gemini (image generation), dipakai sebagai identitas pribadi.
- **Font:** Google Fonts (Outfit dan Plus Jakarta Sans).

## AI Log

| Tanggal | Tool | Untuk apa | Yang saya ambil |
| :--- | :--- | :--- | :--- |
| 2026-11-27 | Gemini | Memahami struktur folder tugas besar, alur Git/GitHub Pages, dan setup workspace di Spck Editor | Penjelasan konsep dan langkah setup, tidak ada kode |
| 2026-11-30 | Gemini | Penyusunan dokumentasi README, ide palet warna awal, dan pilihan tipografi | Ide struktur README, palet, dan pasangan font; saya sesuaikan sendiri |
| 2026-12-01 | Gemini | Pengecekan struktur HTML5 semantik, perbaikan tag `<body>`, dan tautan kontak | Saran perbaikan, saya tulis ulang sendiri di `index.html` |
| 2026-12-06 | Gemini | Pembuatan aset logo inisial "R" bergaya sirkuit biru-navy untuk favicon dan identitas visual | Hasil gambar logo yang saya simpan dan sesuaikan ukurannya sebagai `favicon.png` |
| 2026-12-08 | Claude | Konsultasi pemilihan ulang palet agar selaras dengan logo biru dan foto merah, serta perapian README | Pilihan warna dan alasannya, lalu saya terapkan sendiri lewat CSS Variables |

## Bonus yang Diklaim

(Isi hanya bonus yang benar-benar sudah ada di kodemu, lengkap dengan lokasinya. Contoh:)
