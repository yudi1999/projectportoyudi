# Changelog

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
