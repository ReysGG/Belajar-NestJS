# Bab 05: Autentikasi (Login) dengan JWT

## 🎯 Tujuan
Membuat sistem **Register** dan **Login** menggunakan **JWT (JSON Web Token)**, lalu melindungi rute-rute tertentu agar hanya bisa diakses oleh user yang sudah login.

## 📝 Konsep yang Dipelajari
- **JWT (JSON Web Token)**: Token yang diberikan setelah login berhasil
- **Guards**: "Satpam" di NestJS yang memeriksa apakah request punya token valid
- **Hashing Password**: Menyimpan password dalam bentuk terenkripsi (tidak bisa dibaca)
- **Passport**: Library autentikasi populer untuk Node.js

---

## 🔧 Langkah 1: Install Library yang Dibutuhkan
```bash
npm install @nestjs/passport passport @nestjs/jwt passport-jwt bcrypt
npm install -D @types/passport-jwt @types/bcrypt
```

---

## 🔧 Langkah 2: Tambah Model User di Prisma Schema

Buka `prisma/schema.prisma` dan tambahkan model User:

```prisma
// Tambahkan di prisma/schema.prisma
model User {
  id        Int      @id @default(autoincrement())
  nama      String
  email     String   @unique  // Email harus unik, tidak boleh duplikat
  password  String            // Akan disimpan dalam bentuk hash
  role      String   @default("user") // "user" atau "admin"
  createdAt DateTime @default(now())
}
```

Lalu jalankan migration:
```bash
npx prisma migrate dev --name add-user
```

---

## 🔧 Langkah 3: Generate Auth Module
```bash
npx @nestjs/cli g resource auth --no-spec
```
Pilih REST API, pilih Yes untuk CRUD.

---

## 🔧 Langkah 4: Buat DTO untuk Register dan Login

```typescript
// src/auth/dto/register.dto.ts
import { IsEmail, IsNotEmpty, IsString, MinLength } from 'class-validator';

export class RegisterDto {
  @IsString()
  @IsNotEmpty()
  nama: string;

  @IsEmail({}, { message: 'Format email tidak valid' })
  email: string;

  @IsString()
  @MinLength(6, { message: 'Password minimal 6 karakter' })
  password: string;
}
```

```typescript
// src/auth/dto/login.dto.ts
import { IsEmail, IsNotEmpty, IsString } from 'class-validator';

export class LoginDto {
  @IsEmail()
  email: string;

  @IsString()
  @IsNotEmpty()
  password: string;
}
```

---

## 🔧 Langkah 5: Buat Auth Service

```typescript
// src/auth/auth.service.ts
import { Injectable, UnauthorizedException, ConflictException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { PrismaService } from '../prisma/prisma.service';
import { RegisterDto } from './dto/register.dto';
import { LoginDto } from './dto/login.dto';
import * as bcrypt from 'bcrypt';

@Injectable()
export class AuthService {
  constructor(
    private prisma: PrismaService,
    private jwtService: JwtService,
  ) {}

  // REGISTER - Mendaftarkan user baru
  async register(dto: RegisterDto) {
    // 1. Cek apakah email sudah terdaftar
    const existingUser = await this.prisma.user.findUnique({
      where: { email: dto.email },
    });
    if (existingUser) {
      throw new ConflictException('Email sudah terdaftar');
    }

    // 2. Hash password (agar tidak disimpan sebagai teks biasa)
    const hashedPassword = await bcrypt.hash(dto.password, 10);

    // 3. Simpan user baru ke database
    const user = await this.prisma.user.create({
      data: {
        nama: dto.nama,
        email: dto.email,
        password: hashedPassword,
      },
    });

    // 4. Kembalikan data user (TANPA password)
    return {
      pesan: 'Registrasi berhasil!',
      user: { id: user.id, nama: user.nama, email: user.email },
    };
  }

  // LOGIN - Mengecek kredensial dan memberikan token
  async login(dto: LoginDto) {
    // 1. Cari user berdasarkan email
    const user = await this.prisma.user.findUnique({
      where: { email: dto.email },
    });
    if (!user) {
      throw new UnauthorizedException('Email atau password salah');
    }

    // 2. Bandingkan password yang dikirim dengan hash di database
    const passwordValid = await bcrypt.compare(dto.password, user.password);
    if (!passwordValid) {
      throw new UnauthorizedException('Email atau password salah');
    }

    // 3. Buat JWT Token
    const payload = { sub: user.id, email: user.email, role: user.role };
    const token = this.jwtService.sign(payload);

    return {
      pesan: 'Login berhasil!',
      access_token: token, // <-- Token ini yang harus dikirim di setiap request
    };
  }

  // Mengambil profil user dari token
  async getProfile(userId: number) {
    const user = await this.prisma.user.findUnique({
      where: { id: userId },
    });
    if (!user) throw new UnauthorizedException();
    const { password, ...result } = user; // Hapus password dari response
    return result;
  }
}
```

### Alur Kerja Login:
```
Client mengirim email + password
        ↓
Server cari user di database
        ↓
Bandingkan password (bcrypt.compare)
        ↓
Jika cocok → Buat JWT Token → Kirim ke client
        ↓
Client simpan token → Kirim di setiap request berikutnya
```

---

## 🔧 Langkah 6: Buat JWT Strategy (Strategi Validasi Token)

```typescript
// src/auth/jwt.strategy.ts (Buat file baru)
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private prisma: PrismaService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(), // Ambil token dari header "Authorization: Bearer xxx"
      ignoreExpiration: false,
      secretOrKey: 'rahasia-jwt-kamu',  // Ganti dengan secret yang aman!
    });
  }

  // Method ini dipanggil otomatis setelah token berhasil di-decode
  async validate(payload: { sub: number; email: string; role: string }) {
    const user = await this.prisma.user.findUnique({
      where: { id: payload.sub },
    });
    if (!user) throw new UnauthorizedException();
    return { userId: payload.sub, email: payload.email, role: payload.role };
  }
}
```

---

## 🔧 Langkah 7: Setup Auth Module

```typescript
// src/auth/auth.module.ts
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { PassportModule } from '@nestjs/passport';
import { AuthService } from './auth.service';
import { AuthController } from './auth.controller';
import { JwtStrategy } from './jwt.strategy';

@Module({
  imports: [
    PassportModule,
    JwtModule.register({
      secret: 'rahasia-jwt-kamu', // Gunakan secret yang sama dengan strategy
      signOptions: { expiresIn: '1d' }, // Token berlaku 1 hari
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, JwtStrategy],
})
export class AuthModule {}
```

---

## 🔧 Langkah 8: Buat Auth Controller

```typescript
// src/auth/auth.controller.ts
import { Controller, Post, Body, Get, UseGuards, Request } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';
import { AuthService } from './auth.service';
import { RegisterDto } from './dto/register.dto';
import { LoginDto } from './dto/login.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  // POST /auth/register
  @Post('register')
  register(@Body() dto: RegisterDto) {
    return this.authService.register(dto);
  }

  // POST /auth/login
  @Post('login')
  login(@Body() dto: LoginDto) {
    return this.authService.login(dto);
  }

  // GET /auth/profile (DILINDUNGI - Harus punya token JWT!)
  @UseGuards(AuthGuard('jwt'))  // <-- GUARD: Cek token dulu sebelum masuk!
  @Get('profile')
  getProfile(@Request() req: any) {
    return this.authService.getProfile(req.user.userId);
  }
}
```

---

## 🔧 Langkah 9: Lindungi Route Buku (Hanya User Login yang Bisa Tambah/Edit/Hapus)

Buka `src/books/books.controller.ts` dan tambahkan guard:

```typescript
import { Controller, Get, Post, Body, Patch, Param, Delete, ParseIntPipe, UseGuards } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';
// ... import lainnya

@Controller('books')
export class BooksController {
  constructor(private readonly booksService: BooksService) {}

  // GET tetap PUBLIK (siapa saja bisa lihat daftar buku)
  @Get()
  findAll() {
    return this.booksService.findAll();
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.booksService.findOne(id);
  }

  // POST, PATCH, DELETE DILINDUNGI 🔒
  @UseGuards(AuthGuard('jwt'))
  @Post()
  create(@Body() dto: CreateBookDto) {
    return this.booksService.create(dto);
  }

  @UseGuards(AuthGuard('jwt'))
  @Patch(':id')
  update(@Param('id', ParseIntPipe) id: number, @Body() dto: UpdateBookDto) {
    return this.booksService.update(id, dto);
  }

  @UseGuards(AuthGuard('jwt'))
  @Delete(':id')
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.booksService.remove(id);
  }
}
```

---

## 🧪 Uji Coba Autentikasi

### 1. Register User Baru
```
POST http://localhost:3000/auth/register
Content-Type: application/json

{
  "nama": "David Boy",
  "email": "david@email.com",
  "password": "password123"
}
```

### 2. Login
```
POST http://localhost:3000/auth/login
Content-Type: application/json

{
  "email": "david@email.com",
  "password": "password123"
}
```
Response:
```json
{
  "pesan": "Login berhasil!",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6..."
}
```
**Salin token ini!**

### 3. Akses Profil (Dengan Token)
```
GET http://localhost:3000/auth/profile
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6...
```

### 4. Coba Tambah Buku TANPA Token
```
POST http://localhost:3000/books
Content-Type: application/json

{ "judul": "Test", "penulis": "Test", ... }
```
Response: `401 Unauthorized` ❌

### 5. Tambah Buku DENGAN Token
```
POST http://localhost:3000/books
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6...
Content-Type: application/json

{
  "judul": "Belajar JWT",
  "penulis": "David",
  "tahun": 2025,
  "harga": 80000,
  "categoryId": 1
}
```
Response: `201 Created` ✅

---

## ✅ Checklist Pemahaman
- [ ] Apa itu JWT dan bagaimana alur kerjanya?
- [ ] Mengapa password harus di-hash sebelum disimpan?
- [ ] Apa fungsi `@UseGuards(AuthGuard('jwt'))`?
- [ ] Apa perbedaan `401 Unauthorized` dan `403 Forbidden`?
- [ ] Di mana client menyimpan token JWT (di browser/mobile)?

---

## 🎉 Selamat!
Anda telah menyelesaikan seluruh studi kasus! Anda sekarang punya REST API Toko Buku Online dengan fitur:
- ✅ CRUD Buku & Kategori
- ✅ Relasi antar Module
- ✅ Validasi Input
- ✅ Database dengan Prisma ORM
- ✅ Autentikasi JWT (Register, Login, Protected Routes)

### Tantangan Selanjutnya:
1. Tambahkan fitur **Role-Based Access** (hanya Admin yang bisa hapus buku)
2. Tambahkan fitur **Pagination** (tampilkan 10 buku per halaman)
3. Tambahkan fitur **Search** (cari buku berdasarkan judul)
4. Deploy API ke **Railway** atau **Vercel**
