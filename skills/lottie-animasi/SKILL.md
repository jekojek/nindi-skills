---
name: lottie-animasi
description: Putar animasi ringan format Lottie (JSON dari After Effects) di web dan video Nindi — stiker, ikon, dan aksen gerak tanpa file video berat.
when_to_use: Saat butuh elemen animasi kecil di video/halaman Nindi (hati melayang, keranjang, panah, harga coret, centang) yang ringan, tajam di segala ukuran, dan bisa dikontrol play/pause.
---

# Lottie — Animasi Ringan dari JSON

> lottie-web (https://github.com/airbnb/lottie-web, lisensi MIT, 33 ribu star, di-update 7 Des 2026). Lottie = file JSON hasil ekspor After Effects (plugin Bodymovin) yang diputar sebagai animasi vektor — ringan dan tajam. **Teruji di VM ini 7 Des 2026: `npm install lottie-web` berhasil; `loadAnimation` jalan dengan totalFrames 30 dan isLoaded true (di jsdom + canvas asli).**

## Pasang

```bash
npm install lottie-web
```

```js
import lottie from 'lottie-web';
```

## Pakai — Contoh Minimal

```js
const anim = lottie.loadAnimation({
  container: document.getElementById('stiker'), // elemen penampung
  renderer: 'svg',        // 'svg' (paling ringan/tajam) atau 'canvas' atau 'html'
  loop: true,
  autoplay: true,
  animationData: dataJson, // objek JSON Lottie (bukan path file)
});
```

## Kontrol Playback

```js
anim.play();              // mulai
anim.pause();             // jeda
anim.stop();              // berhenti + kembali ke frame 0
anim.setSpeed(1.5);       // 1,5x lebih cepat
anim.goToAndPlay(0);      // ulang dari awal
anim.goToAndStop(15);     // diam di frame 15
anim.addEventListener('complete', () => console.log('selesai'));
```

## Dari Mana Dapat File JSON-nya

- **LottieFiles.com** — ribuan animasi gratis (hati, keranjang belanja, panah, centang, bintang). Unduh JSON-nya, simpan di proyek, lalu `loadAnimation` dengan `animationData`.
- **After Effects + plugin Bodymovin** — kalau animasi dibuat sendiri di After Effects, ekspor sebagai JSON.
- **Untuk Nindi:** stiker hati melayang (hook), ikon keranjang kuning (CTA), animasi harga coret, centang "terjual", panah menunjuk link bio.

## Pakai di Dalam Video Remotion

Paket `@remotion/lottie` menampilkan animasi Lottie sebagai komponen Remotion dan mengikuti frame video (bukan waktu dinding):

```bash
npm install @remotion/lottie
```

```tsx
import {Lottie} from '@remotion/lottie';
// <Lottie animationData={dataJson} />
```

## Hasil Uji Jujur (VM, 7 Des 2026)

- `npm install lottie-web` — **berhasil**.
- `loadAnimation` di jsdom + paket `@napi-rs/canvas` — **berhasil** (totalFrames 30, isLoaded true).
- `loadAnimation` di Node polos tanpa canvas — **gagal** (`getContext()` null). Ini wajar: lottie-web adalah library browser, bukan Node. Verifikasi visual akhir harus di browser (atau di render Remotion yang memakai Chromium).

## Aturan Praktis

- Pilih renderer `svg` untuk ikon/stiker (tajam, ringan); `canvas` kalau animasinya kompleks/berat.
- Satu animasi Lottie sebaiknya < 200 KB — kalau lebih besar, kompres di LottieFiles atau sederhanakan di After Effects.
- Jangan autoplay semua animasi sekaligus — putar yang relevan dengan adegan yang sedang tampil.
