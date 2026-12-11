---
name: frontend-design
description: Desain UI yang khas dan disengaja untuk dashboard, game web, dan halaman trial — anti tampilan templat AI generik. Dipakai saat membangun atau merombak antarmuka yang dinilai manusia/juri.
when_to_use: Saat membuat dashboard Superteam, entry make.fun kategori web/game, company profile web, atau landing page apa pun yang tampilannya ikut dinilai.
---

# Frontend Design

> Diadaptasi dari anthropics/skills (Apache-2.0), `skills/frontend-design/SKILL.md`, https://github.com/anthropics/skills — diringkas dan disesuaikan ke konteks bounty/dashboard kita.

## Prinsip

Tampilan harus lahir dari subjeknya, bukan dari templat. Dashboard analis token, game maze, dan profil eksportir buah tidak boleh terlihat seperti produk yang sama dengan warna diganti. Ambil palet, tipografi, dan layout dari dunia subjek itu sendiri (data on-chain, pasar buah tropis, arena game), dan berani mengambil satu risiko estetika yang terjustifikasi.

## Tanda desain AI generik — hindari kecuali brief memang meminta

1. Latar krem hangat + serif display kontras tinggi + aksen terracotta.
2. Latar near-black + satu aksen acid-green/vermilion.
3. Layout broadsheet: garis rambut, sudut siku semua, kolom koran padat.
4. Kit kartu SaaS: semua isi dipotong kartu rounded identik, shadow abu sama, gradien dekoratif.
5. Chrome templat: eyebrow ALL-CAPS di atas tiap heading, label mono untuk data kecil, panah "→" di semua tombol.

## Proses dua tahap

1. **Rencana token desain dulu, sebelum kode:** 4–6 warna bernama (hex), 1–2 typeface dengan peran jelas, konsep layout satu paragraf + wireframe ASCII, dan satu kalimat yang membuat halaman ini unik.
2. **Kritik rencana itu terhadap brief:** kalau ada bagian yang terasa seperti default generik untuk prompt serupa, revisi dan catat alasannya. Baru bangun mengikuti rencana yang sudah lolos kritik.
3. **Hero = hal paling khas dari subjek**, dalam bentuk paling tepat (angka besar, demo hidup, visual utama) — bukan otomatis "angka besar + label kecil + gradien".

## Lantai kualitas (tanpa diumumkan)

- Responsif sampai mobile, fokus keyboard terlihat, `prefers-reduced-motion` dihormati.
- Motion hemat: satu momen terorkestrasi mengalahkan efek fade di semua kartu; animasi yang menjawab aksi pengguna selalu boleh.
- Tipografi membawa karakter: skala jelas, baris <80 karakter, jangan aksen satu kata italic/berwarna di headline.
- Copy dari sudut pandang pengguna, kata kerja aktif, CTA menyebut hasil persis ("Simpan perubahan", bukan "Submit"); error menjelaskan sebab + cara memperbaiki, tanpa minta maaf berlebihan.
- Screenshot hasil sendiri dan kritik sebelum menyatakan selesai — satu elemen jadi yang diingat, sisanya tenang.
