# Product Requirements Document (PRD)
## Website SPMB — SMK Budi Bakti Ciwidey
**Versi:** 1.0  
**Tanggal:** Mei 2026  
**Status:** Draft  

---

## 1. Latar Belakang

SMK Budi Bakti Ciwidey membutuhkan sebuah landing page digital untuk mendukung proses Sistem Penerimaan Murid Baru (SPMB) tahun ajaran 2026/2027. Website ini berfungsi sebagai wajah digital sekolah sekaligus pintu masuk utama bagi calon siswa dan orang tua untuk mendapatkan informasi serta melakukan pendaftaran.

---

## 2. Tujuan Produk

- Mempermudah calon siswa dan orang tua mengakses informasi sekolah secara online.
- Meningkatkan jumlah pendaftar melalui pengalaman digital yang modern dan mudah digunakan.
- Menampilkan identitas, keunggulan, dan program sekolah secara profesional.
- Menyediakan panduan alur pendaftaran SPMB yang jelas dan terstruktur.

---

## 3. Target Pengguna

| Segmen | Deskripsi |
|---|---|
| Calon Siswa | Lulusan SMP/MTs berusia 14–16 tahun yang mencari sekolah menengah kejuruan. |
| Orang Tua/Wali | Pengambil keputusan utama dalam pemilihan sekolah anak. |
| Guru BK SMP | Konselor sekolah yang merekomendasikan SMK kepada siswanya. |
| Masyarakat Umum | Pihak yang ingin mengetahui profil SMK Budi Bakti Ciwidey. |

---

## 4. Ruang Lingkup

### 4.1 Dalam Ruang Lingkup (In Scope)

- Landing page statis satu halaman (single-page application).
- Navigasi responsif dengan hamburger menu untuk mobile.
- Slider/carousel gambar galeri sekolah.
- Informasi keunggulan sekolah.
- Informasi tiga program keahlian.
- Informasi tiga program unggulan.
- Alur pendaftaran SPMB (5 langkah).
- Call-to-action (CTA) pendaftaran.
- Footer dengan tautan media sosial.

### 4.2 Di Luar Ruang Lingkup (Out of Scope)

- Sistem pendaftaran online (form registrasi, upload berkas, login).
- CMS (Content Management System) untuk pengelolaan konten.
- Dashboard admin.
- Integrasi database.
- Fitur multi-bahasa.

---

## 5. Fitur & Persyaratan Fungsional

### 5.1 Navigasi

**FR-NAV-01:** Navbar harus sticky (tetap di atas saat scroll).  
**FR-NAV-02:** Logo dan nama sekolah harus selalu terlihat.  
**FR-NAV-03:** Menu navigasi menampilkan: Beranda, Keahlian, Program, Pendaftaran.  
**FR-NAV-04:** Di layar mobile (<768px), menu navigasi harus dilipat dalam hamburger menu.  
**FR-NAV-05:** Klik link navigasi harus melakukan smooth scroll ke section yang dituju.  
**FR-NAV-06:** Menu mobile harus tertutup otomatis saat link diklik atau area di luar menu disentuh.  

### 5.2 Hero Section

**FR-HERO-01:** Menampilkan badge label "SMPB 2026/2027".  
**FR-HERO-02:** Menampilkan tagline utama dan sub-tagline sekolah.  
**FR-HERO-03:** Menampilkan dua tombol CTA: "Daftar Sekarang" dan "Pelajari Lebih Lanjut".  
**FR-HERO-04:** Slider gambar harus auto-play setiap 4 detik.  
**FR-HERO-05:** Slider harus mendukung navigasi manual via dot indicator.  
**FR-HERO-06:** Slider harus mendukung swipe gesture di perangkat mobile.  
**FR-HERO-07:** Slider menampilkan minimal 4 slide (Gerbang, Suasana, Prestasi, Lingkungan).  

### 5.3 Keunggulan Sekolah

**FR-UNGGULAN-01:** Menampilkan 4 kartu keunggulan: Pendidikan Berkualitas, Guru Profesional, Prestasi Unggul, Fasilitas Lengkap.  
**FR-UNGGULAN-02:** Setiap kartu memiliki ikon, judul, dan deskripsi singkat.  
**FR-UNGGULAN-03:** Layout grid responsif: 1 kolom di mobile, 2 kolom di tablet, 4 kolom di desktop.  

### 5.4 Program Keahlian

**FR-KEAHLIAN-01:** Menampilkan 3 program keahlian: RPL (Perangkat Lunak & Gim), DKV (Desain Komunikasi Visual), BDP (Bisnis Ritel & Pemasaran).  
**FR-KEAHLIAN-02:** Setiap program menampilkan gambar, nama program, dan deskripsi.  
**FR-KEAHLIAN-03:** Layout grid responsif: 1 kolom di mobile, 3 kolom di desktop.  

### 5.5 Program Unggulan

**FR-PROGRAM-01:** Menampilkan 3 program unggulan: Akademik, Ekstrakulikuler, Pengembangan Karakter.  
**FR-PROGRAM-02:** Setiap program menampilkan gambar dan deskripsi.  
**FR-PROGRAM-03:** Layout grid responsif: 2 kolom gambar+teks di mobile, 3 kolom di desktop.  

### 5.6 Alur Pendaftaran

**FR-ALUR-01:** Menampilkan 5 langkah pendaftaran secara berurutan.  
**FR-ALUR-02:** Setiap langkah memiliki ikon, judul, dan deskripsi.  
**FR-ALUR-03:** Menampilkan banner CTA "Pendaftaran SPMB 2026/2027 Telah Dibuka".  
**FR-ALUR-04:** Tombol "Daftar Sekarang" pada banner harus terlihat jelas dan dapat diklik.  

### 5.7 Footer

**FR-FOOTER-01:** Menampilkan logo dan nama sekolah.  
**FR-FOOTER-02:** Menampilkan ikon media sosial: Facebook, Instagram, YouTube.  
**FR-FOOTER-03:** Ikon media sosial harus memiliki hover effect.  

---

## 6. Persyaratan Non-Fungsional

### 6.1 Performa

| Metrik | Target |
|---|---|
| First Contentful Paint (FCP) | < 2 detik pada koneksi 4G |
| Largest Contentful Paint (LCP) | < 3 detik |
| Ukuran halaman total | < 3 MB |
| Lighthouse Performance Score | ≥ 80 |

### 6.2 Responsivitas

| Breakpoint | Ukuran Layar | Perangkat Target |
|---|---|---|
| Mobile | < 768px | Smartphone |
| Tablet | 768px – 1024px | iPad, tablet Android |
| Desktop | > 1024px | Laptop, PC |

### 6.3 Kompatibilitas Browser

- Google Chrome (versi 2 terakhir)
- Mozilla Firefox (versi 2 terakhir)
- Safari (versi 2 terakhir)
- Microsoft Edge (versi 2 terakhir)
- Chrome Mobile di Android

### 6.4 Aksesibilitas

- Semua gambar harus memiliki atribut `alt` yang deskriptif.
- Kontras warna teks terhadap latar belakang minimum 4.5:1 (WCAG AA).
- Elemen interaktif (tombol, link) harus memiliki minimum ukuran sentuh 44×44px.

### 6.5 SEO Dasar

- Tag `<title>` dan `<meta description>` terisi.
- Struktur heading hierarkis (H1 → H2).
- URL yang ramah mesin pencari.

---

## 7. Desain & Identitas Visual

### 7.1 Palet Warna

| Nama | Hex | Penggunaan |
|---|---|---|
| Biru Brand | `#2563eb` | Aksen utama, ikon, border |
| Biru Gelap | `#1d4ed8` | Hover state |
| Biru Muda | `#bfdbfe` | Background kartu, dot slider |
| Ungu Brand | `#5b21b6` | Nama sekolah di navbar |
| Ungu Tombol | `#4f46e5` | Tombol CTA utama |
| Hitam Brand | `#0f0f0f` | Teks utama |
| Abu-abu | `#374151` | Teks deskripsi |

### 7.2 Tipografi

| Peran | Font | Berat |
|---|---|---|
| Heading utama | Poppins | 700–800 (Bold/ExtraBold) |
| Subheading/label | Poppins | 600 (SemiBold) |
| Body text | Nunito | 400–700 |

### 7.3 Komponen Visual

- Pola latar belakang hexagonal (SVG inline) dengan transparansi rendah.
- Elemen dekoratif berbentuk blob/organik berwarna biru di sudut-sudut section.
- Border 2px hitam (`#111827`) pada kartu dan elemen penting (neobrutalism-lite style).
- Border radius konsisten: 10px (kartu kecil), 14px (kartu besar), 30px (tombol rounded).

---

## 8. Aset yang Diperlukan

### 8.1 Gambar

| File | Deskripsi | Dimensi Rekomendasi |
|---|---|---|
| `images/logo/BBC.png` | Logo SMK Budi Bakti Ciwidey | 64×64px min |
| `images/logo/BDP.png` | Logo Jurusan BDP | 64×64px min |
| `images/logo/rpl-logo.png` | Logo Jurusan RPL | 64×64px min |
| `images/logo/DKV.png` | Logo Jurusan DKV | 64×64px min |
| `images/gallery/GERBANG.jpeg` | Foto gerbang sekolah | 1200×600px |
| `images/gallery/SUASANA.jpeg` | Foto suasana sekolah | 1200×600px |
| `images/gallery/PRESTASI.jpeg` | Foto prestasi siswa | 1200×600px |
| `images/gallery/LINGKUNGAN.jpeg` | Foto lingkungan sekolah | 1200×600px |
| `images/programs/RPL-MODEL.jpeg` | Foto siswa RPL | 600×400px |
| `images/programs/DKV-MODEL.jpeg` | Foto siswa DKV | 600×400px |
| `images/programs/BDP-MODEL.jpeg` | Foto siswa BDP | 600×400px |
| `images/programs/AKADEMIK.jpeg` | Foto kegiatan akademik | 600×400px |
| `images/programs/EKSTRAKULIKULER.jpeg` | Foto kegiatan ekskul | 600×400px |
| `images/programs/PENGEMBANGAN.jpeg` | Foto kegiatan karakter | 600×400px |

### 8.2 Dependensi Eksternal

| Library | Versi | CDN |
|---|---|---|
| Tailwind CSS Browser | 4.x | `@tailwindcss/browser@4` via jsDelivr |
| Google Fonts — Nunito | Latest | fonts.googleapis.com |
| Google Fonts — Poppins | Latest | fonts.googleapis.com |

---

## 9. Alur Pengguna (User Flow)

```
Pengguna membuka URL
    ↓
Melihat Hero Section (slider + CTA)
    ↓
Scroll ke bawah / Klik "Pelajari Lebih Lanjut"
    ↓
Membaca Keunggulan Sekolah
    ↓
Melihat Program Keahlian yang tersedia
    ↓
Melihat Program Unggulan
    ↓
Membaca Alur Pendaftaran (5 langkah)
    ↓
Klik "Daftar Sekarang" → (Halaman/sistem pendaftaran eksternal)
```

---

## 10. Kriteria Penerimaan (Acceptance Criteria)

| ID | Kriteria | Prioritas |
|---|---|---|
| AC-01 | Halaman dapat diakses dan dirender dengan benar di Chrome, Firefox, Safari, Edge. | Harus Ada |
| AC-02 | Slider berjalan otomatis setiap 4 detik dan bisa digeser secara manual. | Harus Ada |
| AC-03 | Hamburger menu berfungsi di layar < 768px. | Harus Ada |
| AC-04 | Smooth scroll berfungsi untuk semua link navigasi. | Harus Ada |
| AC-05 | Semua gambar ditampilkan dengan benar (tidak broken). | Harus Ada |
| AC-06 | Tombol CTA "Daftar Sekarang" dapat diklik. | Harus Ada |
| AC-07 | Halaman responsif dan tidak ada overflow horizontal di mobile. | Harus Ada |
| AC-08 | Semua teks terbaca dengan kontras yang memadai. | Harus Ada |
| AC-09 | Swipe gesture slider berfungsi di perangkat mobile. | Sebaiknya Ada |
| AC-10 | Lighthouse Performance Score ≥ 80. | Sebaiknya Ada |

---

## 11. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Gambar belum tersedia saat development | Tampilan rusak/kosong | Gunakan placeholder image sementara |
| CDN Tailwind lambat | Halaman lambat dimuat | Pertimbangkan build Tailwind CSS lokal untuk produksi |
| Tombol "Daftar Sekarang" belum terhubung ke sistem | Dead link | Arahkan sementara ke kontak WhatsApp sekolah |
| Koneksi internet lambat di area Ciwidey | UX buruk | Kompresi semua gambar, gunakan format WebP |

---

## 12. Timeline

| Fase | Aktivitas | Estimasi |
|---|---|---|
| Fase 1 | Desain & pengembangan HTML/CSS/JS | 3–5 hari |
| Fase 2 | Pengumpulan & optimasi aset gambar | 2–3 hari |
| Fase 3 | Testing lintas browser & perangkat | 1–2 hari |
| Fase 4 | Review konten & revisi | 1–2 hari |
| Fase 5 | Deployment ke hosting | 1 hari |

---

*Dokumen ini merupakan versi awal dan dapat direvisi sesuai kebutuhan stakeholder.*
