# Modul 03: Service & Providers (Logika Bisnis)

Jika *Controller* bertugas menangani request dari luar (seperti HTTP GET/POST), maka *Service* atau *Provider* bertugas memproses data atau logika bisnis yang sesungguhnya.

Service di NestJS dihiasi dengan decorator **`@Injectable()`**. Kita memisahkan logika dari controller agar kodenya lebih *bersih* (Clean Code) dan mudah diuji (*testing*).

## 1. Konsep Pemisahan: Controller vs Service 

Pahami perbedaan kerjanya:
*   **Controller**: "Halo Service, tolong berikan semua daftar pendaftaran tiket untuk user ini!"
*   **Service**: "Baik, tunggu sebentar. Saya akan membuka koneksi ke database, mencari tiket user ini, dan mengembalikan datanya kepadamu."

```typescript
// == INI ADALAH FILE SERVICE (src/tiket/tiket.service.ts) ==
import { Injectable } from '@nestjs/common';

@Injectable() // <- DECORATOR INI WAJIB ADA
export class TiketService {
  
  // Array sementara (sebelum ada database)
  private semuaTiket = [
    { id: 1, nama: 'Adi', jenis: 'VIP' },
    { id: 2, nama: 'Budi', jenis: 'Reguler' }
  ];

  // Fungsi Logika Bisnis
  ambilSemuaTiket() {
    // Di masa depan, ini akan berisi kode koneksi ke Database (misal SQLite/Postgres)
    return this.semuaTiket; 
  }

  buatTiket(nama: string, jenis: string) {
    const tiketBaru = { id: Date.now(), nama, jenis };
    this.semuaTiket.push(tiketBaru); // Masukkan ke dalam database array kita

    return tiketBaru; // kembalikan datanya ke controller
  }
}
```

## 2. Dependency Injection: Memanggil Service di Controller
Agar Controller bisa memakai fitur-fitur yang dibuat di Service, kita memasukkannya (Inject) melalui *Constructor*.

```typescript
// == INI ADALAH FILE CONTROLLER (src/tiket/tiket.controller.ts) ==
import { Controller, Get, Post, Body } from '@nestjs/common';
// 1. Import class service nya
import { TiketService } from './tiket.service';

@Controller('tiket')
export class TiketController {
  
  // 2. DI - Melalui Constructor (Secara otomatis di-*inject* oleh NestJS)
  constructor(private tiketService: TiketService) {}

  @Get() // 3. Rute HTTP GET
  findAll() { 
    // Memanggil logika dari tiket.service.ts
    return this.tiketService.ambilSemuaTiket(); 
  }

  @Post() // 4. Rute HTTP POST
  create(@Body() tiketData: any) { 
    // Memanggil logika penyimpanan dari tiket.service.ts
    // Parameter yang dikirim dari /Body JSON
    return this.tiketService.buatTiket(tiketData.nama, tiketData.jenis); 
  }
}
```

## Latihan Praktik:
1. Buka folder `belajar-nestjs` Anda di terminal.
2. Buat otomatis Service dan Controller dengan perintah:
   `npx @nestjs/cli g service tiket`
   `npx @nestjs/cli g controller tiket`
   (Atau bisa gunakan `npx @nestjs/cli g resource tiket` agar digenerate sekalian lengkap).
3. Buka file `src/tiket/tiket.service.ts`.
4. Copy-Paste kode deklarasi Array "sementara" dan fungsi "ambilSemuaTiket()" di atas.
5. Coba sambungkan melalui Constructor pada `tiket.controller.ts`.
