# Bab 03: Validasi Data & Error Handling

## 🎯 Tujuan
Memastikan setiap data yang dikirim oleh client (user) ke server **benar-benar valid** sebelum diproses. Misalnya: judul tidak boleh kosong, harga harus angka positif, email harus berformat email.

## 📝 Konsep yang Dipelajari
- **class-validator**: Library untuk menambah aturan validasi menggunakan decorator
- **ValidationPipe**: Pipe bawaan NestJS yang otomatis memeriksa data
- **Custom Exception Filter**: Menangani error dengan format response yang konsisten
- **HttpException**: Cara membuat error kustom

---

## 🔧 Langkah 1: Install Library Validasi
```bash
npm install class-validator class-transformer
```

---

## 🔧 Langkah 2: Aktifkan Global Validation Pipe

Buka `src/main.ts` dan tambahkan ValidationPipe:

```typescript
// src/main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Aktifkan validasi global
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,    // Buang property yang tidak ada di DTO
      forbidNonWhitelisted: true, // Tolak jika ada property asing
      transform: true,    // Otomatis ubah tipe data (misal string "1" jadi angka 1)
    }),
  );

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

### Penjelasan Opsi ValidationPipe:
| Opsi | Fungsi |
|------|--------|
| `whitelist: true` | Jika client mengirim property yang tidak ada di DTO (contoh: `"hack": "xxx"`), property itu akan dihapus otomatis |
| `forbidNonWhitelisted: true` | Lebih ketat dari whitelist: langsung **tolak** request jika ada property asing |
| `transform: true` | Auto-konversi tipe data. Contoh: Parameter URL `"1"` (string) diubah menjadi `1` (number) |

---

## 🔧 Langkah 3: Tambahkan Decorator Validasi ke DTO

Buka `src/books/dto/create-book.dto.ts` dan tambahkan validasi:

```typescript
// src/books/dto/create-book.dto.ts
import { IsString, IsNotEmpty, IsNumber, IsPositive, Min, Max } from 'class-validator';

export class CreateBookDto {
  @IsString({ message: 'Judul harus berupa teks' })
  @IsNotEmpty({ message: 'Judul tidak boleh kosong' })
  judul: string;

  @IsString({ message: 'Penulis harus berupa teks' })
  @IsNotEmpty({ message: 'Nama penulis tidak boleh kosong' })
  penulis: string;

  @IsNumber({}, { message: 'Tahun harus berupa angka' })
  @Min(1900, { message: 'Tahun minimal 1900' })
  @Max(2030, { message: 'Tahun maksimal 2030' })
  tahun: number;

  @IsNumber({}, { message: 'Harga harus berupa angka' })
  @IsPositive({ message: 'Harga harus lebih dari 0' })
  harga: number;

  @IsNumber({}, { message: 'Category ID harus berupa angka' })
  categoryId: number;
}
```

### Daftar Decorator Validasi yang Sering Dipakai:
| Decorator | Fungsi |
|-----------|--------|
| `@IsString()` | Wajib berupa teks/string |
| `@IsNumber()` | Wajib berupa angka |
| `@IsNotEmpty()` | Tidak boleh kosong |
| `@IsEmail()` | Harus format email valid |
| `@MinLength(n)` | Minimal panjang n karakter |
| `@MaxLength(n)` | Maksimal panjang n karakter |
| `@Min(n)` | Nilai angka minimal n |
| `@Max(n)` | Nilai angka maksimal n |
| `@IsPositive()` | Harus angka positif (> 0) |
| `@IsOptional()` | Boleh tidak diisi (untuk Update DTO) |
| `@IsEnum(MyEnum)` | Harus salah satu dari nilai Enum |
| `@IsArray()` | Harus berupa array |

---

## 🔧 Langkah 4: Update DTO Kategori

```typescript
// src/categories/dto/create-category.dto.ts
import { IsString, IsNotEmpty, MaxLength } from 'class-validator';

export class CreateCategoryDto {
  @IsString()
  @IsNotEmpty({ message: 'Nama kategori wajib diisi' })
  @MaxLength(50, { message: 'Nama kategori maksimal 50 karakter' })
  nama: string;

  @IsString()
  @IsNotEmpty({ message: 'Deskripsi wajib diisi' })
  deskripsi: string;
}
```

---

## 🔧 Langkah 5: Custom HTTP Exception (Error Kustom)

Selain `NotFoundException`, NestJS menyediakan banyak jenis exception bawaan:

```typescript
import {
  BadRequestException,    // 400 - Data dari client salah
  UnauthorizedException,  // 401 - Belum login
  ForbiddenException,     // 403 - Tidak punya izin
  NotFoundException,      // 404 - Data tidak ditemukan
  ConflictException,      // 409 - Data konflik (misal: email sudah terdaftar)
} from '@nestjs/common';

// Contoh penggunaan:
throw new BadRequestException('Format data tidak valid');
throw new ConflictException('Email sudah terdaftar di sistem');
```

---

## 🔧 Langkah 6: Custom Exception Filter (Opsional - Tingkat Lanjut)

Jika Anda ingin SEMUA error di aplikasi punya format JSON balikan yang konsisten, buat Exception Filter:

```typescript
// src/common/filters/http-exception.filter.ts  (Buat file baru)
import { ExceptionFilter, Catch, ArgumentsHost, HttpException } from '@nestjs/common';
import { Response } from 'express';

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const status = exception.getStatus();
    const exceptionResponse = exception.getResponse();

    response.status(status).json({
      sukses: false,
      statusCode: status,
      timestamp: new Date().toISOString(),
      pesan:
        typeof exceptionResponse === 'string'
          ? exceptionResponse
          : (exceptionResponse as any).message,
    });
  }
}
```

Lalu daftarkan di `main.ts`:
```typescript
// Tambahkan di main.ts, di bawah useGlobalPipes
import { HttpExceptionFilter } from './common/filters/http-exception.filter';
app.useGlobalFilters(new HttpExceptionFilter());
```

---

## 🧪 Uji Coba Validasi

### Kirim data TIDAK VALID (judul kosong, tahun huruf):
```
POST http://localhost:3000/books
Content-Type: application/json

{
  "judul": "",
  "penulis": "",
  "tahun": "bukan-angka",
  "harga": -5000,
  "categoryId": 1
}
```

Response otomatis dari NestJS (400 Bad Request):
```json
{
  "statusCode": 400,
  "message": [
    "Judul tidak boleh kosong",
    "Nama penulis tidak boleh kosong",
    "Tahun harus berupa angka",
    "Harga harus lebih dari 0"
  ],
  "error": "Bad Request"
}
```

### Kirim property asing (karena `forbidNonWhitelisted: true`):
```
POST http://localhost:3000/books
{
  "judul": "Test",
  "penulis": "Test",
  "tahun": 2025,
  "harga": 50000,
  "categoryId": 1,
  "hack": "injeksi data berbahaya"
}
```
Response: `"property hack should not exist"` — Ditolak!

---

## ✅ Checklist Pemahaman
- [ ] Apa fungsi `ValidationPipe` dan di mana ia didaftarkan?
- [ ] Apa beda `whitelist` dan `forbidNonWhitelisted`?
- [ ] Bagaimana cara memberi pesan error kustom pada decorator validasi?
- [ ] Sebutkan 5 decorator validasi yang sering digunakan!
- [ ] Apa fungsi Exception Filter?

> **Lanjut ke Bab 04** untuk menghubungkan aplikasi ke Database menggunakan Prisma ORM!
