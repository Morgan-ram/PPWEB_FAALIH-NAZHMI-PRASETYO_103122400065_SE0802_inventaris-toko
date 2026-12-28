# Laporan Modul 12 — Testing dan Optimisasi Performa

## 1. Identitas

- **Nama:** Faalih Nazhmi Prasetyo
- **NIM:** 103122400065
- **Nama project:** Inventaris Toko
- **Modul:** Modul 12 — Testing dan Optimisasi Performa
- **Frontend:** React, TypeScript, Vite
- **Backend:** NestJS, Prisma ORM, PostgreSQL
- **Database production:** Neon PostgreSQL
- **Deployment:** Vercel

## 2. Ringkasan Project

Inventaris Toko merupakan aplikasi web untuk mengelola data inventaris barang. Aplikasi memiliki frontend React dan backend REST API menggunakan NestJS. Backend menggunakan Prisma ORM untuk berkomunikasi dengan PostgreSQL.

Fitur yang telah disiapkan pada aplikasi meliputi:

- Registrasi dan login pengguna menggunakan autentikasi JWT.
- Penyimpanan password dalam bentuk hash menggunakan bcrypt.
- Pengelolaan kategori barang.
- Pengelolaan produk, termasuk data nama, SKU, deskripsi, harga, stok, stok minimum, dan kategori.
- Pencarian produk serta filter kategori dan stok rendah.
- Endpoint chat pada backend yang menerima daftar pesan.
- Proteksi endpoint tertentu menggunakan autentikasi JWT.

## 3. Teknologi dan Konfigurasi

| Bagian | Teknologi |
|---|---|
| Antarmuka | React + TypeScript |
| Build frontend | Vite |
| Backend API | NestJS |
| ORM | Prisma |
| Database | PostgreSQL |
| Database hosting | Neon |
| Autentikasi | JWT, Passport, bcrypt |
| Validasi request | NestJS ValidationPipe dan class-validator |
| Keamanan HTTP | Helmet |
| Pengujian | Vitest dan Supertest |
| Linter | oxlint |
| Hosting frontend dan backend | Vercel |

Konfigurasi koneksi database menggunakan environment variable `DATABASE_URL`. `DIRECT_URL` disediakan untuk koneksi langsung database apabila diperlukan oleh konfigurasi Prisma. Nilai koneksi dan secret tidak ditulis di dalam laporan maupun di-commit ke repository.

## 4. Pengujian

### 4.1 Unit test

Pengujian unit dijalankan dari direktori backend dengan perintah:

```powershell
npm test
```

Berdasarkan hasil pengujian yang telah dijalankan pada project, seluruh file dan test yang terdeteksi pada saat itu berhasil:

```text
Test Files  4 passed (4)
Tests       4 passed (4)
```

Pengujian unit yang tersedia perlu dibaca sesuai cakupan masing-masing file test. Hasil tersebut tidak berarti seluruh kemungkinan alur aplikasi telah diuji.

### 4.2 End-to-end test

Pengujian E2E dijalankan dengan:

```powershell
npm run test:e2e
```

Hasil pengujian:

```text
Test Files  1 passed (1)
Tests       4 passed (4)
```

Cakupan E2E yang telah dijalankan meliputi:

- Registrasi pengguna.
- Penanganan login dengan email yang tidak valid.
- Penolakan akses kategori tanpa JWT.
- Akses kategori menggunakan JWT yang valid.

### 4.3 Build dan lint

Pemeriksaan backend dilakukan menggunakan:

```powershell
npm run build
npm run lint
```

Hasil yang telah diperoleh:

- Build NestJS berhasil.
- Lint berhasil tanpa error dan warning.

Pemeriksaan frontend dilakukan menggunakan:

```powershell
npm run build
npm run lint
```

Build frontend Vite dan lint juga telah berhasil pada pemeriksaan sebelumnya.

### 4.4 Batasan hasil pengujian

Pengukuran coverage belum dicantumkan karena belum tersedia hasil `npm run test:cov` yang dapat dijadikan bukti. Angka coverage tidak diasumsikan atau dibuat sendiri.

## 5. Optimisasi dan Struktur Database

### 5.1 Struktur model

Database menggunakan model Prisma berikut:

- `User` untuk menyimpan email dan password hash pengguna.
- `Category` untuk menyimpan kategori barang.
- `Product` untuk menyimpan data produk dan relasinya dengan kategori.

Relasi produk dan kategori menggunakan `categoryId`. Penghapusan kategori yang masih digunakan produk dibatasi melalui aturan relasi `onDelete: Restrict`.

### 5.2 Index database

Pada model `Product`, schema Prisma mendefinisikan index berikut:

```prisma
@@index([categoryId])
@@index([createdAt])
@@index([name])
```

Index tersebut mendukung pencarian berdasarkan kategori, pengurutan berdasarkan waktu pembuatan, dan pencarian berdasarkan nama pada query yang sesuai.

Migration database yang tersedia pada project meliputi:

- `20261126051236_init`
- `20261203133950_add_user`
- `20261224210000_add_product_performance_indexes`

Status penerapan migration harus diperiksa terhadap database yang digunakan. Keberadaan folder migration saja tidak membuktikan bahwa seluruh migration sudah diterapkan pada database production.

### 5.3 Pencarian dan filter produk

API frontend menyediakan parameter filter produk:

- `search` untuk pencarian produk.
- `categoryId` untuk filter kategori.
- `lowStock` untuk menampilkan produk dengan stok rendah.

Filter tersebut dikirim ke endpoint `/products`. Pemrosesan filter pada backend perlu dipastikan melalui implementasi service dan query Prisma yang digunakan.

### 5.4 Catatan pengukuran performa

Belum dicantumkan hasil `EXPLAIN ANALYZE`, waktu eksekusi query, atau perbandingan performa sebelum dan sesudah optimisasi karena bukti pengukuran tersebut belum tersedia. Index yang didefinisikan di schema tidak dengan sendirinya membuktikan bahwa suatu query menggunakan index tersebut.

## 6. Keamanan dan Konfigurasi Environment

Konfigurasi keamanan backend mencakup:

- JWT untuk autentikasi.
- bcrypt untuk hashing password.
- `ValidationPipe` dengan `whitelist`, `forbidNonWhitelisted`, dan `transform`.
- Helmet untuk header keamanan HTTP.
- CORS yang dikonfigurasi melalui `CORS_ORIGINS`.
- Environment variable untuk URL database dan JWT secret.

File `.env` tidak boleh dimasukkan ke repository. File `.env.example` dapat digunakan sebagai contoh nama variabel tanpa menyertakan nilai rahasia.

## 7. Deployment

Frontend dan backend disiapkan sebagai project terpisah di Vercel:

- Frontend menggunakan root directory `inventaris-fe`.
- Backend menggunakan root directory `inventaris-be`.
- Database PostgreSQL production menggunakan Neon.
- Frontend menggunakan environment variable `VITE_API_URL` untuk menunjuk ke URL backend production.
- Backend menggunakan `DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET`, dan `CORS_ORIGINS` sesuai konfigurasi deployment.

Deployment frontend telah menunjukkan status **Ready** pada Vercel. Backend juga telah merespons endpoint API. Ketika endpoint `/categories` dibuka tanpa token, server mengembalikan `401 Unauthorized`. Respons tersebut menunjukkan bahwa route terlindungi autentikasi, tetapi belum cukup untuk membuktikan seluruh alur registrasi, login, dan operasi database production berhasil.

Karena itu, pengujian akhir yang masih perlu dilakukan adalah:

1. Mendaftarkan akun melalui website production.
2. Login menggunakan akun yang telah didaftarkan.
3. Memastikan halaman inventaris dapat mengambil kategori dan produk.
4. Membuat atau mengubah data untuk memastikan operasi database Neon berjalan.
5. Memastikan tidak ada error CORS atau konfigurasi environment variable.

## 8. Kesimpulan

Project Inventaris Toko telah memiliki frontend React, backend NestJS, integrasi Prisma dengan PostgreSQL, autentikasi JWT, pengelolaan kategori dan produk, serta konfigurasi deployment frontend dan backend di Vercel.

Pemeriksaan build, lint, unit test, dan E2E test yang tercatat telah berhasil. Schema juga telah mendefinisikan index untuk beberapa kolom produk. Namun, laporan ini tidak mengklaim angka coverage atau hasil benchmark query yang belum diukur. Pengujian registrasi, login, dan operasi data pada deployment production tetap menjadi tahap verifikasi akhir.

## 9. Perintah Verifikasi

Perintah berikut dapat digunakan kembali dari direktori `inventaris-be`:

```powershell
npm test
npm run test:e2e
npm run lint
npm run build
npx prisma validate
npx prisma migrate status
```

Untuk memeriksa build dan lint frontend, jalankan dari direktori `inventaris-fe`:

```powershell
npm run build
npm run lint
```
