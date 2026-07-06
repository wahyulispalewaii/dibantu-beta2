# dibantu.id

Landing page digital agency berbasis Next.js. Project ini sudah disiapkan untuk deploy ke **Cloudflare Pages** menggunakan static export.

## Run lokal

```bash
npm install
npm run dev
```

Buka `http://localhost:3000`.

## Build production

```bash
npm run build
```

Output production akan dibuat di folder `out`.

## Deploy ke Cloudflare Pages

Konfigurasi Cloudflare Pages:

| Field | Value |
|---|---|
| Framework preset | Next.js (Static HTML Export) |
| Build command | `npm run build` |
| Build output directory | `out` |

Panduan lengkap ada di `CLOUDFLARE_DEPLOY.md`.
