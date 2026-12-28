# Laporan Integrasi Layanan AI Berbasis API

## 1. Identitas

-   **Nama:** Faalih Nazhmi Prasetyo
-   **NIM:** 103122400065
-   **Nama project:** Inventaris Toko
-   **Modul:** 13 --- Integrasi AI Berbasis API

## 2. Ringkasan Project

Pada aplikasi Inventaris Toko ditambahkan fitur Asisten AI berbasis
Google Gemini. Fitur ini membantu pengguna memahami penggunaan aplikasi
dan memperoleh informasi inventaris melalui percakapan.

Chatbot dapat menjawab pertanyaan berdasarkan data inventaris yang
tersedia, seperti jumlah produk, total unit stok, informasi produk
tertentu, harga, kategori, stok menipis, dan stok habis.

Chatbot dirancang dalam mode **hanya-baca**. Chatbot tidak dapat
menambah, mengubah, atau menghapus data inventaris.

## 3. Teknologi yang Digunakan

  Bagian                Teknologi
  --------------------- --------------------
  Frontend              React + TypeScript
  Build frontend        Vite
  Backend               NestJS
  ORM                   Prisma
  Database              PostgreSQL
  Database production   Neon
  Model AI              Google Gemini
  API AI                Gemini API
  Autentikasi           JWT
  Hosting               Vercel

## 4. Alur Integrasi AI

1.  Pengguna melakukan login ke aplikasi Inventaris Toko.
2.  Pengguna mengirim pertanyaan melalui panel Asisten AI pada frontend
    React.
3.  Frontend mengirim pesan dan riwayat percakapan terbatas ke endpoint
    `POST /chat`.
4.  Backend NestJS memvalidasi isi percakapan.
5.  Backend mengambil ringkasan inventaris dan data produk yang relevan
    dari PostgreSQL menggunakan Prisma.
6.  Jika pertanyaan membutuhkan informasi stok, backend juga mengambil
    daftar produk dengan stok menipis atau stok habis.
7.  Backend mengirim konteks inventaris dan pertanyaan pengguna ke
    Gemini API.
8.  Jawaban dari Gemini dikembalikan oleh backend dan ditampilkan pada
    panel chatbot.

Dengan alur ini, frontend tidak mengakses database secara langsung dan
API key Gemini tetap berada di sisi backend.

## 5. Implementasi pada Backend

Integrasi chatbot dilakukan melalui endpoint `POST /chat` pada backend
NestJS.

Implementasi mencakup:

-   Endpoint chatbot dilindungi autentikasi JWT sehingga hanya pengguna
    yang sudah login yang dapat menggunakannya.
-   Validasi maksimal 12 pesan dalam satu riwayat percakapan.
-   Setiap pesan dibatasi maksimal 1.000 karakter.
-   Backend mengambil data inventaris yang relevan melalui Prisma.
-   Data produk dan kategori yang dikirim sebagai konteks dibatasi agar
    tidak seluruh isi database dikirim ke layanan AI.
-   Informasi stok menipis dan stok habis dibedakan.
-   Backend memanggil Gemini API dengan batas waktu dan penanganan
    kegagalan.
-   Operasi chatbot hanya membaca data dan tidak menjalankan perintah
    SQL yang dihasilkan AI.

Saat ini aplikasi menggunakan inventaris bersama dan belum memisahkan
data inventaris berdasarkan pengguna.

## 6. Implementasi pada Frontend

Frontend React menyediakan panel percakapan Asisten AI yang responsif.

Pengguna dapat:

-   Menulis pertanyaan mengenai penggunaan aplikasi.
-   Menanyakan ringkasan data inventaris.
-   Menanyakan informasi produk, kategori, harga, dan stok.
-   Melihat jawaban AI pada panel percakapan.

Frontend mengirim pesan ke backend melalui endpoint `/chat`. API key
Gemini tidak disimpan di kode frontend dan tidak dimasukkan ke dalam
riwayat percakapan.

## 7. Konfigurasi API Key Gemini

Untuk mengaktifkan integrasi Gemini, diperlukan API key dari Google AI
Studio.

1.  Buka [Google AI Studio](https://aistudio.google.com/app/apikey).
2.  Buat API key.
3.  Tambahkan variabel berikut pada environment backend:

``` dotenv
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
GEMINI_MODEL="gemini-2.5-flash"
```

4.  Pastikan `JWT_SECRET` juga telah diatur menggunakan secret acak yang
    kuat.
5.  Pada deployment Vercel backend, tambahkan `GEMINI_API_KEY` dan
    `GEMINI_MODEL` melalui Environment Variables, kemudian lakukan
    redeploy backend.

Untuk pengembangan lokal, variabel dapat disimpan di
`inventaris-be/.env`. File `.env` tidak boleh di-commit ke repository.

API key tidak boleh diletakkan pada frontend, dibagikan kepada orang
lain, atau dimasukkan ke dalam source code yang dipublikasikan.

Jika API key belum diatur, chatbot akan menampilkan pesan bahwa
konfigurasi perlu diperbaiki. Fitur inventaris lainnya tetap dapat
digunakan.

## 8. Pengujian dan Verifikasi

Hasil pemeriksaan yang tercatat pada project:

  -----------------------------------------------------------------------
  Pemeriksaan                         Hasil
  ----------------------------------- -----------------------------------
  Unit test chatbot                   4 tes lulus

  Build backend NestJS                Lulus

  Build frontend React                Lulus

  Lint file backend chatbot           Lulus

  
  -----------------------------------------------------------------------

Empat tes chatbot mencakup pemeriksaan pembacaan snapshot inventaris dan
data produk dengan stok menipis.

Hasil unit test dan build tersebut memverifikasi bagian implementasi
yang diuji. Hasil itu belum membuktikan bahwa pemanggilan Gemini API
pada environment production berhasil. Pengujian langsung perlu dilakukan
setelah API key dikonfigurasi.

## 9. Keamanan dan Privasi Data

Beberapa batasan keamanan diterapkan pada integrasi ini:

-   Endpoint chatbot hanya dapat digunakan oleh pengguna yang telah
    login.
-   API key Gemini hanya dibaca oleh backend melalui environment
    variable.
-   Riwayat percakapan dibatasi jumlah pesan dan panjang karakter.
-   Data inventaris yang dikirim ke Gemini dipilih dan dibatasi oleh
    backend.
-   Chatbot tidak memiliki akses untuk mengubah data inventaris.
-   Data produk atau stok yang relevan dikirim ke layanan Google Gemini
    ketika chatbot menjawab pertanyaan inventaris.

Pengguna perlu memahami bahwa pertanyaan inventaris dapat menyebabkan
data inventaris relevan dikirim ke layanan Google Gemini untuk
menghasilkan jawaban.

## 10. Batasan dan Pengembangan Selanjutnya

Batasan implementasi saat ini:

1.  Jawaban AI hanya berdasarkan konteks inventaris yang dipilih
    backend. Data produk dan kategori yang panjang dibatasi.
2.  Chatbot tidak dapat melakukan mutasi database.
3.  Kualitas dan ketersediaan jawaban bergantung pada layanan, kuota,
    dan konfigurasi Gemini API.
4.  Data inventaris masih digunakan bersama dan belum dipisahkan per
    akun pengguna.
5.  Panggilan langsung ke Gemini API perlu diverifikasi setelah API key
    tersedia pada environment yang digunakan.

Jika di masa mendatang chatbot diberi kemampuan mengubah inventaris,
fitur tersebut harus dilengkapi otorisasi, konfirmasi eksplisit dari
pengguna, validasi, dan audit aktivitas. Kemampuan tersebut belum
termasuk dalam implementasi saat ini.

## 11. Kesimpulan

Fitur Asisten AI pada Inventaris Toko mengintegrasikan Google Gemini API
dengan backend NestJS dan database PostgreSQL. Pengguna yang telah login
dapat bertanya mengenai penggunaan aplikasi dan informasi inventaris
melalui panel chatbot pada frontend React.

Backend bertugas memvalidasi percakapan, mengambil data inventaris yang
relevan melalui Prisma, dan meneruskan konteks tersebut ke Gemini API.
API key disimpan di environment backend. Chatbot hanya memiliki
kemampuan membaca data sehingga tidak dapat mengubah inventaris.

Pemeriksaan unit test chatbot, build backend, build frontend, dan lint
telah lulus sesuai hasil yang tercatat. Pengujian panggilan langsung ke
Gemini masih perlu dilakukan setelah API key dikonfigurasi pada
environment deployment.
