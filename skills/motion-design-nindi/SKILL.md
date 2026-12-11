---
name: motion-design-nindi
description: Prinsip gerak (motion design) untuk video Nindi — kapan teks masuk, berapa lama, easing apa, supaya video affiliate 15–60 detik terasa hidup, bukan robotik.
when_to_use: Setiap kali merancang gerakan di video Nindi (teks hook masuk, harga pop, transisi adegan, CTA muncul) — baca dulu sebelum menulis kode animasi di Remotion/GSAP/Lottie.
---

# Motion Design untuk Video Nindi

> Ditulis ulang dalam Bahasa Indonesia untuk Nindi, diadaptasi dari prinsip umum motion design (LottieFiles `motion-design-skill`, lisensi MIT — https://github.com/LottieFiles/motion-design-skill) dan 12 prinsip animasi Disney. **File upstream TIDAK disalin** — skill ini susunan kata nindi sendiri, disesuaikan untuk video vertikal TikTok/IG 15–60 detik, bukan untuk UI aplikasi.

## Tiga Pilar — Cek Dulu Sebelum Animasikan

| Pilar | Pertanyaan | Menentukan |
|---|---|---|
| **Niat emosi** | Penonton harus MERASA apa? (penasaran, gemas, buru-buru) | Easing, tempo, besar gerakan |
| **Narasi visual** | Cerita mikro-nya apa? | Urutan: muncul → aksi → selesai |
| **Craft gerak** | Bagaimana supaya terasa nyata? | Fisika, gerakan lanjutan, lintasan melengkung |

**Tiga lapis gerak** (animasi terasa datar kalau lapisnya hilang):
- **Primer:** aksi utama yang diikuti mata (teks hook masuk).
- **Sekunder:** pendukung (bayangan ikut bergerak, ikon bergeser 2 px).
- **Ambient:** kehidupan latar (gradien bergerak pelan, denyut halus).

## Personalitas Gerak Nindi

Pilih SATU gaya per video, pakai konsisten.

| Gaya | Durasi | Easing | Overshoot | Cocok untuk |
|---|---|---|---|---|
| **Playful** (utama Nindi) | 150–300 ms | ease-out-back | 10–20% | Hook, harga pop, stiker lucu |
| **Premium** | 350–600 ms | cubic-bezier(0.4, 0, 0.2, 1) | 0% | Showcase produk, dress, detail bahan |
| **Energetic** | 100–250 ms | ease-out-expo | 15–30% | Flash sale, hitung mundur, buru-buru |

**Identitas gerak Nindi (tetapkan sekali, pakai terus):** easing khas `ease-out-back` untuk pop, durasi standar 250 ms (cepat) / 400 ms (normal) / 600 ms (lambat), pola masuk konsisten: naik dari bawah + fade-in.

## Tabel Durasi (video vertikal 15–60 detik)

| Elemen | Durasi | Alasan |
|---|---|---|
| Teks hook masuk | 200–350 ms | Harus langsung kebaca |
| Pop harga / badge diskon | 150–250 ms | Terasa spontan |
| Transisi adegan | 400–600 ms | Pergantian konteks |
| CTA muncul | 300–400 ms | Penonton sempat fokus |
| Reveal dramatis (produk) | 600–1200 ms | Bangun penasaran |

**Aturan arah easing:**
- **Masuk** → ease-out (cepat di awal, mendarat lembut).
- **Keluar** → ease-in (pelan di awal, pergi cepat).
- **Di layar** → ease-in-out (halus dua ujung).
- **Jangan pernah linear** untuk gerakan posisi — linear hanya untuk progress bar/spinner.

## Aturan Koreografi

- **Aturan 1/3 (jarak):** satu gerakan tidak menempuh lebih dari 1/3 layar tanpa keyframe perantara.
- **Aturan 1/3 (elemen):** kalau ada 3+ elemen, maksimal 1/3 yang bergerak bersamaan.
- **Stagger (masuk berurutan):** jeda antar elemen 50–100 ms, total < 500 ms. Contoh: tiga poin keunggulan muncul satu-satu (lihat skill `gsap-animasi`).
- **Pahlawan dulu:** elemen utama (produk/teks hook) masuk pertama atau paling menonjol; elemen lain meredup ke 80%.

## Peta Emosi → Gerak

| Emosi | Gerak | Easing | Durasi |
|---|---|---|---|
| Gemas / senang | Memantul, lintasan melengkung ke atas | ease-out-back | 200–400 ms |
| Tenang / elegan | Mengalir halus, lengkung lembut | sine ease-in-out | 500–1000 ms |
| Buru-buru / FOMO | Tajam, cepat, garis lurus | ease-out | 100–200 ms |
| Terkejut | Tiba-tiba, membesar radial | ease-out-expo | 150–300 ms |

**Lintasan bicara:** bersudut = tegang; melengkung = ramah; diagonal = bertujuan; vertikal = tumbuh/berat.

## Checklist 8 Langkah (sebelum render)

1. Emosi targetnya apa?
2. Gaya gerak yang dipilih (Playful/Premium/Energetic)?
3. Properti utama: posisi, scale, rotasi, atau opacity?
4. Durasi sesuai tabel?
5. Easing: masuk = ease-out, keluar = ease-in?
6. Elemen pahlawan sudah paling menonjol?
7. Lapis sekunder + ambient sudah ada?
8. Aturan 1/3 sudah dipatuhi?

## Kalau Hasilnya Terasa Aneh

| Gejala | Penyebab | Perbaiki |
|---|---|---|
| Terasa robotik | Easing linear / tanpa lengkung | Tambah easing + lintasan melengkung |
| Terasa lambat | Durasi kepanjangan | Cek tabel durasi, pakai ease-out |
| Terasa murahan/datar | Lapis sekunder + ambient hilang | Tambah bayangan bergerak + latar hidup |
| Terlalu ramai | Terlalu banyak elemen bergerak | Terapkan aturan 1/3, kecilkan amplitudo |
| Tidak ada ciri khas | Easing generik di mana-mana | Pakai gaya Nindi konsisten |
