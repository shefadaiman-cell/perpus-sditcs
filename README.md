# Perpustakaan Digital SDIT Citra Sahabat

**Pengembang:** Muhammad Fatih Amrullah, S.Pd., Lc.
**Pemilik & Pengelola Database:** `fateh.aldo@gmail.com`
**Motto:** *Membaca, Berilmu, Berakhlak, dan Menginspirasi.*

> اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ
> "Bacalah dengan nama Tuhanmu yang menciptakan." (QS. Al-'Alaq: 1)

## Struktur Paket
- `public/index.html` — Aplikasi PWA lengkap (responsif ponsel & tablet, pembaca PDF internal, dashboard admin, statistik, ekspor CSV/Excel, backup JSON).
- `public/manifest.json` & `public/sw.js` — Konfigurasi Progressive Web App (PWA) siap pasang di Android/desktop.
- `capacitor.config.json` & `package.json` — Konfigurasi Capacitor untuk konversi ke Android **APK** dan **AAB** (Google Play Store).
- `supabase/schema.sql` — Skema 8 tabel database (`users`, `admins`, `categories`, `books`, `reading_history`, `bookmarks`, `favorites`, `visitor_logs`), kebijakan **Row Level Security (RLS)**, dan bucket Storage (`book-covers`, `book-pdfs`).
- `supabase/functions/admin-auth/index.ts` — Edge Function untuk autentikasi administrator sisi server.

## 1. Setup Supabase
1. Login ke [Supabase](https://supabase.com) menggunakan akun Google `fateh.aldo@gmail.com`.
2. Buat proyek baru (mis. `perpus-sdit-citra-sahabat`).
3. Buka **SQL Editor** dan jalankan seluruh isi `supabase/schema.sql`.
4. Deploy Edge Function `supabase/functions/admin-auth/index.ts`:
   ```bash
   supabase functions deploy admin-auth
   supabase secrets set ADMIN_CODE_SALT="ganti-dengan-salt-rahasia-anda"
   ```
5. Tambahkan baris admin pada tabel `public.admins` dengan hash kode akses awal (jangan menyimpan plaintext di frontend).

## 2. Build APK & AAB Android (Capacitor)
1. Install dependensi:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
2. Di **Android Studio**, pilih **Build → Generate Signed Bundle / APK**:
   - Pilih **APK** untuk distribusi langsung ke perangkat siswa/guru.
   - Pilih **Android App Bundle (.aab)** untuk publikasi di **Google Play Store**.
