# Database Wilayah Indonesia Lengkap (Update 2026)

Database administratif wilayah Indonesia terlengkap yang disinkronkan langsung dari data resmi BPS dan Kemendagri per tahun 2026. 

## 📊 Statistik Data
- **Total Kelurahan/Desa**: 83346
- **Provinsi**: 38
- **Kabupaten/Kota**: 514
- **Kecamatan**: 7,265

---

## 📂 Berkas Tersedia
1. **JSON Format**: [`indonesian_regions.json`](./indonesian_regions.json) - Struktur data array objek JSON minimalis untuk integrasi frontend/API.
2. **CSV Format**: [`indonesian_regions.csv`](./indonesian_regions.csv) - Format teks comma-separated datar untuk analisis data excel atau tools visualisasi.
3. **SQL Format**: [`indonesian_regions.sql`](./indonesian_regions.sql) - Schema DDL dan kueri `INSERT` PostgreSQL / MySQL untuk pemuatan instan ke database relasional.

---

## 🛠️ Contoh Skema Database (SQL)
```sql
CREATE TABLE indonesian_regions (
  id VARCHAR(10) PRIMARY KEY,
  province VARCHAR(100) NOT NULL,
  regency VARCHAR(100) NOT NULL,
  district VARCHAR(100) NOT NULL,
  village VARCHAR(100) NOT NULL
);
```

---

## 📜 Lisensi
Lisensi MIT. Bebas digunakan untuk keperluan pribadi, komersial, maupun edukasi.
