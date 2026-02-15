# 🚀 Panduan Deployment: KostApp Enterprise

Panduan ini akan membantu Anda menghubungkan aplikasi KostApp ke **GitHub**, **Supabase**, dan **Vercel** agar siap produksi.

---

## 🏗️ Tahap 1: Setup Supabase (Database & Backend)

Supabase adalah backend pengganti Firebase yang menggunakan PostgreSQL. Ini gratis dan sangat scalable.

1.  Buka [Supabase.com](https://supabase.com) dan login/register.
2.  Klik **"New Project"**.
    *   **Name**: `kostapp-enterprise`
    *   **Region**: Singapore (SG) agar cepat diakses dari Indonesia.
    *   **Password**: Simpan password database Anda dengan aman.
3.  Tunggu hingga project selesai dibuat (1-2 menit).

### Konfigurasi Database (SQL)
1.  Di menu samping kiri, klik **SQL Editor**.
2.  Klik **New Query**.
3.  Buka file `SUPABASE_SCHEMA.sql` yang ada di folder project ini.
4.  Copy semua isinya, lalu Paste ke SQL Editor di Supabase.
5.  Klik **Run** (kanan bawah).
    *   *Ini akan otomatis membuat tabel Users, Kosts, Bookings, dan Security Policies.*

### Konfigurasi Auth (Login)
1.  Di menu samping kiri, klik **Authentication**.
2.  Klik **Providers** > **Email**.
3.  Pastikan **Enable Email Provider** aktif.
4.  Nonaktifkan **Confirm email** jika ingin user bisa login langsung tanpa verifikasi email (opsional).

### Dapatkan API Keys
1.  Klik icon **Settings** (roda gigi) di menu kiri bawah.
2.  Pilih **API**.
3.  Anda akan melihat `Project URL` dan `anon public` Key.
    *   **Simpan ini!** Kita akan membutuhkannya di Vercel.

---

## 🐙 Tahap 2: Push ke GitHub (Source Code)

Kita perlu menaruh kode ini di GitHub agar Vercel bisa mengaksesnya.

1.  Buka terminal di komputer Anda.
2.  Jalankan perintah berikut:

```bash
# Inisialisasi git
git init

# Tambahkan semua file
git add .

# Commit pertama
git commit -m "Initial commit KostApp Enterprise"

# Hubungkan ke repo GitHub baru (Buat repo kosong dulu di github.com)
git remote add origin https://github.com/USERNAME_ANDA/kostapp-enterprise.git

# Upload kode
git branch -M main
git push -u origin main
```

---

## ▲ Tahap 3: Deploy ke Vercel (Hosting)

Vercel adalah tempat website Anda "hidup" dan bisa diakses orang lain.

1.  Buka [Vercel.com](https://vercel.com) dan login dengan GitHub.
2.  Klik **Add New...** > **Project**.
3.  Pilih repository `kostapp-enterprise` yang baru Anda upload.
4.  Klik **Import**.

### Penting: Environment Variables
Sebelum klik Deploy, scroll ke bawah ke bagian **Environment Variables**. Masukkan data dari Supabase tadi:

| Name | Value |
| :--- | :--- |
| `VITE_SUPABASE_URL` | Masukkan Project URL dari Supabase |
| `VITE_SUPABASE_ANON_KEY` | Masukkan Key `anon` / `public` dari Supabase |

5.  Klik **Deploy**.
6.  Tunggu proses build selesai (~1 menit).

---

## 🎉 Selesai!

Website KostApp Anda sekarang sudah online, terhubung ke database asli, dan siap menerima user sungguhan.

### Catatan Penting untuk Pengembangan:
*   File `src/lib/supabase.ts` sudah disiapkan untuk mendeteksi key tersebut.
*   Jika key tidak ditemukan (misal saat development lokal tanpa `.env`), aplikasi akan tetap jalan menggunakan **Mock Data** (mode demo).
*   Untuk menjalankan dengan database asli di laptop (localhost), buat file `.env` di root project dan isi variabel yang sama seperti di Vercel.
