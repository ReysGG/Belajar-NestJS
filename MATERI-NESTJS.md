# Panduan Belajar NestJS (Step-by-Step)

Selamat datang di project pembelajaran NestJS perdana Anda! Folder `belajar-nestjs` ini sudah di-generate secara otomatis menggunakan Nest CLI.

NestJS adalah framework Node.js progresif untuk membangun aplikasi sisi server yang efisien, handal, dan dapat diskalakan.

---

## 🚀 1. Cara Menjalankan Project

Di dalam terminal (di VS Code atau Command Prompt), masuk ke folder `belajar-nestjs`:
```bash
cd belajar-nestjs
```

Lalu jalankan server development (server yang akan otomatis restart jika ada perubahan kode):
```bash
npm run start:dev
```

Buka browser Anda dan akses: **http://localhost:3000**
Anda akan melihat tulisan "Hello World!".

---

## 📂 2. Struktur Folder yang Perlu Dipahami

Saat pertama kali dibuka, berfokuslah pada folder `src/`. Berikut penjelasannya:

*   **`main.ts`**: Ini adalah pintu masuk utama (entry point) aplikasi. Di sini NestFactory membuat *instance* dari aplikasi NestJS Anda, yang kemudian siap menerima *request* di port 3000.
*   **`app.module.ts`**: Akar dari aplikasi (Root Module). Tempat untuk mendaftarkan semua modul, controller, dan provider.
*   **`app.controller.ts`**: Contoh Controller dasar. Controller bertugas menerima *request* dari luar (contoh: request ke rute `/`) dan memberikan balasan (*response*).
*   **`app.service.ts`**: Contoh Provider dasar. Di sinilah **logika bisnis** diletakkan. Contohnya: fungsi yang me-*return* nilai `"Hello World!"`. Controller akan memanggil Service ini.

---

## 🧩 3. Latihan 1: Membuat Endpoint / Salam

Mari kita ubah pesan "Hello World!" menjadi sesuatu yang lain.

1. Buka file `src/app.service.ts`
2. Ubah isi method `getHello()` menjadi:
   ```typescript
   getHello(): string {
     return 'Selamat datang di Kelas NestJS Pertama Saya!';
   }
   ```
3. Simpan (Save). Lihat terminal, NestJS akan merestart otomatis.
4. Coba *refresh* browser di http://localhost:3000

---

## 🛠️ 4. Latihan 2: Membuat Endpoint Baru

Bagaimana kalau kita ingin membuat alamat *URL* baru, misalnya `http://localhost:3000/info`?

1. Buka file `src/app.controller.ts`
2. Tambahkan dekorator dan fungsi baru di bawah fungsi `getHello` seperti ini:

```typescript
import { Controller, Get } from '@nestjs/common';
import { AppService } from './app.service';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get() // -> Ini merespons http://localhost:3000/
  getHello(): string {
    return this.appService.getHello();
  }

  // 👇 TAMBAHKAN KODE INI 👇
  @Get('info') // -> Ini map ke http://localhost:3000/info
  getInfo(): string {
    return 'Ini adalah project backend untuk belajar NestJS';
  }
}
```

3. Simpan. Coba buka `http://localhost:3000/info` di browser atau gunakan Postman/cURL.

---

## ⚡ 5. Latihan 3: Menggunakan CLI (Magic Command)

Nest CLI sangat hebat untuk membuat fitur utuh dengan cepat.
Mari kita buat fitur produk (Products) dengan otomatis.

1. Matikan server *sementara* di terminal dengan menekan `Ctrl + C`.
2. Pastikan Anda berada di folder `belajar-nestjs` lalu jalankan perintah ini:
   ```bash
   npx @nestjs/cli g resource products
   ```
3. Saat muncul pertanyaan *"What transport layer do you use?"*, pilih **REST API** lalu tekan Enter.
4. Saat ditanya *"Would you like to generate CRUD entry points?"*, ketik **Y** lalu tekan Enter.
5. Jalankan server lagi: `npm run start:dev`

**Periksa apa yang terjadi:**
Coba lihat folder `src/products/`. NestJS sudah otomatis membuatkan `Controller`, `Service`, `Module`, bahkan file tipe datanya (`DTO`). Ini disebut konsep **CRUD (Create, Read, Update, Delete)** otomatis!

Coba akses rute barunya:
*   Buka browser: `http://localhost:3000/products` (Ini akan memanggil fungsi findAll di ProductsController).

---

## 📚 Langkah Selanjutnya

Jika Anda sudah nyaman dengan konsep di atas, tahap berikutnya yang biasa dipelajari dalam backend engineering menggunakan NestJS adalah:
1. Menghubungkan NestJS ke Database (Contoh: MongoDB atau PostgreSQL).
2. Memvalidasi Input dari User (Pipes & class-validator).
3. Autentikasi Login (JWT & Guards).

*Jika Anda sudah siap melanjutkan ke materi Database, beri tahu AI Assistant!*
