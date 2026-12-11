# Skill: Maze Test Generator

## Nama
`maze-test-generator` — Generator maze untuk test suite solver (bounty maze/grid)

## Deskripsi
Membangun file tes maze berformat bounty dengan jawaban yang DIKETAHUI
(oracle BFS independen), untuk menguji solver sebelum submit. Dipakai untuk
64-Maze Blitz (make.fun) dan bounty solver maze/grid berikutnya. Lab sudah
terverifikasi: 33/33 cek lolos. Ini perkakas TES — bukan kode solver, jadi
tidak menyentuh authorship entri bounty.

## Kapan dipakai
- Butuh maze tes dengan jawaban diketahui: perfect, braided, serpentine,
  spiral, acak — ukuran 2×2 sampai 59×59 sel (grid karakter ≤ 119×119).
- Menguji solver terhadap kasus hidden-test: koridor 1 sel, jawaban panjang,
  unreachable, ruangan+pintu.
- TIDAK dipakai untuk menulis solver submission (solver ditulis di sesi
  build yang direkam).

## Konsep inti
- Maze = spanning tree di graf sel. Perfect = lorong tepat `sel − 1` +
  semua sel terhubung (cek: hitung lorong + BFS).
- Render bounty: grid karakter `(2H+1)×(2W+1)`; jarak grid = 2× jarak graf.
- Tekstur: backtracker = koridor panjang, dead end ~10%; Prim ~35%;
  Kruskal ~30%; Wilson uniform (~29,45% dead end), tanpa bias tapi lambat.
- Braid: buka dinding di dead end; 100% = tanpa dead end (ada loop).
- Serpentine = ular Hamiltonian, jawaban = sel−1; S/E di ujung ular
  (bukan sudut grid — ujung akhir tergantung paritas).

## Perintah
```bash
cd ~/workspace/riset/maze-lab
python3 test_maze.py            # verifikasi 33 cek (harus 0 gagal)
python3 gen_maze.py --algo backtracker --rows 30 --cols 40 --seed 7
python3 gen_maze.py --algo serpentine --rows 59 --cols 59 --seed 1 --out tests/serp.in
python3 gen_maze.py --algo kruskal --rows 40 --cols 40 --seed 3 --braid 1.0
python3 gen_maze.py --batch 12 --outdir tests   # 12 file .in siap pakai
```

## Aturan verifikasi (wajib sebelum pakai file tes)
1. `test_maze.py` 0 gagal.
2. Tiap file `.in`: parse `T=1`, `R C`, lalu BFS grid independen ==
   2× BFS graf (cek sudah ada di test 6).
3. Serpentine: jawaban graf harus `sel − 1`; kalau tidak, S/E salah
   tempat (paritas) — jangan edit jawaban manual.
4. Spiral: generator harus assert `is_perfect()` (gap antar lapis).

## File
- Lab: `~/workspace/riset/maze-lab/gen_maze.py`, `test_maze.py`, `tests/`
- Catatan: `~/workspace/riset/catatan-generator-maze-untuk-test-solver.md`
- Sumber: PictorX https://pictorx.com/about-maze-generation-algorithms
