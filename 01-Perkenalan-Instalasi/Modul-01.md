# Modul 01: Perkenalan & Sintaks Dasar TypeScript di NestJS

NestJS sangat bergantung pada **TypeScript**. Sebelum mulai membangun fitur, mari pahami struktur sintaks dasar yang digunakan di NestJS.

## 1. Class dan Constructor
Di NestJS, hampir semua hal adalah sebuah `Class` (OOP). `Constructor` digunakan untuk **Dependency Injection** (memasukkan service/bantuan lain ke dalam class ini saat pertama kali dijalankan).

```typescript
// Contoh Sintaks Dasar Class
export class Mobil {
  merk: string;

  constructor(merkMobil: string) {
    this.merk = merkMobil; // Inisialisasi awal
  }

  jalankan() {
    return `Mobil ${this.merk} sedang berjalan.`;
  }
}
```

## 2. Decorators (`@`)
Decorator adalah ciri khas utama NestJS. Ini adalah fungsi khusus yang dipasang di atas Class, Method (fungsi), atau Property untuk memberikan **"Kekuatan Super"** atau **Sifat Tersendiri** pada kode tersebut tanpa mengubah isinya.

### Contoh Decorator pada Class (Menyatakan ini adalah Controller)
```typescript
import { Controller } from '@nestjs/common';

@Controller('users') // <-- DECORATOR: Membuat class ini menjadi penerima HTTP Request di rute /users
export class UsersController {
   // ... isi kode
}
```

### Contoh Decorator pada Method (Menyatakan jenis Request)
```typescript
import { Get, Post } from '@nestjs/common';

export class UsersController {
   
   @Get() // <-- DECORATOR: Method ini hanya merespons HTTP *GET* request
   tampilkanSemuaUser() {
      return "Semua User";
   }

   @Post() // <-- DECORATOR: Method ini hanya merespons HTTP *POST* request
   buatUserBaru() {
      return "User Baru Dibuat";
   }
}
```

## Latihan Praktik (Di file aplikasi nyata)
Buka file `src/app.controller.ts` pada project `belajar-nestjs` Anda. 
Perhatikan bagaimana `@Controller()` dan `@Get()` digunakan bersamaan.

```typescript
import { Controller, Get } from '@nestjs/common';
import { AppService } from './app.service';

@Controller() // Class ini adalah Controller utama
export class AppController {
  constructor(private readonly appService: AppService) {} // Inject AppService

  @Get() // Merespons HTTP GET pada rute utama "/"
  getHello(): string {
    return this.appService.getHello();
  }
}
```

### Tugas Anda:
1. Coba tambahkan decorator `@Get('halo')` di bawah fungsi `getHello()`.
2. Buat fungsi baru bernama `sapaUser()` yang me-*return* kata `"Halo, ini dari NestJS!"`.
3. Jalankan `npm run start:dev` dan akses `http://localhost:3000/halo`.
