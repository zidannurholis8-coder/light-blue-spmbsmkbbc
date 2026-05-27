# 🏫 SMK Budi Bakti Ciwidey — Website SPMB 2026/2027

Landing page resmi untuk **Sistem Penerimaan Murid Baru (SPMB)** SMK Budi Bakti Ciwidey tahun ajaran 2026/2027. Dibangun sebagai halaman statis satu halaman (*single-page*) yang ringan, responsif, dan mudah diakses dari perangkat apapun.

---

## ✨ Fitur

- **Slider Galeri** — Auto-play 4 detik, navigasi manual via dot & swipe gesture mobile
- **Navbar Responsif** — Sticky navbar dengan hamburger menu di mobile
- **Smooth Scroll** — Navigasi antar section tanpa lompatan
- **4 Section Utama** — Keunggulan, Program Keahlian, Program Unggulan, Alur Pendaftaran
- **CTA Banner** — Pengumuman pendaftaran yang menonjol dengan tombol aksi
- **Desain Mobile-First** — Tampilan optimal di smartphone, tablet, dan desktop

---

## 🗂️ Struktur Direktori

```
smk-budi-bakti/
├── index.html                   # File utama halaman web
├── images/
│   ├── logo/
│   │   ├── BBC.png              # Logo SMK Budi Bakti Ciwidey
│   │   ├── BDP.png              # Logo Jurusan BDP
│   │   ├── rpl-logo.png         # Logo Jurusan RPL
│   │   └── DKV.png              # Logo Jurusan DKV
│   ├── gallery/
│   │   ├── GERBANG.jpeg         # Foto gerbang sekolah (slider 1)
│   │   ├── SUASANA.jpeg         # Foto suasana sekolah (slider 2)
│   │   ├── PRESTASI.jpeg        # Foto prestasi siswa (slider 3)
│   │   └── LINGKUNGAN.jpeg      # Foto lingkungan sekolah (slider 4)
│   └── programs/
│       ├── RPL-MODEL.jpeg       # Foto program RPL
│       ├── DKV-MODEL.jpeg       # Foto program DKV
│       ├── BDP-MODEL.jpeg       # Foto program BDP
│       ├── AKADEMIK.jpeg        # Foto program akademik
│       ├── EKSTRAKULIKULER.jpeg # Foto program ekstrakurikuler
│       └── PENGEMBANGAN.jpeg    # Foto program karakter
└── README.md
```

---

## 🚀 Cara Menjalankan

Proyek ini adalah halaman HTML statis murni — **tidak memerlukan build tool, Node.js, atau server khusus**.

### Opsi 1: Buka Langsung di Browser

```bash
# Klik dua kali file index.html
# atau
open index.html       # macOS
start index.html      # Windows
```

> ⚠️ Beberapa browser memblokir font dari Google Fonts saat dibuka via `file://`. Gunakan server lokal untuk hasil terbaik.

### Opsi 2: Gunakan Live Server (Rekomendasi untuk Development)

**Menggunakan VS Code Live Server Extension:**
1. Install ekstensi [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) di VS Code.
2. Klik kanan `index.html` → **Open with Live Server**.
3. Browser otomatis membuka `http://127.0.0.1:5500`.

**Menggunakan Python:**
```bash
# Python 3
python -m http.server 8000

# Buka browser ke http://localhost:8000
```

**Menggunakan Node.js:**
```bash
npx serve .
# Buka browser ke http://localhost:3000
```

---

## 🛠️ Teknologi

| Teknologi | Keterangan |
|---|---|
| **HTML5** | Struktur halaman |
| **Tailwind CSS v4** | Utility-first CSS via CDN Browser Build |
| **Vanilla JavaScript** | Slider, hamburger menu, smooth scroll |
| **Google Fonts** | Nunito & Poppins |
| **SVG Inline** | Ikon dan pola dekoratif hexagonal |

> Tidak ada framework JavaScript, tidak ada npm install, tidak ada proses build — cukup buka dan jalan.

---

## 📐 Struktur Section

| Section | ID | Deskripsi |
|---|---|---|
| Navbar | — | Logo, nama sekolah, navigasi |
| Hero | `#beranda` | Slider galeri + CTA utama |
| Keunggulan | `#keunggulan` | 4 kartu keunggulan sekolah |
| Program Keahlian | `#keahlian` | RPL, DKV, BDP |
| Program Unggulan | `#program` | Akademik, Ekskul, Pengembangan Karakter |
| Pendaftaran | `#pendaftaran` | 5 langkah alur SPMB + banner CTA |
| Footer | — | Logo + media sosial |

---

## 🎨 Panduan Warna

```css
/* Warna Utama */
--biru-brand:    #2563eb;   /* Aksen utama, ikon */
--biru-gelap:    #1d4ed8;   /* Hover state */
--biru-muda:     #bfdbfe;   /* Background kartu, dot */
--ungu-brand:    #5b21b6;   /* Nama sekolah */
--ungu-tombol:   #4f46e5;   /* Tombol CTA */

/* Warna Teks */
--hitam-brand:   #0f0f0f;   /* Teks utama */
--abu-deskripsi: #374151;   /* Teks deskripsi */
```

---

## 🖼️ Panduan Aset Gambar

Untuk hasil terbaik, gunakan gambar dengan spesifikasi berikut:

| Kategori | Resolusi | Format | Ukuran Maks |
|---|---|---|---|
| Logo | 128×128px | PNG (transparan) | 50 KB |
| Slider/Galeri | 1200×600px | JPEG/WebP | 200 KB |
| Program | 800×600px | JPEG/WebP | 150 KB |

**Tips optimasi:**
- Gunakan [Squoosh](https://squoosh.app) atau [TinyPNG](https://tinypng.com) untuk kompresi.
- Format **WebP** direkomendasikan untuk performa lebih baik.
- Pastikan gambar sudah di-crop/fokus sebelum diupload.

---

## 📱 Breakpoint Responsif

| Breakpoint | Lebar | Keterangan |
|---|---|---|
| Mobile | < 768px | 1 kolom, hamburger menu aktif |
| Tablet | 768px – 1024px | 2 kolom grid |
| Desktop | > 1024px | 3–4 kolom grid, desktop nav |

---

## 🔧 Kustomisasi Konten

Semua konten dapat diedit langsung di `index.html`:

### Mengubah Teks CTA / Tagline
Cari bagian `<!-- HERO SECTION -->` dan edit elemen `<h1>` dan `<p>`.

### Menambah/Mengubah Slide
Cari `<!-- Slide 1 -->`, `<!-- Slide 2 -->`, dst. lalu duplikasi dan modifikasi. Jangan lupa tambahkan dot di bagian `id="sliderDots"` dan update variabel `totalSlides` di JavaScript.

```javascript
const totalSlides = 4; // Ganti sesuai jumlah slide
```

### Mengubah Link Media Sosial
Cari bagian `<!-- FOOTER -->` dan ganti `href="#"` dengan URL profil media sosial yang sesuai.

### Mengganti Link "Daftar Sekarang"
Cari semua `href="#"` atau `href="#pendaftaran"` pada tombol CTA dan ganti dengan URL sistem pendaftaran resmi.

---

## 🚢 Deployment

### GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit: SMK Budi Bakti website"
git remote add origin https://github.com/username/smk-budi-bakti.git
git push -u origin main
# Aktifkan GitHub Pages di Settings → Pages → Source: main branch
```

### Netlify (Drag & Drop)
1. Buka [netlify.com](https://www.netlify.com).
2. Drag & drop seluruh folder proyek ke area deploy.
3. Selesai — situs langsung online.

### Hosting Tradisional (cPanel)
1. Kompres seluruh folder menjadi `.zip`.
2. Upload via File Manager di cPanel ke folder `public_html`.
3. Ekstrak file di server.

---

## 📋 Checklist Sebelum Go-Live

- [ ] Semua gambar sudah tersedia dan tidak ada broken image
- [ ] Link "Daftar Sekarang" sudah diarahkan ke URL yang benar
- [ ] Link media sosial di footer sudah diisi
- [ ] Halaman diuji di Chrome, Firefox, Safari, dan Edge
- [ ] Halaman diuji di perangkat mobile (minimal 1 Android + 1 iOS)
- [ ] Tidak ada overflow horizontal di mobile
- [ ] Slider auto-play berjalan normal
- [ ] Semua link navigasi smooth scroll berfungsi
- [ ] Tag `<title>` dan meta description sudah sesuai
- [ ] Gambar sudah dioptimasi (ukuran file tidak terlalu besar)

---

## 👥 Tim

| Peran | Nama |
|---|---|
| Project Owner | SMK Budi Bakti Ciwidey |
| Web Developer | — |
| Desainer | — |
| Content Writer | — |

---

## 📞 Kontak Sekolah

**SMK Budi Bakti Ciwidey**  
Ciwidey, Kabupaten Bandung, Jawa Barat  

---

## 📄 Lisensi

Hak cipta © 2026 SMK Budi Bakti Ciwidey. Seluruh hak dilindungi undang-undang.
