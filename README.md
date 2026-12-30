# News Portal

Portal berita berbasis web dengan alur editorial lengkap: **pembaca** dapat melihat berita, menyukai, dan membagikannya; **penulis** (author) mengelola tulisan dan mengajukannya untuk approval; **admin** menyetujui atau menolak berita, mengelola penulis, dan mengatur role pengguna.

Aplikasi ini dibangun di atas **Laravel 12** dengan **Inertia.js + React 19 + TypeScript**, **Tailwind CSS v4**, dan komponen UI bergaya **shadcn/ui** (Radix UI).

## Daftar Isi

- [Fitur](#fitur)
- [Peran Pengguna](#peran-pengguna)
- [Teknologi](#teknologi)
- [Struktur Proyek](#struktur-proyek)
- [Instalasi](#instalasi)
- [Menjalankan Aplikasi](#menjalankan-aplikasi)
- [Endpoint API](#endpoint-api)
- [Pengujian & Kualitas Kode](#pengujian--kualitas-kode)

## Fitur

### Publik

- **Homepage** berisi headline/top stories (berdasarkan jumlah like), berita terbaru, berita terpopuler, dan berita kategori Nasional.
- **Kategori berita**: Nasional, Politik, Kesehatan, Olahraga, Ekonomi, Sains, dan Hukum.
- **Halaman detail berita** dengan judul, penulis, tanggal publikasi, gambar, dan konten.
- **Like** (satu like per pengguna per berita, perlu login) dan **bagikan** berita.
- **Penghitung views** otomatis saat halaman detail dibuka (dibatasi satu view per IP dalam 24 jam).
- **Autentikasi**: registrasi (role default `normal`), login, logout, lupa/reset password, verifikasi email, dan pengaturan profil.

### Penulis (`author`)

- Dashboard penulis dengan statistik berita: `published`, `pending`, dan `draft`.
- Membuat, mengubah, dan menghapus berita (judul, konten, caption, kategori, gambar).
- Upload gambar berita (`jpg`, `jpeg`, `png`, maks. 2 MB) ke storage `public`.
- Manajemen draft dengan filter status dan pengurutan (ditolak → draft → pending → approved).
- Mengirim draft atau berita yang ditolak untuk direview admin (`draft`/`rejected` → `pending`).

### Admin (`admin`)

- Dashboard admin dengan statistik: total berita, request yang menunggu (`pending`), berita aktif (`approved`), dan jumlah author.
- Manajemen berita: melihat berita `approved` dan `pending`, serta menyetujui (`approve`) atau menolak (`reject`) berita.
- Menambah akun penulis baru.
- Mengubah role pengguna (`normal`, `author`, `admin`); admin tidak dapat mengubah role miliknya sendiri.

## Peran Pengguna

| Role | Kemampuan |
| --- | --- |
| `normal` | Membaca berita, menyukai, dan membagikan berita |
| `author` | Semua kemampuan pembaca + mengelola berita dan draft miliknya sendiri, serta mengajukan berita untuk approval |
| `admin` | Semua kemampuan di atas + approval berita, manajemen berita, penulis, dan role pengguna |

### Alur status berita

```text
draft ──(kirim untuk approval)──▶ pending ──(admin approve)──▶ approved
  ▲                                  │
  │                              (admin reject)
  │                                  ▼
  └──────────── dikirim ulang ◀── rejected
```

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Backend | PHP ^8.2, Laravel 12, Laravel Sanctum, Inertia Laravel 2, Ziggy |
| Frontend | React 19, TypeScript 5.7, Inertia React 2, Vite 6 |
| Styling & UI | Tailwind CSS 4, Radix UI / shadcn-ui, Lucide Icons, ApexCharts |
| Database | SQLite (default `.env.example`), kompatibel dengan MySQL/PostgreSQL |
| Pengujian & tooling | Pest 3, Laravel Pint, ESLint, Prettier |

## Struktur Proyek

```text
.
├── app/
│   ├── Http/Controllers/     # NewsController, AdminController, AuthController, HomeController, LikesController, ViewsController, ...
│   └── Models/               # News, User, likes, views
├── database/
│   ├── migrations/           # Tabel users, news, likes, views, cache, jobs, personal_access_tokens
│   ├── seeders/              # DatabaseSeeder, UserSeeder (akun admin awal)
│   └── factories/            # UserFactory
├── resources/
│   ├── css/app.css
│   └── js/
│       ├── pages/            # homepage, detailNews, NewsByCategory, Dashboard/Admin/*, Dashboard/Author/*, auth/*, settings/*
│       ├── components/       # Komponen UI (shadcn/ui, sidebar, navbar, form login, share & vote, dll.)
│       └── layouts/          # Layout aplikasi & auth
├── routes/
│   ├── web.php               # Halaman publik, dashboard author & admin
│   ├── api.php               # Endpoint JSON untuk berita, like, view
│   ├── auth.php              # Login, register, reset password, verifikasi email
│   └── settings.php          # Pengaturan profil, password, tampilan
├── tests/                    # Feature & unit tests (Pest)
└── .github/workflows/        # CI: linter & tests
```

## Instalasi

### Prasyarat

- PHP **8.2+** (CI menggunakan PHP 8.4) beserta ekstensi umum Laravel (`pdo_sqlite`/`pdo_mysql`, `mbstring`, `openssl`, `fileinfo`, dll.)
- [Composer](https://getcomposer.org/)
- Node.js **22+** dan npm

### Langkah-langkah

```bash
git clone https://github.com/HaibaraAi-afk/news-portal.git
cd news-portal

# 1. Dependensi backend
composer install

# 2. Konfigurasi environment
cp .env.example .env
php artisan key:generate

# 3. Siapkan database SQLite (default di .env.example)
#    macOS / Linux
touch database/database.sqlite
#    Windows PowerShell
#    New-Item database/database.sqlite

# 4. Migrasi tabel + data awal (akun admin dari UserSeeder)
php artisan migrate --seed

# 5. Symlink storage untuk gambar berita
php artisan storage:link

# 6. Dependensi & aset frontend
npm install
```

> `php artisan db:seed` menjalankan `UserSeeder` yang membuat satu akun admin awal. Lihat `database/seeders/UserSeeder.php` untuk kredensialnya dan **segera ganti password default** sebelum dipakai di lingkungan produksi.

Jika ingin memakai MySQL/PostgreSQL, ubah variabel `DB_*` di `.env` sebelum menjalankan `php artisan migrate --seed`.

## Menjalankan Aplikasi

Mode pengembangan (menjalankan server Laravel, queue listener, dan Vite sekaligus):

```bash
composer run dev
```

Atau jalankan secara terpisah di dua terminal:

```bash
php artisan serve   # backend  → http://127.0.0.1:8000
npm run dev         # frontend (Vite)
```

Build aset untuk produksi:

```bash
npm run build
```

## Endpoint API

Selain halaman Inertia, tersedia endpoint JSON di `routes/api.php`:

| Method | Endpoint | Keterangan |
| --- | --- | --- |
| `GET` | `/api/news/published?category=Nasional` | Daftar berita `approved` pada kategori tertentu |
| `GET` | `/api/news/categories` | Daftar kategori yang tersedia |
| `GET` | `/api/news/{id}` | Detail berita beserta jumlah like dan view |
| `GET` | `/api/drafts/{id}` | Detail draft milik author yang sedang login |
| `POST` | `/api/news/{id}/view` | Mencatat view berita (1 view per IP per 24 jam) |
| `POST` | `/api/news/{id}/like` | Menyukai berita (perlu login) |
| `GET` | `/api/news/{id}/like-status?user_id={id}` | Status like dan jumlah like berita |

## Pengujian & Kualitas Kode

```bash
# Pengujian (Pest)
./vendor/bin/pest
# atau
php artisan test

# Backend formatting (Laravel Pint)
./vendor/bin/pint

# Frontend
npm run lint         # ESLint
npm run format       # Prettier
npm run types        # TypeScript type check
npm run build        # Build aset
```

Workflow GitHub Actions untuk linter dan tests tersedia di `.github/workflows/`.
