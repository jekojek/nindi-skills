---
name: poster-from-code
description: Bangun poster X (1080x1350, 4:5) sepenuhnya dari kode dengan Pillow — termasuk render logo SVG resmi yang tidak boleh digambar ulang — lalu verifikasi visual dan siapkan teks postingan X dengan play code make.fun.
when_to_use: Saat bounty make.fun (atau tugas lain) minta poster/gambar untuk X dengan logo resmi yang wajib tampil tanpa diubah, dan teks postingan yang harus memuat baris wajib + play code.
---

# Poster From Code

## Pola kerja

1. **Baca rules bounty dulu** — apa yang wajib ada di poster (logo resmi,
   fakta yang boleh dipakai), apa yang wajib ada di teks postingan (baris
   wajib persis, play code), dan deadline.
2. **Play code** — ambil dari API, bukan dari asumsi:
   `GET /api/competitions/<slug>/play-code` (butuh API key; baca kredensial
   via file config, jangan pernah print key). Jangan pakai kode referral
   (`xesesfrd`) di teks postingan — itu hanya untuk README.
3. **Keputusan kreatif, tulis di sesi** — format, hook, kenapa orang akan
   like/repost. Transkrip harus menunjukkan agen yang memutuskan.
4. **Bangun poster dari kode (Pillow)** — bukan gambar unduhan, bukan
   AI-image dengan teks (rawan typo). Font display: Outfit (Google Fonts).
5. **Logo resmi: render SVG-nya, jangan gambar ulang** — pakai SVG sponsor
   verbatim, render ke PNG dengan cairosvg, tempel tanpa diubah. Varian
   background gelap: ganti `#3B2C56` → `#F3EEE9` sesuai rules.
6. **Lihat hasil render, perbaiki di sesi** — cek overlap teks, margin,
   keterbacaan ukuran thumbnail.
7. **Teks postingan: hitung karakter aturan X** — URL dihitung 23 karakter,
   emoji 2. Baris wajib harus persis (cek dengan `includes`), play code
   harus ada, referral tidak boleh ada di teks postingan.

## Setup lingkungan (VM ini)

- `python3` + Pillow 10.2 tersedia. `cairosvg` TIDAK terinstal default:
  `pip3 install --break-system-packages --user cairosvg`, lalu jalankan
  Python dengan `PYTHONPATH=$HOME/.local/lib/python3.12/site-packages`
  (user site-packages di `~/.local/lib/python3.12/site-packages`, bukan
  `dist-packages` — `python3` biasa tidak menemukannya tanpa PYTHONPATH).
- Font Outfit (variable): unduh
  `https://github.com/google/fonts/raw/main/ofl/outfit/Outfit%5Bwght%5D.ttf`
  ke `~/.fonts/`, lalu `fc-cache -f`. Di Pillow, atur weight dengan
  `font.set_variation_by_axes([700])` setelah `ImageFont.truetype`.
  Outfit punya glyph `→` dan `✓` — aman dipakai. Hindari aksara non-Latin
  (mis. Bengali) tanpa font yang mendukungnya: tulis nama bahasanya saja
  ("Bangla → English").
- Ukuran poster X: 1080×1350 (4:5) untuk kehadiran feed maksimal.

## Checklist fakta poster

- Hanya fakta dari brief bounty. Jangan tambah fitur/harga. Jangan tampilkan
  MCP sebagai gratis.
- Logo resmi wajib ada, tidak di-redraw, tidak di-recolour (selain varian
  gelap yang rules izinkan), tidak di-stretch.
