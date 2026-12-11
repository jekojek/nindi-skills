---
name: long-form-motion-graphic
description: Produksi video animasi long-form (8-10 menit) gratis lewat coding frame-by-frame di Claude Free, dengan voice over Google AI Studio dan transkrip .srt TurboScribe. Dipakai saat membuat konten animasi panjang untuk YouTube/TikTok Nindi Cari Cuan.
when_to_use: Saat membuat video animasi berdurasi panjang (di atas 3 menit) tanpa generator video AI berbayar, dari naskah sampai file MP4.
---

# Long-Form Motion Graphic

> Diadaptasi dari tutorial Nalarka, "Ternyata Claude Gratis Bisa Bikin Video Animasi Durasi Panjang!" (https://youtu.be/C1Ul4viinEM, transkrip lengkap di `~/workspace/tiktok/nindi-cari-cuan/transkrip-nalarka-long-form.md`). Hanya metode umum yang publik dan legal. **Tidak menyalin file .skill, template, atau materi berbayar dari video tersebut** — yang dicatat di sini adalah alur kerjanya saja.

## Prinsip Inti

- Animasi long-form dibuat **lewat coding frame-by-frame sampai jadi MP4** — bukan klip video AI. AI menulis kode, browser/artefak menjalankannya sebagai animasi, lalu hasilnya digabung jadi satu file MP4.
- Kuncinya ada di **skill khusus** (lihat skill `claude-skill-maker` untuk cara merancangnya): skill itu yang memerintahkan AI menulis naskah, meminta aset, lalu membangun video lewat kode.
- Durasi video **mengikuti panjang audio voice over** — bukan sebaliknya.

## Alur Produksi (6 Tahap)

### 1. Buat / pasang skill "Long Form Motion Graphic"

- Skill dirancang dengan template 4 komponen: **peran, tugas, aturan, format** (detail di skill `claude-skill-maker`).
- Peran: motion graphic designer sekaligus video editor yang memproduksi video **lewat coding** — kata "coding" wajib ada.
- Tugas: saat user memasukkan topik, AI menulis naskah voice over dulu, lalu meminta aset pendukung (audio voice over, gambar/video referensi, musik), setelah semua aset terkumpul barulah video dibuat pakai kode frame demi frame sampai digabung jadi satu file MP4.
- Aturan kunci:
  - Durasi video mengikuti panjang audio voice over; **dilarang memotong atau mempercepat suara**.
  - Gambar referensi dari user, kalau ada, **wajib dipakai**; kalau tidak ada, AI membuat visualnya sendiri lewat kode.
  - **AI dilarang mengarang fakta**; wajib melanjutkan proses kalau video belum selesai.
- Format output: naskah voice over di awal, file video MP4 di akhir.
- Kalau skill dibuat di akun yang sama, langsung pakai. Kalau beda akun: buka sidebar → Customize → Upload Skill → pilih file .skill → Upload → buka New Chat.

### 2. Minta naskah dari AI

- Panggil skill (ketik `/` lalu pilih skill-nya), kirim ide konten + durasi target, misal: video sejarah 8–9 menit tentang runtuhnya Julius Caesar.
- AI menghasilkan naskah voice over, lalu meminta media referensi: audio voice over, gambar ilustrasi atau referensi motion graphic, musik latar, dan orientasi layar.

### 3. Voice over gratis — Google AI Studio

- Buka Google AI Studio (mode Everyday Assistant), hapus kolom teks bawaan yang tidak diperlukan.
- Pilih model suara **Bodi** (nama suara dari video; kalau tidak tersedia, pilih suara lain yang tersedia).
- Salin seluruh naskah voice over dari AI, tempel, klik Run, tunggu sampai timeline berhenti bertambah.
- Unduh file audio (MP3). Contoh dari video: naskah 8–9 menit menghasilkan audio ~9 menit 42 detik.

### 4. Transkrip .srt gratis — TurboScribe

- Buka TurboScribe (bisa tanpa login: klik "Try TurboScribe for Free"), unggah file audio voice over.
- Atur Audio Language ke **Bahasa Indonesia**, pilih mode **Dolphin (Balanced)**, klik Transcribe.
- Setelah selesai: ikon titik tiga → Export → Export SRT. Unduh file .srt-nya.

### 5. Kirim aset + render

- Kumpulkan aset: (1) gambar screenshot/referensi gaya animasi, (2) file audio voice over, (3) file transkrip .srt. Referensi boleh berupa gambar ataupun video.
- Unggah ketiganya ke chat AI (ikon +), lalu kirim prompt yang menjelaskan: voice over sudah dilampirkan, gaya animasi yang diinginkan sesuai referensi, format video (misal landscape), dan permintaan lain (misal: tanpa musik latar).
- Proses render lama untuk durasi 9 menit — bersabar dan pantau.

### 6. Trik hemat kredit (akun Free)

- **Limit kredit pasti habis di tengah jalan** pada akun Free. Contoh dari video: render mulai 13.23, kredit habis 13.35, reset 5 jam, lanjut 18.00, selesai 18.43 (total hasil: 9 menit 46 detik, 439 MB).
- Tab browser boleh ditutup/ditinggal selama menunggu reset; atau sambil bikin konten lain pakai akun yang berbeda.
- **Kalau muncul tombol "try again", JANGAN diklik** — berisiko mengulang dari awal. Ketik manual: `Continue from last point`, lalu kirim. AI melanjutkan dari titik terakhir, bukan dari nol.
- **Video kedua lebih murah:** jangan buka chat baru — ketik ide berikutnya di ruang chat yang sama. Fondasi kode dan kerangka sudah terbentuk di chat itu, jadi video kedua (contoh video: 8 menitan) bisa selesai tanpa menunggu reset limit lagi. **(KLAIM dari video — belum diverifikasi nindi secara independen.)**

## Cek Sebelum Publish

- [ ] Durasi video = durasi audio voice over (tidak ada suara yang dipotong/dipercepat)
- [ ] Gambar referensi dipakai (kalau ada yang dilampirkan)
- [ ] Fakta dalam naskah benar — tidak ada yang dikarang AI (cek silang sumber tepercaya)
- [ ] File MP4 bisa diunduh dan diputar penuh
- [ ] Label AI/keterangan sesuai kebijakan platform tempat upload

## Batasan & Kejujuran

- Hasil akhir video ini **bukan rekaman video AI generatif** — ini animasi kode (motion graphic). Jangan klaim sebaliknya ke penonton.
- Angka-angka di atas (9 menit 46 detik, 439 MB, reset 5 jam, video kedua tanpa reset) adalah **hasil yang dilaporkan video** — **KLAIM**, bukan jaminan. Limit kredit akun Free bisa berubah sewaktu-waktu mengikuti kebijakan penyedia.
- Monetisasi konten long-form (misal YouTube Partner Program) mengikuti syarat platform masing-masing dan **tidak dijamin** oleh metode ini.
- Patuhi syarat layanan tiap alat yang dipakai (Claude, Google AI Studio, TurboScribe). Jangan unggah konten berhak cipta orang lain sebagai referensi.
