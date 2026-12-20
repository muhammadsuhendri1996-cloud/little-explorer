# Little Explorer by PHLabs

Aplikasi belajar anak offline-first berbasis Vite + PWA + Capacitor. Versi awal berisi materi ABC, angka, warna, hewan, buah, English, matching game, kuis, latihan tracing sederhana, dan cerita mini.

## Jalankan lokal

```bash
npm install
npm run dev
```

## Build web/PWA

```bash
npm run build
```

Folder hasil build ada di `dist/`.

## Build APK lewat GitHub Actions

1. Buat repository GitHub baru, misalnya `little-explorer`.
2. Upload seluruh isi folder project ini ke repository (jangan upload folder `node_modules`).
3. Pastikan branch utama bernama `main`.
4. Buka tab **Actions** dan izinkan Actions bila diminta.
5. Workflow **Build Little Explorer APK** akan berjalan otomatis saat push ke `main`. Bisa juga jalankan manual lewat **Actions → Build Little Explorer APK → Run workflow**.
6. Setelah selesai, buka hasil workflow dan unduh artifact `little-explorer-debug-apk`. Ekstrak ZIP artifact untuk mendapatkan `app-debug.apk`.

## Catatan penting

- APK yang dihasilkan adalah **debug APK** untuk instalasi dan pengujian, bukan rilis Play Store.
- Untuk rilis publik/Play Store, perlu membuat signing key dan mengatur GitHub Secrets untuk menghasilkan signed release APK/AAB.
- Nama aplikasi dan application ID ada di `capacitor.config.json`.
- Progress dan bintang disimpan lokal di perangkat/browser melalui `localStorage`; tidak ada akun, server, atau sinkronisasi antarperangkat.
- Service worker meng-cache aset inti agar aplikasi web dapat dibuka offline setelah kunjungan pertama. Fitur suara menggunakan text-to-speech perangkat jika tersedia.
- Ikon saat ini SVG. Untuk distribusi Play Store, sebaiknya siapkan ikon Android PNG/adaptive icon dan splash screen.
