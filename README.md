# Database & API Wilayah Indonesia Lengkap (Update 2026)

Database administratif wilayah Indonesia terlengkap yang disinkronkan langsung dari data resmi BPS dan Kemendagri per tahun 2026. Data ini menjamin ketersediaan data wilayah secara 100% lengkap (termasuk **Desa Ledug** di Banyumas, serta wilayah-wilayah yang biasanya terpotong/missing di API publik lain).

Repositori ini juga berfungsi sebagai **API Statis (CDN) Gratis** yang siap pakai.

## 📊 Statistik Data
- **Total Kelurahan/Desa**: 83346
- **Kecamatan**: 7,265
- **Kabupaten/Kota**: 514
- **Provinsi**: 38

---

## ⚡ Cara Penggunaan (Sebagai API Publik / CDN)

Anda dapat menggunakan API gratis ini langsung tanpa perlu database sendiri dengan memanggil endpoint CDN GitHub Pages berikut (aktifkan fitur **GitHub Pages** di tab *Settings* repositori ini agar URL ini aktif):

### 1. Dapatkan Semua Provinsi
- **Endpoint URL**: `https://pangesturahmatn.github.io/api-wilayah-indonesia/api/provinces.json`
- **Response Format**:
  ```json
  [
    { "id": "11", "name": "ACEH" },
    { "id": "33", "name": "JAWA TENGAH" }
  ]
  ```

### 2. Dapatkan Kabupaten/Kota Berdasarkan ID Provinsi
- **Endpoint URL**: `https://pangesturahmatn.github.io/api-wilayah-indonesia/api/regencies/{provinceId}.json`
- **Contoh (Jawa Tengah - ID 33)**: `https://pangesturahmatn.github.io/api-wilayah-indonesia/api/regencies/33.json`
- **Response Format**:
  ```json
  [
    { "id": "3301", "name": "KABUPATEN CILACAP", "provinceId": "33" },
    { "id": "3302", "name": "KABUPATEN BANYUMAS", "provinceId": "33" }
  ]
  ```

### 3. Dapatkan Kecamatan Berdasarkan ID Kabupaten
- **Endpoint URL**: `https://pangesturahmatn.github.io/api-wilayah-indonesia/api/districts/{regencyId}.json`
- **Contoh (Kabupaten Banyumas - ID 3302)**: `https://pangesturahmatn.github.io/api-wilayah-indonesia/api/districts/3302.json`
- **Response Format**:
  ```json
  [
    { "id": "330220", "name": "KEMBARAN", "regencyId": "3302" },
    { "id": "330222", "name": "BATURRADEN", "regencyId": "3302" }
  ]
  ```

### 4. Dapatkan Desa/Kelurahan Berdasarkan ID Kecamatan
- **Endpoint URL**: `https://pangesturahmatn.github.io/api-wilayah-indonesia/api/villages/{districtId}.json`
- **Contoh (Kecamatan Kembaran - ID 330220)**: `https://pangesturahmatn.github.io/api-wilayah-indonesia/api/villages/330220.json`
- **Response Format**:
  ```json
  [
    { "id": "3302202001", "name": "LEDUG", "districtId": "330220" },
    { "id": "3302202002", "name": "PLIKEN", "districtId": "330220" }
  ]
  ```

---

## 🛠️ Contoh Kode Integrasi

### 1. Menggunakan Next.js / JavaScript Fetch
```javascript
// Ambil daftar provinsi
const res = await fetch("https://pangesturahmatn.github.io/api-wilayah-indonesia/api/provinces.json");
const provinces = await res.json();
console.log(provinces);
```

### 2. Menggunakan PHP / Laravel Http Client
```php
use Illuminate\Support\Facades\Http;

// Ambil daftar kabupaten di Jawa Tengah (ID 33)
$response = Http::get("https://pangesturahmatn.github.io/api-wilayah-indonesia/api/regencies/33.json");
$regencies = $response->json();
```

---

## 📂 Berkas Mentah (Raw Database Dump)
Bagi developer yang ingin menyimpan datanya langsung di database internal mereka sendiri:
1. **JSON Format**: [`indonesian_regions.json`](./indonesian_regions.json) - Seluruh 83346 baris data flat.
2. **CSV Format**: [`indonesian_regions.csv`](./indonesian_regions.csv) - Format datar siap impor ke MS Excel atau Google Sheets.
3. **SQL Format**: [`indonesian_regions.sql`](./indonesian_regions.sql) - Skema DDL dan Query `INSERT INTO` instan untuk PostgreSQL, MySQL, MariaDB, SQLite.

---

## 📜 Lisensi
MIT License. Bebas digunakan untuk aplikasi komersial, personal, maupun edukasi.
