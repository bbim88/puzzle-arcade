# Puzzle Arcade

Aplikasi React + Vite, mobile-first, berisi 3 game puzzle yang dapat dimainkan:
- 2048 (keyboard, swipe, dan tombol arah)
- Memory Match
- Sliding Puzzle

Skor terbaik, riwayat, dan koin virtual disimpan di localStorage browser. Tidak ada deposit, withdraw, taruhan uang asli, atau pembayaran.

## Menjalankan
```bash
npm install
npm run dev
```
Buka alamat lokal yang ditampilkan Vite.

## Build produksi
```bash
npm run build
npm run preview
```

## Publikasi gratis
1. Buat akun GitHub dan unggah isi folder proyek ini ke repository baru.
2. Buka https://vercel.com, masuk dengan GitHub, pilih **Add New → Project**.
3. Import repository. Framework akan terdeteksi sebagai Vite; Build Command `npm run build`, Output Directory `dist`.
4. Tekan **Deploy**. Vercel memberi URL publik.

Data permainan disimpan di perangkat/browser masing-masing pengguna, bukan disinkronkan antarperangkat.
