---
name: game-design
description: Desain game untuk entry make.fun — GDD, core loop, balancing, tuning angka. Dipakai saat merancang game sebelum membangun.
when_to_use: Saat merancang game baru untuk bounty (GTA6, flight game, turkey run, dll.) — sebelum satu baris kode ditulis.
---

# Game Design

> Diadaptasi dari msitarzewski/agency-agents (MIT), `game-development/game-designer.md`. Diringkas dan disesuaikan untuk game web kecil bounty make.fun. Yang dibuang: bagian engine spesifik (Unity/Unreal/Godot) — game di sini dibangun web-native.

## Dokumen Desain (GDD)

- Setiap mekanik didokumentasikan dengan: tujuan, pengalaman pemain yang dituju, input, output, edge case, dan failure state. Mekanik tanpa dokumen = belum selesai dirancang.
- GDD adalah dokumen hidup — beri changelog tiap revisi signifikan.

## Core Loop

Tulis tiga lapis loop sebelum membangun:

- **Moment-to-moment (0–30 detik):** aksi → feedback langsung (visual/suara) → reward kecil.
- **Session loop (5–30 menit):** tujuan sesi → ketegangan (risiko/tekanan resource) → kondisi menang/kalah.
- **Long-term:** progres, unlock, alasan pemain kembali.

Tiap sistem harus menjawab: "Apa yang dirasakan pemain? Keputusan apa yang dia buat?" Jangan tambah kompleksitas yang tidak menambah pilihan bermakna.

## Balance

- Semua angka mulai sebagai hipotesis — tandai `[PLACEHOLDER]` sampai di-playtest.
- Tiap variabel ekonomi (cost, reward, durasi, cooldown) harus punya alasan — tidak ada angka ajaib.
- Buat spreadsheet tuning bersamaan dengan desain, bukan sesudahnya.
- Tentukan dulu definisi "rusak" sebelum playtest — supaya tahu saat melihatnya.

## Aturan Khusus Game Bounty Bos

- **Verifikasi orientasi kiri/kanan** (gerakan, kamera, tombol) sebelum selesai — pernah ketuker.
- **Kontrol sesederhana mungkin:** nembak cukup klik kiri mouse, jangan pakai keyboard untuk aksi inti.
- Desain harus bisa dinilai server make.fun: mekanik yang terlihat dan terukur (skor, misi selesai, progres) lebih baik daripada yang abstrak.
- Jangan meniru game orang lain — pelajari metodenya, tulis mekanik sendiri.
