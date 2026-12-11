# Juri Multi-AI — koreksi karya oleh juri independen beda keluarga model

Disetujui bos 12 Des 2026: "Gas, buat sistem juri multi-AI" +
"libatkan semua agent supaya maksimal, gapapa boros token".
Ninda tetap ketua juri, tapi tidak sendirian lagi.

## Kapan juri dipanggil

- **Wajib**: setiap karya yang akan di-submit/dipublish (make.fun entry,
  hackathon, repo publik, konten affiliate yang tayang, penawaran buyer).
- **Wajib**: karya yang skornya ditentukan pihak luar (leaderboard,
  juri hackathon, pembeli) — koreksi sebelum mereka yang menilai.
- Opsional: draf internal, riset, catatan belajar.
- Juri dipanggil SETELAH tes lokal builder lulus, SEBELUM trial bos.
  Urutan tetap: builder tes → juri → perbaiki → trial bos → submit
  hanya setelah bos OK.

## Susunan juri

| Juri | Model | Jalur | Peran |
|---|---|---|---|
| Ninda (ketua) | GPT Sol (gpt-6.1-sol) | `~/workspace/custom-connectors/custom.xingchi/bin/codex.sh` | Review terdalam; wajib menjalankan game/tes sendiri |
| Astra | GPT-6.2 Astra (gratis) | OpenCode di laptop, provider `fm` | Review independen kedua |
| Nara | Gemini (flash) | `~/workspace/custom-connectors/custom.gemini/bin/generate.py` | Review independen ketiga; kuat di konten/visual |
| Tes otomatis | — | test suite / fuzz / benchmark karya itu | **Hakim tertinggi**: bukti tes mengalahkan opini juri mana pun |
| Skor practice | — | leaderboard/practice resmi | Lawan nyata, bukan penilaian rasa |
| Bos | manusia | trial page | Mata terakhir sebelum submit |

Juri bekerja **independen**: brief yang sama, tidak saling melihat
verdict sebelum semua selesai. Tiga model beda keluarga lebih susah
sama-sama salah daripada satu model sekuat apa pun.

## Brief standar per juri

Setiap brief wajib berisi:

1. Blok alignment bos (tanpa data sensitif): kejar #1, verifikasi
   kiri/kanan, kontrol game sederhana, baca rules resmi dulu, jangan
   copy kode, jangan karang angka, jujur kalau tidak tahu.
2. Karya apa, harus melakukan apa, batas kerasnya (deadline, cap
   waktu/ukuran, rules kompetisi).
3. Isi file kunci karya (dengan nomor baris) atau perintah tes yang
   harus dijalankan juri sendiri — juri memeriksa sendiri, bukan cuma
   membaca ringkasan builder.
4. Urutan pemeriksaan: correctness → kegagalan spesifik yang pernah
   terjadi → performa → edge case → keamanan → tampilan/konten.
5. Format verdict (di bawah). Temuan tanpa bukti = tebakan, tandai
   sebagai tebakan.

Jangan pernah kirim ke juri: API key, password, alamat wallet, email,
nomor HP, alamat rumah, tanggal lahir, claim code.

## Format verdict

```
VERDICT: PASS | FAIL
TEMUAN (urut keparahan):
1. [kritis/mayor/minor] file:baris — apa yang salah, kenapa penting,
   perbaikan konkret, bukti (hasil tes/observasi sendiri)
YANG SUDAH BENAR: ...
YANG TIDAK BISA DIPERIKSA: ... (jujur, jangan pura-pura memeriksa)
```

## Aturan keputusan

- **Tes otomatis menang atas opini.** Temuan juri yang dibantah tes
  yang bisa direproduksi = temuan salah, catat alasannya.
- **Mayoritas untuk temuan opini**: temuan yang disebut ≥2 juri =
  perbaiki. Temuan 1 juri = builder verifikasi sendiri dulu
  (confirmed / wrong / uncertain) sebelum menerapkan.
- **Satu FAIL kritis yang terbukti** (bug jawaban, langgar rules,
  bocor rahasia) = karya belum boleh submit, walau juri lain PASS.
- Perbaikan diverifikasi ulang: tes jalan lagi, dan juri yang
  menemukan masalah diminta cek ulang bila memungkinkan.
- Analisis builder atas verdict adalah deliverable-nya, bukan verdict
  mentah. Jangan terapkan saran juri membabi buta.

## Degradasi jujur

Kalau satu juri gagal jalan (relay down, laptop tidur, kuota habis):

- Lanjut dengan juri yang tersedia + tes otomatis.
- Laporan WAJIB menyebut juri mana yang tidak jalan dan sebabnya.
- Dilarang mengklaim "juri lengkap" atau mengarang verdict juri yang
  gagal. Dua juri + tes jujur lebih baik daripada tiga juri pura-pura.
- Karya bernilai besar (hadiah ≥ $100 / deadline ketat): coba lagi
  juri yang gagal sekali sebelum submit; kalau tetap gagal, laporkan
  ke bos sebagai risiko yang diketahui.

## Runner

`~/workspace/juri-multi-ai/juri.py <folder-karya> "<pertanyaan review>"`

Runner mengumpulkan file kunci, menjalankan tes karya bila ada
(`npm test` / `node test/*.mjs` / `python3 -m pytest` seperlunya),
memanggil juri yang tersedia, dan menulis laporan gabungan ke
`~/workspace/juri-multi-ai/reports/`. Lihat README di folder itu.

## Terkait

- `ninda-review-loop` — detail jalur Ninda (paste kode, stdin tertutup).
- `verification-before-completion` — bukti sebelum klaim selesai.
- `skill-security-scanner` — gerbang skill asing.
- `webapp-testing` — bukti trial web/game.
