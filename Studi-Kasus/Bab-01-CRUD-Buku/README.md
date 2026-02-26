# Bab 01: CRUD Data Buku (Create, Read, Update, Delete)

## 🎯 Tujuan
Membuat API sederhana untuk mengelola data buku. Kita akan menggunakan Array sebagai penyimpanan data sementara (belum pakai database).

## 📝 Konsep yang Dipelajari
- **Controller**: Menerima request HTTP (GET, POST, PUT/PATCH, DELETE)
- **Service**: Menyimpan logika bisnis (tambah buku, hapus buku, dll)
- **Module**: Membungkus Controller & Service menjadi satu fitur utuh
- **DTO**: Mendefinisikan bentuk data yang dikirim dari client

---

## 🔧 Langkah 1: Generate Resource
Buka terminal di folder `belajar-nestjs`, lalu jalankan:
```bash
npx @nestjs/cli g resource books --no-spec
```
Pilih **REST API** dan **Yes** untuk CRUD entry points.

NestJS akan otomatis membuat folder `src/books/` berisi:
```
src/books/
├── books.controller.ts
├── books.module.ts
├── books.service.ts
├── dto/
│   ├── create-book.dto.ts
│   └── update-book.dto.ts
└── entities/
    └── book.entity.ts
```

---

## 🔧 Langkah 2: Definisikan Entity (Bentuk Data Buku)
Buka file `src/books/entities/book.entity.ts` dan isi seperti ini:

```typescript
// src/books/entities/book.entity.ts
export class Book {
  id: number;
  judul: string;
  penulis: string;
  tahun: number;
  harga: number;
}
```

Penjelasan: Entity adalah "cetak biru" dari bentuk data kita. Setiap buku punya **id**, **judul**, **penulis**, **tahun**, dan **harga**.

---

## 🔧 Langkah 3: Buat DTO (Data Transfer Object)
DTO mendefinisikan data apa saja yang HARUS dikirim oleh client saat membuat buku baru.

Buka `src/books/dto/create-book.dto.ts`:

```typescript
// src/books/dto/create-book.dto.ts
export class CreateBookDto {
  judul: string;
  penulis: string;
  tahun: number;
  harga: number;
}
```

> Perhatikan: `id` tidak ada di DTO karena ID akan di-generate otomatis oleh sistem.

---

## 🔧 Langkah 4: Isi Logika di Service

Buka `src/books/books.service.ts` dan ganti isinya:

```typescript
// src/books/books.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { CreateBookDto } from './dto/create-book.dto';
import { UpdateBookDto } from './dto/update-book.dto';
import { Book } from './entities/book.entity';

@Injectable()
export class BooksService {
  // "Database sementara" berupa Array
  private books: Book[] = [
    { id: 1, judul: 'Belajar NestJS', penulis: 'Andi', tahun: 2024, harga: 85000 },
    { id: 2, judul: 'Belajar TypeScript', penulis: 'Budi', tahun: 2023, harga: 75000 },
  ];

  private idCounter = 3; // Auto-increment ID

  // CREATE - Menambah buku baru
  create(createBookDto: CreateBookDto): Book {
    const bukuBaru: Book = {
      id: this.idCounter++, // ID otomatis naik
      ...createBookDto,     // Spread operator: salin semua property dari DTO
    };
    this.books.push(bukuBaru);
    return bukuBaru;
  }

  // READ ALL - Mengambil semua buku
  findAll(): Book[] {
    return this.books;
  }

  // READ ONE - Mengambil satu buku berdasarkan ID
  findOne(id: number): Book {
    const buku = this.books.find((b) => b.id === id);
    if (!buku) {
      // Jika buku tidak ditemukan, lempar Error 404
      throw new NotFoundException(`Buku dengan ID ${id} tidak ditemukan`);
    }
    return buku;
  }

  // UPDATE - Mengubah data buku
  update(id: number, updateBookDto: UpdateBookDto): Book {
    const buku = this.findOne(id); // Cari dulu, kalau tidak ada -> error
    Object.assign(buku, updateBookDto); // Timpa data lama dengan data baru
    return buku;
  }

  // DELETE - Menghapus buku
  remove(id: number): { pesan: string } {
    const index = this.books.findIndex((b) => b.id === id);
    if (index === -1) {
      throw new NotFoundException(`Buku dengan ID ${id} tidak ditemukan`);
    }
    this.books.splice(index, 1); // Hapus dari array
    return { pesan: `Buku dengan ID ${id} berhasil dihapus` };
  }
}
```

### Penjelasan Kode Penting:
| Kode | Penjelasan |
|------|------------|
| `@Injectable()` | Menandai class ini sebagai Provider/Service yang bisa di-inject |
| `private books: Book[]` | Array yang berfungsi sebagai "database sementara" |
| `...createBookDto` | Spread operator: menyalin semua property dari objek DTO ke objek baru |
| `throw new NotFoundException()` | NestJS bawaan: otomatis mengembalikan HTTP 404 ke client |
| `Object.assign(buku, dto)` | Menimpa property lama dengan nilai baru |

---

## 🔧 Langkah 5: Isi Controller

Buka `src/books/books.controller.ts` dan ganti isinya:

```typescript
// src/books/books.controller.ts
import { Controller, Get, Post, Body, Patch, Param, Delete, ParseIntPipe } from '@nestjs/common';
import { BooksService } from './books.service';
import { CreateBookDto } from './dto/create-book.dto';
import { UpdateBookDto } from './dto/update-book.dto';

@Controller('books')
export class BooksController {
  // Dependency Injection: NestJS otomatis memasukkan BooksService
  constructor(private readonly booksService: BooksService) {}

  // POST /books -> Menambah buku baru
  @Post()
  create(@Body() createBookDto: CreateBookDto) {
    return this.booksService.create(createBookDto);
  }

  // GET /books -> Menampilkan semua buku
  @Get()
  findAll() {
    return this.booksService.findAll();
  }

  // GET /books/:id -> Menampilkan satu buku
  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.booksService.findOne(id);
  }

  // PATCH /books/:id -> Mengubah data buku
  @Patch(':id')
  update(
    @Param('id', ParseIntPipe) id: number,
    @Body() updateBookDto: UpdateBookDto,
  ) {
    return this.booksService.update(id, updateBookDto);
  }

  // DELETE /books/:id -> Menghapus buku
  @Delete(':id')
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.booksService.remove(id);
  }
}
```

### Penjelasan Kode Penting:
| Kode | Penjelasan |
|------|------------|
| `@Controller('books')` | Semua rute di controller ini diawali `/books` |
| `ParseIntPipe` | Pipe bawaan NestJS: otomatis mengubah string `"1"` jadi angka `1` |
| `@Body()` | Mengambil data dari body request (JSON yang dikirim client) |
| `@Param('id')` | Mengambil parameter dari URL (misal `/books/3` -> id = 3) |

---

## 🧪 Langkah 6: Uji Coba API

Jalankan server:
```bash
npm run start:dev
```

Gunakan **Postman**, **Thunder Client** (Extension VS Code), atau **cURL** untuk menguji:

### 1. GET Semua Buku
```
GET http://localhost:3000/books
```
Response: Daftar semua buku dalam array JSON.

### 2. GET Satu Buku
```
GET http://localhost:3000/books/1
```
Response: Data buku dengan ID 1.

### 3. POST Tambah Buku Baru
```
POST http://localhost:3000/books
Content-Type: application/json

{
  "judul": "Belajar Prisma ORM",
  "penulis": "Citra",
  "tahun": 2025,
  "harga": 95000
}
```

### 4. PATCH Edit Buku
```
PATCH http://localhost:3000/books/1
Content-Type: application/json

{
  "harga": 90000
}
```

### 5. DELETE Hapus Buku
```
DELETE http://localhost:3000/books/2
```

### 6. Coba Akses Buku yang Tidak Ada (Error Handling)
```
GET http://localhost:3000/books/999
```
Response: `{ "statusCode": 404, "message": "Buku dengan ID 999 tidak ditemukan" }`

---

## ✅ Checklist Pemahaman
Setelah selesai bab ini, pastikan Anda bisa menjawab:
- [ ] Apa perbedaan Controller dan Service?
- [ ] Apa fungsi decorator `@Injectable()`?
- [ ] Apa itu DTO dan mengapa kita memisahkannya dari Entity?
- [ ] Apa fungsi `ParseIntPipe`?
- [ ] Bagaimana cara NestJS menangani error 404 secara otomatis?

> **Lanjut ke Bab 02** untuk belajar membuat fitur Kategori dan menghubungkannya ke Buku!
