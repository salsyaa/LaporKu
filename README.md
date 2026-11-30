# LaporKu

## 1. Nama Aplikasi dan Alamat Vercel

- Nama aplikasi: LaporKu
- Alamat Vercel: https://lapor-ku.vercel.app/

## 2. Cara Menjalankan di Laptop

1. Clone repositori dan masuk ke folder proyek:
   ```bash
   git clone [https://github.com/salsyaa/LaporKu.git](https://github.com/salsyaa/LaporKu.git)
   cd LaporKu/laporku
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Jalankan skrip pada database.sql di SQL Editor proyek Supabase milik sendiri untuk membuat tabel kategori dan laporan, constraint, trigger, RLS, dan data awal.
4. Buat file .env.local di folder utama proyek dengan nama variabel berikut (tanpa menuliskan nilai rahasianya):

Code snippet
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SECRET_KEY=
ADMIN_PASSWORD=
SESSION_SECRET=
(Sandi admin yang digunakan: laporku.)

5. Jalankan server pengembangan
   ```bash
   npm run dev
   ```
6. Buka browser dan akses http://localhost:3000.
7. Untuk memeriksa kode dan membangun versi production, jalankan:
   ```bash
   npm run lint
   npm run build
   ```

## 4. Struktur Folder

```text
laporku/
├── database.sql
├── next.config.ts
├── package.json
├── README.md
└── src/
    ├── app/
    │   ├── layout.tsx
    │   ├── page.tsx
    │   ├── lapor/
    │   │   ├── page.tsx
    │   │   ├── FormLaporan.tsx
    │   │   └── actions.ts
    │   ├── laporan/
    │   │   ├── page.tsx
    │   │   └── [kode]/
    │   │       ├── page.tsx
    │   │       ├── TombolDukung.tsx
    │   │       └── actions.ts
    │   ├── lacak/
    │   │   └── page.tsx
    │   ├── login/
    │   │   ├── page.tsx
    │   │   ├── FormLogin.tsx
    │   │   └── actions.ts
    │   └── admin/
    │       ├── page.tsx
    │       ├── kategori/
    │       │   ├── page.tsx
    │       │   ├── DaftarKategoriAdmin.tsx
    │       │   └── actions.ts
    │       └── laporan/
    │           └── [id]/
    │               ├── page.tsx
    │               ├── FormKelolaLaporan.tsx
    │               └── actions.ts
    ├── components/
    │   ├── Navbar.tsx
    │   └── TombolLogout.tsx
    └── lib/
        ├── supabase.ts
        ├── session.ts
        ├── types.ts
        └── queries.ts
```
