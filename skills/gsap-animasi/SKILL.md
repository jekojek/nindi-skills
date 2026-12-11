---
name: gsap-animasi
description: Animasi gerakan halus dengan GSAP (GreenSock) — tween, timeline, easing, dan stagger untuk teks, kartu, dan elemen web/video Nindi.
when_to_use: Saat menganimasikan elemen di halaman web/artefak HTML (trial page, landing, kartu interaktif) atau saat butuh gerakan timeline yang presisi; untuk video Remotion utamakan API bawaan Remotion (lihat skill remotion-video-nindi).
---

# GSAP — Animasi Gerakan Halus

> GSAP (GreenSock Animation Platform, https://github.com/greensock/GSAP, 32 ribu star, di-update 7 Des 2026). **Inti GSAP gratis** (termasuk komersial); plugin Club (berbayar) tidak dipakai di sini. **Teruji di VM ini 7 Des 2026: `npm install gsap` berhasil, tween Node `gsap.to({x:0}, {x:100})` jalan (x = 100).**

## Pasang

```bash
npm install gsap
```

```js
import {gsap} from 'gsap';
```

## Tiga Konsep Inti

### 1. Tween — satu gerakan

```js
// Elemen .hook naik dari bawah + fade-in dalam 0,6 detik
gsap.from('.hook', {y: 80, opacity: 0, duration: 0.6, ease: 'power3.out'});

// Harga pop memantul
gsap.fromTo('.harga', {scale: 0.6}, {scale: 1, duration: 0.5, ease: 'back.out(2)'});
```

### 2. Timeline — urutan gerakan (pola AICO)

```js
const tl = gsap.timeline({defaults: {ease: 'power3.out'}});
tl.from('.hook', {y: 80, opacity: 0, duration: 0.6})          // Hook
  .from('.produk', {scale: 0.8, opacity: 0, duration: 0.5}, '+=0.2') // Solution
  .from('.cta', {y: 30, opacity: 0, duration: 0.4}, '+=0.3');        // CTA
```

### 3. Stagger — banyak elemen masuk berurutan

```js
// Tiga poin keunggulan muncul satu-satu, jeda 0,12 detik
gsap.from('.poin', {y: 40, opacity: 0, duration: 0.5, stagger: 0.12});
```

## Easing yang Paling Kepake untuk Nindi

| Easing | Rasa | Pakai untuk |
|---|---|---|
| `power3.out` | Halus, berhenti lembut | Teks masuk (hook, CTA) |
| `back.out(1.7)` | Pop memantul sedikit | Harga, badge diskon |
| `elastic.out(1, 0.5)` | Memantul kuat | Stiker/ikon lucu (hati, bintang) |
| `power2.in` | Mulai pelan, pergi cepat | Elemen keluar/transisi |
| `none` (linear) | Datang | Hanya untuk progress bar/spinner — jangan untuk gerakan spasial |

## Aturan Praktis

- **Durasi:** teks masuk 0,4–0,7 detik; pop harga 0,3–0,5 detik; transisi adegan 0,5–0,8 detik.
- **Jangan animasikan semua sekaligus** — maksimal sepertiga elemen bergerak bersamaan, sisanya diam (lihat skill `motion-design-nindi`).
- Untuk animasi yang dipicu scroll di halaman web, pakai plugin gratis `ScrollTrigger` (`import {ScrollTrigger} from 'gsap/ScrollTrigger'` + `gsap.registerPlugin(ScrollTrigger)`).
- GSAP jalan di Node untuk logika murni (tween angka), tapi animasi elemen DOM butuh browser — tes akhir selalu di browser.

## Cek Sebelum Pakai

- [ ] Gerakan terasa halus, tidak robotik (ada easing, bukan linear)
- [ ] Total gerakan satu adegan < 2 detik (video TikTok cepat)
- [ ] Tidak ada elemen yang bertabrakan saat animasi berjalan
