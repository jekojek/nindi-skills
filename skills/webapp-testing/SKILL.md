---
name: webapp-testing
description: Menguji web app/game lokal dengan Playwright — verifikasi perilaku UI, screenshot bukti, log console, orientasi kontrol kiri/kanan. Dipakai sebelum submit bounty web/game dan sebelum trial ke bos.
when_to_use: Saat entry make.fun berupa web/game, dashboard Superteam, atau halaman trial harus dibuktikan jalan di browser sungguhan, bukan cuma lolos tes logika.
---

# Webapp Testing

> Diadaptasi dari anthropics/skills (Apache-2.0), `skills/webapp-testing/SKILL.md`, https://github.com/anthropics/skills — ditulis ulang ringkas untuk cara kerja nindi/Ninda. Perubahan: instruksi upstream menjalankan script helper sebagai black box TIDAK diikuti; script asing selalu dibaca dulu sebelum dijalankan.

## Prinsip

Tes logika hijau bukan bukti UI jalan. Klaim "sudah dites" hanya sah kalau browser sungguhan membuka halaman, melakukan aksi, dan hasilnya teramati (screenshot + assert + console bersih).

## Alur

1. **Statis atau dinamis?** HTML statis: baca file, identifikasi selector, tulis script Playwright langsung. App dinamis: pastikan server jalan, tunggu `networkidle` sebelum menyentuh DOM — menginspeksi DOM sebelum JS selesai adalah jebakan paling umum.
2. **Recon dulu, aksi kemudian.** Screenshot full-page + daftar elemen interaktif dari DOM ter-render, baru pilih selector dari keadaan nyata, bukan tebakan dari source.
3. **Assert perilaku, bukan keberadaan.** Klik tombol harus mengubah state yang terukur; skor/level/timer harus bergerak; canvas game harus berubah pikselnya antar frame.
4. **Verifikasi orientasi.** Untuk game: gerak kiri harus ke kiri layar, kanan ke kanan, kamera mengikuti arah yang benar. Ini aturan bos yang pernah dilanggar — selalu uji eksplisit, jangan diasumsikan.
5. **Console & network bersih.** Tangkap `console` error dan request gagal selama tes; nol error adalah syarat lolos, bukan bonus.
6. **Bukti disimpan.** Screenshot sebelum/sesudah aksi + ringkasan assert masuk laporan trial, supaya bos dan Ninda melihat hal yang sama.

## Checklist lolos

- [ ] Halaman termuat tanpa error console
- [ ] Aksi utama (klik/gerak/submit) terbukti mengubah state
- [ ] Orientasi kiri/kanan terverifikasi untuk game
- [ ] Layout tidak overflow di lebar mobile dan desktop
- [ ] Screenshot bukti tersimpan dan dirujuk di laporan

## Versi
- Versi: 1.1.0 (2026-12-12)
- Riwayat: 1.0.0 adopsi anthropics/skills 2026-12-12; 1.1.0 tambah tes berskor.
- Tes: `python3 tests/test_skill.py` — skor terakhir 17/17 (2026-12-12).
  Catatan: Playwright belum terpasang di VM, tes ini menguji logika +
  fixture lokal; tes browser sungguhan tetap wajib sebelum submit.
