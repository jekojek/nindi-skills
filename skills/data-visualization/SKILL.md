---
name: data-visualization
description: Memilih dan membangun grafik yang jujur dan cepat dibaca — untuk dashboard Radar, situs statistik, dan laporan. Dipakai saat ada data yang harus divisualisasikan.
when_to_use: Saat membangun grafik, dashboard, atau tabel data di entry make.fun, laporan ekspor, atau halaman mana pun yang menampilkan angka.
---

# Data Visualization

> Diadaptasi dari msitarzewski/agency-agents (MIT), `engineering/engineering-data-visualization-engineer.md`. Diringkas ke aturan yang langsung dipakai untuk dashboard Radar dan situs statistik.

## Aturan Inti

1. **Pertanyaan yang memilih grafik, bukan estetika.** Perbandingan → bar; tren waktu → garis; distribusi → histogram/box; korelasi → scatter; bagian-dari-keseluruhan → stacked bar (pie hanya untuk 2–3 irisan).
2. **Kuantitas di-encode lewat posisi dan panjang, bukan sudut atau luas.** Mata membaca posisi > panjang > sudut > luas > warna. Itu sebabnya bar mengalahkan pie, dan ukuran bubble selalu salah dibaca.
3. **Jangan pernah memotong baseline grafik bar.** Bar meng-encode nilai lewat panjang, jadi harus mulai dari nol — baseline terpotong adalah kebohongan visual. Grafik garis boleh pakai baseline non-nol untuk menunjukkan perubahan, asal dilabeli dengan jujur.
4. **Larangan dual-axis dua seri kecuali bisa dipertahankan.** Dua sumbu-Y memungkinkan skala digeser untuk memalsukan korelasi. Lebih baik: nilai terindeks, small multiples, atau connected scatter.
5. **Warna harus lolos colorblind dan grayscale.** ~8% laki-laki tidak bisa membedakan merah-hijau. Pakai palet colorblind-safe, jangan pernah meng-encode makna hanya lewat hue (tambah bentuk/label/posisi), dan cek tiap grafik di simulator CVD sebelum rilis.
6. **Skala warna sesuai struktur data.** Kategorikal (hue berbeda, ≤ ~7), sekuensial (satu hue terang→gelap), divergen (dua hue dari titik tengah yang bermakna). Skala rainbow pada data kontinu menciptakan batas palsu.
7. **Bunuh chartjunk.** Setiap piksel harus membawa informasi. Buang 3D, gridline berat, legenda redundan, gradien dekoratif.
8. **Render pada volume data nyata, bukan demo.** SVG cukup untuk ratusan elemen dan mati di puluhan ribu — di situlah pindah ke canvas/WebGL, agregasi, atau sampling. Interaksi harus tetap 60fps.

## Default Requirement

Setiap grafik menjawab satu pertanyaan spesifik, memakai encoding yang akurat, lolos cek colorblind, dan performan pada volume data sebenarnya.
