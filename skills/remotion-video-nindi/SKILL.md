---
name: remotion-video-nindi
description: Render video vertikal 1080x1920 untuk konten affiliate Nindi dari kode React (Remotion) — teks hook, showcase produk, dan CTA dianimasikan frame demi frame, lalu diekspor jadi MP4 siap upload TikTok/IG Reels.
when_to_use: Saat membuat video Nindi 15–60 detik yang butuh teks/animasi presisi (hook, harga coret, CTA) dan bisa diulang dengan ganti teks/produk; saat butuh render video dari kode, bukan dari generator video AI.
---

# Remotion — Video Nindi dari Kode

> Remotion (https://github.com/remotion-dev/remotion, 78 ribu star, di-update 7 Des 2026). **Lisensi gratis** untuk individu dan perusahaan sampai 3 karyawan (termasuk komersial) — baca `LICENSE.md` di repo untuk detail. **Teruji di VM ini 7 Des 2026: Remotion 4.0.548, render 30 frame 1080x1920 jadi MP4 berhasil.**

## Syarat

- Node.js 18+ dan npm (VM ini: Node v24.22.1).
- Browser headless untuk render — sekali saja: `npx remotion browser install chrome` (unduh Chromium ±150 MB, sudah teruji jalan di VM ini).
- React: `npm install remotion @remotion/cli react react-dom`.

## Struktur Proyek Minimal

```
video-nindi/
  package.json
  tsconfig.json
  src/
    index.ts        → registerRoot(RemotionRoot)
    Root.tsx        → daftar <Composition>
    NindiCard.tsx   → satu adegan (komponen React)
```

`src/index.ts`:

```ts
import {registerRoot} from 'remotion';
import {RemotionRoot} from './Root';
registerRoot(RemotionRoot);
```

`src/Root.tsx` — satu komposisi = satu video vertikal:

```tsx
import React from 'react';
import {Composition} from 'remotion';
import {NindiCard} from './NindiCard';

export const RemotionRoot: React.FC = () => (
  <Composition
    id="NindiCard"
    component={NindiCard}
    durationInFrames={900}   // 30 detik x 30 fps
    fps={30}
    width={1080}
    height={1920}
  />
);
```

## Animasi — Tiga API Inti

- `useCurrentFrame()` — frame saat ini (0 sampai `durationInFrames - 1`).
- `interpolate(frame, [awal, akhir], [dari, ke])` — ubah frame jadi nilai (posisi, opacity). Selalu pasang `extrapolateLeft/Right: 'clamp'` supaya nilai tidak bocor di luar rentang.
- `spring({frame, fps, from, to})` — gerakan memantul natural (untuk pop harga, muncul CTA).

Contoh pola AICO (Hook → Solution → CTA) dalam satu komponen:

```tsx
import {AbsoluteFill, interpolate, spring, useCurrentFrame, useVideoConfig} from 'remotion';

export const NindiCard: React.FC = () => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  // Hook: detik 0–1, teks naik dari bawah + fade-in
  const hookY = interpolate(frame, [0, 20], [300, 0], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'});
  const hookOpacity = interpolate(frame, [0, 10], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'});
  // Solution: detik 1–2, scale-in memantul
  const solutionScale = spring({frame: frame - 30, fps, from: 0.6, to: 1});
  // CTA: detik 2–3, fade-in
  const ctaOpacity = interpolate(frame, [60, 75], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'});
  // ...tampilkan tiga <div> dengan style di atas, di dalam <AbsoluteFill>
};
```

**Aturan keras Remotion:** jangan pakai `Math.random()`, `Date.now()`, atau `new Date()` di dalam komponen — render harus deterministik (frame yang sama = gambar yang sama). Kalau butuh acak, pakai `random()` dari `remotion` dengan seed tetap.

## Render

```bash
# Render seluruh komposisi jadi MP4
npx remotion render src/index.ts NindiCard out.mp4

# Render sebagian frame saja (untuk tes cepat)
npx remotion render src/index.ts NindiCard out.mp4 --frames=0-29

# Satu frame jadi gambar (untuk thumbnail / cek visual)
npx remotion still src/index.ts NindiCard thumb.png --frame=15
```

Hasil tes di VM ini: 30 frame 1080x1920 → `out-nindi.mp4`, H.264, durasi 1,000 detik, render lancar (±124 ms/frame capture).

## Subtitle di Dalam Video

- Buat `.srt` dari voice over pakai skill `whisperx-subtitle` (atau TurboScribe, lihat skill `long-form-motion-graphic`).
- Tampilkan caption dengan paket `@remotion/captions`: ubah SRT jadi daftar caption, lalu render tiap kata/baris dengan komponen `<Caption>` (baca `npm i @remotion/captions` + dokumentasi resminya sebelum pakai — API-nya berubah antar versi).

## Skill Resmi Upstream (14 skill, TERPASANG 7 Des 2026)

Repo https://github.com/remotion-dev/skills berisi 14 skill resmi — **sudah terpasang verbatim** lewat installer resmi (`npx remotion skills add`, dijalankan 7 Des 2026 di proyek tes `~/workspace/riset/video-tools-scratch/npm-test/`, atas go-ahead bos 17:32 WIB). Lokasi: `~/workspace/riset/video-tools-scratch/npm-test/.agents/skills/` (total 1,5 MB, 263 file). Semua 14 terverifikasi ada + terbaca:

| Skill | Isi singkat | Paling kepake buat Nindi |
|---|---|---|
| `remotion-best-practices` | Router — petunjuk skill mana yang dibaca untuk tiap tugas | Baca dulu tiap mulai kerja video baru |
| `remotion-captions` | Transkripsi, tampilkan & animasikan caption (`@remotion/captions`, import `.srt`) | Subtitle kata-per-kata di video 15–60 detik |
| `remotion-create` | Buat video/komposisi & proyek baru | Scaffolding video baru |
| `remotion-docs` | Cari jawaban di dokumentasi Remotion | Rujukan kalau API berubah |
| `remotion-elements` | Komponen video reusable dari library Elements | Elemen siap pakai (lower-third, dll.) |
| `remotion-interactivity` | Video interaktif (klik, input penonton) | Bukan prioritas TikTok (video statis) |
| `remotion-license` | Aturan lisensi & kunci lisensi | Cek sebelum render komersial |
| `remotion-maps` | Peta di dalam video | Jarang dipakai konten fashion |
| `remotion-markup` | Best practice markup React di Remotion | Patokan nulis komponen |
| `remotion-multimedia` | Gambar, video, audio, GIF di dalam komposisi | Masukkan foto Nindi & foto produk |
| `remotion-render` | Ekspor video/still/OpenTimelineIO (`npx remotion render`) | Perintah render + `--props` + `--license-key` |
| `remotion-saas` | Bangun SaaS render video | Tidak dipakai konten Nindi |
| `remotion-studio` | Pakai Remotion Studio (preview interaktif) | Preview sebelum render |
| `remotion-upgrade` | Upgrade versi Remotion | Saat naik versi |

**Cara pakai:** saat kerja di proyek Remotion, baca `SKILL.md` skill yang relevan di `.agents/skills/<nama-skill>/` sebelum menulis kode (mis. baca `remotion-captions/SKILL.md` sebelum bikin subtitle, `remotion-render/SKILL.md` sebelum render). `remotion-best-practices` adalah router — baca itu dulu kalau bingung skill mana yang dipakai.

**Update skill:** `cd ~/workspace/riset/video-tools-scratch/npm-test && ./node_modules/.bin/remotion skills update` (atau `npx remotion skills update` di proyek Remotion mana pun).

**Catatan jujur:** skill upstream ini berbahasa Inggris (tulisan asli Remotion, bukan nindi) dan generik — bukan khusus video vertikal Nindi. Skill custom di file ini tetap jadi panduan utama untuk format 1080×1920 dan pola AICO; skill upstream dipakai sebagai rujukan teknis (API, perintah, best practice). Yang sudah dicek isinya: `remotion-captions` (tipe `Caption`, import SRT, animasi kata) dan `remotion-render` (perintah render, `--props`, `--license-key`, `--is-production=false` untuk tes).

## Cek Sebelum Publish

- [ ] Resolusi 1080x1920, 30 fps, durasi sesuai naskah (15–60 detik)
- [ ] Hook terbaca dalam 1 detik pertama (teks besar, kontras)
- [ ] Tidak ada teks terpotong di tepi (beri padding minimal 60 px)
- [ ] File MP4 bisa diputar penuh; suara (kalau ada) sinkron
- [ ] Label AI/keterangan sesuai kebijakan TikTok/IG

## Batasan & Kejujuran

- Render butuh Chromium headless (unduh sekali ±150 MB); tanpa itu render gagal.
- Kecepatan render tergantung kompleksitas adegan — tes 30 frame sederhana ±124 ms/frame; video 30 detik (900 frame) dengan banyak elemen bisa beberapa menit.
- Remotion TIDAK membuat gambar/video AI — ia merender kode jadi video. Gambar Nindi tetap dibuat dulu lewat tool gambar (lihat skill `muse-spark-ai-influencer` dan `muse-spark-sara-motion-video`).
