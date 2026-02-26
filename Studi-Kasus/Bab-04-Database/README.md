# Bab 04: Koneksi Database dengan Prisma ORM

## 🎯 Tujuan
Mengganti penyimpanan data dari **Array sementara** ke **Database sungguhan** menggunakan Prisma ORM dan SQLite (database berbasis file, cocok untuk belajar).

## 📝 Konsep yang Dipelajari
- **Prisma ORM**: Library modern untuk berinteraksi dengan database di NestJS
- **Migration**: Membuat struktur tabel database dari kode
- **Prisma Client**: Cara melakukan query (CRUD) ke database
- **PrismaService**: Membungkus Prisma Client menjadi NestJS Service

---

## 🔧 Langkah 1: Install Prisma
```bash
npm install prisma --save-dev
npm install @prisma/client
```

---

## 🔧 Langkah 2: Inisialisasi Prisma
```bash
npx prisma init --datasource-provider sqlite
```

Perintah ini akan membuat:
- Folder `prisma/` berisi file `schema.prisma`
- File `.env` berisi URL koneksi database

---

## 🔧 Langkah 3: Definisikan Schema (Struktur Tabel)

Buka file `prisma/schema.prisma` dan ganti isinya:

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

// Tabel Kategori
model Category {
  id        Int      @id @default(autoincrement())
  nama      String
  deskripsi String
  books     Book[]   // Relasi: satu kategori punya banyak buku
  createdAt DateTime @default(now())
}

// Tabel Buku
model Book {
  id         Int      @id @default(autoincrement())
  judul      String
  penulis    String
  tahun      Int
  harga      Float
  category   Category @relation(fields: [categoryId], references: [id])
  categoryId Int
  createdAt  DateTime @default(now())
}
```

### Penjelasan Sintaks Prisma:
| Sintaks | Penjelasan |
|---------|------------|
| `@id` | Menjadikan kolom ini sebagai Primary Key |
| `@default(autoincrement())` | ID naik otomatis (1, 2, 3, ...) |
| `@default(now())` | Otomatis terisi waktu sekarang |
| `Book[]` | Hubungan "satu ke banyak" (satu kategori → banyak buku) |
| `@relation(fields: [...])` | Mendefinisikan Foreign Key |

---

## 🔧 Langkah 4: Jalankan Migration
```bash
npx prisma migrate dev --name init
```

Perintah ini akan:
1. Membuat file migrasi SQL di folder `prisma/migrations/`
2. Membuat database SQLite (`prisma/dev.db`)
3. Men-generate Prisma Client

---

## 🔧 Langkah 5: Buat PrismaService

Buat file baru `src/prisma/prisma.service.ts`:

```typescript
// src/prisma/prisma.service.ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect(); // Otomatis terhubung ke database saat aplikasi nyala
  }
}
```

Buat module-nya `src/prisma/prisma.module.ts`:

```typescript
// src/prisma/prisma.module.ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global() // <-- Dengan @Global, PrismaService bisa dipakai di SEMUA module tanpa import
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

### Penjelasan:
- **`@Global()`**: Membuat module ini tersedia di seluruh aplikasi tanpa perlu diimport satu per satu.
- **`OnModuleInit`**: Interface NestJS. Method `onModuleInit()` dipanggil otomatis saat module dimuat.

---

## 🔧 Langkah 6: Daftarkan PrismaModule ke AppModule

```typescript
// src/app.module.ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';
import { BooksModule } from './books/books.module';
import { CategoriesModule } from './categories/categories.module';
import { PrismaModule } from './prisma/prisma.module'; // <-- IMPORT

@Module({
  imports: [
    PrismaModule, // <-- TAMBAHKAN (karena @Global, cukup sekali di sini)
    BooksModule,
    CategoriesModule,
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

---

## 🔧 Langkah 7: Ubah BooksService Menggunakan Prisma

Ganti penyimpanan array menjadi query database:

```typescript
// src/books/books.service.ts (GANTI SELURUHNYA)
import { Injectable, NotFoundException } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import { CreateBookDto } from './dto/create-book.dto';
import { UpdateBookDto } from './dto/update-book.dto';

@Injectable()
export class BooksService {
  constructor(private prisma: PrismaService) {} // Inject PrismaService

  // CREATE
  async create(dto: CreateBookDto) {
    return this.prisma.book.create({
      data: dto,
      include: { category: true }, // Ikut-sertakan data kategori di response
    });
  }

  // READ ALL
  async findAll() {
    return this.prisma.book.findMany({
      include: { category: true },
    });
  }

  // READ ONE
  async findOne(id: number) {
    const buku = await this.prisma.book.findUnique({
      where: { id },
      include: { category: true },
    });
    if (!buku) throw new NotFoundException(`Buku dengan ID ${id} tidak ditemukan`);
    return buku;
  }

  // READ BY CATEGORY
  async findByCategory(categoryId: number) {
    return this.prisma.book.findMany({
      where: { categoryId },
      include: { category: true },
    });
  }

  // UPDATE
  async update(id: number, dto: UpdateBookDto) {
    await this.findOne(id); // Validasi buku ada
    return this.prisma.book.update({
      where: { id },
      data: dto,
      include: { category: true },
    });
  }

  // DELETE
  async remove(id: number) {
    await this.findOne(id); // Validasi buku ada
    await this.prisma.book.delete({ where: { id } });
    return { pesan: `Buku dengan ID ${id} berhasil dihapus` };
  }
}
```

### Perbandingan: Array vs Prisma
| Operasi | Array (sebelum) | Prisma (sekarang) |
|---------|------------------|-------------------|
| Tambah | `this.books.push(data)` | `this.prisma.book.create({ data })` |
| Ambil semua | `return this.books` | `this.prisma.book.findMany()` |
| Cari satu | `this.books.find(...)` | `this.prisma.book.findUnique({ where: { id } })` |
| Update | `Object.assign(...)` | `this.prisma.book.update({ where, data })` |
| Hapus | `this.books.splice(...)` | `this.prisma.book.delete({ where: { id } })` |

---

## 🔧 Langkah 8: Seed Data Awal (Opsional)

Buat file `prisma/seed.ts`:

```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();

async function main() {
  // Buat kategori
  const pemrograman = await prisma.category.create({
    data: { nama: 'Pemrograman', deskripsi: 'Buku tentang coding' },
  });

  const novel = await prisma.category.create({
    data: { nama: 'Novel', deskripsi: 'Buku cerita fiksi' },
  });

  // Buat buku
  await prisma.book.createMany({
    data: [
      { judul: 'Belajar NestJS', penulis: 'Andi', tahun: 2024, harga: 85000, categoryId: pemrograman.id },
      { judul: 'Belajar TypeScript', penulis: 'Budi', tahun: 2023, harga: 75000, categoryId: pemrograman.id },
      { judul: 'Laskar Pelangi', penulis: 'Andrea Hirata', tahun: 2005, harga: 65000, categoryId: novel.id },
    ],
  });

  console.log('✅ Seed berhasil!');
}

main()
  .catch(console.error)
  .finally(() => prisma.$disconnect());
```

Tambahkan script seed di `package.json`:
```json
"prisma": {
  "seed": "ts-node prisma/seed.ts"
}
```

Jalankan seed:
```bash
npx prisma db seed
```

---

## 🔧 Bonus: Prisma Studio (GUI Database)

Prisma menyediakan tool visual untuk melihat dan mengedit data di database:
```bash
npx prisma studio
```
Akan terbuka di browser `http://localhost:5555`. Anda bisa melihat semua tabel dan datanya secara visual!

---

## ✅ Checklist Pemahaman
- [ ] Apa perbedaan Prisma ORM dengan TypeORM?
- [ ] Apa fungsi `@Global()` pada PrismaModule?
- [ ] Apa itu Migration dan mengapa penting?
- [ ] Bagaimana cara mendefinisikan relasi "satu ke banyak" di Prisma Schema?
- [ ] Apa fungsi `include` di dalam query Prisma?

> **Lanjut ke Bab 05** untuk belajar Autentikasi (Login) menggunakan JWT!
