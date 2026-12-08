# Pempek Dika — Sistem Informasi Promosi & Pemesanan

Versi **Vercel + Neon PostgreSQL** (Node.js ESM + Express + `@neondatabase/serverless`).

## Arsitektur Produksi (Vercel + Neon)
Aplikasi ini telah dimigrasikan agar berjalan optimal di lingkungan serverless Vercel dan database PostgreSQL Neon:
- **Runtime**: Node.js (Express) via `api/index.js` + `vercel.json`.
- **Database**: Neon PostgreSQL (`@neondatabase/serverless`), skema lengkap di `database/neon_schema.sql`.
- **Sesi & Keamanan**: Cookie terenkripsi **AES-256-GCM** (`HttpOnly`, `SameSite=Lax`, `Secure` di HTTPS) + proteksi **CSRF** (`timingSafeEqual`). Tidak bergantung pada filesystem sesi lokal.
- **Unggahan Gambar (Serverless-ready)**: Bukti pembayaran, foto produk baru, dan QRIS baru divalidasi dengan *magic bytes* (JPG/PNG/WEBP, maks. 2 MB) dan disimpan persisten di tabel `media_files` pada Neon PostgreSQL.
- **Zona Waktu**: Seluruh tanggal/jam bisnis, laporan penjualan, dan promo dikunci ke `Asia/Jakarta` (WIB).

## Akun Awal
| Peran | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Owner | `owner` | `owner123` |
| Pembeli | `pelanggan` | `pelanggan123` |

> **Penting:** Segera ubah seluruh password awal setelah deploy!

## Cara Deploy ke Vercel + Neon

### 1. Siapkan Database Neon
1. Buka [Neon Console](https://console.neon.tech) dan buat project/database baru.
2. Salin **Connection String** (disarankan memilih **Pooled connection**, contoh: `postgresql://user:pass@ep-xxxx-pooler.ap-southeast-1.aws.neon.tech/neondb?sslmode=require`).
3. *(Opsional)* Anda bisa langsung menjalankan `database/neon_schema.sql` di **Neon SQL Editor**, atau biarkan script migrasi / auto-bootstrap membuatnya otomatis saat request pertama.

### 2. Deploy ke Vercel
**Opsi A — Via Vercel CLI:**
```bash
cd pempek-dika
npm install
vercel
```
Lalu atur Environment Variables di Vercel Dashboard (**Settings → Environment Variables**) atau lewat CLI:
- `DATABASE_URL` = connection string Neon PostgreSQL Anda
- `SESSION_SECRET` = string acak minimal 32 karakter (generate dengan: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`)

Kemudian deploy ke produksi:
```bash
vercel --prod
```

**Opsi B — Via GitHub + Vercel Dashboard (atau Neon Marketplace Integration):**
1. Push folder `pempek-dika` ke repository GitHub.
2. Import project di Vercel Dashboard (jika repo berada satu tingkat di atas, atur **Root Directory** ke `pempek-dika`).
3. Tambahkan Environment Variables `DATABASE_URL` dan `SESSION_SECRET` (atau hubungkan integrasi **Neon** dari Vercel Marketplace agar `DATABASE_URL` otomatis terisi).
4. Klik **Deploy**.

## Menjalankan Secara Lokal
```bash
cd pempek-dika
cp .env.example .env
# Isi DATABASE_URL dan SESSION_SECRET di .env

npm install
npm run db:migrate   # Inisialisasi tabel & data awal di Neon
npm run dev          # Jalankan server lokal di http://localhost:3000
```

## Menjalankan Pengujian Otomatis
```bash
npm test
```
