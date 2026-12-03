# Laporan Praktikum — Implementasi CRUD Website Toko Online Dinamis (NusaMart) Menggunakan CodeIgniter 4

| Komponen | Keterangan |
|---|---|
| **Nama Mahasiswa** | Danar Rizkia Yuda |
| **NRP** | 5025241128 |
| **Mata Kuliah / Kelas** | Pemrograman Berbasis Kerangka Kerja (PBKK C) |
| **Topik** | CRUD Website Toko Online Dinamis — Storefront, Register & Login Member, Order Member, Logout Session, Admin Produk, & Admin Invoice |
| **Aplikasi / Studi Kasus** | **NusaMart — Online Store** |
| **Framework & Stack** | CodeIgniter `v4.6.5`, PHP `8.1.10`, Bootstrap `5.3.3`, Bootstrap Icons `1.11.3`, MySQL 8.0 (`db_toko_online`) |
| **Lokasi Proyek** | `Tugas 12/toko_online_ci4/` |

---

## 1. Pendahuluan & Tujuan

Dalam pembuatan website dinamis seperti toko online (*e-commerce*), **CRUD (Create, Read, Update, dan Delete)** merupakan fondasi utama yang memungkinkan pengguna (member) maupun administrator untuk menambah, menampilkan, mengubah, dan menghapus data secara terstruktur dan persisten.

Pada proyek ini, dibangun aplikasi toko online **NusaMart** menggunakan framework **CodeIgniter 4 (MVC)** yang mengimplementasikan seluruh **6 komponen utama toko online**:

1. **Halaman Utama Toko Online** — Katalog produk dinamis (Read), pencarian kata kunci, filter kategori, pengurutan harga/nama, halaman detail produk, dan penambahan item ke keranjang belanja.
2. **Register dan Login Member** — Pendaftaran akun member baru (Create) dengan validasi keunikan username/email serta hashing password `BCRYPT`, diikuti autentikasi login terpadu untuk Member dan Administrator beserta pembatasan hak akses berbasis *Role Filter*.
3. **Order Member** — Pengelolaan keranjang belanja berbasis session (Tambah, Ubah Kuantitas, Hapus, Kosongkan), halaman Checkout Order Member, penerbitan nomor invoice otomatis (`INV-YYYYMMDD-XXXX`), pengurangan stok otomatis, serta halaman riwayat dan detail invoice member.
4. **Logout Session** — Penghapusan seluruh atribut sesi autentikasi dan keranjang, regenerasi ID sesi (`$session->regenerate(true)`) untuk mencegah *session fixation*, serta proteksi ulang rute terproteksi (`AuthFilter` & `AdminFilter`).
5. **Halaman Admin — Produk (CRUD)** — Pengelolaan katalog produk lengkap (Read tabel + pencarian/filter, Create produk baru + upload gambar, Update data & gambar, Delete produk) oleh Administrator.
6. **Halaman Admin — Invoice** — Pengelolaan seluruh transaksi masuk dari member (Read daftar invoice + filter status, Detail item pesanan per invoice, Update status pesanan dari *Menunggu Pembayaran* hingga *Selesai/Dibatalkan* dengan pengembalian stok otomatis saat dibatalkan, serta Delete invoice).

---

## 2. Arsitektur MVC & Struktur Direktori Proyek

```text
Tugas 12/
├── README.md                                <- Laporan praktikum lengkap + bukti screenshot
├── Laporan_Toko_Online_CI4.pdf              <- Versi PDF siap kumpul dengan seluruh dokumentasi
├── screenshots/                             <- 13 bukti screenshot eksekusi aplikasi nyata
│   ├── 01-halaman-utama.png
│   ├── 02-register-member.png
│   ├── 03-login-member.png
│   ├── 04-keranjang-belanja.png
│   ├── 05-checkout-order-member.png
│   ├── 06-order-member-invoice.png
│   ├── 07-logout-session.png
│   ├── 08-admin-dashboard.png
│   ├── 09-admin-produk-list.png
│   ├── 10-admin-produk-create.png
│   ├── 11-admin-produk-edit.png
│   ├── 12-admin-invoice-list.png
│   └── 13-admin-invoice-detail.png
└── toko_online_ci4/                         <- Proyek CodeIgniter 4.6.5
    ├── database/
    │   └── db_toko_online.sql               <- Skema 4 tabel MySQL + seed data lengkap
    ├── app/
    │   ├── Common.php                       <- Helper rupiah(), status_badge_class(), product_image_url()
    │   ├── Config/
    │   │   ├── App.php                      <- baseURL = http://localhost:8080/, indexPage = ''
    │   │   ├── Database.php                 <- Koneksi MySQLi db_toko_online
    │   │   ├── Filters.php                  <- Global CSRF, SecureHeaders, alias auth & admin
    │   │   └── Routes.php                   <- 29 route eksplisit (storefront, auth, member, admin)
    │   ├── Filters/
    │   │   ├── AuthFilter.php               <- Proteksi rute checkout & order member
    │   │   └── AdminFilter.php              <- Proteksi rute khusus Administrator (role === 'admin')
    │   ├── Models/
    │   │   ├── UserModel.php                <- Model tabel users
    │   │   ├── ProductModel.php             <- Model tabel products
    │   │   ├── InvoiceModel.php             <- Model tabel invoices
    │   │   └── InvoiceItemModel.php         <- Model tabel invoice_items
    │   ├── Libraries/
    │   │   └── DataStore.php                <- Layer akses data dual-mode (MySQLi + fallback JSON persisten)
    │   ├── Controllers/
    │   │   ├── BaseController.php           <- Shared view data, kalkulasi keranjang server-side
    │   │   ├── HomeController.php           <- Halaman utama toko & detail produk
    │   │   ├── AuthController.php           <- Register, Login, & Logout Session
    │   │   ├── CartController.php           <- CRUD item keranjang belanja
    │   │   ├── OrderController.php          <- Checkout order member, riwayat & detail invoice
    │   │   └── Admin/
    │   │       ├── DashboardController.php  <- Ringkasan KPI toko (produk, stok, invoice, pendapatan)
    │   │       ├── ProdukController.php     <- CRUD Produk Admin + upload gambar
    │   │       └── InvoiceController.php    <- Manajemen Invoice Admin (Read, Detail, Update Status, Delete)
    │   └── Views/
    │       ├── layouts/                     <- store.php & admin.php
    │       ├── store/                       <- home.php, detail.php, cart.php
    │       ├── auth/                        <- register.php, login.php
    │       ├── member/                      <- checkout.php, orders.php, order_detail.php
    │       └── admin/
    │           ├── dashboard.php
    │           ├── produk/                  <- index.php, form.php
    │           └── invoice/                 <- index.php, detail.php
    └── public/
        ├── assets/                          <- Bootstrap 5.3.3, Bootstrap Icons 1.11.3, nusamart.css
        └── uploads/products/                <- Aset gambar produk & direktori hasil upload admin
```

---

## 3. Perancangan Database (`db_toko_online.sql`)

Skema database relasional disiapkan pada `toko_online_ci4/database/db_toko_online.sql` dengan 4 tabel inti yang saling berelasi melalui *Foreign Key*:

```text
┌──────────────────────┐       ┌──────────────────────────┐       ┌─────────────────────────┐
│        users         │ 1   N │         invoices         │ 1   N │      invoice_items      │
├──────────────────────┤──────►├──────────────────────────┤──────►├─────────────────────────┤
│ PK id                │       │ PK id                    │       │ PK id                   │
│    nama              │       │ UQ no_invoice            │       │ FK invoice_id           │
│ UQ username          │       │ FK user_id               │       │ FK product_id           │
│ UQ email             │       │    nama_penerima         │       │    nama_produk          │
│    password (BCRYPT) │       │    no_hp                 │       │    harga                │
│    no_hp             │       │    alamat_kirim          │       │    jumlah               │
│    alamat            │       │    metode_bayar          │       │    subtotal             │
│    role (admin/mbr)  │       │    catatan               │       └───────────▲─────────────┘
│    created_at        │       │    total_bayar           │                   │ N
└──────────────────────┘       │    status                │                   │
                               │    tgl_pesan             │                   │ 1
                               │    batas_bayar           │       ┌───────────┴─────────────┐
                               └──────────────────────────┘       │        products         │
                                                                  ├─────────────────────────┤
                                                                  │ PK id                   │
                                                                  │ UQ kode_produk          │
                                                                  │    nama_produk          │
                                                                  │    kategori             │
                                                                  │    deskripsi            │
                                                                  │    harga                │
                                                                  │    stok                 │
                                                                  │    gambar               │
                                                                  │    created_at/updated_at│
                                                                  └─────────────────────────┘
```

> **Catatan Arsitektur Dual-Mode (`DataStore.php`)**: Ketika layanan MySQL (Laragon/XAMPP) aktif dan `db_toko_online.sql` telah diimpor, seluruh operasi CRUD otomatis mengeksekusi query melalui **CodeIgniter 4 Models (`MySQLi`)**. Apabila MySQL sedang dimatikan saat demonstrasi lokal via `php spark serve`, aplikasi otomatis beralih ke penyimpanan persisten lokal (`writable/data/store.json`) agar seluruh alur CRUD tetap dapat diuji tanpa kegagalan koneksi.

---

## 4. Pemetaan Routing (`app/Config/Routes.php`)

Seluruh endpoint terverifikasi melalui perintah `php spark routes` dengan proteksi filter `csrf`, `auth`, `admin`, dan `secureheaders`:

| Modul Komponen | Method | URI | Controller & Method | Filter |
|---|---|---|---|---|
| **Halaman Utama** | `GET` | `/` | `HomeController::index` | `csrf` |
| **Detail Produk** | `GET` | `/produk/(:num)` | `HomeController::detail/$1` | `csrf` |
| **Register Member** | `GET`, `POST` | `/register` | `AuthController::register`, `attemptRegister` | `csrf` |
| **Login Member/Admin** | `GET`, `POST` | `/login` | `AuthController::login`, `attemptLogin` | `csrf` |
| **Logout Session** | `GET`, `POST` | `/logout` | `AuthController::logout` | `csrf` |
| **Keranjang Belanja** | `GET` / `POST` | `/keranjang`, `/keranjang/{tambah,ubah,hapus,kosongkan}` | `CartController::{index,add,update,remove,clear}` | `csrf` |
| **Order Member** | `GET`, `POST` | `/checkout`, `/checkout/proses` | `OrderController::checkout`, `process` | `csrf`, `auth` |
| **Riwayat & Invoice Member** | `GET` | `/member/orders`, `/member/orders/(:num)` | `OrderController::history`, `detail/$1` | `csrf`, `auth` |
| **Dashboard Admin** | `GET` | `/admin`, `/admin/dashboard` | `Admin\DashboardController::index` | `csrf`, `admin` |
| **Admin — Produk (CRUD)** | `GET`, `POST` | `/admin/produk`, `/create`, `/store`, `/edit/(:num)`, `/update/(:num)`, `/delete/(:num)` | `Admin\ProdukController::{index,create,store,edit,update,delete}` | `csrf`, `admin` |
| **Admin — Invoice** | `GET`, `POST` | `/admin/invoice`, `/(:num)`, `/status/(:num)`, `/delete/(:num)` | `Admin\InvoiceController::{index,detail,updateStatus,delete}` | `csrf`, `admin` |

---

## 5. Implementasi & Dokumentasi Bukti Screenshot (6 Komponen Toko Online)

Seluruh fitur telah diuji secara langsung (*end-to-end*) pada server lokal CodeIgniter 4 (`http://localhost:8080`) menggunakan browser headless Chrome. Berikut rincian implementasi beserta bukti dokumentasi screenshot pada setiap komponen.

### 5.1 Komponen 1 — Membuat Halaman Utama Toko Online

`HomeController::index()` mengambil data katalog produk secara dinamis melalui `DataStore::getProducts()` dengan dukungan parameter pencarian (`?q=`), filter kategori (`?kategori=`), dan pengurutan (`?sort=harga_asc|harga_desc|nama_asc`). Tampilan antarmuka (`app/Views/store/home.php`) menampilkan navbar pencarian, hero section, tombol kategori beserta jumlah item, grid kartu produk responsif, status stok, harga berformat Rupiah, tombol **Beli** (tambah ke keranjang), serta akses detail produk.

![Halaman Utama Toko Online NusaMart](screenshots/01-halaman-utama.png)
*Gambar 1. Halaman Utama Toko Online NusaMart yang menampilkan Hero Banner, filter 5 kategori produk, pengurutan, dan grid 8 produk dinamis.*

---

### 5.2 Komponen 2 — Register dan Login Member

#### A. Register Member (`AuthController::register` & `attemptRegister`)
Form pendaftaran member (`app/Views/auth/register.php`) melakukan validasi server-side terhadap kelengkapan nama, username alfanumerik, format email, nomor HP, alamat pengiriman, panjang password minimal 6 karakter, dan konfirmasi password. Sistem juga memverifikasi keunikan `username` dan `email` sebelum menyimpan data baru dengan enkripsi `password_hash(..., PASSWORD_BCRYPT)` dan role otomatis `member`.

![Form Register Member Baru](screenshots/02-register-member.png)
*Gambar 2. Halaman Register Member dengan pengisian data pengujian akun baru (`Budi Santoso` / `@budisantoso`).*

#### B. Login Member & Admin (`AuthController::login` & `attemptLogin`)
Setelah registrasi berhasil, pengguna diarahkan ke halaman `/login` dengan *flashdata* konfirmasi. Proses autentikasi memverifikasi kredensial menggunakan `password_verify()`, melakukan regenerasi session ID (`$session->regenerate(true)`), lalu mengarahkan pengguna sesuai hak akses (`member` ke halaman utama toko, `admin` ke Dashboard Admin).

![Halaman Login Member dengan Notifikasi Registrasi Berhasil](screenshots/03-login-member.png)
*Gambar 3. Halaman Login menampilkan flash notification registrasi berhasil dan form login untuk Member maupun Administrator.*

---

### 5.3 Komponen 3 — Order Member

#### A. Keranjang Belanja (`CartController`)
Member yang sudah login dapat menambahkan beberapa produk ke keranjang, mengubah kuantitas dengan validasi batas stok tersedia, menghapus item tertentu, atau mengosongkan keranjang. Total harga dihitung ulang di sisi server melalui `BaseController::getDetailedCart()`.

![Halaman Keranjang Belanja Member](screenshots/04-keranjang-belanja.png)
*Gambar 4. Keranjang belanja akun Budi Santoso berisi 1× Headphone Wireless ANC Pro dan 2× Smartwatch Amoled Fitness S4 dengan total Rp 4.230.000.*

#### B. Checkout Order Member (`OrderController::checkout` & `process`)
Halaman `/checkout` dilindungi oleh `AuthFilter` sehingga hanya member yang telah login yang dapat mengaksesnya. Form secara otomatis memuat profil penerima milik member, pilihan metode pembayaran (*Transfer Bank BCA/Mandiri, QRIS/E-Wallet, COD*), serta catatan pesanan. Saat disubmit, sistem membuat record baru di tabel `invoices` & `invoice_items`, **mengurangi stok produk otomatis**, dan mengosongkan keranjang belanja.

![Halaman Checkout Order Member](screenshots/05-checkout-order-member.png)
*Gambar 5. Halaman Checkout Order Member lengkap dengan data alamat penerima, pilihan metode pembayaran QRIS / E-Wallet, dan ringkasan pesanan.*

#### C. Detail Invoice Hasil Order Member (`OrderController::detail`)
Setelah checkout berhasil diproses, sistem menerbitkan nomor invoice unik (`INV-20261201-0003`) beserta batas waktu pembayaran 24 jam dan tombol cetak invoice.

![Detail Invoice Hasil Order Member](screenshots/06-order-member-invoice.png)
*Gambar 6. Halaman Detail Invoice `INV-20261201-0003` yang baru dibuat oleh member Budi Santoso beserta rincian item dan total Rp 4.230.000.*

---

### 5.4 Komponen 4 — Logout Session

Endpoint `/logout` pada `AuthController::logout()` membersihkan seluruh data autentikasi (`isLoggedIn`, `user_id`, `nama`, `username`, `email`, `role`, `login_at`, `cart`) serta memanggil `$session->regenerate(true)` agar file session lama di server dihancurkan dan tidak dapat dipakai ulang. Pengguna kemudian diarahkan ke halaman `/login` dengan notifikasi konfirmasi logout. Ketika pengguna mencoba mengakses `/admin/produk` atau `/checkout` setelah logout, filter `AdminFilter` dan `AuthFilter` secara otomatis menolak akses dan mengalihkan kembali ke `/login`.

![Bukti Logout Session Berhasil](screenshots/07-logout-session.png)
*Gambar 7. Bukti Logout Session berhasil — notifikasi pengakhiran sesi untuk "Budi Santoso" ditampilkan dan navbar kembali ke status tamu (Login / Register).*

---

### 5.5 Komponen 5 — Halaman Admin - Produk (CRUD)

Setelah login menggunakan akun Administrator (`admin` / `admin123`), `AdminFilter` memberikan akses ke panel admin dengan sidebar navigasi khusus.

#### A. Dashboard Admin (`Admin\DashboardController::index`)
Menampilkan ringkasan statistik toko secara real-time: total produk, total stok, total invoice, total pendapatan, jumlah member terdaftar, daftar invoice terbaru, dan produk terbaru.

![Dashboard Admin NusaMart](screenshots/08-admin-dashboard.png)
*Gambar 8. Dashboard Admin menampilkan KPI real-time termasuk invoice baru `INV-20261201-0003` dari member Budi Santoso.*

#### B. Read — Daftar Data Produk (`Admin\ProdukController::index`)
Menampilkan seluruh katalog produk dalam bentuk tabel dilengkapi thumbnail gambar, kode produk, kategori, harga, badge stok (terlihat stok Headphone berkurang dari 18 menjadi 17 dan Smartwatch dari 22 menjadi 20 akibat order member sebelumnya), fitur pencarian & filter kategori, serta tombol aksi **Edit** dan **Hapus**.

![Halaman Admin Daftar Produk CRUD](screenshots/09-admin-produk-list.png)
*Gambar 9. Halaman Admin - Data Produk (CRUD) menampilkan tabel produk dinamis dengan tombol Tambah, Edit, dan Hapus.*

#### C. Create — Tambah Produk Baru (`Admin\ProdukController::create` & `store`)
Admin dapat menambahkan produk baru dengan kode produk otomatis (`PRD-009`), validasi input server-side, serta fitur **upload gambar produk** (`JPG/PNG/WEBP/SVG`) ke `public/uploads/products/`.

![Halaman Admin Form Tambah Produk](screenshots/10-admin-produk-create.png)
*Gambar 10. Form Tambah Produk Baru (`Create`) di halaman Admin untuk menambahkan produk "Mouse Wireless Ergonomis Vertical Pro".*

#### D. Update & Delete — Edit dan Hapus Produk (`Admin\ProdukController::edit`, `update`, `delete`)
Admin dapat memperbarui informasi harga, stok, deskripsi, maupun mengganti gambar produk yang sudah ada, serta menghapus produk secara aman melalui permintaan `POST` berproteksi CSRF dan dialog konfirmasi.

![Halaman Admin Form Edit Produk](screenshots/11-admin-produk-edit.png)
*Gambar 11. Form Edit Data Produk (`Update`) pada produk `PRD-009` dengan perubahan harga menjadi Rp 325.000 dan stok menjadi 35 unit.*

---

### 5.6 Komponen 6 — Halaman Admin - Invoice

#### A. Daftar Seluruh Invoice Pesanan (`Admin\InvoiceController::index`)
Menampilkan seluruh pesanan yang masuk dari para member lengkap dengan nomor invoice, nama penerima, tanggal pesan, metode pembayaran, total bayar, badge status warna-warni, filter status, pencarian, serta tombol **Detail** dan **Hapus Invoice**.

![Halaman Admin Daftar Invoice](screenshots/12-admin-invoice-list.png)
*Gambar 12. Halaman Admin - Data Invoice Pesanan menampilkan daftar seluruh transaksi member termasuk pesanan terbaru `INV-20261201-0003`.*

#### B. Detail Invoice & Update Status Pesanan (`Admin\InvoiceController::detail` & `updateStatus`)
Admin dapat memeriksa detail lengkap penerima, akun member pemesan, catatan pengiriman, daftar item barang (`invoice_items`), serta memperbarui status pesanan (*Menunggu Pembayaran → Diproses → Dikirim → Selesai / Dibatalkan*). Apabila status diubah menjadi **Dibatalkan**, sistem secara otomatis mengembalikan jumlah stok barang ke tabel `products`.

![Halaman Admin Detail Invoice dan Update Status](screenshots/13-admin-invoice-detail.png)
*Gambar 13. Halaman Admin - Detail Invoice `INV-20261201-0003` setelah Admin memperbarui status pesanan menjadi "Diproses".*

---

## 6. Hasil Pengujian End-to-End CRUD & Keamanan

| No | Skenario Pengujian | Komponen | Hasil yang Diharapkan | Status |
|---|---|---|---|---|
| 1 | Membuka `/` dan memfilter/mencari katalog | Halaman Utama | 8 produk tampil dengan gambar, stok, kategori, & harga | **PASS** |
| 2 | Mendaftarkan member baru `@budisantoso` via `/register` | Register Member | Data tersimpan dengan hash BCRYPT, redirect `/login` | **PASS** |
| 3 | Login member menggunakan akun baru via `/login` | Login Member | Session aktif, nama pengguna tampil di navbar | **PASS** |
| 4 | Tambah 2 produk ke keranjang & proses `/checkout` | Order Member | Invoice `INV-20261201-0003` terbit, stok berkurang otomatis | **PASS** |
| 5 | Menekan Logout (`/logout`) lalu akses `/admin/produk` | Logout Session | Sesi hancur, tampil pesan logout, akses admin diblokir | **PASS** |
| 6 | Login sebagai `admin` dan buka `/admin/dashboard` | Admin Auth | Masuk ke Panel Admin dan menampilkan statistik KPI | **PASS** |
| 7 | Admin Create, Read, Update, & Delete produk | Admin - Produk | Produk `PRD-009` berhasil dibuat & diubah; produk uji hapus terhapus | **PASS** |
| 8 | Admin melihat daftar invoice & update status `INV-20261201-0003` | Admin - Invoice | Status berubah menjadi `Diproses` dan persisten | **PASS** |

---

## 7. Panduan Menjalankan Proyek

### A. Menjalankan Cepat dengan PHP Built-in Server (`spark serve`)
```bash
cd "E:\Tugas Kuliah Semester 5\PBKK\Tugas 12\toko_online_ci4"
php spark serve --host localhost --port 8080
```
Buka browser dan akses `http://localhost:8080`.

### B. Integrasi Database MySQL (Laragon / XAMPP)
1. Nyalakan layanan **MySQL** pada Laragon / XAMPP.
2. Impor file SQL `Tugas 12/toko_online_ci4/database/db_toko_online.sql` melalui phpMyAdmin atau perintah:
   ```bash
   mysql -u root < "Tugas 12/toko_online_ci4/database/db_toko_online.sql"
   ```
3. Koneksi default sudah dikonfigurasi pada `app/Config/Database.php` (`localhost`, user `root`, password kosong, database `db_toko_online`).

### C. Akun Pengujian Default
| Role | Username | Email | Password |
|---|---|---|---|
| **Administrator** | `admin` | `admin@nusamart.id` | `admin123` |
| **Member** | `danar` | `danar@student.its.ac.id` | `member123` |
| **Member** | `aulia` | `aulia@nusamart.id` | `member123` |

---

## 8. Kesimpulan

Implementasi aplikasi toko online **NusaMart** berbasis **CodeIgniter 4** telah berhasil memenuhi seluruh komponen yang dipersyaratkan: Halaman Utama Toko Online, Register dan Login Member, Order Member beserta keranjang dan checkout, Logout Session yang aman, Halaman Admin Produk dengan operasi CRUD lengkap, serta Halaman Admin Invoice dengan rincian item dan pembaruan status pesanan. Seluruh fitur telah terverifikasi bekerja secara nyata dengan proteksi CSRF, hashing password `BCRYPT`, dan *Role-Based Filter*.
