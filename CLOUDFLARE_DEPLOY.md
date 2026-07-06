# Panduan Deploy dibantu.id ke Cloudflare Pages

Project ini sudah disiapkan untuk **Cloudflare Pages Static HTML Export**. Output build berada di folder `out`.

## 1. Persiapan lokal

Pastikan Node.js versi 22 atau minimal versi yang kompatibel dengan Next.js 15.

```bash
npm install
npm run build
```

Jika berhasil, folder `out` akan terbentuk. Folder inilah yang di-upload oleh Cloudflare Pages.

## 2. Deploy via Cloudflare Dashboard + GitHub

1. Upload project ini ke repository GitHub.
2. Masuk ke Cloudflare Dashboard.
3. Buka **Workers & Pages**.
4. Klik **Create application**.
5. Pilih tab **Pages**.
6. Pilih **Import an existing Git repository**.
7. Pilih repository project ini.
8. Isi konfigurasi build berikut:

| Field | Value |
|---|---|
| Framework preset | Next.js (Static HTML Export) |
| Production branch | main |
| Build command | `npx next build` atau `npm run build` |
| Build output directory | `out` |
| Root directory | kosongkan jika project berada di root repository |

9. Tambahkan environment variable bila nanti dibutuhkan. Untuk versi saat ini, halaman utama tidak membutuhkan variable server.
10. Klik **Save and Deploy**.

## 3. Deploy via terminal

Login Cloudflare terlebih dahulu:

```bash
npx wrangler login
```

Lalu deploy:

```bash
npm run deploy:cloudflare
```

## 4. Custom domain dibantu.id

Setelah Pages berhasil online di domain `*.pages.dev`:

1. Buka project Pages di Cloudflare.
2. Masuk ke **Custom domains**.
3. Klik **Set up a custom domain**.
4. Masukkan `dibantu.id` atau `www.dibantu.id`.
5. Ikuti instruksi DNS dari Cloudflare.

Rekomendasi umum:

| Host | Type | Target |
|---|---|---|
| `@` | CNAME / Flattened CNAME | domain Pages dari Cloudflare |
| `www` | CNAME | domain Pages dari Cloudflare |

## 5. Catatan penting

- File `next.config.ts` memakai `output: 'export'`, sehingga hasil build menjadi static site.
- File `public/_headers` menambahkan cache untuk aset Next.js dan header keamanan dasar.
- File `public/_redirects` mengarahkan semua path ke homepage. Hapus file ini jika nanti website punya banyak route nyata seperti `/blog`, `/layanan`, atau dashboard.
- Jika nanti project memakai API route, database, auth server-side, Gemini API server-side, atau SSR, jangan pakai static export. Pindahkan ke Cloudflare Workers dengan OpenNext.
