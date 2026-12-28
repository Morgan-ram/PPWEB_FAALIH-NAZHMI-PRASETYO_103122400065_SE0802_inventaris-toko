# Panduan Deployment Full-Stack --- Inventaris Toko

## 1. Identitas Project

-   **Nama:** Faalih Nazhmi Prasetyo
-   **NIM:** 103122400065
-   **Nama aplikasi:** Inventaris Toko
-   **Repository GitHub:**
    [PPWEB_FAALIH-NAZHMI-PRASETYO_103122400065_SE0802_inventaris-toko](https://github.com/Morgan-ram/PPWEB_FAALIH-NAZHMI-PRASETYO_103122400065_SE0802_inventaris-toko)
-   **Branch deployment:** `main`

## 2. Arsitektur Deployment

Project disimpan dalam satu repository (monorepo), tetapi frontend dan
backend dideploy sebagai dua project Vercel yang terpisah. Database
production menggunakan Neon PostgreSQL.

  Komponen      Root Directory    Teknologi                 Platform
  ------------- ----------------- ------------------------- ----------
  Frontend      `inventaris-fe`   React, TypeScript, Vite   Vercel
  Backend/API   `inventaris-be`   NestJS, Prisma            Vercel
  Database      ---               PostgreSQL                Neon

### URL deployment yang digunakan

-   **Frontend:**
    https://ppwebfaalih-nazhmi-prasetyo10312240.vercel.app/
-   **Backend/API:** https://inventaris-toko-api-self.vercel.app
-   **Endpoint pemeriksaan:**
    `https://inventaris-toko-api-self.vercel.app/categories`

URL tersebut merupakan URL yang digunakan pada proses deployment project
ini.

## 3. Prasyarat

-   Repository project sudah tersedia di GitHub.
-   Akun Vercel sudah terhubung dengan GitHub.
-   Project database PostgreSQL sudah dibuat di Neon.
-   Node.js dan npm tersedia untuk menjalankan build serta perintah
    Prisma dari komputer lokal.
-   File `.env` lokal tidak dimasukkan ke repository.

## 4. Deploy Backend NestJS ke Vercel

### 4.1 Konfigurasi project backend

Buat project baru di Vercel dengan mengimpor repository GitHub project
Inventaris Toko.

Pengaturan yang digunakan:

  Pengaturan         Nilai
  ------------------ -----------------------
  Project Name       `inventaris-toko-api`
  Root Directory     `inventaris-be`
  Branch             `main`
  Framework Preset   `Other`
  Build Command      `npm run build`
  Output Directory   `public`
  Install Command    `npm install`

Backend menggunakan konfigurasi serverless Vercel yang sudah tersedia
pada `inventaris-be/vercel.json` dan handler
`inventaris-be/api/index.js`. Handler tersebut memanggil aplikasi NestJS
dari hasil build `dist/main.js`.

### 4.2 Environment Variables backend

Tambahkan variabel berikut pada project `inventaris-toko-api` di Vercel,
melalui **Settings → Environment Variables**. Pilih environment
**Production**.

  -----------------------------------------------------------------------
  Key                                 Kegunaan
  ----------------------------------- -----------------------------------
  `DATABASE_URL`                      Connection string Neon dengan
                                      connection pooling untuk koneksi
                                      aplikasi

  `DIRECT_URL`                        Connection string Neon tanpa
                                      pooling untuk operasi Prisma yang
                                      memerlukan koneksi langsung

  `JWT_SECRET`                        Secret untuk menandatangani dan
                                      memverifikasi token JWT

  `CORS_ORIGINS`                      Origin frontend yang diizinkan
                                      mengakses API
  -----------------------------------------------------------------------

Nilai `DATABASE_URL` dan `DIRECT_URL` disalin dari menu **Connect** pada
project Neon. Untuk `DATABASE_URL`, gunakan connection string dengan
**Connection pooling** aktif. Untuk `DIRECT_URL`, gunakan connection
string dengan pooling tidak aktif.

Nilai `JWT_SECRET` mengikuti secret yang digunakan pada konfigurasi
lokal project. Jangan menuliskan nilai secret ke dokumentasi,
repository, atau screenshot publik.

Nilai `CORS_ORIGINS` untuk domain frontend production:

``` text
https://ppwebfaalih-nazhmi-prasetyo10312240.vercel.app
```

Jangan menambahkan garis miring `/` di akhir origin. Jika domain
frontend berubah, nilai ini harus diperbarui.

### 4.3 Status deployment backend

Backend `inventaris-toko-api` telah berhasil dideploy ke Vercel dengan
status **Ready**.

Endpoint `/categories` sudah diuji melalui browser. Ketika dibuka tanpa
token JWT, API mengembalikan:

``` json
{
  "statusCode": 401,
  "message": {
    "message": "Unauthorized",
    "statusCode": 401
  }
}
```

Respons `401 Unauthorized` tersebut sesuai dengan perilaku endpoint
kategori yang dilindungi autentikasi. Ini membuktikan server dan route
merespons, tetapi belum membuktikan seluruh operasi database production
berhasil.

## 5. Database Neon PostgreSQL dan Prisma

### 5.1 Koneksi database

Database production menggunakan Neon PostgreSQL. Connection string
disimpan sebagai environment variable pada project backend Vercel, bukan
pada frontend.

-   `DATABASE_URL`: koneksi pooled untuk runtime aplikasi.
-   `DIRECT_URL`: koneksi langsung untuk operasi administrasi/migrasi
    Prisma.

Jangan membagikan connection string karena memuat kredensial database.

### 5.2 Penerapan migration

Sebelum aplikasi production menggunakan tabel, pastikan migration Prisma
sudah diterapkan ke database Neon.

Dari PowerShell, masuk ke folder backend:

``` powershell
cd "D:\Faate\PPWEB_FAALIH NAZHMI PRASETYO_103122400065_SE0802\inventaris-web\inventaris-be"
```

Atur `DIRECT_URL` sementara pada sesi PowerShell menggunakan connection
string direct Neon:

``` powershell
$env:DIRECT_URL = "ISI_CONNECTION_STRING_DIRECT_NEON"
```

Kemudian jalankan:

``` powershell
npx prisma migrate deploy
```

Periksa status migration:

``` powershell
npx prisma migrate status
```

Setelah selesai, hapus variabel sementara dari sesi PowerShell:

``` powershell
Remove-Item Env:DIRECT_URL
```

Gunakan connection string Neon yang sebenarnya pada terminal lokal, dan
jangan menyalin nilainya ke laporan atau commit. Jika migration sudah
diterapkan pada Neon, jangan menjalankannya berulang tanpa memeriksa
status terlebih dahulu.

## 6. Deploy Frontend React + Vite ke Vercel

### 6.1 Konfigurasi project frontend

Buat project Vercel kedua dengan mengimpor repository GitHub yang sama.

Pengaturan yang digunakan:

  Pengaturan         Nilai
  ------------------ ----------------------------------
  Project Name       Project frontend Inventaris Toko
  Root Directory     `inventaris-fe`
  Branch             `main`
  Framework Preset   `Vite`
  Build Command      `npm run build`
  Output Directory   `dist`
  Install Command    `npm install`

### 6.2 Environment Variable frontend

Pada project frontend, buka **Settings → Environment Variables** dan
tambahkan:

  Pengaturan    Nilai
  ------------- -----------------------------------------------
  Type          `Config`
  Key           `VITE_API_URL`
  Value         `https://inventaris-toko-api-self.vercel.app`
  Environment   `Production`

`VITE_API_URL` menggunakan tipe **Config**, bukan Secret, karena URL API
memang perlu diketahui oleh browser. Jangan memasukkan `DATABASE_URL`,
`DIRECT_URL`, `JWT_SECRET`, atau API key Gemini ke frontend.

Pada `inventaris-fe/src/api.ts`, aplikasi membaca variabel tersebut
sebagai alamat dasar request API. Jika variabel tidak tersedia, kode
memiliki fallback ke `http://localhost:3001`, sehingga konfigurasi
production harus benar.

### 6.3 Redeploy frontend

Setelah `VITE_API_URL` disimpan, frontend harus di-redeploy karena Vite
menyisipkan nilai `VITE_*` pada saat build.

Langkah yang dilakukan:

1.  Buka project frontend di Vercel.
2.  Masuk ke menu **Deployments**.
3.  Pilih deployment terbaru.
4.  Buka menu titik tiga dan pilih **Redeploy**.
5.  Pilih environment **Production**.
6.  Tunggu hingga status menjadi **Ready** dan deployment menjadi
    **Current**.

Frontend telah menunjukkan status **Ready** pada deployment Production
setelah proses redeploy.

## 7. Pengujian Deployment

### 7.1 Pemeriksaan endpoint backend

Buka:

``` text
https://inventaris-toko-api-self.vercel.app/categories
```

Jika request tanpa JWT mendapatkan `401 Unauthorized`, endpoint
terlindungi dan server merespons. Jika mendapatkan `500`, periksa
runtime logs backend Vercel dan konfigurasi database/environment.

### 7.2 Pemeriksaan CORS

Dari PowerShell, jalankan preflight request berikut:

``` powershell
curl.exe -i -X OPTIONS "https://inventaris-toko-api-self.vercel.app/auth/login" `
  -H "Origin: https://ppwebfaalih-nazhmi-prasetyo10312240.vercel.app" `
  -H "Access-Control-Request-Method: POST" `
  -H "Access-Control-Request-Headers: content-type"
```

Periksa bahwa respons mengizinkan origin frontend yang tepat melalui
header `Access-Control-Allow-Origin`. Jika header tidak ada atau origin
tidak cocok, periksa `CORS_ORIGINS` pada backend, simpan perubahan, lalu
redeploy backend.

### 7.3 Pengujian alur aplikasi

Buka frontend production:

https://ppwebfaalih-nazhmi-prasetyo10312240.vercel.app/

Lakukan pemeriksaan berikut:

1.  Registrasi akun baru.
2.  Login menggunakan akun yang telah terdaftar.
3.  Buka daftar kategori dan produk.
4.  Tambah, ubah, dan hapus data sesuai kebutuhan pengujian.
5.  Periksa apakah perubahan data tetap tersedia setelah halaman dimuat
    ulang.
6.  Jika fitur Asisten AI digunakan, pastikan `GEMINI_API_KEY` dan
    `GEMINI_MODEL` sudah dikonfigurasi pada backend production, lalu uji
    chatbot.

Status deployment frontend dan backend yang **Ready** serta respons
`401` dari endpoint terlindungi sudah teramati. Namun, registrasi,
login, operasi CRUD pada Neon, CORS dari browser, dan pemanggilan Gemini
production tetap harus diuji langsung sebelum menyatakan seluruh alur
production tervalidasi.

## 8. Troubleshooting

  -----------------------------------------------------------------------
  Gejala                              Hal yang perlu diperiksa
  ----------------------------------- -----------------------------------
  `Failed to fetch` atau CORS error   Cocokkan `CORS_ORIGINS` dengan
                                      origin frontend, tanpa `/` di
                                      akhir. Periksa juga apakah backend
                                      mengalami error 500.

  Request masih menuju                Pastikan key tepat `VITE_API_URL`,
  `localhost:3001`                    tipe `Config`, nilai URL backend
                                      benar, lalu redeploy frontend.

  Endpoint API mengembalikan `401`    Request belum menyertakan JWT atau
                                      token tidak valid. Untuk endpoint
                                      terlindungi, respons ini dapat
                                      diharapkan.

  Backend mengembalikan `500`         Periksa Vercel Runtime Logs,
                                      `DATABASE_URL`, `DIRECT_URL`,
                                      `JWT_SECRET`, dan status migration
                                      Neon.

  Login atau registrasi gagal         Periksa response API, log backend,
                                      konfigurasi database, serta apakah
                                      migration sudah diterapkan.

  Chatbot tidak merespons             Pastikan `GEMINI_API_KEY` dan
                                      `GEMINI_MODEL` terpasang pada
                                      backend, kemudian redeploy backend.

  Perubahan environment variable      Redeploy project terkait setelah
  belum berlaku                       menyimpan variabel.
  -----------------------------------------------------------------------

## 9. Keamanan

-   Jangan commit file `.env`.
-   Jangan menaruh connection string Neon atau `JWT_SECRET` pada
    frontend.
-   Jangan membagikan API key Gemini.
-   Simpan variabel rahasia sebagai **Secret** di Vercel.
-   Gunakan tipe **Config** untuk `VITE_API_URL` karena nilainya memang
    publik.
-   Jika connection string atau secret pernah terekspos, lakukan rotasi
    kredensial melalui penyedia layanan terkait dan perbarui environment
    variable, lalu redeploy backend.

## 10. Kesimpulan

Aplikasi Inventaris Toko milik Faalih Nazhmi Prasetyo menggunakan
repository GitHub monorepo dengan frontend React + Vite dan backend
NestJS + Prisma yang dideploy sebagai dua project terpisah di Vercel.
Database production menggunakan Neon PostgreSQL.

Frontend telah berhasil dideploy dan berstatus **Ready** setelah
`VITE_API_URL` ditambahkan dan deployment diulang. Backend juga berhasil
dideploy dengan status **Ready** dan endpoint kategori merespons
`401 Unauthorized` ketika diakses tanpa token, sesuai proteksi JWT.

Agar deployment dinyatakan tervalidasi secara menyeluruh, migration
Neon, CORS, registrasi, login, operasi CRUD, dan integrasi Gemini pada
environment production tetap perlu diuji sesuai langkah di atas.
