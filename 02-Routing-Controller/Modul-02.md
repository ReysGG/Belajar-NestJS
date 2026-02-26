# Modul 02: Routing & Controllers

Controller bertanggung jawab untuk menangani **HTTP Request** yang masuk (seperti orang mengetik URL di browser) dan mengembalikan **Response** ke client.

## 1. Membuat Routing (Jalur Akses)
Kita mendefinisikan *Route Path* di dalam decorator `@Controller()`.

```typescript
import { Controller, Get } from '@nestjs/common';

// Semua rute di dalam class ini akan diawali dengan '/karyawan'
@Controller('karyawan') 
export class KaryawanController {

  // Akses: GET http://localhost:3000/karyawan
  @Get() 
  findAll(): string { // ini fungsi
    return 'Ini aksi mengembalikan semua data karyawan';
  }

  // Akses: GET http://localhost:3000/karyawan/kontrak
  @Get('kontrak') 
  findKontrak(): string {
    return 'Ini aksi mengembalikan data karyawan kontrak';
  }
}
```

## 2. Mengambil Parameter dari URL (Path Variable)
Terkadang kita butuh mengambil ID dinamis dari URL, contoh: `/karyawan/1` atau `/karyawan/100`. Kita gunakan sintaks `:id` di Route dan decorator `@Param()` di fungsi parameter.

```typescript
import { Controller, Get, Param } from '@nestjs/common';

@Controller('karyawan')
export class KaryawanController {

  // Rute dinamis: /karyawan/:id  (contoh akses: /karyawan/14)
  @Get(':id')
  findOne(@Param('id') id: string): string { // Parameter 'id' diambil dan dimasukkan ke variabel 'id'
    return `Ini aksi mengambil karyawan spesifik dengan ID: ${id}`;
  }
}
```

## 3. Menangani Body Request (POST)
Saat *Client* (misal: Aplikasi Web/Mobile) mengirim Form Data atau JSON saat *Login/Register*, data tersebut ada di **Body Request**. Kita mengambilnya menggunakan decorator `@Body()`.

```typescript
import { Controller, Post, Body } from '@nestjs/common';

@Controller('karyawan')
export class KaryawanController {

  @Post() // Request type POST
  create(@Body() bodyData: any) { 
    // bodyData akan berisi objek JSON yang dikirim client
    return {
      pesan: 'Berhasil membuat karyawan baru',
      dataYangDiterima: bodyData
    };
  }
}
```

## Latihan Praktik
1. Masuk ke folder `belajar-nestjs/src/`.
2. Hasilkan Controller baru dengan Nest CLI:
   Di terminal jalankan: `npx @nestjs/cli g controller karyawan`
3. Buka file `src/karyawan/karyawan.controller.ts` yang baru saja terbuat.
4. Tulis contoh kode-kode `GET`, `GET ':id'`, dan `POST` di atas ke dalamnya.
5. Coba akses via Postman atau Browser!
