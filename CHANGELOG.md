# Changelog

## [1.5.1-PROD] - 2026-12-20
### Added
- Menambahkan **OmniMotion AI Studio** (`https://github.com/yudi1999/omnimotion-studio`) sebagai card featured ke-10 dan ke dalam direktori repository GitHub (total 54 repo).
- Menambahkan tautan channel YouTube **https://www.youtube.com/@podkabar** dengan keterangan pemilik channel sekaligus builder sistem generate video otomatis.

## [1.5.0-PROD] - 2026-12-20
### Added
- Menambahkan card featured **Smart Backup Attendance (GPS + Selfie)** (`https://github.com/yudi1999/absen-backup`) di section Proyek Digitalisasi HR.
- Menambahkan direktori interaktif **Semua Project GitHub (`53` Repositories)** dari `github.com/yudi1999` lengkap dengan fitur pencarian, filter kategori (`HR & Operasional`, `Psikometri & Rekrutmen`, `AI, Agents & Automation`, `Mobile & Tools`), badge status `Public`/`Private`, dan tautan langsung ke repository.

## [1.4.0-PROD] - 2026-12-16
### Performance, Accessibility & Agentic Optimization
- **Pre-compiled Tailwind CSS (`styles.css`, 36 KB):** Menghapus Tailwind Play CDN (`124 KiB` runtime compiler) untuk menghilangkan *render-blocking* dan lonjakan TBT.
- **Non-Blocking Fonts & Icons + Deferred 3D/GSAP:** Memuat Google Fonts & Font Awesome secara non-blocking (`media="print"` + `onload`), menambahkan `defer` pada `three.min.js` & `gsap`, serta menunda `init3D()` ke `requestIdleCallback` setelah `window.load`.
- **Optimasi Gambar Profil (`yudi-profile.webp`):** Mengonversi foto profil dari JPEG (`59 KB`, `925x1280`) menjadi WebP (`7.7 KB`, `320x442`) dengan atribut dimensi eksplisit dan `fetchpriority="high"`.
- **Aksesibilitas (A11y) & Kontras:** Menambahkan landmark `<main>`, memperbaiki urutan heading (`h1` -> `h2` -> `h3`), menambah `aria-label` pada seluruh slider, tombol modal, dan input dinamis KPI, serta meningkatkan kontras `text-slate-500` ke `text-slate-400`.
- **Agentic Browsing (`llms.txt`):** Memperbarui tautan utama di `llms.txt` ke format Markdown links.

## [1.3.2-PROD] - 2026-12-16
### Added
- Menambahkan file verifikasi Google Search Console (`googleb6b793a361529867.html`) di root project.

## [1.3.1-PROD] - 2026-12-16
### Added
- **Optimasi SEO Teknis & Local SEO** di `index.html`: menambahkan tag `<link rel="canonical">`, meta `robots` (`index, follow, max-image-preview:large`), `keywords`, `og:site_name`, `og:locale` (`id_ID` / `en_US`), dan `og:image:alt`.
- Memperkaya Schema.org `Person` JSON-LD dengan properti `address`, `homeLocation` (Karawang, Jawa Barat, Indonesia), dan `knowsLanguage` untuk relevansi pencarian lokal rekruter.

## [1.3.0-PROD] - 2026-12-16
### Added
- **Simulasi Perhitungan KPI Bukti Nyata** (`#kpi-simulator`) dengan 3 preset posisi (*HR Operations*, *Store / Sales 64+ Staff*, *Security / Manpower*), input bobot/target/aktual dinamis, cap realisasi 120% (Anti-Skew), Grade A/B/C otomatis, rekomendasi keputusan HR, dan tombol *Salin Laporan KPI*.
- **Section Studi Kasus (Proof of Work)** dengan format *Masalah -> Solusi -> Dampak Angka* serta modal *Workflow Blueprint Preview* (`#preview-modal`).
- **Mode Quick-Scan HRD** (`#quickscan-modal`) berupa ringkasan eksekutif 1 menit dengan tombol *Download CV ATS (PDF)* dan *Undang Interview (WA)*.
- **Upgrade Kalkulator DISC & Job-Fit**: rekomendasi pertanyaan interview **BEI / STAR** otomatis per profil DISC dan tombol *Salin Ringkasan Profil*.
- **Filter Kategori** pada 8+ *Web-Based Tools* (`Semua`, `Psikometri`, `HR & KPI`, `AI & Automation`) dan **Tab Filter Sertifikasi** (`HR & Psikometri` sebagai default, `Tech, AI & Security`, `Semua`).
- **Light / Dark Mode Toggle** persisten (`localStorage`) dan melengkapi seluruh 132 kunci terjemahan `i18nDict` (ID & EN).

### Changed
- Mengganti bagian organisasi SMA (2014-2016) dengan **Highlight Pencapaian Utama** agar profil lebih fokus untuk rekruter HR.
- Mengubah tombol kontak WhatsApp di header menjadi tautan langsung `wa.me` dengan template pesan undangan interview.

## [1.2.1-PROD] - 2026-12-16
### Fixed
- Melengkapi seluruh 106 kunci terjemahan `i18nDict` (ID & EN) di `index.html` untuk semua elemen `data-i18n` (Hero metrics, Hologram card, 3 Pillars, Experience timeline, 8 Project cards, Simulator, Skills, Education & Certifications, Contact, hingga Footer) agar perpindahan ke Bahasa Inggris mengubah seluruh halaman secara konsisten.

## [1.2.0-PROD] - 2026-12-16
### Added
- Menambahkan 2 showcase proyek baru di `#projects`: **Agentic AI Document & HR Workflow** dan **Receipt-OCR & Operational Telemetry**.
- Meng-upgrade `#interactive-demo` menjadi **DISC & KPI Job-Fit Calculator** dengan 3 slider parameter real-time (Target KPI, Kepatuhan SOP, Adaptasi HRIS) dan tier kelayakan otomatis.
- Menambahkan **Custom SVG Favicon**, toggle bahasa **ID / EN** persisten, serta tombol **Salin Nomor / Salin Email** sekali klik di `#contact`.

### Changed
- Menyinkronkan `CV_Yudi_Pratama.pdf`, `llms.txt`, `mcp.json`, `sitemap.xml`, dan Schema.org `Person` JSON-LD (`hasCredential` & `knowsAbout`) dengan 5 sertifikasi terbaru (CCEP, CRTOM, People Analytics & Agentic AI, HR Management, K3 Umum) serta peran Admin CCTV Security.

## [1.1.3-PROD] - 2026-12-16
### Changed
- Merombak total UI/UX latar belakang 3D Three.js di `index.html`: mengganti icosahedron flat & partikel kotak menjadi **Neural Data Globe** dengan *dark-glass sphere*, geodesic wireframe halus, halo atmosferik, 110 node Fibonacci + filamen jaringan neural, cincin orbital dengan satelit data bergerak, serta *glowing circular starfield*.
- Menambahkan overlay grid & vignette halus agar kontras teks tetap tajam dan latar menyatu elegan.
- Memperbaiki bug skala saat pergantian mode 3D dan menghadirkan 3 mode visual yang kontras: **Neural Data Globe**, **Psychometric Constellation**, dan **Cyber Horizon Grid**.

## [1.1.2-PROD] - 2026-12-16
### Added
- Menambahkan 2 sertifikasi dari Red Team Leaders ke bagian Pelatihan & Sertifikasi di `index.html` beserta tautan verifikasi resmi: **Certified Cybersecurity Educator Professional (CCEP)** (Okt 2026) dan **Certified Red Team Operations Management (CRTOM)** (Des 2025).

## [1.1.1-PROD] - 2026-12-16
### Changed
- Mengubah label "Operasional & Audit" menjadi "Admin CCTV Security" pada Hero 3D Card dan menyesuaikan deskripsi pengalaman PT Astra Daihatsu Motor di `index.html` serta `llms.txt` agar akurat sesuai peran Admin CCTV Security.

## [1.1.0-PROD] - 2026-12-16
### Added
- Menambahkan foto profil resmi (`yudi-profile.jpg`) ke Hero 3D Interactive Card dengan framing `object-cover object-top` di dalam animasi cincin hologram.
- Menambahkan OpenGraph (`og:*`) dan Twitter Card (`twitter:*`) meta tags serta properti `image` pada Schema.org `Person` JSON-LD untuk preview tautan media sosial dan AI Knowledge Graph.
- Menyinkronkan 3 kartu Pelatihan & Sertifikasi tambahan (*HR Management & Industrial Relations*, *People Analytics & Agentic AI Automation*, dan *K3 Umum & Plant Security Operations*) ke repositori utama.

### Status
- Siap deploy otomatis ke Netlify via GitHub (`yudi1999/projectportoyudi` branch `master`).
