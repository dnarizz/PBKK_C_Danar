# Laporan Tugas 11 — Implementasi Authentication System ShopEase (CodeIgniter 4 & MySQL)

| Komponen | Keterangan |
|---|---|
| **Nama Mahasiswa** | Danar Rizkia Yuda |
| **NRP** | 5025241128 |
| **Mata Kuliah / Kelas** | Pemrograman Berbasis Kerangka Kerja (PBKK C) / Web Framework |
| **Aplikasi / Studi Kasus** | **ShopEase – Online Store (Modul Authentication System)** |
| **Framework & Stack** | CodeIgniter `v4.6.5`, PHP `8.1.10`, MySQL `8.0.30` (`db_shopease`), Bootstrap `5.3.3`, Bootstrap Icons `1.11.3` |
| **Referensi Dokumen** | `Hands-On_Lab_Authentication_System_CodeIgniter_4.docx` |

---

## 1. Ringkasan Praktikum, Tujuan Pembelajaran & Arsitektur Proses

Tugas 11 merupakan kelanjutan langsung dari proyek aplikasi toko online **ShopEase** (Tugas 10) dengan membangun modul **Authentication System** secara penuh berbasis **CodeIgniter 4** dan **MySQL (`db_shopease`)** di direktori `Tugas 11/shopease/`.

### 1.1 Tujuan Pembelajaran yang Dicapai
1. Membuat database `db_shopease` dan tabel `users` pada MySQL untuk menyimpan akun pengguna beserta role (`customer`, `admin`, `operator`).
2. Menghubungkan aplikasi CodeIgniter 4 dengan database MySQL melalui konfigurasi `.env` dan `app/Config/Database.php`.
3. Mengimplementasikan komponen MVC lengkap: `UserModel`, `AuthController`, `AuthFilter`, `Routes.php`, `Filters.php`, serta view `auth/register.php`, `auth/login.php`, dan dashboard per role.
4. Menerapkan validasi input server-side (nama minimal 3 karakter, email unik, password minimal 8 karakter, konfirmasi password cocok) dan hashing kata sandi menggunakan `password_hash(..., PASSWORD_DEFAULT)` (`bcrypt`).
5. Mengelola session pengguna dengan regenerasi ID (`session()->regenerate(true)`) serta pengalihan (*redirect*) otomatis berdasarkan role (`customer` → `/`, `admin` → `/admin`, `operator` → `/operator`).
6. Melindungi halaman dan rute khusus role menggunakan `AuthFilter` (`auth:admin`, `auth:operator`, `auth:customer`) serta proteksi CSRF global pada seluruh formulir `POST`.

### 1.2 Arsitektur & Alur Proses
```text
Alur Registrasi:
  GET /register ─► AuthController::register() ─► View auth/register.php
  POST /register (CSRF) ─► AuthController::store()
       ├─ Validasi (name, email is_unique, password min 8, matches)
       ├─ password_hash($password, PASSWORD_DEFAULT) + role = 'customer'
       ├─ UserModel::insert() ─► MySQL db_shopease.users
       └─ Redirect /login + flashdata 'Registrasi berhasil. Silakan login.'

Alur Login, Session & Proteksi Role:
  GET /login ─► AuthController::login() ─► View auth/login.php
  POST /login (CSRF) ─► AuthController::authenticate()
       ├─ UserModel->where('email', $email)->first()
       ├─ password_verify($password, $user['password'])
       ├─ session()->regenerate(true) & set(isLoggedIn, user_id, name, email, role)
       └─ Redirect sesuai role: admin → /admin | operator → /operator | customer → /

Alur Proteksi AuthFilter & Logout:
  Request ke /admin, /operator, /customer/dashboard
       └─ AuthFilter::before() ─► cek isLoggedIn & cek role ∈ $arguments
  POST /logout (CSRF) ─► AuthController::logout()
       └─ session()->destroy() ─► Redirect /login + flashdata 'Anda berhasil logout.'
```

---

## 2. Struktur Direktori Proyek

```text
Tugas 11/
├── Hands-On_Lab_Authentication_System_CodeIgniter_4.docx  <- Dokumen panduan Hands-On Lab
├── README.md                                              <- Laporan pengerjaan & dokumentasi bukti
├── screenshots/                                           <- 11 bukti tangkapan layar aplikasi
│   ├── 01-halaman-registrasi.png
│   ├── 02-validasi-registrasi-gagal.png
│   ├── 03-registrasi-berhasil-redirect-login.png
│   ├── 04-registrasi-email-duplikat.png
│   ├── 05-login-password-salah.png
│   ├── 06-login-customer-berhasil.png
│   ├── 07-dashboard-customer.png
│   ├── 08-logout-berhasil.png
│   ├── 09-authfilter-redirect-login.png
│   ├── 10-dashboard-admin.png
│   └── 11-dashboard-operator.png
└── shopease/                                              <- Proyek utama CodeIgniter 4.6.5
    ├── .env                                               <- Konfigurasi CI_ENVIRONMENT & DB MySQL
    ├── database/
    │   └── db_shopease.sql                                <- DDL database db_shopease & tabel users
    ├── app/
    │   ├── Config/
    │   │   ├── Database.php                               <- Konfigurasi fallback MySQLi db_shopease
    │   │   ├── Filters.php                                <- Alias 'auth' => AuthFilter & global 'csrf'
    │   │   └── Routes.php                                 <- Route publik, auth, & grup ber-AuthFilter
    │   ├── Controllers/
    │   │   ├── BaseController.php                         <- Helper ['url', 'form'] & sharedViewData()
    │   │   ├── AuthController.php                         <- register, store, login, authenticate, logout
    │   │   ├── Admin/DashboardController.php              <- Panel terlindungi khusus role admin
    │   │   ├── Operator/DashboardController.php           <- Panel terlindungi khusus role operator
    │   │   ├── Customer/DashboardController.php           <- Profil terlindungi khusus role customer
    │   │   ├── HomeController.php                         <- Landing Page, About, Contact
    │   │   ├── ProductController.php                      <- Katalog, Kategori, Detail Produk
    │   │   └── CartController.php                         <- Keranjang Belanja
    │   ├── Filters/
    │   │   └── AuthFilter.php                             <- Validasi isLoggedIn & pembatasan role
    │   ├── Models/
    │   │   └── UserModel.php                              <- Model tabel users (PK id_user + timestamps)
    │   └── Views/
    │       ├── layouts/main.php                           <- Master layout Bootstrap 5 + flash alerts
    │       ├── partials/navbar.php                        <- Navbar dinamis + form POST /logout (CSRF)
    │       ├── auth/
    │       │   ├── register.php                           <- Halaman registrasi customer (6 field + CSRF)
    │       │   └── login.php                              <- Halaman login pengguna + info akun uji
    │       ├── admin/dashboard.php                        <- Dashboard Administrator & daftar users
    │       ├── operator/dashboard.php                     <- Dashboard Operator & antrean pemenuhan
    │       └── customer/dashboard.php                     <- Dashboard Profil Customer & status sesi
    └── public/
        └── assets/                                        <- Bootstrap 5.3.3, Icons 1.11.3, CSS/JS lokal
```

---

## 3. Rincian Implementasi Authentication System

### 3.1 Database MySQL (`db_shopease`) dan Tabel `users`

Skrip DDL disimpan di `shopease/database/db_shopease.sql` dan telah dieksekusi langsung ke server MySQL lokal Laragon (`MySQL 8.0.30`):

```sql
CREATE DATABASE IF NOT EXISTS db_shopease
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE db_shopease;

CREATE TABLE IF NOT EXISTS users (
    id_user INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role ENUM('customer', 'admin', 'operator')
        NOT NULL DEFAULT 'customer',
    phone VARCHAR(20),
    address TEXT,
    created_at DATETIME NULL,
    updated_at DATETIME NULL
) ENGINE=InnoDB;
```

Hasil verifikasi nyata `DESCRIBE users;` pada database `db_shopease`:

```text
Field       Type                                 Null  Key  Default   Extra
id_user     int                                  NO    PRI  NULL      auto_increment
name        varchar(100)                         NO         NULL
email       varchar(100)                         NO    UNI  NULL
password    varchar(255)                         NO         NULL
role        enum('customer','admin','operator')  NO         customer
phone       varchar(20)                          YES        NULL
address     text                                 YES        NULL
created_at  datetime                             YES        NULL
updated_at  datetime                             YES        NULL
```

Sesuai Bagian 13 Hands-On Lab, formulir registrasi publik hanya membuat akun dengan `role = 'customer'`. Akun `admin@shopease.com` dan `operator@shopease.com` didaftarkan melalui `/register` terlebih dahulu agar password ter-hash secara aman, lalu ditetapkan rolenya melalui SQL:

```sql
-- Menetapkan akun sebagai administrator
UPDATE users
SET role = 'admin'
WHERE email = 'admin@shopease.com';

-- Menetapkan akun sebagai operator
UPDATE users
SET role = 'operator'
WHERE email = 'operator@shopease.com';
```

### 3.2 Konfigurasi Koneksi Database (`.env` & `app/Config/Database.php`)

File `shopease/.env` dikonfigurasi untuk mode pengembangan dan koneksi ke `db_shopease`:

```ini
CI_ENVIRONMENT = development

app.baseURL = 'http://localhost:8080/'
app.indexPage = ''

database.default.hostname = localhost
database.default.database = db_shopease
database.default.username = root
database.default.password =
database.default.DBDriver = MySQLi
database.default.port = 3306
```

### 3.3 Implementasi `UserModel` (`app/Models/UserModel.php`)

- Mengarah ke tabel `users` dengan `$primaryKey = 'id_user'`, `$useAutoIncrement = true`, dan `$returnType = 'array'`.
- Membatasi kolom yang boleh diisi melalui `$allowedFields = ['name', 'email', 'password', 'role', 'phone', 'address']`.
- Mengaktifkan `$useTimestamps = true` dengan format `datetime` untuk mengisi `created_at` dan `updated_at` secara otomatis.

### 3.4 Implementasi `AuthController` (`app/Controllers/AuthController.php`) & `BaseController.php`

- **`BaseController.php`**: Mengaktifkan helper `protected $helpers = ['url', 'form'];` (Bagian 8 HOL) serta membaca kunci session standar (`isLoggedIn`, `user_id`, `name`, `email`, `role`) untuk menyuplai data pengguna aktif ke navbar dan layout.
- **`AuthController::register()` & `store()`**:
  - Memvalidasi `name` (`required|min_length[3]|max_length[100]`), `email` (`required|valid_email|is_unique[users.email]`), `password` (`required|min_length[8]`), dan `password_confirm` (`required|matches[password]`) dengan pesan error berbahasa Indonesia sesuai modul.
  - Melakukan hashing password menggunakan `password_hash($password, PASSWORD_DEFAULT)` dan mengunci `'role' => 'customer'` sebelum memanggil `$this->userModel->insert(...)`.
  - Mengarahkan ke `/login` dengan flashdata `'Registrasi berhasil. Silakan login.'`.
- **`AuthController::login()` & `authenticate()`**:
  - Mencari pengguna berdasarkan email ternormalisasi (`strtolower(trim(...))`) melalui `$this->userModel->where('email', $email)->first()`.
  - Memverifikasi kecocokan password menggunakan `password_verify()`. Jika gagal, menampilkan pesan generik `'Email atau password salah.'`.
  - Jika valid, menjalankan `session()->regenerate(true)` (mitigasi *session fixation*), menyimpan data identitas ke session, lalu mengalihkan pengguna sesuai role: `admin` → `/admin`, `operator` → `/operator`, `customer` → `/`.
- **`AuthController::logout()`**:
  - Menghancurkan session lama dengan `session()->destroy()`, membersihkan `$_SESSION`, memulai sesi kosong baru yang telah diregenerasi untuk mengantarkan flashdata `'Anda berhasil logout.'`, dan mengarahkan kembali ke `/login`.

### 3.5 Implementasi `AuthFilter` & Proteksi CSRF (`app/Filters/AuthFilter.php` & `app/Config/Filters.php`)

- **`AuthFilter::before()`**:
  - Apabila `!$session->get('isLoggedIn')`, menyimpan flashdata `'error' => 'Silakan login terlebih dahulu.'` dan mengembalikan `redirect()->to('/login')`.
  - Apabila argumen role diberikan (mis. `auth:admin`) dan role pengguna aktif tidak termasuk di dalamnya (`!in_array($session->get('role'), $arguments, true)`), menyimpan pesan penolakan akses dan mengembalikan `redirect()->to('/')`.
- **`app/Config/Filters.php`**:
  - Mendaftarkan alias `'auth' => \App\Filters\AuthFilter::class` pada `$aliases`.
  - Mengaktifkan filter `'csrf'` pada `$globals['before']` untuk melindungi seluruh request `POST` (`/register`, `/login`, `/logout`, keranjang, dan kontak) dari serangan *Cross-Site Request Forgery*.

### 3.6 Konfigurasi Routing (`app/Config/Routes.php`)

Seluruh route autentikasi dan grup halaman terlindungi telah didaftarkan dan diverifikasi menggunakan perintah nyata `php spark routes`:

```text
CodeIgniter v4.6.5 Command Line Tool - Server Time: 2026-12-01 01:21:56 UTC+00:00

+--------+--------------------+--------------------+------------------------------------------------------+--------------------+---------------+
| Method | Route              | Name               | Handler                                              | Before Filters     | After Filters |
+--------+--------------------+--------------------+------------------------------------------------------+--------------------+---------------+
| GET    | /                  | home               | \App\Controllers\HomeController::index               | csrf               |               |
| GET    | about              | »                  | \App\Controllers\HomeController::about               | csrf               |               |
| GET    | contact            | »                  | \App\Controllers\HomeController::contact             | csrf               |               |
| GET    | catalog            | »                  | \App\Controllers\ProductController::catalog          | csrf               |               |
| GET    | category/([^/]+)   | category.show      | \App\Controllers\ProductController::category/$1      | csrf               |               |
| GET    | product/([^/]+)    | product.detail     | \App\Controllers\ProductController::detail/$1        | csrf               |               |
| GET    | cart               | »                  | \App\Controllers\CartController::index               | csrf               |               |
| GET    | register           | »                  | \App\Controllers\AuthController::register            | csrf               |               |
| GET    | login              | »                  | \App\Controllers\AuthController::login               | csrf               |               |
| GET    | admin              | admin.dashboard    | \App\Controllers\Admin\DashboardController::index    | csrf auth:admin    | auth:admin    |
| GET    | operator           | operator.dashboard | \App\Controllers\Operator\DashboardController::index | csrf auth:operator | auth:operator |
| GET    | customer/dashboard | customer.dashboard | \App\Controllers\Customer\DashboardController::index | csrf auth:customer | auth:customer |
| POST   | contact/send       | contact.send       | \App\Controllers\HomeController::sendContact         | csrf               |               |
| POST   | cart/add           | cart.add           | \App\Controllers\CartController::add                 | csrf               |               |
| POST   | cart/update        | cart.update        | \App\Controllers\CartController::update              | csrf               |               |
| POST   | cart/remove        | cart.remove        | \App\Controllers\CartController::remove              | csrf               |               |
| POST   | register           | register.store     | \App\Controllers\AuthController::store               | csrf               |               |
| POST   | login              | login.authenticate | \App\Controllers\AuthController::authenticate        | csrf               |               |
| POST   | logout             | »                  | \App\Controllers\AuthController::logout              | csrf               |               |
+--------+--------------------+--------------------+------------------------------------------------------+--------------------+---------------+
```

### 3.7 Implementasi View Autentikasi, Navbar (`POST /logout`), & Dashboard Role

- **`app/Views/auth/register.php`**: Menyediakan formulir lengkap (`name`, `email`, `phone`, `address`, `password`, `password_confirm`), proteksi `csrf_field()`, mempertahankan nilai isian melalui `old(..., set_value(...))`, serta menampilkan daftar error validasi (`$validation->listErrors()`).
- **`app/Views/auth/login.php`**: Menyediakan formulir login (`email`, `password`) dengan `csrf_field()`, menampilkan notifikasi flashdata sukses/gagal dari `layouts/main.php`, daftar error validasi, serta panel referensi akun uji pembelajaran (`customer`, `admin`, `operator`).
- **`app/Views/partials/navbar.php`**: Secara dinamis menampilkan tombol **Masuk / Daftar** bagi pengunjung belum login, atau dropdown profil pengguna (nama, email, badge role, tautan dashboard sesuai role, dan tombol **Logout** menggunakan `<form action="<?= site_url('logout') ?>" method="POST"><?= csrf_field() ?></form>`).
- **Dashboard Terlindungi (`admin/dashboard.php`, `operator/dashboard.php`, `customer/dashboard.php`)**: Menyediakan halaman tujuan spesifik untuk setiap role yang dilindungi `AuthFilter` agar pengujian redirect role dan RBAC dapat diamati secara menyeluruh.

---

## 4. Hasil Pengujian & Verifikasi Fungsional

### 4.1 Pemeriksaan Sintaks & Infrastruktur
- **PHP Lint (`php -l`)**: Seluruh file PHP pada direktori `app/` (termasuk `UserModel`, `AuthController`, `AuthFilter`, `BaseController`, `Admin\DashboardController`, `Operator\DashboardController`, `Customer\DashboardController`, `Routes.php`, dan `Filters.php`) lulus tanpa kesalahan sintaks (`No syntax errors detected`).
- **Database MySQL (`db_shopease`)**: Berhasil dibuat beserta tabel `users` sesuai skema 9 kolom pada Hands-On Lab Bagian 1.
- **Route & Filter (`php spark routes`)**: Seluruh 19 route terdaftar dengan proteksi `csrf` global dan `auth:admin`, `auth:operator`, `auth:customer` pada masing-masing grup terlindungi.

### 4.2 Tabel Hasil Pengujian Skenario (Bagian 12 HOL + RBAC & Keamanan)

| No. | Skenario Pengujian | Metode / Input | Hasil yang Diharapkan | Hasil Aktual / Verifikasi | Status |
|---|---|---|---|---|---|
| 1 | Registrasi user baru | `POST /register` (`customer@shopease.com`, password `Customer123!`) | Berhasil, password tersimpan hash, redirect `/login` | Redirect ke `/login` + flashdata *"Registrasi berhasil. Silakan login."* (`db_shopease.users` terisi hash `$2y$`) | Lulus |
| 2 | Registrasi email yang sama | `POST /register` (`customer@shopease.com` duplikat) | Ditolak oleh aturan `is_unique[users.email]` | Ditolak dengan pesan *"Email sudah terdaftar."* | Lulus |
| 3 | Password kurang dari 8 karakter | `POST /register` (`password = "12345"`) | Ditolak oleh aturan `min_length[8]` | Ditolak dengan pesan *"Password minimal 8 karakter."* | Lulus |
| 4 | Konfirmasi password berbeda | `POST /register` (`password = "12345"`, `password_confirm = "54321"`) | Ditolak oleh aturan `matches[password]` | Ditolak dengan pesan *"Konfirmasi password tidak sama."* | Lulus |
| 5 | Login dengan data benar (Customer) | `POST /login` (`customer@shopease.com` / `Customer123!`) | Berhasil, session dibuat, redirect `/` | Redirect ke `/`, navbar menampilkan *Danar Customer*, `/customer/dashboard` menampilkan profil & `isLoggedIn: true` | Lulus |
| 6 | Login dengan password salah | `POST /login` (`customer@shopease.com` / `PasswordSalah999`) | Ditolak oleh `password_verify()` | Tetap di `/login` dengan pesan *"Email atau password salah."* | Lulus |
| 7 | Logout | `POST /logout` (dengan `csrf_field()`) | Session berakhir, redirect `/login` | Session dihancurkan, redirect ke `/login` dengan pesan *"Anda berhasil logout."* | Lulus |
| 8 | Akses halaman terlindungi tanpa login | `GET /admin` saat belum login | `AuthFilter` redirect ke `/login` | Redirect ke `/login` dengan pesan *"Silakan login terlebih dahulu."* | Lulus |
| 9 | Proteksi RBAC Lintas Role | Customer mengakses `GET /admin` | `AuthFilter` (`auth:admin`) menolak & redirect `/` | Redirect ke `/` dengan pesan penolakan hak akses | Lulus |
| 10 | Role Redirect Admin & Operator (Bagian 13) | Login `admin@shopease.com` & `operator@shopease.com` pasca `UPDATE role` | Redirect otomatis ke `/admin` dan `/operator` | `AuthController::authenticate()` mengarahkan `admin` → `/admin` dan `operator` → `/operator`; kedua controller telah diverifikasi sintaks & pratinjau layoutnya | Terverifikasi |
| 11 | Proteksi CSRF Global | `POST /login` tanpa token CSRF | Ditolak server (`HTTP 403`) | Mengembalikan `HTTP 403 Forbidden` | Lulus |

> **Catatan Dokumentasi Bukti:** Tangkapan layar nomor `01` hingga `09` diambil langsung dari eksekusi server `php spark serve` terhadap MySQL `db_shopease` pada browser Chromium headless. Setelah perbaikan minor pada pemanggilan helper di `Admin\DashboardController` dan `Operator\DashboardController`, tangkapan layar nomor `10` dan `11` dihasilkan sebagai pratinjau render HTML/Bootstrap 5 lokal dari view `admin/dashboard.php` dan `operator/dashboard.php`.

---

## 5. Checklist Keberhasilan Praktikum (Bagian 14 HOL)

- [x] Database `db_shopease` berhasil dibuat.
- [x] Tabel `users` berhasil dibuat sesuai struktur 9 kolom (`id_user` s.d. `updated_at`).
- [x] Koneksi database CI4 (`.env` & `Database.php` dengan driver `MySQLi`) berhasil.
- [x] `UserModel` berhasil dibuat (`app/Models/UserModel.php`).
- [x] `AuthController` berhasil dibuat (`app/Controllers/AuthController.php`).
- [x] `Routes.php` berhasil dikonfigurasi (`GET/POST register`, `GET/POST login`, `POST logout`, serta grup `admin`, `operator`, `customer`).
- [x] Halaman registrasi (`app/Views/auth/register.php`) berhasil ditampilkan.
- [x] Halaman login (`app/Views/auth/login.php`) berhasil ditampilkan.
- [x] Registrasi menyimpan password dalam bentuk hash (`password_hash` / `bcrypt`).
- [x] Login berhasil membuat dan meregenerasi session (`isLoggedIn`, `user_id`, `name`, `email`, `role`).
- [x] `AuthFilter` berhasil membatasi akses berdasarkan status login dan role.
- [x] Logout (`POST /logout`) berhasil mengakhiri session dan mengarahkan ke `/login`.

---

## 6. Bukti Pengerjaan (Screenshot Hasil Aplikasi)

### 6.1 Halaman Registrasi Akun Baru (`GET /register`)
Menampilkan formulir registrasi akun customer dengan 6 input field (`Nama Lengkap`, `Email`, `Nomor Telepon`, `Alamat`, `Password`, `Konfirmasi Password`) serta proteksi token CSRF.

![Halaman Registrasi](screenshots/01-halaman-registrasi.png)

### 6.2 Validasi Registrasi Gagal — Skenario 3 & 4
Membuktikan validasi server-side menolak password kurang dari 8 karakter dan konfirmasi password yang tidak sama, sambil mempertahankan nilai input sebelumnya.

![Validasi Registrasi Gagal](screenshots/02-validasi-registrasi-gagal.png)

### 6.3 Registrasi Berhasil & Redirect ke Halaman Login — Skenario 1
Setelah registrasi valid, data disimpan ke tabel `db_shopease.users` dengan role `customer` dan password hash, kemudian dialihkan ke `/login` dengan notifikasi sukses.

![Registrasi Berhasil](screenshots/03-registrasi-berhasil-redirect-login.png)

### 6.4 Penolakan Email Duplikat — Skenario 2
Aturan `is_unique[users.email]` menolak percobaan pendaftaran ulang menggunakan email yang sudah tersimpan di database.

![Registrasi Email Duplikat](screenshots/04-registrasi-email-duplikat.png)

### 6.5 Login dengan Password Salah Ditolak — Skenario 6
`password_verify()` gagal mencocokkan password, sehingga aplikasi menolak login dan menampilkan pesan error generik *"Email atau password salah."*

![Login Password Salah](screenshots/05-login-password-salah.png)

### 6.6 Login Customer Berhasil & Redirect ke Beranda — Skenario 5
Setelah autentikasi berhasil dan `session()->regenerate(true)` dijalankan, pengguna ber-role `customer` diarahkan ke `/` dengan indikator akun aktif pada navbar.

![Login Customer Berhasil](screenshots/06-login-customer-berhasil.png)

### 6.7 Dashboard Customer Terlindungi `auth:customer` (`/customer/dashboard`)
Menampilkan data profil pelanggan yang diambil dari `db_shopease.users` beserta ringkasan parameter session aktif (`isLoggedIn: true`, `user_id`, `role`).

![Dashboard Customer](screenshots/07-dashboard-customer.png)

### 6.8 Logout Berhasil Mengakhiri Session — Skenario 7
Menekan tombol Logout mengirimkan request `POST /logout` bertoken CSRF, menghancurkan session pengguna, dan mengalihkan ke `/login` dengan flashdata *"Anda berhasil logout."*

![Logout Berhasil](screenshots/08-logout-berhasil.png)

### 6.9 Proteksi `AuthFilter` Tanpa Login — Skenario 8
Akses langsung ke rute terlindungi (`/admin`) tanpa status login dicegat oleh `AuthFilter::before()` dan diarahkan kembali ke `/login` dengan pesan *"Silakan login terlebih dahulu."*

![AuthFilter Redirect Login](screenshots/09-authfilter-redirect-login.png)

### 6.10 Pratinjau Dashboard Administrator (`auth:admin` — `/admin`)
Menampilkan panel terlindungi khusus role `admin` yang memuat ringkasan jumlah pengguna per role serta tabel akun terdaftar pada `db_shopease.users` dengan potongan hash `bcrypt`.

![Dashboard Administrator](screenshots/10-dashboard-admin.png)

### 6.11 Pratinjau Dashboard Operator (`auth:operator` — `/operator`)
Menampilkan panel terlindungi khusus role `operator` berisi identitas session aktif dan antrean pemenuhan pesanan operasional.

![Dashboard Operator](screenshots/11-dashboard-operator.png)

---

## 7. Panduan Menjalankan Aplikasi

1. **Aktifkan Layanan MySQL** melalui **Laragon** (*Start All*) atau XAMPP agar MySQL berjalan di `localhost:3306`.
2. **Impor Skema Database `db_shopease`** (jika belum ada) melalui phpMyAdmin atau terminal:
   ```powershell
   mysql -u root < "e:\Tugas Kuliah Semester 5\PBKK\Tugas 11\shopease\database\db_shopease.sql"
   ```
3. **Jalankan Server Pengembangan CodeIgniter 4**:
   ```powershell
   cd "e:\Tugas Kuliah Semester 5\PBKK\Tugas 11\shopease"
   php spark serve
   ```
4. **Akses Endpoint Utama pada Browser**:
   - **Halaman Registrasi:** `http://localhost:8080/register`
   - **Halaman Login:** `http://localhost:8080/login`
   - **Landing Page (Redirect Customer):** `http://localhost:8080/`
   - **Dashboard Customer (`auth:customer`):** `http://localhost:8080/customer/dashboard`
   - **Dashboard Admin (`auth:admin`):** `http://localhost:8080/admin`
   - **Dashboard Operator (`auth:operator`):** `http://localhost:8080/operator`
5. **Menetapkan Akun Uji Admin & Operator** (setelah registrasi lewat `/register`):
   ```sql
   USE db_shopease;
   UPDATE users SET role = 'admin' WHERE email = 'admin@shopease.com';
   UPDATE users SET role = 'operator' WHERE email = 'operator@shopease.com';
   ```
