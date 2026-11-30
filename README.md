# GetLink

Website Next.js siap deploy ke Vercel.

## Menjalankan lokal

1. Install Node.js 20 atau lebih baru.
2. Jalankan `npm install`.
3. Salin `.env.example` menjadi `.env.local`.
4. Isi `AXAPI_KEY` dengan API key milikmu.
5. Jalankan `npm run dev` lalu buka `http://localhost:3000`.

## Deploy ke Vercel

1. Push folder project ini ke repository GitHub.
2. Import repository di Vercel.
3. Di **Project Settings → Environment Variables**, tambahkan `AXAPI_KEY` dengan API key provider.
4. Deploy / Redeploy.

## Catatan integrasi API

Backend mengirim URL input sebagai parameter query `url` ke endpoint AXAI yang sesuai. Format parameter dan bentuk respons belum didokumentasikan dalam informasi yang diberikan. Jika provider memakai nama parameter atau skema respons berbeda, sesuaikan `app/api/tool/route.ts` dan `findResult()` di `app/page.tsx`.

Jangan commit `.env.local` atau menaruh API key di kode frontend. Gunakan hanya untuk konten yang boleh diakses dan diunduh.
