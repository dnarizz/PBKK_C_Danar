# Laporan Progres Pengembangan — Landing Page Aplikasi TIKETIN Berbasis CodeIgniter 4

| Komponen | Keterangan |
|---|---|
| **Nama Mahasiswa** | Danar Rizkia Yuda |
| **NRP** | 5025241128 |
| **Mata Kuliah / Kelas** | Pemrograman Berbasis Kerangka Kerja (PBKK C) |
| **Tugas / Progres** | Tugas 14 — Progres Sprint 1: Setup Proyek CodeIgniter 4 & Implementasi Landing Page |
| **Nama Produk** | **TIKETIN — Online Ticket Booking & Management System** |
| **Dokumen Acuan** | `PRD_Aplikasi_TIKETIN_CodeIgniter4.pdf` (Versi 1.0) |
| **Framework & Stack** | CodeIgniter `v4.6.5`, PHP `8.1.10`, HTML5, CSS3, JavaScript (ES6), Bootstrap `5.3.3`, Bootstrap Icons `1.11.3` |
| **Sumber Data Progres Ini** | Data dummy terstruktur di Model CI4 (`EventCategoryModel` & `EventModel`), siap migrasi ke MySQL (13 tabel PRD) pada sprint berikutnya |
| **Lokasi Proyek** | `Tugas14/tiketin/` |

---

## 1. Latar Belakang & Deskripsi Produk

Pemesanan tiket secara konvensional memiliki sejumlah kendala utama, yaitu:
1. Proses transaksi yang masih dilakukan secara manual dan rawan kesalahan pencatatan.
2. Keterbatasan informasi ketersediaan kuota tiket secara *real-time* bagi calon peserta.
3. Kesulitan penyelenggara dalam mengelola data pemesanan, kategori tiket, pembayaran, dan laporan penjualan.
4. Proses validasi tiket fisik di lokasi acara yang memakan waktu serta rentan terhadap tiket ganda.

Sebagai solusi, **TIKETIN** dikembangkan sebagai platform pemesanan dan pengelolaan tiket berbasis web dengan arsitektur *client-server* menggunakan **CodeIgniter 4** sebagai framework backend dan **MySQL** sebagai database utama. Dari sisi pelanggan (*Customer Portal*), pengguna dapat mencari acara, memilih kategori tiket, memesan, menyelesaikan pembayaran, dan memperoleh **E-Ticket berbasis QR Code**. Dari sisi pengelola (*Management Portal*), aplikasi menyediakan dashboard terintegrasi bagi *Super Admin*, *Event Organizer*, dan *Ticket Officer*.

Pada versi awal, jenis tiket yang dikelola mencakup **5 kategori utama**:
1. **Seminar & Workshop**
2. **Konser & Pertunjukan**
3. **Kegiatan Pendidikan**
4. **Festival & Pameran**
5. **Kegiatan Komunitas**

---

## 2. Ruang Lingkup Progres Hari Ini (Sprint 1 — Landing Page)

Sesuai target progres harian, pekerjaan difokuskan pada fondasi proyek CodeIgniter 4 dan implementasi penuh **Landing Page TIKETIN** dengan cakupan berikut:

| Aspek PRD | Referensi PRD | Status Implementasi Hari Ini |
|---|---|---|
| Arsitektur MVC CodeIgniter 4 | Section 7.1 & 7.3 | Selesai — struktur `Config`, `Controllers`, `Models`, `Views`, `Services`, `Filters`, `public/assets`, `public/uploads/posters` |
| Design System (Warna & Tipografi) | Section 9.1 | Selesai — Primary `#123B72`, Secondary `#2563EB`, Accent `#F59E0B`, Background `#F1F5F9`, font `Poppins` & `Inter`, Bootstrap 5 |
| 5 Jenis Tiket Versi Awal | Section 1.3 | Selesai — 5 kartu kategori interaktif sekaligus filter langsung pada katalog acara |
| Komponen Homepage Customer | Section 9.2 | Selesai — Hero section, pencarian acara (kata kunci, kategori, kota), 5 kategori, Event Populer, Event Terbaru, Alur Pemesanan, Pratinjau Portal Pengelola, CTA, dan Footer |
| Rumus Ketersediaan Stok | Section 8.4 | Selesai — `Available = Quota - Reserved Qty - Sold Qty` via helper `hitung_stok_tersedia()` |
| Rumus Perhitungan Harga | Section 11.1 | Selesai — `Total = (Harga × Quantity) + Admin Fee (Rp5.000)` pada Modal Detail & Simulasi Tiket |
| Endpoint Publik & JSON | Section 10.1–10.2 | Selesai — `GET /`, `GET /events`, dan `GET /events/(:segment)` |
| Keamanan & Responsivitas | NFR-001, NFR-004, NFR-006, NFR-011 | Selesai — CSRF & SecureHeaders aktif, output escaping `esc()`, tampilan responsif desktop & mobile tanpa overflow |

---

## 3. Arsitektur MVC & Struktur Direktori Proyek

Struktur proyek disusun mengikuti pola MVC CodeIgniter 4 dan rancangan folder pada PRD Section 7.3:

```text
Tugas14/
├── PRD_Aplikasi_TIKETIN_CodeIgniter4.pdf      <- Dokumen PRD acuan produk
├── README.md                                  <- Laporan dokumentasi progres & bukti screenshot
├── screenshots/                               <- 7 bukti screenshot pengujian aplikasi nyata
│   ├── 01-hero-dan-pencarian.png
│   ├── 02-kategori-dan-event-populer.png
│   ├── 03-event-terbaru-dan-filter.png
│   ├── 04-modal-detail-simulasi-tiket.png
│   ├── 05-alur-dan-portal-pengelola.png
│   ├── 06-landing-page-full.png
│   └── 07-responsive-mobile.png
└── tiketin/                                   <- Proyek CodeIgniter 4.6.5
    ├── app/
    │   ├── Common.php                         <- Helper format_rupiah(), format_tanggal_id(), hitung_stok_tersedia(), poster_url()
    │   ├── Config/
    │   │   ├── App.php                        <- baseURL = http://localhost:8080/, indexPage = '', timezone Asia/Jakarta
    │   │   ├── Database.php                   <- Konfigurasi target MySQLi db_tiketin (siap Sprint 2)
    │   │   ├── Filters.php                    <- Global CSRF Protection & SecureHeaders aktif
    │   │   └── Routes.php                     <- Routing publik (/, /events, /events/{slug}) + kerangka route sprint lanjutan
    │   ├── Controllers/
    │   │   ├── BaseController.php             <- Shared view data (branding & biaya admin platform)
    │   │   └── HomeController.php             <- Controller Landing Page, query filter GET, & endpoint JSON event
    │   ├── Models/
    │   │   ├── EventCategoryModel.php         <- Repositori dummy 5 kategori tiket sesuai tabel event_categories
    │   │   └── EventModel.php                 <- Repositori dummy 6 acara & tier tiket (Early Bird, Regular, VIP) sesuai tabel events & ticket_categories
    │   ├── Services/                          <- Disiapkan untuk BookingService, PaymentService, QRCodeService (sprint berikutnya)
    │   ├── Filters/                           <- Disiapkan untuk AuthFilter & RoleFilter (RBAC Sprint 2)
    │   ├── Database/
    │   │   ├── Migrations/                    <- Disiapkan untuk 13 tabel migrasi PRD
    │   │   └── Seeds/                         <- Disiapkan untuk seeder awal role, user, kategori, dan acara
    │   └── Views/
    │       ├── layouts/
    │       │   └── landing.php                <- Master layout (Sticky Navbar, Bootstrap 5, Footer)
    │       └── landing/
    │           └── index.php                  <- Seluruh section Landing Page + Modal Detail Tiket + Modal Roadmap Auth
    ├── public/
    │   ├── index.php                          <- Front controller CodeIgniter 4
    │   ├── assets/
    │   │   ├── css/tiketin.css                <- Design System TIKETIN sesuai PRD Section 9.1
    │   │   ├── js/tiketin.js                  <- Interaktivitas filter kategori, pencarian cepat, pengurutan, & kalkulator harga tiket
    │   │   └── vendor/                        <- Bootstrap 5.3.3 & Bootstrap Icons 1.11.3 lokal (dapat berjalan offline)
    │   └── uploads/posters/                   <- 6 aset poster acara (3 foto editorial JPG + 3 ilustrasi poster SVG kustom)
    ├── writable/
    ├── vendor/
    ├── composer.json
    ├── env                                    <- Template konfigurasi environment (.env)
    └── spark                                  <- CLI CodeIgniter 4
```

---

## 4. Rancangan Design System & Implementasi Kode

### 4.1 Design System (PRD Section 9.1)

Seluruh token warna, tipografi, dan komponen UI dituangkan ke dalam `public/assets/css/tiketin.css`:

| Elemen | Nilai Spesifikasi | Penerapan di Landing Page |
|---|---|---|
| **Primary** | `#123B72` | Gradien Hero & Portal Pengelola, heading utama, tombol primer, aksen merek |
| **Secondary** | `#2563EB` | Tombol aksi sekunder, indikator aktif filter, tautan kategori, progress bar kuota |
| **Accent** | `#F59E0B` | Highlight judul Hero, tombol Cari, badge status (*Terpopuler*, *Hampir Habis*), aksen ikon |
| **Background** | `#F1F5F9` | Latar kanvas utama dengan kontras permukaan kartu putih (`#FFFFFF`) |
| **Typography** | `Poppins` & `Inter` | `Poppins` untuk judul/KPI display, `Inter` untuk teks paragraf & komponen UI |
| **Framework UI** | Bootstrap 5.3.3 + Bootstrap Icons 1.11.3 | Grid responsif 12 kolom, navbar collapse, modal interaktif, badge, dan ikon vektor |

### 4.2 Routing & Controller (`Routes.php` & `HomeController.php`)

Routing publik didaftarkan secara eksplisit pada `app/Config/Routes.php`:
- `GET /` → `HomeController::index` — menampilkan halaman utama beserta dukungan parameter query `?q=`, `?category=`, `?city=`, dan `?sort=`.
- `GET /events` → `HomeController::index` — alias katalog acara yang terhubung ke halaman penjelajahan acara.
- `GET /events/(:segment)` → `HomeController::eventJson/$1` — mengembalikan detail lengkap acara & tier tiket dalam format JSON untuk kebutuhan pratinjau API/AJAX.

### 4.3 Struktur Data Dummy Model (Selaras Skema PRD)

Walaupun pada progres hari ini data masih disimpan di dalam Model PHP (`EventCategoryModel` & `EventModel`) tanpa koneksi MySQL aktif, penamaan atribut sudah diseragamkan dengan PRD Section 4.2 dan 8.1 agar perpindahan ke database pada Sprint 2 tidak memerlukan perombakan pada View:
- **Atribut Acara**: `id`, `organizer_id`, `category_id`, `event_name`, `slug`, `description`, `poster`, `event_date`, `start_time`, `end_time`, `venue`, `address`, `status`, `created_at`.
- **Atribut Kategori Tiket**: `id`, `ticket_name` (*Early Bird*, *Regular*, *VIP*), `price`, `quota`, `reserved_qty`, `sold_qty`, `max_per_order`, `sale_start`, `sale_end`, `status`.
- **Kalkulasi Stok Otomatis (`app/Common.php`)**:
  ```php
  function hitung_stok_tersedia(int $quota, int $reservedQty, int $soldQty): int
  {
      return max(0, $quota - $reservedQty - $soldQty);
  }
  ```
- **Perlindungan Kategori Habis (`FR-024`)**: Tiket *Early Bird* pada *Indonesia AI & Cloud Tech Summit 2026* yang kuotanya sudah terjual penuh (`120/120`) otomatis ditandai **Habis** dan dinonaktifkan pada pemilih tiket.

---

## 5. Hasil Pengujian & Bukti Screenshot

Pengujian dilakukan langsung pada server pengembangan CodeIgniter 4 (`php spark serve --host localhost --port 8080`) menggunakan browser headless pada resolusi desktop (`1440px`) dan mobile (`390×844px`).

### 5.1 Ringkasan Hasil Verifikasi Teknis

| Skenario Uji | Endpoint / Target | Hasil Pengujian | Keterangan |
|---|---|---|---|
| Cek sintaks seluruh file PHP (`php -l`) | Controller, Model, Config, Helper, Views | **Lulus** | `No syntax errors detected` pada semua file |
| Verifikasi tabel routing (`php spark routes`) | `/`, `/events`, `/events/(:segment)` | **Lulus** | Filter global `csrf` & `secureheaders` aktif |
| Waktu muat halaman utama (`NFR-001`) | `GET http://localhost:8080/` | **Lulus (`367 ms`)** | Memenuhi target PRD `≤ 3 detik` (`HTTP 200`, `108.9 KB`) |
| Pencarian & filter server-side (`FR-017`) | `GET /?category=konser-pertunjukan` | **Lulus (`HTTP 200`)** | Filter parameter sinkron dengan tampilan katalog |
| Endpoint JSON detail acara | `GET /events/indonesia-ai-cloud-tech-summit-2026` | **Lulus (`HTTP 200`)** | Mengembalikan `status: "ok"` dengan `3` kategori tiket |
| Integritas aset visual & layout desktop | `1440px` viewport | **Lulus** | `10/10` gambar termuat (`brokenImgs: 0`), `horizontalOverflow: false` |
| Responsivitas perangkat mobile (`NFR-011`) | `390×844px` viewport | **Lulus** | `horizontalOverflow: false`, menu navbar otomatis menjadi toggle button |

---

### 5.2 Dokumentasi Bukti Screenshot

#### 1. Hero Section, Kolom Pencarian, KPI, & Pratinjau E-Ticket Digital
Menampilkan navigasi utama, *value proposition* TIKETIN, form pencarian berdasarkan kata kunci, 5 kategori tiket, dan kota, strip KPI utama (`6+ Acara`, `5 Kategori`, `100% Akurasi Kuota`, `< 3 Detik Validasi QR`), serta kartu pratinjau **E-Ticket Official** lengkap dengan QR Code dan indikator anti *overselling*.

![Hero Section dan Pencarian TIKETIN](screenshots/01-hero-dan-pencarian.png)

---

#### 2. Lima Jenis Tiket Versi Awal & Bagian Event Populer
Menampilkan kelima kategori tiket sesuai PRD (*Seminar & Workshop*, *Konser & Pertunjukan*, *Kegiatan Pendidikan*, *Festival & Pameran*, *Kegiatan Komunitas*) yang dapat diklik untuk memfilter katalog, diikuti deretan **Event Populer Minggu Ini** lengkap dengan poster acara, lokasi, jadwal, progress bar keterisian kuota, sisa tiket tersedia, dan harga mulai.

![Kategori Tiket dan Event Populer](screenshots/02-kategori-dan-event-populer.png)

---

#### 3. Event Terbaru & Pengujian Filter Kategori Interaktif
Menampilkan bagian **Jelajahi Semua Acara di TIKETIN** saat pengguna memilih filter pill **Seminar & Workshop**, sehingga katalog secara instan menyaring dan menampilkan 2 acara yang sesuai (*Hands-On UI/UX & Full-Stack CodeIgniter 4 Workshop* dan *Indonesia AI & Cloud Tech Summit 2026*) beserta badge tier tiket yang tersedia.

![Event Terbaru dan Filter Kategori](screenshots/03-event-terbaru-dan-filter.png)

---

#### 4. Modal Detail Acara & Simulasi Kalkulator Harga Tiket
Menampilkan pratinjau detail lengkap acara beserta seluruh kategori tiket (`Early Bird` otomatis nonaktif karena kuota habis, `Regular` tersedia 58, dan `VIP` terpilih dengan sisa 15 kursi). Pada pengujian dipilih **2× VIP (`Rp450.000`)**, menghasilkan perhitungan otomatis sesuai rumus PRD Section 11.1:
- Subtotal (`Harga × Qty`): `Rp900.000`
- Biaya Admin Platform: `Rp5.000`
- **Total Pembayaran**: `Rp905.000`

![Modal Detail Acara dan Simulasi Tiket](screenshots/04-modal-detail-simulasi-tiket.png)

---

#### 5. Alur Pemesanan End-to-End & Pratinjau Portal Pengelola
Menampilkan 4 langkah pemesanan tiket digital (*Cari & Pilih Tiket* → *Booking & Reservasi Stok* → *Pembayaran Terverifikasi* → *E-Ticket & QR Check-in*) serta gambaran **Management Portal** berbasis RBAC untuk *Super Admin*, *Event Organizer*, dan *Ticket Officer* lengkap dengan pratinjau ringkasan statistik penjualan & keterisian kuota.

![Alur Pemesanan dan Portal Pengelola](screenshots/05-alur-dan-portal-pengelola.png)

---

#### 6. Tampilan Utuh Landing Page (Desktop Full Page)
Tangkapan layar menyeluruh dari *sticky navbar*, *hero section*, 5 kategori, *event populer*, katalog interaktif, alur pemesanan, portal pengelola, banner CTA, hingga *footer* yang memuat metode pembayaran yang direncanakan (*QRIS*, *Virtual Account*, *E-Wallet*, *Transfer Bank*).

![Full Page Landing Page TIKETIN](screenshots/06-landing-page-full.png)

---

#### 7. Pengujian Tampilan Responsif Mobile (`390×844`)
Menunjukkan konsistensi desain responsif sesuai `NFR-011` pada layar smartphone dengan navigasi *hamburger menu*, form pencarian tersusun vertikal yang mudah dijangkau jempol, kartu KPI 2×2 yang rapi, dan bebas *horizontal overflow*.

![Tampilan Responsif Mobile TIKETIN](screenshots/07-responsive-mobile.png)

---

## 6. Cara Menjalankan Aplikasi Secara Lokal

1. Pastikan **PHP 8.1+** telah terpasang di sistem.
2. Buka terminal pada direktori proyek:
   ```powershell
   cd "e:\Tugas Kuliah Semester 5\PBKK\Tugas14\tiketin"
   ```
3. Jalankan server pengembangan CodeIgniter 4:
   ```powershell
   php spark serve --host localhost --port 8080
   ```
4. Buka browser dan akses:
   - Landing Page utama: `http://localhost:8080/`
   - Pengujian filter via URL: `http://localhost:8080/?category=seminar-workshop`
   - Pengujian endpoint JSON pratinjau acara: `http://localhost:8080/events/indonesia-ai-cloud-tech-summit-2026`

---

## 7. Rencana Progres Sprint Berikutnya

Mengacu pada **Section 13 (Development Roadmap)** dan **Section 19 (Artefak Pengembangan Berikutnya)** pada PRD TIKETIN, tahapan selanjutnya adalah:
1. **Sprint 2 — Database MySQL & Authentication (RBAC)**: Membuat SQL DDL & CodeIgniter 4 Migrations untuk 13 tabel PRD (`roles`, `users`, `event_categories`, `events`, `ticket_categories`, `bookings`, `booking_items`, `payments`, `e_tickets`, `check_ins`, `payment_logs`, `activity_logs`, `event_officers`) beserta sistem Login, Register, Logout, dan filter otorisasi 4 role.
2. **Sprint 3 — Event & Ticket Management**: CRUD Acara + upload poster tervalidasi dan pengelolaan kategori tiket (harga, kuota, batas pembelian, periode penjualan).
3. **Sprint 4 — Booking & Payment**: Transaksi pemesanan dengan reservasi stok atomik (`database transaction` + `locking`), batas waktu 15 menit, dan verifikasi pembayaran.
4. **Sprint 5 — E-Ticket, QR Validation, & Reporting**: Penerbitan E-Ticket PDF dengan QR Code unik, halaman scanner *Ticket Officer* anti tiket ganda, serta ekspor laporan PDF/Excel.
