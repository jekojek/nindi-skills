---
name: python-performance
description: Disiplin mengukur dan mengoptimasi Python — profile dulu, benchmark yang adil, satu perubahan sekali ukur, regression gate. Dipakai untuk solver bounty yang dinilai CPU time (64-Maze) dan script data.
when_to_use: Saat kecepatan Python menentukan skor (solver, blitz, sprint) atau script terasa lambat dan penyebabnya belum terukur.
---

# Python Performance

> Diadaptasi dari wdm0006/python-skills (MIT), `skills/python/performance/SKILL.md`, https://github.com/wdm0006/python-skills — digabung disiplin measure-first dari addyosmani/agent-skills (MIT) `skills/performance-optimization/SKILL.md`. Ditulis ulang untuk konteks solver bounty.

## Loop wajib: ukur → identifikasi → perbaiki → verifikasi → jaga

1. **Ukur dulu, jangan menebak bottleneck.** `python -m cProfile -s cumulative` untuk rincian fungsi; pyinstrument untuk profil statistik yang mudah dibaca; `tracemalloc`/memray untuk memori.
2. **Benchmark yang adil.** Input worst-case realistis (untuk maze: 64 maze 120×120), pemanasan dulu, ulangi beberapa kali, laporkan median — bukan run tercepat. Bandingkan before/after pada input, mesin, dan versi Python yang sama.
3. **Satu bottleneck terbesar sekali jalan.** Urutan kemenangan: hapus kerja yang tidak perlu → algoritma/representasi data → struktur data (set untuk membership, deque untuk antrean, join untuk string, lru_cache untuk subproblem berulang) → detail sintaks terakhir.
4. **Keep-or-revert berdasarkan angka.** Perubahan yang tidak terbukti lebih cepat di benchmark dibuang, sebagus apa pun kelihatannya. Kebenaran dijaga fuzz/oracle sebelum dan sesudah optimasi — solver cepat yang salah jawab bernilai nol.
5. **Regression gate.** Simpan angka benchmark terakhir di catatan entry; practice run terakhir (bukan rata-rata) harus tetap di atas floor sebelum submit.

## Khusus solver grid/maze

- Representasi bitboard/bytearray mengalahkan list-of-list karakter untuk BFS besar.
- Hindari alokasi per sel: antrean berisi int ter-encode, visited sebagai bytearray/bitset.
- Parsing input sering jadi separuh waktu — ukur terpisah dari pencarian.
- Early exit dan bidirectional search hanya sah kalau tetap menjamin jarak minimum.

## Versi
- Versi: 1.1.0 (2026-12-12)
- Riwayat: 1.0.0 adopsi wdm0006 + addyosmani 2026-12-12; 1.1.0 tambah tes berskor.
- Tes: `python3 tests/test_skill.py` — skor terakhir 14/14 (2026-12-12).
