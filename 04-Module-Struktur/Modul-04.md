# Modul 04: Modules & Struktur Aplikasi

Di NestJS, arsitektur aplikasi diorganisir menggunakan `Modules`. Bayangkan sebuah Module adalah "Bungkus Folder" untuk satu fitur utuh (contoh: Semua perihal User dibungkus di *UsersModule*).

Setiap *Module* didefinisikan menggunakan decorator **`@Module()`**.

## 1. Pemahaman @Module()
Saat kita menggunakan *CLI* (Nest command tools) untuk membuat Service & Controller, ia otomatis di-daftarkan pada class `Module` agar NestJS bisa mengenalinya. 

Decorator `@Module()` punya 4 kelompok penting:
*   `providers`: Daftar Service (Class bisnis logik) yang ingin di-\*inject\* dan bisa dipakai oleh file lain di modul ini.
*   `controllers`: Daftar Controller yang akan menerima respon HTTP *(API Entry Point)*.
*   `imports`: Daftar *Module lain* yang diperlukan oleh Modul ini (Misal: modul *Auth* butuh data user, ia akan `imports: [UsersModule]`).
*   `exports`: Mengizinkan *Provider/Service* dari modul ini digunakan oleh modul asing.

```typescript
// == CONTOH FILE MODULE (src/tiket/tiket.module.ts) ==
import { Module } from '@nestjs/common';
import { TiketController } from './tiket.controller';
import { TiketService } from './tiket.service';

@Module({
  // Mendaftarkan Controller
  controllers: [TiketController], 
  
  // Mendaftarkan Service
  providers: [TiketService], 

  // Agar TiketService bisa dipakai oleh app.module.ts (Atau modul lain)
  // exports: [TiketService], // (Dihapus komentar-nya/Uncomment jika butuh) 
})
export class TiketModule {}
```

## 2. App Module (Root Module)
NestJS hanya merender/menjalankan apa yang didaftarkan ke Root Module, biasanya berada di `src/app.module.ts`. 

Jika Anda menambah module baru seperti `TiketModule`, kita harus menautkannya ke Root:

```typescript
// == CONTOH FILE (src/app.module.ts) ==
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';
import { TiketModule } from './tiket/tiket.module'; // 1. Import TiketModule 

@Module({
  // 2. Hubungkan TiketModule ke dalam keseluruhan sistem NestJS
  imports: [TiketModule], 
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

## Latihan Praktik:
1. Setiap kali Anda menggunakan `nest g resource something`, NestJS akan membuat folder `something/` dan *TIGA* file esensial (Controller, Service, dan Module). 
2. Coba jalankan:
   `nest g resource categories`
   *(Pilih REST API).*
3. Buka `src/categories/categories.module.ts`. Perhatikan bagaimana provider dan controller sudah langsung didaftarkan otomatis!
4. Buka `src/app.module.ts`. Perhatikan `CategoriesModule` sudah otomatis dituliskan di dalam Array `Imports: []`. Itulah kehebatan Nest CLI.
