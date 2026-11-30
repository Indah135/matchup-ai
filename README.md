# MatchUp AI

**Intelligent Career Concierge** — aplikasi web mobile-first yang membantu profesional teknologi menganalisis CV dengan AI, menemukan lowongan kerja yang paling cocok, memetakan skill gap, dan menyusun roadmap karier.

## Fitur Utama

- **Analisis CV dengan AI** — unggah CV (PDF), teks diekstrak via PDF.js, lalu dianalisis oleh model AI (OpenRouter) menghasilkan skor kesiapan, hard/soft skill, kekuatan, dan gap kandidat.
- **AI Job Matching** — mesin pencocokan lowongan berbobot:
  - Skill **50%** · Pendidikan **20%** · Lokasi **10%** · Minat karier **20%**
  - Dilengkapi alasan kecocokan (AI match reason) untuk tiap lowongan.
- **Dashboard Karier** — ringkasan career readiness, rekomendasi lowongan, dan insight AI.
- **Skill Gap & Learning Recommendation** — identifikasi skill yang kurang beserta rekomendasi pembelajaran.
- **Career Roadmap 4 Minggu** — roadmap belajar mingguan menuju role target.
- **Job Detail & Kompatibilitas** — analisis mengapa kamu cocok, skill yang kurang, dan potensi peningkatan peluang.
- **Saved & Applied Jobs** — simpan lowongan dan lacak status lamaran.
- **Autentikasi & Profil** — login, daftar, lengkapi profil, unggah avatar.

## Tech Stack

| Layer | Teknologi |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7 |
| Styling | Tailwind CSS 3, PostCSS, Material Symbols |
| Database & Auth | Supabase (PostgreSQL + RLS) |
| AI | OpenRouter REST API (model gratis), fallback analisis lokal |
| PDF | PDF.js (dimuat dari CDN, ekstraksi teks di browser) |
| Linter | Oxlint |
| Deploy | Vercel (SPA rewrite) |

## Struktur Proyek

```
matchup-ai/
├── public/              # Ikon & favicon
├── src/
│   ├── components/      # Sidebar, BottomNavigation, MobileContainer
│   ├── layouts/         # MainLayout
│   ├── lib/             # Klien Supabase
│   ├── pages/           # Splash, Login, SignUp, Dashboard, Jobs, dll.
│   ├── router/          # Definisi route React Router
│   ├── services/        # db.js (CRUD), matching.js (mesin match), careerCoach.js (AI)
│   └── assets/
├── scratch/             # Skrip uji AI CV (node)
├── supabase_schema.sql  # Skema DB + seed data
├── vercel.json          # Konfigurasi SPA routing
└── index.html
```

## Persyaratan

- Node.js 18+ dan npm
- Akun [Supabase](https://supabase.com) (untuk database)
- API key [OpenRouter](https://openrouter.ai) (opsional — tanpa key, fitur AI memakai data fallback lokal)

## Instalasi & Menjalankan

```bash
# 1. Clone repo
git clone <url-repo>
cd matchup-ai

# 2. Install dependensi
npm install

# 3. Salin file environment lalu isi nilainya
cp .env.example .env

# 4. Jalankan server development
npm run dev
```

Aplikasi berjalan di `http://localhost:5173`.

## Environment Variables

Buat file `.env` di root proyek:

```env
VITE_SUPABASE_URL=https://<project-id>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon-key-supabase>
VITE_OPENROUTER_API_KEY=<api-key-openrouter>
```

| Variabel | Wajib | Keterangan |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Ya* | URL project Supabase |
| `VITE_SUPABASE_ANON_KEY` | Ya* | Anon key Supabase |
| `VITE_OPENROUTER_API_KEY` | Tidak | Untuk analisis AI; jika kosong/`Demo`, fitur AI memakai fallback lokal |
| `VITE_GEMINI_API_KEY` | Tidak | Alternatif key bila `VITE_OPENROUTER_API_KEY` tidak tersedia |

\* Jika tidak diisi, aplikasi memakai nilai default bawaan dan data mock, sehingga tetap bisa berjalan untuk demo.

## Setup Database

1. Buka **Supabase Dashboard → SQL Editor**.
2. Jalankan seluruh isi `supabase_schema.sql`.
3. Skrip akan membuat tabel `profiles`, `jobs`, `saved_jobs`, `applied_jobs`, `user_cvs`, mengaktifkan RLS, serta mengisi seed data lowongan dan profil demo.

> **Catatan:** kebijakan RLS pada skema diatur longgar (publik read/write) agar demo berjalan tanpa auth. Untuk produksi, ganti dengan kebijakan yang terikat `auth.uid()`.

## Perintah Tersedia

| Perintah | Fungsi |
| --- | --- |
| `npm run dev` | Jalankan server development (Vite HMR) |
| `npm run build` | Build produksi ke folder `dist/` |
| `npm run preview` | Pratinjau hasil build produksi |
| `npm run lint` | Jalankan Oxlint |

## Deployment (Vercel)

1. Impor repo ke Vercel.
2. Framework preset: **Vite** (otomatis terdeteksi).
3. Tambahkan environment variables yang sama di **Project Settings → Environment Variables**.
4. `vercel.json` sudah berisi rewrite SPA (`/index.html`) sehingga semua route React Router berfungsi.

## Cara Kerja AI Matching

Setiap lowongan diberi skor 0–100 dari empat komponen:

```
skor = (skill × 0.50) + (pendidikan × 0.20) + (lokasi × 0.10) + (minat × 0.20)
```

Hasil dibatasi pada rentang 65–99, lalu diurutkan dari skor tertinggi. Detail skor dan alasan kecocokan tersedia di halaman detail lowongan.

## Lisensi

MIT
