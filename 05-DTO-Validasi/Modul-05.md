# Modul 05: DTO (Data Transfer Object) & Validasi

DTO adalah sebuah Object (kelas/struktur data) yang mendefinisikan **bagaimana bentuk data yang dikirim* dari Client ke Server, atau sebaliknya.

Bayangkan DTO adalah **"Filter Keamanan"** yang memastikan user tidak mengirim data sembarangan (misal: usia diisi huruf, email tidak pakai `@`, password terlalu pendek).

Di NestJS, kita menggunakan DTO bersamaan dengan **Pipes** (Pipa Validasi).

## 1. Persiapan: Install Library Validasi
Sebelum mulai, pastikan library validasinya sudah terinstall di project Anda (di terminal, pastikan masuk folder project):
```bash
npm install class-validator class-transformer
```

## 2. Mengaktifkan Validation Pipe Secara Global
Agar seluruh API di aplikasi kita divalidasi otomati, aktifkan *Global Validation Pipe* di file utama (`src/main.ts`).

```typescript
// == UBAH FILE INI (src/main.ts) ==
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common'; // 1. Import ValidationPipe

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  
  // 2. Aktifkan Validasi Global
  // Ini akan mencegah request masuk ke controller jika data (DTO) tidak valid!
  app.useGlobalPipes(new ValidationPipe()); 

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

## 3. Membuat DTO & Menggunakan Decorator Validasi
Buat file baru untuk DTO (misal di fitur Pendaftaran User), beri nama `create-user.dto.ts`.
Gunakan decorator dari `class-validator` untuk menentukan syarat datanya.

```typescript
// == CONTOH FILE DTO (src/users/dto/create-user.dto.ts) ==
import { IsEmail, IsNotEmpty, IsString, MinLength } from 'class-validator';

export class CreateUserDto { // Inilah "Penyaring"-nya
  
  @IsString()  // Harus berupa huruf/teks
  @IsNotEmpty() // Tidak boleh kosong
  nama: string;

  @IsEmail()   // Harus berformat email (contoh: a@b.com)
  email: string;

  @IsString()
  @MinLength(6) // Password minimal 6 karakter
  password: string;

}
```

## 4. Menerapkan DTO pada Controller (@Body)
Sekarang, panggil kelas DTO tersebut sebagai tipe data pada parameter `@Body()` di Controller POST.

```typescript
// == CONTOH FILE CONTROLLER (src/users/users.controller.ts) ==
import { Controller, Post, Body } from '@nestjs/common';
import { CreateUserDto } from './dto/create-user.dto'; // Import DTO

@Controller('users')
export class UsersController {
  
  @Post('daftar') // Akses: POST http://localhost:3000/users/daftar
  daftarUserMbaru(@Body() bodyData: CreateUserDto) { // <- Gunakan DTO Di Sini
    
    // Jika data tidak valid (misal email salah), NestJS OTOMATIS menolak request
    // sebelum kode di blok ini dijalankan! Dan mengembalikan Error 400 Bad Request.

    return {
       pesan: "Pendaftaran berhasil, data sudah divalidasi!",
       data: bodyData
    };
  }
}
```

## Latihan Praktik:
1. Buat folder baru di dalam `src`, beri nama `users`.
2. Di dalam `users`, buat file `users.controller.ts` dan folder `dto` lalu file `create-user.dto.ts`. (Sesuai contoh di atas).
3. Ubah `main.ts` untuk mengaktifkan validasi global.
4. Gunakan program **Postman/Thunder Client/Insomnia**.
5. Tembak HTTP POST ke `http://localhost:3000/users/daftar`.
6. Coba kirimkan data JSON dengan **email yang salah format** atau **password yang kurang dari 6 karakter**, seperti ini:
   ```json
   {
      "nama": "Boy",
      "email": "inbukanemail",
      "password": "123"
   }
   ```
7. Lihat apa yang terjadi! NestJS otomatis memberikan respon *"email must be an email"*. Ajaib!
