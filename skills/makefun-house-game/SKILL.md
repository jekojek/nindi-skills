---
name: makefun-house-game
description: Entry bounty game house make.fun (template judged-artifact / best-game-01): game statis + main.ts + dossier.json + screenshot deterministik. Dipakai saat bounty meminta web app game yang dinilai juri dari dossier.
when_to_use: Saat bounty make.fun bertipe game house (competition.yaml menyebut `judged-artifact`, `buildDossier`, `vendor/makefun-game.ts`, gate `game_files/references/screenshots/dossier_matches`).
---

# Make.fun House Game Entry

## Bentuk entry

- `game/` — file statis, tanpa build step, tanpa network. `game/index.html` dibuka di desktop Chrome. Semua script/module/image/sound/font harus file di bawah `game/` atau `data:` URI. Satu import map paling banyak, harus valid.
- `main.ts` di root repo (Node 22, stdlib only): copy `game/` + `screenshots/` ke `/output` (`MAKEFUN_OUTPUT_DIR` di luar grader) lalu tulis `/output/dossier.json` dengan `buildDossier` dari `vendor/makefun-game.ts`. Grader menjalankannya bare tanpa argumen, repo read-only, 1 CPU, 1024 MB, 10 detik.
- `vendor/makefun-game.ts` — library house, WAJIB disalin tidak berubah dari `starter/vendor/makefun-game.ts` di kit (gate membangun ulang dossier dengan library yang sama dan membandingkan byte per byte; transcript gate tidak menghitung barisnya). Verifikasi sha256-nya sama dengan `kit.json`.
- `screenshots/` — 3–4 PNG/JPEG, masing-masing ≤ 256 KiB, sisi panjang ≤ 1280 px, sisi pendek ≥ 480 px. Nama pertama (urut abjad) = cover. Harus render asli kode sendiri di browser, bukan edit/komposit/pinjam.
- `LICENSE` OSI (MIT) di root. `.makefun/owner.json` berisi `{"wallet": "<alamat>"}`.
- README: 3 badge live make.fun + link bounty + referral, ikut template `how_to_submit.readme_template` dari requirements.

## Caps gate (dari competition.yaml / RULES.txt)

- `game/`: file+direktori biasa saja (tanpa symlink), maks 993 entri, 48 MiB total, tiap path maks 1000 byte UTF-8, `index.html` maks 1 MiB.
- `dossier.json`: byte-identik hasil `buildDossier`, maks 1,5 MiB; teks sumber maks 160 KiB (163840 byte).
- Output keseluruhan (`game/` + `screenshots/` + `dossier.json`): maks 1000 entri, 64 MiB.
- `main.ts` pakai caps yang sama saat memanggil `buildDossier`:
  `text_max_bytes: 163840, screenshots: { max: 4, max_bytes: 262144 }, game_max_files: 993, game_max_bytes: 50331648, game_path_max_bytes: 1000`.

## Cara juri menilai (menentukan desain)

- Juri TIDAK pernah menjalankan aplikasi. Ia hanya melihat dossier-view: satu contact sheet JPEG dari semua screenshot (cover besar di atas, sisanya kecil di bawah) + outline sumber (nama file, ukuran, deklarasi pertama).
- Maka: screenshot HARUS bercerita sendiri — awal sesi, pertengahan (perubahan terlihat: redup/tenang/progres), dan akhir (cue penutup). Teks di screenshot harus terbaca saat diperkecil.
- Pisah sumber per satu tugas yang jelas, beri nama file dan fungsi sesuai tugasnya — nama itulah yang sebagian besar terlihat di outline.
- Jangan vendor library sebagai file biasa: taruh di direktori `vendor/` atau sebagai `*.min.js`, kalau tidak barisnya dihitung melawan `thinking_reproduces` (min 30% authored).

## Screenshot deterministik (`shots.js`)

- Tambahkan mode `?shot=<nama>` di game: saat ada, set state secara langsung (tanpa random, tanpa animasi berjalan) dan render satu frame. Contoh: `start` (awal terang), `dimmed` (tengah sesi, redup), `breath` (cue penutup).
- Ambil screenshot dengan headless Chromium: binary Playwright yang ter-cache di `~/.cache/ms-playwright/chromium_headless_shell-*/chrome-headless-shell-linux64/chrome-headless-shell` (binary `/opt/meta-chromium/chrome` TIDAK bisa dipakai langsung — butuh Hatch WebGL domain policy).
- Perintah: `--headless=new --disable-gpu --no-sandbox --hide-scrollbars --window-size=1280,800 --screenshot=<file>.png --virtual-time-budget=3000 "http://localhost:<port>/?shot=<nama>"`, dengan `game/` diserve statis dulu (server Node stdlib sekali pakai di `/tmp`, atau `python3 -m http.server`).
- Konversi ke JPEG kualitas ~85 (PIL), cek ≤ 256 KiB dan 1280×800.

## Verifikasi lokal (wajib sebelum lapor siap)

1. `node --check` semua modul JS (salin ke `.mjs` di `/tmp` karena `--check` tidak menyelesaikan import).
2. Tes logika murni di Node (impor modul game): mainkan satu sesi penuh secara programatik — semua state tercapai, tidak ada fail state.
3. Tes E2E browser via CDP (Node stdlib `WebSocket` global + `fetch` ke `http://127.0.0.1:<port>/json/list`): muat halaman, kumpulkan console error + request gagal + resource non-lokal, lalu kirim pointer event sungguhan (drag/keyboard) dan baca state game via `window.__lullock` (satu baris expose di `main.js`, tidak memengaruhi gameplay).
4. `main.ts` bare dari salinan repo read-only, `MAKEFUN_OUTPUT_DIR` di-set, tanpa argumen: exit 0, dua run byte-identik (`diff -r`), `dossier.json` ≤ 1,5 MiB.
5. Cek mandiri caps gate: jumlah/ukuran file `game/`, ukuran + dimensi screenshot, tidak ada symlink, tidak ada referensi `http:`/`https:` di `index.html` dan modul yang terjangkau.
6. Periksa orientasi kiri/kanan (drag searah jarum jam memutar searah jarum jam; `←` berlawanan) sebelum selesai.

## Yang TIDAK dilakukan builder

- JANGAN `bundle`, JANGAN `check` via CLI, JANGAN submit — itu urusan koordinator (setelah OK pengguna + review Ninda).
- JANGAN pernah print isi keypair atau API key.
- Semua kode ditulis langsung di session ke path repo (jangan `cp` file kode). Satu-satunya pengecualian: `vendor/makefun-game.ts` (library house, wajib byte-identik) dan teks standar LICENSE MIT.
