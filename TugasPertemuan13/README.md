# Laporan Praktikum — Implementasi CRUD Laravel: Sistem Peminjaman Buku Perpustakaan Desa (PustakaDesa)

| Komponen | Keterangan |
|---|---|
| **Nama Mahasiswa** | Danar Rizkia Yuda |
| **NRP** | 5025241128 |
| **Mata Kuliah / Kelas** | Pemrograman Berbasis Kerangka Kerja (PBKK C) |
| **Tugas / Topik** | Tugas 13 — CRUD Laravel: Sistem Peminjaman Buku Perpustakaan Desa |
| **Aplikasi / Studi Kasus** | **PustakaDesa — Perpustakaan Desa Sukamaju** |
| **Framework & Stack** | Laravel `v10.50.5`, PHP `8.1.10`, Blade, Eloquent ORM, Bootstrap `5.3.3`, Bootstrap Icons `1.11.3`, MySQL `8.0` (`db_perpustakaan_desa`) / SQLite |
| **Lokasi Proyek** | `Tugas 13/perpustakaan_desa/` |

---

## 1. Pendahuluan, Analisis Masalah & Pemetaan Use Case

### 1.1 Latar Belakang Masalah

Sistem peminjaman buku di Perpustakaan Desa sebelumnya masih dilakukan secara manual. Calon peminjam harus terdaftar sebagai anggota perpustakaan dan memiliki kartu anggota terlebih dahulu sebelum dapat meminjam buku.

- **Alur Peminjaman:** Peminjam menyerahkan buku dan kartu anggota kepada petugas. Petugas mencatat 7 informasi utama transaksi (*nomor induk buku, judul buku, nama pengarang, tanggal peminjaman, tanggal pengembalian, nomor anggota peminjam, dan nama anggota peminjam*), menyerahkan buku kepada peminjam, dan **menyimpan kartu anggota peminjam**.
- **Alur Pengembalian, Denda & Perpanjangan:** Peminjam menyerahkan buku yang dipinjam kepada petugas, lalu petugas mencocokkan tanggal pengembalian. Apabila melewati batas tanggal pengembalian, peminjam dikenakan **denda keterlambatan** (Rp 1.000/hari). Apabila peminjam ingin **memperpanjang masa peminjaman**, proses kembali mengikuti alur peminjaman dengan memperbarui tanggal pengembalian sementara kartu anggota tetap disimpan petugas. Setelah buku dikembalikan, petugas menyimpan buku kembali ke rak (stok bertambah) dan **mengembalikan kartu anggota kepada peminjam**.

### 1.2 Kebutuhan Fungsional & Pemetaan Aktor (Use Case)

Aplikasi **PustakaDesa** dirancang menggunakan arsitektur MVC **Laravel 10** untuk memenuhi seluruh kebutuhan pustakawan sekaligus mencerminkan ketiga aktor pada Use Case Diagram:

| Aktor | Hak Akses & Use Case yang Diimplementasikan |
|---|---|
| **Peminjam (Anggota)** | Akses **Portal Katalog Publik** tanpa login untuk **mencari buku** (berdasarkan judul, pengarang, nomor induk, kategori, dan status stok), melihat lokasi rak, mengecek status kartu anggota & daftar pinjaman aktif, serta panduan **menyerahkan buku & kartu anggota** kepada petugas. |
| **Admin Perpustakaan** | Login sebagai `admin`. Bertanggung jawab penuh atas **Mengelola Data Buku** (*Memasukkan data buku, Mengubah data buku, Menghapus data buku, Melihat detail & riwayat*) serta memiliki akses supervisi ke seluruh modul (Dashboard, Anggota, Peminjaman, Pengembalian, Laporan). |
| **Petugas (Pustakawan)** | Login sebagai `petugas`. Mengelola **Data Anggota & Kartu Anggota** (*Tambah, Ubah, Hapus, Cetak Kartu*), **Mengelola Data Peminjaman** (*Catat peminjaman baru, Ubah data peminjaman, Perpanjangan masa pinjam, Hapus*), **Mencatat Transaksi Pengembalian & Denda**, **Laporan - Laporan & Export**, serta melihat katalog Data Buku. |

---

## 2. Arsitektur MVC & Struktur Direktori Proyek

```text
Tugas 13/
├── README.md                                  <- Laporan dokumentasi pengerjaan + bukti screenshot
├── Laporan_Perpustakaan_Desa_Laravel.pdf      <- Versi PDF siap kumpul dengan seluruh dokumentasi
├── screenshots/                               <- 14 bukti screenshot eksekusi aplikasi nyata
│   ├── 01-portal-katalog-publik.png
│   ├── 02-login-multi-role.png
│   ├── 03-dashboard-pustakawan.png
│   ├── 04-data-buku-admin.png
│   ├── 05-tambah-data-buku.png
│   ├── 06-data-anggota-petugas.png
│   ├── 07-kartu-anggota-digital.png
│   ├── 08-transaksi-peminjaman-list.png
│   ├── 09-catat-peminjaman-baru.png
│   ├── 10-detail-dan-perpanjangan.png
│   ├── 11-pengembalian-dan-denda.png
│   ├── 12-proses-pengembalian-terlambat.png
│   ├── 13-laporan-perpustakaan.png
│   └── 14-cetak-laporan-resmi.png
└── perpustakaan_desa/                         <- Proyek Laravel 10.50.5
    ├── database/
    │   ├── db_perpustakaan_desa.sql           <- Skema SQL MySQL siap impor (phpMyAdmin / Laragon)
    │   ├── database.sqlite                    <- Database SQLite siap pakai (sudah ter-seed)
    │   ├── migrations/
    │   │   ├── 2014_10_12_000000_create_users_table.php
    │   │   ├── 2026_12_01_000001_create_buku_table.php
    │   │   ├── 2026_12_01_000002_create_anggota_table.php
    │   │   └── 2026_12_01_000003_create_peminjaman_table.php
    │   └── seeders/
    │       └── DatabaseSeeder.php             <- Seed 2 akun, 12 buku, 8 anggota, 9 transaksi contoh
    ├── app/
    │   ├── Http/
    │   │   ├── Middleware/RoleMiddleware.php  <- Pembatasan hak akses berbasis peran (admin / petugas)
    │   │   └── Controllers/
    │   │       ├── KatalogController.php      <- Portal pencarian buku & cek kartu anggota publik
    │   │       ├── AuthController.php         <- Login (username/email) & Logout regenerasi sesi
    │   │       ├── DashboardController.php    <- KPI perpustakaan, peringatan jatuh tempo & aktivitas
    │   │       ├── BukuController.php         <- CRUD Data Buku + penyesuaian stok otomatis
    │   │       ├── AnggotaController.php      <- CRUD Data Anggota + Kartu Anggota Digital
    │   │       ├── PeminjamanController.php   <- CRUD Peminjaman + Perpanjangan + Simpan Kartu
    │   │       ├── PengembalianController.php <- Pengembalian, hitung denda otomatis & kembali kartu
    │   │       └── LaporanController.php      <- 4 jenis laporan, cetak resmi & export CSV
    │   └── Models/
    │       ├── User.php                       <- Model Admin & Petugas
    │       ├── Buku.php                       <- Model Master Buku + generator nomor induk
    │       ├── Anggota.php                    <- Model Anggota + sinkronisasi posisi kartu
    │       └── Peminjaman.php                 <- Model Transaksi + kalkulator denda keterlambatan
    ├── routes/
    │   └── web.php                            <- 36 route aplikasi (publik, auth, CRUD & laporan)
    ├── resources/views/
    │   ├── layouts/                           <- public.blade.php & app.blade.php
    │   ├── katalog/                           <- index.blade.php, show.blade.php
    │   ├── auth/                              <- login.blade.php
    │   ├── dashboard.blade.php
    │   ├── buku/                              <- index.blade.php, form.blade.php, show.blade.php
    │   ├── anggota/                           <- index.blade.php, form.blade.php, show.blade.php, kartu.blade.php
    │   ├── peminjaman/                        <- index.blade.php, create.blade.php, edit.blade.php, show.blade.php
    │   ├── pengembalian/                      <- index.blade.php, proses.blade.php
    │   └── laporan/                           <- index.blade.php, cetak.blade.php
    ├── public/assets/
    │   ├── css/pustakadesa.css                <- Tema antarmuka khusus Perpustakaan Desa
    │   └── vendor/                            <- Bootstrap 5.3.3 & Bootstrap Icons 1.11.3 lokal
    └── tests/Feature/
        └── PerpustakaanCrudTest.php           <- Automated Feature Test CRUD & Sirkulasi
```

---

## 3. Perancangan Database Relasional (`db_perpustakaan_desa`)

Database terdiri dari **4 tabel utama** yang saling terelasi dengan *Foreign Key Constraint* untuk menjaga integritas referensial antara koleksi buku, data anggota, petugas pencatat, dan transaksi sirkulasi:

```text
┌────────────────────────┐            ┌────────────────────────────────────┐            ┌────────────────────────┐
│          buku          │ 1        N │             peminjaman             │ N        1 │        anggota         │
├────────────────────────┤───────────►├────────────────────────────────────┤◄───────────├────────────────────────┤
│ PK id                  │            │ PK id                              │            │ PK id                  │
│ UQ nomor_induk_buku    │            │ UQ kode_transaksi                  │            │ UQ nomor_anggota       │
│    judul_buku          │            │ FK buku_id                         │            │    nama_anggota        │
│    nama_pengarang      │            │ FK anggota_id                      │            │    nik                 │
│    penerbit            │            │ FK petugas_id ─────────┐           │            │    jenis_kelamin       │
│    tahun_terbit        │            │    nomor_induk_buku    │           │            │    alamat              │
│    kategori            │            │    judul_buku          │           │            │    no_telepon          │
│    kode_rak            │            │    nama_pengarang      │           │            │    tanggal_daftar      │
│    isbn                │            │    nomor_anggota       │           │            │    status_keanggotaan  │
│    stok_total          │            │    nama_anggota        │           │            │    status_kartu        │
│    stok_tersedia       │            │    tanggal_peminjaman  │           │            └────────────────────────┘
│    deskripsi           │            │    tanggal_pengembalian│           │
└────────────────────────┘            │    tanggal_dikembalikan│           │            ┌────────────────────────┐
                                      │    status              │           └───────────►│         users          │
                                      │    jumlah_perpanjangan │                        ├────────────────────────┤
                                      │    kartu_disimpan_ptg  │                        │ PK id                  │
                                      │    hari_terlambat      │                        │    name                │
                                      │    tarif_denda_per_hari│                        │ UQ username            │
                                      │    total_denda         │                        │ UQ email               │
                                      │    status_denda        │                        │    password (BCRYPT)   │
                                      │    catatan             │                        │    role (admin/petugas)│
                                      └────────────────────────┘                        │    kode_petugas        │
                                                                                        │    jabatan             │
                                                                                        └────────────────────────┘
```

### Keunggulan Skema Database

1. **Snapshot 7 Field Wajib Transaksi:** Tabel `peminjaman` menyimpan relasi `buku_id` dan `anggota_id` sekaligus *snapshot* `nomor_induk_buku`, `judul_buku`, `nama_pengarang`, `nomor_anggota`, dan `nama_anggota` agar bukti riwayat transaksi tetap akurat secara historis.
2. **Pelacakan Kartu Anggota Otomatis:** Kolom `anggota.status_kartu` (`dipegang_anggota` / `disimpan_petugas`) dan `peminjaman.kartu_disimpan_petugas` disinkronkan secara atomik melalui `DB::transaction` saat transaksi dibuat, diperpanjang, dihapus, maupun dikembalikan.
3. **Kalkulasi Denda Transparan:** Menyimpan `tarif_denda_per_hari` (default `Rp 1.000`), `hari_terlambat`, `total_denda`, dan `status_denda` (`tidak_ada` / `belum_lunas` / `lunas`).

---

## 4. Perancangan Route & Logika Bisnis Sirkulasi

### 4.1 Ringkasan Endpoint Utama (`routes/web.php`)

| Modul | Method & URI | Controller@Action | Middleware / Peran |
|---|---|---|---|
| **Portal Publik** | `GET /`, `GET /katalog/buku/{buku}` | `KatalogController@index, show` | Publik (Peminjam/Anggota) |
| **Autentikasi** | `GET/POST /login`, `POST /logout` | `AuthController@showLogin, login, logout` | Publik / `auth` |
| **Dashboard** | `GET /dashboard` | `DashboardController@index` | `auth`, `role:admin,petugas` |
| **Data Buku (Read)** | `GET /buku`, `GET /buku/{buku}` | `BukuController@index, show` | `auth`, `role:admin,petugas` |
| **Data Buku (CUD)** | `GET /buku/create`, `POST /buku`, `GET /buku/{buku}/edit`, `PUT/DELETE /buku/{buku}` | `BukuController@create, store, edit, update, destroy` | `auth`, `role:admin` |
| **Data Anggota** | `RESOURCE /anggota`, `GET /anggota/{anggota}/kartu` | `AnggotaController` | `auth`, `role:admin,petugas` |
| **Peminjaman** | `RESOURCE /peminjaman`, `POST /peminjaman/{peminjaman}/perpanjang` | `PeminjamanController` | `auth`, `role:admin,petugas` |
| **Pengembalian** | `GET /pengembalian`, `GET/POST /pengembalian/{peminjaman}/proses`, `POST /pengembalian/{peminjaman}/lunasi-denda` | `PengembalianController` | `auth`, `role:admin,petugas` |
| **Laporan** | `GET /laporan`, `GET /laporan/cetak`, `GET /laporan/export` | `LaporanController@index, cetak, exportCsv` | `auth`, `role:admin,petugas` |

### 4.2 Logika Otomatisasi Sirkulasi

1. **Saat Peminjaman Dicatat (`PeminjamanController@store`):**
   - Validasi bahwa anggota berstatus `aktif` dan `buku.stok_tersedia >= 1`.
   - Menerbitkan `kode_transaksi` otomatis (`PJM-YYYYMMDD-XXX`), mengurangi `stok_tersedia` buku sebanyak 1, dan mengubah `anggota.status_kartu` menjadi `disimpan_petugas`.
2. **Saat Peminjaman Diperpanjang (`PeminjamanController@perpanjang`):**
   - Memperbarui `tanggal_pengembalian` (+7 hari atau tanggal kustom), menaikkan `jumlah_perpanjangan`, mengubah status menjadi `diperpanjang`, menambahkan log riwayat pada `catatan`, dan mempertahankan `kartu_disimpan_petugas = true`.
3. **Saat Pengembalian Diproses (`PengembalianController@store`):**
   - Mencocokkan `tanggal_dikembalikan` dengan `tanggal_pengembalian`. Jika terlambat, menghitung `hari_terlambat × Rp 1.000` secara otomatis (baik live preview JavaScript maupun validasi sisi server).
   - Menambah `buku.stok_tersedia` (+1), menandai `status = dikembalikan` dan `kartu_disimpan_petugas = false`, lalu memanggil `$anggota->sinkronStatusKartu()` agar kartu anggota otomatis kembali berstatus `dipegang_anggota` jika tidak ada pinjaman aktif tersisa.

---

## 5. Implementasi Fitur & Bukti Screenshot Aplikasi

Seluruh screenshot di bawah ini merupakan hasil eksekusi nyata aplikasi **PustakaDesa** pada Laravel 10 dengan data koleksi, anggota, dan transaksi perpustakaan desa.

### 5.1 Portal Katalog Publik & Cek Kartu Anggota (Aktor: Peminjam / Anggota)

Peminjam dapat mencari buku berdasarkan judul, pengarang, nomor induk, atau kategori, melihat jumlah eksemplar tersedia beserta kode rak, serta mengecek status kartu anggota dan tanggungan pinjaman menggunakan Nomor Anggota.

![Portal Katalog Publik Perpustakaan Desa](screenshots/01-portal-katalog-publik.png)

---

### 5.2 Halaman Login Multi-Role (Admin & Petugas)

Autentikasi terpadu berbasis sesi Laravel (`Auth::attempt`) yang mendukung login menggunakan `username` atau `email`, dengan regenerasi sesi untuk keamanan serta pengisian akun demo cepat sesuai peran Use Case.

![Halaman Login Multi-Role PustakaDesa](screenshots/02-login-multi-role.png)

---

### 5.3 Dashboard Perpustakaan Desa

Menampilkan ringkasan KPI secara *real-time* (total judul & eksemplar tersedia, jumlah anggota & kartu yang sedang disimpan petugas, peminjaman aktif & terlambat, serta total denda terkumpul), aksi cepat pustakawan, peringatan keterlambatan, dan tabel aktivitas sirkulasi terbaru.

![Dashboard Pustakawan Perpustakaan Desa](screenshots/03-dashboard-pustakawan.png)

---

### 5.4 Mengelola Data Buku — Daftar & Form CRUD (Aktor: Admin)

Admin Perpustakaan dapat melihat inventaris koleksi buku, melakukan pencarian & filter kategori, serta menambah, mengubah, dan menghapus data buku. Penghapusan buku yang masih dipinjam secara otomatis dicegah sistem.

![Daftar Master Data Buku oleh Admin](screenshots/04-data-buku-admin.png)

![Form Tambah Data Buku Baru](screenshots/05-tambah-data-buku.png)

---

### 5.5 Mengelola Data Anggota & Kartu Anggota Digital (Aktor: Petugas)

Petugas dapat mendaftarkan warga desa menjadi anggota baru, mengubah atau menghapus data anggota, memantau status keanggotaan (`Aktif` / `Nonaktif`), serta memantau posisi Kartu Anggota (`Disimpan Petugas` saat meminjam vs `Dipegang Anggota` saat tidak ada pinjaman).

![Daftar Data Anggota dan Posisi Kartu Anggota](screenshots/06-data-anggota-petugas.png)

![Kartu Anggota Resmi Perpustakaan Desa Siap Cetak](screenshots/07-kartu-anggota-digital.png)

---

### 5.6 Mencatat Transaksi Peminjaman & Perpanjangan Buku

Petugas mencatat transaksi peminjaman dengan 7 informasi wajib (*nomor induk buku, judul buku, nama pengarang, tanggal peminjaman, tanggal pengembalian, nomor anggota, dan nama anggota*). Panel ringkasan di sebelah kanan memperbarui pratinjau secara otomatis saat buku dan anggota dipilih.

![Daftar Transaksi Peminjaman Buku](screenshots/08-transaksi-peminjaman-list.png)

![Form Catat Transaksi Peminjaman Buku Baru](screenshots/09-catat-peminjaman-baru.png)

Pada halaman detail transaksi, petugas dapat mencetak bukti peminjaman maupun memproses **Perpanjangan Masa Peminjaman** dengan mencatat tambahan hari serta riwayat perpanjangan.

![Detail Bukti Peminjaman dan Form Perpanjangan](screenshots/10-detail-dan-perpanjangan.png)

---

### 5.7 Mencatat Transaksi Pengembalian Buku & Perhitungan Denda

Halaman pengembalian menampilkan seluruh buku yang sedang dipinjam dengan penandaan otomatis (baris merah) bagi peminjaman yang melewati tanggal pengembalian, beserta estimasi denda keterlambatan dan tabel riwayat pengembalian.

![Halaman Transaksi Pengembalian dan Riwayat Denda](screenshots/11-pengembalian-dan-denda.png)

Saat tombol **Proses Pengembalian** diklik, petugas mencocokkan tanggal aktual pengembalian. Sistem otomatis menghitung keterlambatan (contoh pada bukti: `4 hari × Rp 1.000/hari = Rp 4.000`), menambahkan stok buku kembali ke rak, dan mengubah status Kartu Anggota kembali menjadi **Dipegang Anggota**.

![Form Proses Pengembalian Buku Terlambat dan Kalkulasi Denda](screenshots/12-proses-pengembalian-terlambat.png)

---

### 5.8 Laporan - Laporan Perpustakaan Desa & Cetak Resmi

Tersedia 4 kategori laporan terpadu (**Laporan Peminjaman**, **Laporan Pengembalian & Denda**, **Laporan Data Buku**, dan **Laporan Data Anggota**) yang dilengkapi filter rentang tanggal/kategori/status, **Export CSV** (UTF-8 BOM untuk Excel), serta lembar **Cetak Laporan Resmi** lengkap dengan kop Perpustakaan Desa Sukamaju dan kolom tanda tangan petugas.

![Halaman Laporan Perpustakaan Desa](screenshots/13-laporan-perpustakaan.png)

![Lembar Cetak Laporan Resmi Pengembalian dan Denda](screenshots/14-cetak-laporan-resmi.png)

---

## 6. Hasil Pengujian & Verifikasi Fungsional

Pengujian dilakukan terhadap seluruh endpoint, proteksi middleware peran, dan logika bisnis menggunakan skrip verifikasi otomatis Laravel serta `tests/Feature/PerpustakaanCrudTest.php`:

| No | Skenario Uji | Hasil yang Diharapkan | Status |
|---|---|---|---|
| 1 | Pencarian buku & cek kartu anggota di Portal Publik (`/`) | Katalog terfilter, status kartu `AGT-2026-001` tampil `Disimpan Petugas` | **LULUS** |
| 2 | Login menggunakan akun `admin` dan `petugas` | Autentikasi berhasil, sesi diregenerasi, redirect ke `/dashboard` | **LULUS** |
| 3 | Proteksi peran: `petugas` mengakses `/buku/create` | Ditolak oleh `RoleMiddleware` (`302 Redirect` ke `/dashboard`) | **LULUS** |
| 4 | CRUD Data Buku oleh `admin` (Create, Read, Update, Delete) | Nomor induk otomatis, stok sinkron, validasi aktif, hapus berfungsi | **LULUS** |
| 5 | CRUD Data Anggota & Kartu Anggota oleh `petugas` | Nomor anggota otomatis, status kartu awal `dipegang_anggota`, kartu tampil | **LULUS** |
| 6 | Catat Peminjaman Buku baru | 7 field tercatat, `stok_tersedia` berkurang 1, `status_kartu = disimpan_petugas` | **LULUS** |
| 7 | Perpanjangan masa peminjaman (`POST /peminjaman/{id}/perpanjang`) | `tanggal_pengembalian` bertambah, status `diperpanjang`, kartu tetap disimpan | **LULUS** |
| 8 | Pengembalian buku terlambat (contoh 3 hari / 4 hari) | Denda otomatis `Rp 1.000/hari`, stok pulih `+1`, kartu kembali ke anggota | **LULUS** |
| 9 | Pelunasan denda (`POST /pengembalian/{id}/lunasi-denda`) | Status denda berubah menjadi `lunas` dan masuk rekap laporan | **LULUS** |
| 10 | Laporan 4 kategori, Cetak Resmi & Export CSV | Seluruh 4 tab, lembar cetak kop desa, dan unduhan CSV berstatus `200 OK` | **LULUS** |

---

## 7. Panduan Instalasi & Menjalankan Aplikasi

### 7.1 Menggunakan MySQL (Laragon / XAMPP — Konfigurasi Default `.env`)

1. Aktifkan layanan **MySQL** pada Laragon / XAMPP.
2. Buat database `db_perpustakaan_desa` (atau impor file `perpustakaan_desa/database/db_perpustakaan_desa.sql`).
3. Jalankan perintah berikut di terminal pada direktori `Tugas 13/perpustakaan_desa`:
   ```powershell
   php artisan migrate --seed
   php artisan serve
   ```
4. Buka browser dan kunjungi `http://127.0.0.1:8000`.

### 7.2 Alternatif Cepat Tanpa MySQL (SQLite)

Proyek ini juga dilengkapi file `database/database.sqlite` yang sudah ter-migrasi dan berisi seluruh data awal:
1. Ubah `DB_CONNECTION=sqlite` dan hapus/komentari `DB_DATABASE` pada `.env`.
2. Jalankan `php -d extension=pdo_sqlite -d extension=sqlite3 artisan serve`.

### 7.3 Akun Demo Aplikasi

| Peran | Username | Email | Password | Akses Utama |
|---|---|---|---|---|
| **Admin** | `admin` | `admin@pustakadesa.id` | `admin123` | CRUD Data Buku + Supervisi seluruh modul |
| **Petugas (Pustakawan)** | `petugas` | `petugas@pustakadesa.id` | `petugas123` | CRUD Anggota, Peminjaman, Perpanjangan, Pengembalian & Denda, Laporan |
| **Peminjam (Anggota)** | *(Tanpa Login)* | — | — | Portal Katalog Publik (`/`) & Cek Status Kartu (`AGT-2026-001` s/d `AGT-2026-008`) |

---

## 8. Kesimpulan

Aplikasi **PustakaDesa** berbasis **Laravel 10** berhasil mendigitalisasi proses peminjaman buku manual di Perpustakaan Desa secara menyeluruh. Seluruh mekanisme yang diminta — pengelolaan data buku, pengelolaan data anggota beserta pelacakan penyimpanan kartu anggota, pencatatan transaksi peminjaman dan perpanjangan, pencatatan pengembalian buku dengan perhitungan denda keterlambatan otomatis, hingga modul laporan siap cetak dan ekspor CSV — telah diimplementasikan dengan rapi sesuai arsitektur MVC Laravel dan terverifikasi melalui pengujian fungsional.



### Link Drive Projek
```
https://drive.google.com/drive/folders/1SGifFRztndk0M4-tQYJfA9rHqIiqc7ep?usp=sharing
```
