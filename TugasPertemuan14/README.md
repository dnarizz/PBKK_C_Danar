# Laporan Dokumentasi Proyek — Aplikasi Pemesanan & Pengelolaan Tiket Online (TIKETIN) Berbasis CodeIgniter 4

| Komponen | Keterangan |
|---|---|
| **Nama Mahasiswa** | Danar Rizkia Yuda |
| **NRP** | 5025241128 |
| **Mata Kuliah / Kelas** | Pemrograman Berbasis Kerangka Kerja (PBKK C) |
| **Proyek / Tugas** | Tugas 14 — Pengembangan Lengkap Aplikasi Web **TIKETIN** |
| **Nama Produk** | **TIKETIN — Online Ticket Booking & Management System** |
| **Dokumen Acuan** | `PRD_Aplikasi_TIKETIN_CodeIgniter4.pdf` (Versi 1.0) |
| **Arsitektur & Stack** | CodeIgniter `v4.6.5` (MVC + Service Layer), PHP `8.1+`, MySQL 8 / MariaDB (`db_tiketin`), HTML5, CSS3, JavaScript (ES6), Bootstrap `5.3.3`, Bootstrap Icons `1.11.3` |
| **Lokasi Proyek** | `Tugas14/tiketin/` |

---

## 1. Ringkasan Eksekutif & Latar Belakang

Pemesanan tiket secara konvensional memiliki berbagai keterbatasan, seperti proses transaksi manual yang rentan kesalahan, minimnya transparansi ketersediaan kuota tiket secara *real-time*, kesulitan penyelenggara dalam mengelola data pemesanan dan rekap laporan penjualan, serta proses validasi tiket fisik di lokasi acara yang lambat dan berisiko tiket ganda.

**TIKETIN** dikembangkan sebagai platform pemesanan dan pengelolaan tiket berbasis web dengan arsitektur *client-server* menggunakan **CodeIgniter 4** sebagai framework backend dan **MySQL** sebagai basis data relasional. Aplikasi ini terbagi ke dalam dua portal utama yang terintegrasi:
- **Customer Portal**: Pencarian dan filter acara, halaman detail acara, pemesanan (*booking*) dengan reservasi kuota atomik 15 menit, pembayaran (*Virtual Account*, *QRIS*, *E-Wallet*, *Transfer Bank*, *Konfirmasi Manual*), riwayat transaksi & bukti pembayaran, penerbitan **E-Ticket PDF dengan QR Code unik**, serta manajemen profil.
- **Management Portal (RBAC)**: Dashboard statistik & grafik penjualan, manajemen pengguna & role (*Super Admin*), manajemen 5 kategori acara, CRUD acara + upload poster tervalidasi + penugasan *Ticket Officer*, CRUD kategori tiket (*Early Bird*, *Regular*, *VIP*), monitoring booking & pembayaran + log callback webhook, **pemindai & validasi QR Code Check-in atomik** anti tiket ganda, serta **pelaporan terintegrasi** dengan ekspor **PDF** dan **Excel (CSV UTF-8 BOM)**.

Lima jenis tiket yang dikelola pada versi awal sesuai PRD Section 1.3:
1. **Seminar & Workshop**
2. **Konser & Pertunjukan**
3. **Kegiatan Pendidikan**
4. **Festival & Pameran**
5. **Kegiatan Komunitas**

---

## 2. Arsitektur Sistem & Struktur Direktori CodeIgniter 4

Mengacu pada **PRD Section 7.1, 7.3, dan 18**, aplikasi menerapkan pola **MVC + Service Layer + RBAC Filters** agar logika bisnis krusial (reservasi stok, transaksi pembayaran, idempotency webhook, penerbitan e-ticket, validasi check-in, dan agregasi laporan) terpisah bersih dari Controller.

```text
CLIENT LAYER       : Customer | Super Admin | Event Organizer | Ticket Officer
        │
PRESENTATION LAYER : HTML5 | CSS3 (Design System TIKETIN) | Bootstrap 5.3.3 | JavaScript ES6
        │
APPLICATION LAYER  : CodeIgniter 4.6.5
  ├── Filters      : CSRF (Global, kecuali webhook), SecureHeaders, AuthFilter, RoleFilter (RBAC)
  ├── Controllers  : Home, Auth, Dashboard, Event, Ticket, Booking, Payment, ETicket, Validation, Report, User, EventCategory
  ├── Services     : BookingService, PaymentService, TicketService, QRCodeService, ReportService
  ├── Models       : 13 Model (1-to-1 dengan 13 tabel relasional PRD)
  └── Views        : layouts/landing, layouts/portal, landing/, events/, auth/, customer/, dashboard/, admin/, officer/
        │
DATA LAYER         : MySQL 8 / MariaDB (db_tiketin — 13 Tabel InnoDB dengan Foreign Key & Row Locking)
```

### Struktur Direktori Lengkap (`Tugas14/tiketin/`)

```text
Tugas14/
├── PRD_Aplikasi_TIKETIN_CodeIgniter4.pdf
├── README.md                                  <- Laporan dokumentasi lengkap keseluruhan proyek
├── screenshots/                               <- Bukti tangkapan layar tampilan Landing Page (7 file)
└── tiketin/
    ├── database/
    │   └── db_tiketin.sql                     <- SQL DDL 13 tabel + index + FK + seed data lengkap
    ├── app/
    │   ├── Common.php                         <- Helper format_rupiah(), format_tanggal_id(), hitung_stok_tersedia(), hitung_total_booking(), slugify_text(), status_badge_class()
    │   ├── Config/
    │   │   ├── App.php                        <- baseURL = http://localhost:8080/, indexPage = '', timezone Asia/Jakarta
    │   │   ├── Database.php                   <- Koneksi MySQLi db_tiketin
    │   │   ├── Filters.php                    <- Global CSRF (kecuali webhooks/payment), SecureHeaders, alias auth & role
    │   │   └── Routes.php                     <- Seluruh rute Public, Auth, Customer, Organizer, Officer, Admin, & Webhook
    │   ├── Database/
    │   │   ├── Migrations/
    │   │   │   └── 2026-12-10-000001_CreateTiketinTables.php
    │   │   └── Seeds/
    │   │       └── TiketinSeeder.php
    │   ├── Filters/
    │   │   ├── AuthFilter.php                 <- Validasi sesi login & status akun Active
    │   │   └── RoleFilter.php                 <- Role-Based Access Control (role:admin, organizer, officer, customer)
    │   ├── Models/                            <- 13 Model lengkap sesuai 13 tabel PRD
    │   │   ├── RoleModel.php
    │   │   ├── UserModel.php
    │   │   ├── EventCategoryModel.php
    │   │   ├── EventModel.php
    │   │   ├── TicketCategoryModel.php
    │   │   ├── BookingModel.php
    │   │   ├── BookingItemModel.php
    │   │   ├── PaymentModel.php
    │   │   ├── ETicketModel.php
    │   │   ├── CheckInModel.php
    │   │   ├── PaymentLogModel.php
    │   │   ├── ActivityLogModel.php
    │   │   └── EventOfficerModel.php
    │   ├── Services/                          <- 5 Service Layer inti (PRD Section 7.3)
    │   │   ├── BookingService.php             <- Atomic stock locking (FOR UPDATE), reservasi 15 menit, auto-expire
    │   │   ├── PaymentService.php             <- Pembuatan tagihan, verifikasi HMAC-SHA256 webhook, idempotency, reserved->sold
    │   │   ├── TicketService.php              <- Penerbitan E-Ticket otomatis & validasi QR check-in atomik
    │   │   ├── QRCodeService.php              <- Token QR 64-char kriptografis, parser input scan, & renderer QR SVG
    │   │   └── ReportService.php              <- Agregasi KPI dashboard, 7 laporan terfilter, & generator CSV/Excel
    │   ├── Controllers/                       <- 13 Controller MVC
    │   │   ├── BaseController.php
    │   │   ├── HomeController.php
    │   │   ├── AuthController.php
    │   │   ├── DashboardController.php
    │   │   ├── EventController.php
    │   │   ├── TicketController.php
    │   │   ├── BookingController.php
    │   │   ├── PaymentController.php
    │   │   ├── ETicketController.php
    │   │   ├── ValidationController.php
    │   │   ├── ReportController.php
    │   │   ├── UserController.php
    │   │   └── EventCategoryController.php
    │   └── Views/
    │       ├── layouts/                       <- landing.php, portal.php
    │       ├── landing/                       <- index.php
    │       ├── events/                        <- index.php, show.php
    │       ├── auth/                          <- login.php, register.php, forgot_password.php, reset_password.php, profile.php
    │       ├── customer/                      <- dashboard.php, checkout.php, bookings.php, booking_detail.php, payment_receipt.php, tickets.php, ticket_pdf.php
    │       ├── dashboard/                     <- admin.php (Super Admin & Event Organizer)
    │       ├── officer/                       <- validation.php (QR Scanner & riwayat check-in)
    │       └── admin/
    │           ├── users/                     <- index.php, form.php
    │           ├── categories/                <- index.php
    │           ├── events/                    <- index.php, form.php
    │           ├── tickets/                   <- index.php, form.php
    │           ├── bookings/                  <- index.php, show.php
    │           ├── payments/                  <- index.php
    │           ├── etickets/                  <- index.php
    │           └── reports/                   <- index.php, print.php
    ├── public/
    │   ├── assets/                            <- tiketin.css, tiketin.js, Bootstrap 5.3.3 & Bootstrap Icons 1.11.3 lokal
    │   └── uploads/posters/                   <- Poster acara (JPG & SVG) + target upload tervalidasi MIME
    ├── tests/unit/
    │   └── TiketinBusinessLogicTest.php       <- PHPUnit test stok, kalkulasi harga, QR token, & webhook signature
    └── env                                    <- Template .env (termasuk database & payment.webhookSecret)
```

---

## 3. Perancangan Database Relasional (13 Tabel & ERD)

Seluruh rancangan database pada **PRD Section 8** diimplementasikan dalam dua artefak sinkron: `database/db_tiketin.sql` (siap impor MySQL/phpMyAdmin) dan Migration CodeIgniter 4 (`app/Database/Migrations/2026-12-10-000001_CreateTiketinTables.php`) beserta `TiketinSeeder.php`.

### 3.1 Diagram Relasi Entitas (ERD)

```mermaid
erDiagram
    ROLES ||--o{ USERS : "memiliki"
    USERS ||--o{ EVENTS : "menyelenggarakan (organizer_id)"
    EVENT_CATEGORIES ||--o{ EVENTS : "mengelompokkan"
    EVENTS ||--o{ TICKET_CATEGORIES : "memiliki tier"
    USERS ||--o{ BOOKINGS : "memesan"
    EVENTS ||--o{ BOOKINGS : "dipesan pada"
    BOOKINGS ||--o{ BOOKING_ITEMS : "terdiri dari"
    TICKET_CATEGORIES ||--o{ BOOKING_ITEMS : "dipilih pada"
    BOOKINGS ||--o{ PAYMENTS : "memiliki pembayaran"
    PAYMENTS ||--o{ PAYMENT_LOGS : "mencatat callback"
    BOOKING_ITEMS ||--o{ E_TICKETS : "menerbitkan"
    E_TICKETS ||--o{ CHECK_INS : "divalidasi pada"
    USERS ||--o{ CHECK_INS : "dipindai oleh (officer_id)"
    USERS ||--o{ ACTIVITY_LOGS : "mencatat audit"
    EVENTS ||--o{ EVENT_OFFICERS : "menugaskan"
    USERS ||--o{ EVENT_OFFICERS : "ditugaskan (officer_id)"
```

### 3.2 Ringkasan 13 Tabel & Aturan Integritas (PRD Section 8.1–8.4)

| No. | Nama Tabel | Fungsi Utama | Constraint & Indeks Penting |
|---|---|---|---|
| 1 | `roles` | 4 hak akses (`admin`, `organizer`, `officer`, `customer`) | `UNIQUE(role_name)` |
| 2 | `users` | Akun pengguna, hash BCRYPT, status aktif/nonaktif, token reset | `UNIQUE(email)`, `FK(role_id)`, Soft Delete (`deleted_at`) |
| 3 | `event_categories` | 5 jenis tiket versi awal & kategori tambahan | `UNIQUE(slug)`, Soft Delete (`deleted_at`) |
| 4 | `events` | Data acara, jadwal, lokasi, poster, status publikasi | `UNIQUE(slug)`, `FK(organizer_id, category_id)`, Soft Delete |
| 5 | `ticket_categories` | Tier tiket (*Early Bird*, *Regular*, *VIP*), harga, kuota, periode jual | `FK(event_id)`, `INDEX(event_id, status)`, Row Lock `FOR UPDATE` |
| 6 | `bookings` | Transaksi pemesanan, biaya admin, batas waktu 15 menit | `UNIQUE(booking_code)`, `INDEX(status, expired_at)` |
| 7 | `booking_items` | Detail item & **snapshot harga (`unit_price`)** saat transaksi | `FK(booking_id, ticket_category_id)` |
| 8 | `payments` | Histori percobaan pembayaran (VA, QRIS, E-Wallet, Transfer, Manual) | `UNIQUE(payment_reference)`, `INDEX(booking_id, payment_status)` |
| 9 | `e_tickets` | Tiket elektronik unik & token QR acak 64 karakter hex | `UNIQUE(ticket_code)`, `UNIQUE(qr_token)`, `FK(booking_item_id)` |
| 10 | `check_ins` | Log hasil validasi QR Code (`Success` / `Rejected`) & waktu check-in | `FK(e_ticket_id, officer_id)` |
| 11 | `payment_logs` | Audit payload callback & pencegahan replay/idempotency | `UNIQUE(gateway_event_id)`, `FK(payment_id)` |
| 12 | `activity_logs` | Audit log aktivitas pengguna & admin (`NFR-015`) | `FK(user_id)`, `INDEX(created_at)` |
| 13 | `event_officers` | Relasi penugasan *Ticket Officer* terhadap acara spesifik | `UNIQUE(event_id, officer_id)` |

**Aturan Perhitungan Stok & Harga:**
- **Ketersediaan Stok (PRD Section 8.4)**: `Available = Quota − Reserved Qty − Sold Qty`. Saat booking dibuat, `reserved_qty` bertambah secara atomik di dalam `DB Transaction + SELECT ... FOR UPDATE`. Jika booking kedaluwarsa (> 15 menit) atau dibatalkan, `reserved_qty` dikembalikan. Saat pembayaran terverifikasi (`Paid`), kuantitas berpindah atomik dari `reserved_qty` ke `sold_qty`.
- **Total Pembayaran (PRD Section 11.1)**: `Total = (Harga × Quantity) + Admin Fee (Rp5.000) − Discount`.

---

## 4. Matriks Hak Akses (RBAC) & Daftar Endpoint Routing

### 4.1 Role-Based Access Control (PRD Section 3)

| Fitur / Modul | Super Admin (`admin`) | Event Organizer (`organizer`) | Ticket Officer (`officer`) | Customer (`customer`) |
|---|:---:|:---:|:---:|:---:|
| Dashboard | Ya | Ya (acara sendiri) | Redirect ke Validasi QR | Ya |
| Kelola Pengguna & Kategori | Ya | Tidak | Tidak | Tidak |
| Kelola Acara & Kategori Tiket | Ya | Ya (kepemilikan sendiri) | Tidak | Tidak |
| Pemesanan & Pembayaran | Monitoring | Monitoring (acara sendiri) | Tidak | Ya (transaksi sendiri) |
| Verifikasi Pembayaran Manual | Ya | Ya (acara sendiri) | Tidak | Tidak |
| Validasi QR Check-in | Ya | Ya (acara sendiri) | Ya (acara yang ditugaskan) | Tidak |
| Laporan PDF & Excel | Ya (semua acara) | Ya (acara sendiri) | Tidak | Riwayat & bukti sendiri |

### 4.2 Daftar Endpoint Utama (`app/Config/Routes.php`)

| Method | Endpoint | Filter | Controller & Method | Fungsi |
|---|---|---|---|---|
| `GET` | `/` | Public | `HomeController::index` | Landing Page TIKETIN |
| `GET` | `/events`, `/events/{slug}` | Public | `EventController::index`, `show` | Katalog & Detail Acara |
| `GET` | `/events/{slug}/json` | Public | `HomeController::eventJson` | Pratinjau acara format JSON |
| `GET/POST` | `/login`, `/auth/login`, `/register`, `/auth/register`, `/logout` | Public/CSRF | `AuthController` | Autentikasi & manajemen sesi |
| `GET/POST` | `/forgot-password`, `/reset-password/{token}`, `/profile` | Public / `auth` | `AuthController` | Reset password, profil, audit log |
| `GET` | `/customer/dashboard` | `auth` | `DashboardController::customer` | Dashboard pelanggan |
| `GET/POST` | `/customer/checkout/{slug}`, `/customer/bookings`, `/customer/bookings/{code}` | `auth` | `BookingController` | Checkout, reservasi stok, riwayat, batal |
| `GET/POST` | `/customer/payments`, `/customer/payments/{ref}/confirm`, `/receipt` | `auth` | `PaymentController` | Buat tagihan, simulasi sandbox, bukti bayar |
| `GET` | `/customer/tickets`, `/customer/tickets/{code}/pdf` | `auth` | `ETicketController` | Daftar E-Ticket QR & cetak/unduh PDF |
| `GET` | `/organizer/dashboard` | `role:organizer,admin` | `DashboardController::organizer` | Dashboard Event Organizer |
| `GET/POST` | `/officer/validation`, `/officer/validation/scan` | `role:officer,organizer,admin` | `ValidationController` | Kamera/manual QR Scanner & check-in |
| `GET` | `/admin/dashboard` | `role:admin,organizer` | `DashboardController::admin` | Dashboard statistik & grafik penjualan |
| `GET/POST` | `/admin/events`, `/admin/events/{id}/tickets`, `/officers` | `role:admin,organizer` | `EventController`, `TicketController` | CRUD acara, poster, tier tiket, officer |
| `GET/POST` | `/admin/bookings`, `/admin/payments`, `/admin/tickets-issued` | `role:admin,organizer` | `BookingController`, `PaymentController`, `ETicketController` | Monitoring transaksi, verifikasi manual, e-ticket |
| `GET` | `/admin/reports`, `/export/excel`, `/export/pdf` | `role:admin,organizer` | `ReportController` | 8 laporan & ekspor Excel/PDF |
| `GET/POST` | `/admin/users`, `/admin/categories` | `role:admin` | `UserController`, `EventCategoryController` | CRUD pengguna (status aktif/nonaktif) & kategori |
| `POST` | `/webhooks/payment` | HMAC Signature (exempt CSRF) | `PaymentController::webhook` | Callback payment gateway tervalidasi |

---

## 5. Penjelasan Implementasi Modul & Pemenuhan Kebutuhan PRD

### 5.1 Authentication, Authorization & Audit (`FR-001` s.d. `FR-007`)
- Password di-hash menggunakan `PASSWORD_BCRYPT` (`NFR-002`).
- `AuthController::processLogin()` melakukan `$session->regenerate(true)` untuk mencegah *session fixation*, sementara `logout()` menghancurkan sesi dan meregenerasi ID sesi.
- Fitur Lupa & Reset Password (`FR-004`) menghasilkan token acak 48 karakter dengan masa berlaku 1 jam.
- `RoleFilter` membatasi akses berdasarkan daftar role pada route, didukung pengecekan kepemilikan (`scopedOrganizerId()`) di Controller agar Organizer tidak dapat mengakses data acara Organizer lain.

### 5.2 Event & Ticket Management (`FR-008` s.d. `FR-025`)
- Upload poster acara (`EventController::handlePosterUpload()`) memvalidasi MIME type ketat (`image/jpeg`, `image/png`, `image/webp`), ukuran maksimal 2 MB, dan menyimpan dengan nama file acak (`$file->getRandomName()`) sesuai standar keamanan PRD Section 7.3.
- Penghapusan acara maupun kategori tiket menggunakan **Soft Delete** (`deleted_at`) agar histori booking dan e-ticket tetap terjaga integritasnya.
- Penjualan kategori tiket otomatis dihentikan apabila `available_qty <= 0` (`Sold Out`), berstatus `Inactive`, atau berada di luar rentang `sale_start` – `sale_end`.

### 5.3 Booking & Atomic Stock Reservation (`FR-026` s.d. `FR-035`)
- `BookingService::createBooking()` membungkus seluruh proses dalam transaksi database (`transBegin()` / `transCommit()` / `transRollback()`) dan mengunci baris `ticket_categories` dengan `SELECT ... FOR UPDATE` (`NFR-007`).
- Harga satuan disimpan sebagai **snapshot (`unit_price`)** di `booking_items` sehingga perubahan harga kategori tiket di masa mendatang tidak memengaruhi transaksi lama.
- `BookingService::releaseExpiredBookings()` secara otomatis mendeteksi booking `Pending` yang melampaui `expired_at` (15 menit), mengubah status menjadi `Expired`, dan mengembalikan `reserved_qty` ke stok tersedia.

### 5.4 Payment, Sandbox Confirmation & Webhook Idempotency (`FR-036` s.d. `FR-044`)
- Mendukung 5 metode pembayaran PRD: *Virtual Account*, *QRIS*, *E-Wallet*, *Transfer Bank*, dan *Konfirmasi Manual*.
- `PaymentController::webhook()` memverifikasi header `X-Tiketin-Signature` dengan `hash_hmac('sha256', $rawBody, $secret)` dan mencocokkan nominal pembayaran.
- `PaymentService::settlePayment()` menyimpan setiap callback ke tabel `payment_logs` dengan `UNIQUE(gateway_event_id)` untuk menjamin **idempotency** (callback duplikat tidak pernah menerbitkan tiket ganda). Saat status berubah menjadi `Paid`, stok dipindah atomik dari `reserved_qty` ke `sold_qty` lalu `TicketService::issueTicketsForBooking()` menerbitkan E-Ticket.

### 5.5 E-Ticket, QR Code & Atomic Check-in Validation (`FR-045` s.d. `FR-060`)
- Setiap kursi tiket memperoleh `ticket_code` unik dan `qr_token` acak 64 karakter hex (`bin2hex(random_bytes(32))`) yang dirender menjadi **QR Code SVG** oleh `QRCodeService::renderSvg()`.
- Halaman `ETicketController::downloadPdf()` mendukung ekspor biner PDF otomatis jika paket `dompdf/dompdf` terpasang, sekaligus menyediakan tampilan cetak PDF (*print-ready layout*) yang langsung berfungsi tanpa dependensi eksternal.
- `TicketService::validateAndCheckIn()` menggunakan row lock `SELECT ... FOR UPDATE` pada tabel `e_tickets` untuk memverifikasi keaslian tiket, otorisasi petugas pada `event_officers`, status booking `Paid`, dan status tiket `Valid`. Tiket yang sudah `Used` langsung ditolak dan dicatat sebagai percobaan `Rejected` di `check_ins`.

### 5.6 Dashboard Statistik & Pelaporan (`FR-061` s.d. `FR-068`)
- `DashboardController` + `ReportService` menampilkan KPI real-time (total acara, kuota, tiket terjual, pendapatan terverifikasi, rekap check-in QR, grafik penjualan berbasis Canvas, acara populer, dan transaksi terbaru).
- `ReportController` menyajikan filter periode tanggal untuk 4 kelompok laporan menyeluruh (Daftar Acara & Pendapatan per Acara, Penjualan per Kategori Tiket, Transaksi Pembayaran, serta Daftar Peserta & Kehadiran Check-in) yang dapat diekspor ke **Excel (CSV UTF-8 BOM)** maupun **PDF/Print**.

---

## 6. Rancangan Pengujian & Keamanan (PRD Section 12)

### 6.1 Unit Testing (`tests/unit/TiketinBusinessLogicTest.php`)
Mencakup 4 skenario uji otomatis PHPUnit untuk logika bisnis kritis:
1. `testPerhitunganStokTersediaSesuaiPrd()` — memverifikasi rumus `Available = Quota - Reserved - Sold` termasuk kondisi batas nol.
2. `testPerhitunganTotalHargaBookingSesuaiPrd()` — memverifikasi rumus `Total = (Harga × Qty) + Admin Fee - Discount` (contoh PRD Rp505.000).
3. `testQrCodeTokenUnikDanParserPayload()` — memastikan token QR unik 64 karakter, parser payload `TIKETIN|<kode>|<token>`, dan output SVG valid.
4. `testValidasiSignatureWebhookPayment()` — memverifikasi penerimaan signature HMAC-SHA256 sah dan penolakan signature palsu/kosong.

### 6.2 Matriks User Acceptance Testing (UAT — PRD Section 12.3)

| No. | Skenario UAT | Jalur Implementasi | Hasil yang Diharapkan |
|---:|---|---|---|
| 1 | Customer registrasi | `POST /auth/register` (`AuthController::processRegister`) | Akun tersimpan dengan password BCRYPT & role `customer` |
| 2 | Customer login | `POST /auth/login` (`AuthController::processLogin`) | Sesi teregenerasi & diarahkan ke `/customer/dashboard` |
| 3 | Admin/Organizer menambah acara & tiket | `POST /admin/events` & `/admin/events/{id}/tickets` | Acara, poster tervalidasi, & tier tiket tersimpan |
| 4 | Customer memesan tiket | `POST /customer/bookings` (`BookingService::createBooking`) | Booking `Pending` terbentuk, `reserved_qty` bertambah atomik |
| 5 | Customer membayar | `POST /customer/payments/{ref}/confirm` / `POST /webhooks/payment` | Status menjadi `Paid`, `reserved_qty -> sold_qty` |
| 6 | Pembayaran kedaluwarsa (> 15 menit) | `BookingService::releaseExpiredBookings()` | Status menjadi `Expired` dan stok reservasi dilepas |
| 7 | Sistem menerbitkan e-ticket | `TicketService::issueTicketsForBooking()` | E-Ticket & QR token unik tersedia di `/customer/tickets` |
| 8 | Petugas scan tiket valid | `POST /officer/validation/scan` (`TicketService::validateAndCheckIn`) | Status tiket menjadi `Used` & tercatat di `check_ins` |
| 9 | Petugas scan tiket yang sudah digunakan | `POST /officer/validation/scan` | Sistem menolak (`ALREADY_USED`) & mencatat log `Rejected` |
| 10 | Admin mencetak laporan | `GET /admin/reports/export/pdf` & `/export/excel` | Laporan PDF / file Excel berhasil diunduh |

### 6.3 Checklist Pengujian Keamanan (PRD Section 12.4)
- **SQL Injection & XSS (`NFR-006`)**: Query menggunakan Query Builder & parameterized bindings (`?`); seluruh output View di-escape dengan fungsi `esc()`.
- **CSRF & Session Management (`NFR-004`)**: Global filter `csrf` dan `secureheaders` aktif di `app/Config/Filters.php` (hanya mengecualikan `webhooks/payment`), dilengkapi regenerasi sesi saat login/logout.
- **Upload File Validation**: Hanya menerima `image/jpeg`, `image/png`, `image/webp` maksimal 2 MB dengan nama file acak.
- **Concurrent Booking & Check-in**: Menggunakan `InnoDB Transaction` + `SELECT ... FOR UPDATE` pada `ticket_categories` dan `e_tickets`.

---

## 7. Dokumentasi Bukti Screenshot (Landing Page Progres Sebelumnya)

Berikut dokumentasi visual antarmuka **Landing Page TIKETIN** yang telah diambil pada tahap progres pertama (sesuai permintaan, proyek akhir disusun dan didokumentasikan tanpa menjalankan ulang server aplikasi):

| Bukti Screenshot | Deskripsi |
|---|---|
| ![Hero Section & Pencarian](screenshots/01-hero-dan-pencarian.png) | **Hero Section, Form Pencarian, KPI, & Pratinjau E-Ticket QR** — menerapkan palet warna PRD (`#123B72`, `#2563EB`, `#F59E0B`, `#F1F5F9`). |
| ![Kategori & Event Populer](screenshots/02-kategori-dan-event-populer.png) | **5 Jenis Tiket Versi Awal & Event Populer** — menampilkan kuota tersedia secara transparan. |
| ![Event Terbaru & Filter](screenshots/03-event-terbaru-dan-filter.png) | **Katalog Event & Filter Interaktif** — penyaringan kategori *Seminar & Workshop* secara instan. |
| ![Modal Simulasi Tiket](screenshots/04-modal-detail-simulasi-tiket.png) | **Detail Acara & Kalkulator Harga Tiket** — tier habis otomatis nonaktif & kalkulasi `Total = (Harga × Qty) + Rp5.000`. |
| ![Alur & Portal Pengelola](screenshots/05-alur-dan-portal-pengelola.png) | **Alur Pemesanan 4 Langkah & Pratinjau Management Portal** (*Super Admin*, *Event Organizer*, *Ticket Officer*). |
| ![Responsif Mobile](screenshots/07-responsive-mobile.png) | **Pengujian Responsif Mobile (`390×844`)** — tanpa *horizontal overflow* sesuai `NFR-011`. |

*(Tangkapan layar utuh halaman tersedia di `screenshots/06-landing-page-full.png`.)*

---

## 8. Panduan Instalasi & Menjalankan Secara Lokal

Apabila proyek akan dijalankan untuk demo atau pengujian di perangkat lokal:

1. **Siapkan Database MySQL (`db_tiketin`)**:
   - **Cara 1 (Impor SQL langsung)**: Impor file `Tugas14/tiketin/database/db_tiketin.sql` melalui phpMyAdmin atau MySQL CLI.
   - **Cara 2 (CLI Migration & Seeder CI4)**: Buat database kosong `db_tiketin`, lalu jalankan:
     ```powershell
     cd "e:\Tugas Kuliah Semester 5\PBKK\Tugas14\tiketin"
     php spark migrate
     php spark db:seed TiketinSeeder
     ```
2. **Konfigurasi Environment (Opsional)**:
   - Salin `env` menjadi `.env` jika username/password MySQL lokal berbeda dari `root` (kosong).
3. **Jalankan Server Pengembangan**:
   ```powershell
   php spark serve --host localhost --port 8080
   ```
4. **Akun Demo Siap Pakai (Password seluruh akun: `password123`)**:
   - **Super Admin**: `admin@tiketin.id` → `/admin/dashboard`
   - **Event Organizer**: `organizer@tiketin.id` → `/organizer/dashboard`
   - **Ticket Officer**: `officer@tiketin.id` → `/officer/validation`
   - **Customer**: `danar@tiketin.id` → `/customer/dashboard`
5. **Menjalankan Unit Test**:
   ```powershell
   vendor\bin\phpunit tests\unit\TiketinBusinessLogicTest.php
   ```
