# Bab 02: CRUD Kategori & Relasi Antar Modul

## 🎯 Tujuan
Membuat fitur **Kategori Buku** (misal: Pemrograman, Novel, Sains) dan menghubungkannya ke data Buku yang sudah kita buat di Bab 01.

## 📝 Konsep yang Dipelajari
- Membuat Module kedua dan cara mengimport antar module
- **`exports`** pada `@Module()`: cara berbagi Service antar module
- **Relasi data** sederhana (satu kategori punya banyak buku)

---

## 🔧 Langkah 1: Generate Resource Kategori
```bash
npx @nestjs/cli g resource categories --no-spec
```
Pilih **REST API** dan **Yes** untuk CRUD.

---

## 🔧 Langkah 2: Buat Entity Kategori

```typescript
// src/categories/entities/category.entity.ts
export class Category {
  id: number;
  nama: string;        // Contoh: "Pemrograman", "Novel", "Sains"
  deskripsi: string;
}
```

---

## 🔧 Langkah 3: Buat DTO Kategori

```typescript
// src/categories/dto/create-category.dto.ts
export class CreateCategoryDto {
  nama: string;
  deskripsi: string;
}
```

---

## 🔧 Langkah 4: Isi Service Kategori

```typescript
// src/categories/categories.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { CreateCategoryDto } from './dto/create-category.dto';
import { UpdateCategoryDto } from './dto/update-category.dto';
import { Category } from './entities/category.entity';

@Injectable()
export class CategoriesService {
  private categories: Category[] = [
    { id: 1, nama: 'Pemrograman', deskripsi: 'Buku tentang coding dan teknologi' },
    { id: 2, nama: 'Novel', deskripsi: 'Buku cerita fiksi' },
  ];

  private idCounter = 3;

  create(dto: CreateCategoryDto): Category {
    const kategoriBaru: Category = {
      id: this.idCounter++,
      ...dto,
    };
    this.categories.push(kategoriBaru);
    return kategoriBaru;
  }

  findAll(): Category[] {
    return this.categories;
  }

  findOne(id: number): Category {
    const kategori = this.categories.find((c) => c.id === id);
    if (!kategori) {
      throw new NotFoundException(`Kategori dengan ID ${id} tidak ditemukan`);
    }
    return kategori;
  }

  update(id: number, dto: UpdateCategoryDto): Category {
    const kategori = this.findOne(id);
    Object.assign(kategori, dto);
    return kategori;
  }

  remove(id: number): { pesan: string } {
    const index = this.categories.findIndex((c) => c.id === id);
    if (index === -1) {
      throw new NotFoundException(`Kategori dengan ID ${id} tidak ditemukan`);
    }
    this.categories.splice(index, 1);
    return { pesan: `Kategori dengan ID ${id} berhasil dihapus` };
  }
}
```

---

## 🔧 Langkah 5: Isi Controller Kategori

```typescript
// src/categories/categories.controller.ts
import { Controller, Get, Post, Body, Patch, Param, Delete, ParseIntPipe } from '@nestjs/common';
import { CategoriesService } from './categories.service';
import { CreateCategoryDto } from './dto/create-category.dto';
import { UpdateCategoryDto } from './dto/update-category.dto';

@Controller('categories')
export class CategoriesController {
  constructor(private readonly categoriesService: CategoriesService) {}

  @Post()
  create(@Body() dto: CreateCategoryDto) {
    return this.categoriesService.create(dto);
  }

  @Get()
  findAll() {
    return this.categoriesService.findAll();
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.categoriesService.findOne(id);
  }

  @Patch(':id')
  update(@Param('id', ParseIntPipe) id: number, @Body() dto: UpdateCategoryDto) {
    return this.categoriesService.update(id, dto);
  }

  @Delete(':id')
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.categoriesService.remove(id);
  }
}
```

---

## 🔗 Langkah 6: Menghubungkan Buku ke Kategori (Relasi Antar Modul)

Ini adalah bagian paling penting di bab ini. Kita ingin setiap buku punya **categoryId** agar terhubung ke kategori tertentu.

### 6a. Tambahkan `categoryId` ke Entity Buku
```typescript
// src/books/entities/book.entity.ts (UBAH)
export class Book {
  id: number;
  judul: string;
  penulis: string;
  tahun: number;
  harga: number;
  categoryId: number; // <-- TAMBAHKAN INI
}
```

### 6b. Tambahkan `categoryId` ke DTO Buku
```typescript
// src/books/dto/create-book.dto.ts (UBAH)
export class CreateBookDto {
  judul: string;
  penulis: string;
  tahun: number;
  harga: number;
  categoryId: number; // <-- TAMBAHKAN INI
}
```

### 6c. Export CategoriesService dari CategoriesModule
Agar `BooksModule` bisa menggunakan `CategoriesService`, kita harus **meng-export**-nya.

```typescript
// src/categories/categories.module.ts (UBAH)
import { Module } from '@nestjs/common';
import { CategoriesService } from './categories.service';
import { CategoriesController } from './categories.controller';

@Module({
  controllers: [CategoriesController],
  providers: [CategoriesService],
  exports: [CategoriesService], // <-- TAMBAHKAN INI agar bisa dipakai module lain
})
export class CategoriesModule {}
```

### 6d. Import CategoriesModule ke BooksModule
```typescript
// src/books/books.module.ts (UBAH)
import { Module } from '@nestjs/common';
import { BooksService } from './books.service';
import { BooksController } from './books.controller';
import { CategoriesModule } from '../categories/categories.module'; // <-- IMPORT

@Module({
  imports: [CategoriesModule], // <-- TAMBAHKAN INI
  controllers: [BooksController],
  providers: [BooksService],
})
export class BooksModule {}
```

### 6e. Gunakan CategoriesService di BooksService
Sekarang kita bisa memvalidasi apakah `categoryId` yang dikirim user benar-benar ada.

```typescript
// src/books/books.service.ts (UBAH bagian constructor dan create)
import { Injectable, NotFoundException } from '@nestjs/common';
import { CreateBookDto } from './dto/create-book.dto';
import { UpdateBookDto } from './dto/update-book.dto';
import { Book } from './entities/book.entity';
import { CategoriesService } from '../categories/categories.service'; // IMPORT

@Injectable()
export class BooksService {
  // Inject CategoriesService melalui constructor
  constructor(private readonly categoriesService: CategoriesService) {}

  private books: Book[] = [
    { id: 1, judul: 'Belajar NestJS', penulis: 'Andi', tahun: 2024, harga: 85000, categoryId: 1 },
    { id: 2, judul: 'Belajar TypeScript', penulis: 'Budi', tahun: 2023, harga: 75000, categoryId: 1 },
  ];

  private idCounter = 3;

  create(dto: CreateBookDto): Book {
    // Validasi: Pastikan kategori dengan ID tersebut ada!
    // Jika tidak ada, CategoriesService akan otomatis throw NotFoundException
    this.categoriesService.findOne(dto.categoryId);

    const bukuBaru: Book = {
      id: this.idCounter++,
      ...dto,
    };
    this.books.push(bukuBaru);
    return bukuBaru;
  }

  findAll(): Book[] {
    return this.books;
  }

  findOne(id: number): Book {
    const buku = this.books.find((b) => b.id === id);
    if (!buku) throw new NotFoundException(`Buku dengan ID ${id} tidak ditemukan`);
    return buku;
  }

  // Fitur baru: Cari buku berdasarkan kategori
  findByCategory(categoryId: number): Book[] {
    this.categoriesService.findOne(categoryId); // Validasi kategori ada
    return this.books.filter((b) => b.categoryId === categoryId);
  }

  update(id: number, dto: UpdateBookDto): Book {
    const buku = this.findOne(id);
    Object.assign(buku, dto);
    return buku;
  }

  remove(id: number): { pesan: string } {
    const index = this.books.findIndex((b) => b.id === id);
    if (index === -1) throw new NotFoundException(`Buku dengan ID ${id} tidak ditemukan`);
    this.books.splice(index, 1);
    return { pesan: `Buku dengan ID ${id} berhasil dihapus` };
  }
}
```

### 6f. Tambahkan Route Baru di Controller
```typescript
// Tambahkan di src/books/books.controller.ts
@Get('category/:categoryId')
findByCategory(@Param('categoryId', ParseIntPipe) categoryId: number) {
  return this.booksService.findByCategory(categoryId);
}
```

---

## 🧪 Uji Coba

### Tambah buku dengan kategori valid:
```
POST http://localhost:3000/books
{
  "judul": "Belajar Prisma",
  "penulis": "Citra",
  "tahun": 2025,
  "harga": 95000,
  "categoryId": 1
}
```

### Tambah buku dengan kategori TIDAK VALID (akan error 404):
```
POST http://localhost:3000/books
{
  "judul": "Buku Misteri",
  "penulis": "Dian",
  "tahun": 2025,
  "harga": 70000,
  "categoryId": 999
}
```

### Cari buku berdasarkan kategori:
```
GET http://localhost:3000/books/category/1
```

---

## ✅ Checklist Pemahaman
- [ ] Apa fungsi `exports` pada `@Module()`?
- [ ] Apa fungsi `imports` pada `@Module()`?
- [ ] Mengapa kita bisa memakai `CategoriesService` di `BooksService`?
- [ ] Apa yang terjadi jika kita lupa menambahkan `imports: [CategoriesModule]`?

> **Lanjut ke Bab 03** untuk belajar memvalidasi input agar data yang masuk selalu benar!
