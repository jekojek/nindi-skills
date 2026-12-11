Diadaptasi dari tokenomist-ai/tokenomist-cli (MIT).

---
name: tokenomist-allocation-breakdown
description: Menilai distribusi suplai token — siapa memegang apa, berapa yang terkunci vs terbuka. Dipakai saat menilai konsentrasi kepemilikan dan overhang suplai masa depan.
when_to_use: Saat memahami distribusi suplai token antar alokasi (tim, investor, community, ekosistem, dll.) dan menilai siapa yang masih memegang token terkunci.
---

# Metode: Breakdown Alokasi Token

> **Catatan adaptasi:** Skill aslinya membutuhkan TOKENOMIST_API_KEY (gratis/berbayar tidak jelas dari dokumen) dan CLI `tok`; bagian API itu TIDAK dipasang. File ini hanya metodenya: cara membaca dan menilai data unlock/emisi/alokasi/fundraising yang sudah didapat dari sumber publik.

## Data yang dibutuhkan

Untuk satu token, kumpulkan dari whitepaper, dashboard tokenomics, atau Tokenomist/TokenUnlocks:

- **Max supply** (null kalau tidak terbatas).
- **Total unlocked amount** vs **total locked amount** saat ini.
- **Total untracked amount** — token yang tidak terlacak datanya.
- **Total TBD locked amount** — token yang diketahui terkunci tapi belum ada jadwal unlock-nya.
- Per alokasi: nama alokasi, **kategori standar** (standardAllocationName), jumlah total, jumlah terbuka, jumlah terkunci, dan persentase terhadap total suplai terlacak.

## Kategori alokasi standar

Gunakan kategori standar ini agar bisa membandingkan antar proyek (nama proyek boleh berbeda, kategorinya sama):

- `community` — community, ekosistem, insentif, airdrop
- `founderTeam` — tim inti, founder, kontributor, advisor
- `privateInvestors` — investor privat (seed, VC, strategis)
- `publicInvestors` — investor publik (IDO/ICO/publik sale)
- `reserve` — cadangan treasury/foundation
- `others` — sisanya

## Metrik kunci

### 1. Rasio terkunci vs terbuka

- **Locked % = totalLockedAmount ÷ (totalLockedAmount + totalUnlockedAmount).**
- Locked % tinggi (> 50%) = sebagian besar suplai belum masuk pasar; overhang masa depan besar.
- Locked % rendah (< 20%) = sebagian besar suplai sudah beredar; risiko unlock ke depan kecil.

### 2. Konsentrasi insider (founderTeam + privateInvestors)

- Jumlahkan persentase alokasi founderTeam + privateInvestors.
- **> 40%** = konsentrasi insider tinggi; token sangat bergantung pada perilaku segelintir pemegang.
- **< 20%** = distribusi relatif tersebar; risiko dump insider lebih kecil.
- Periksa juga **berapa persen dari alokasi insider yang masih terkunci** — itu adalah overhang yang belum terealisasi.

### 3. Porsi community

- Alokasi community besar (> 40%) umumnya positif untuk desentralisasi, TAPI cek apakah community itu benar-benar tersebar atau justru dikuasai segelintir alamat (cek holder on-chain kalau bisa).
- Alokasi community kecil (< 10%) + insider besar = tokenomics yang berat ke insider.

### 4. TBD locked amount

- Token terkunci tanpa jadwal (TBD) adalah **ketidakpastian**: tidak bisa dijadwalkan, tapi bisa muncul tiba-tiba begitu proyek mengumumkan jadwalnya.
- TBD besar (> 10% suplai) = beri diskon ketidakpastian pada penilaian; catat sebagai risiko, bukan angka pasti.

### 5. Untracked amount

- Porsi untracked besar berarti data tidak lengkap — kesimpulan dari breakdown ini lemah. Sebutkan batasannya, jangan pura-pura datanya lengkap.

## Cara menilai (langkah kerja)

1. **Hitung locked % keseluruhan** dan locked % per alokasi kunci (investor, tim).
2. **Jumlahkan porsi insider** (founderTeam + privateInvestors) dan porsi community.
3. **Bandingkan antar token sejenis** memakai kategori standar — mis. tim 15% di proyek A vs tim 30% di proyek B.
4. **Silangkan dengan jadwal unlock** (skill tokenomist-unlock-analysis): alokasi terkunci besar + cliff dekat = tekanan jual dekat.
5. **Silangkan dengan fundraising** (skill tokenomist-fundraising-lookup): harga yang dibayar investor vs harga sekarang menunjukkan insentif mereka menjual saat unlock.

## Peringatan penting

- **Data alokasi adalah pemahaman saat ini** dan bisa diperbarui saat proyek merilis info baru. Untuk melihat alokasi seperti yang dipublikasikan pada tanggal lampau, pakai metode point-in-time (skill tokenomist-point-in-time) — dengan catatan aksesnya berbayar.
- **Nama alokasi proyek menipu.** "Ecosystem" di satu proyek bisa berarti insentif community, di proyek lain bisa berarti treasury yang dikontrol tim. Selalu petakan ke kategori standar dan baca definisinya di whitepaper.
- **Terkunci ≠ tidak bisa dijual selamanya.** Token terkunci tetap punya tanggal buka; yang penting adalah kapan dan berapa banyak.

## Kesimpulan yang bisa ditarik

- Insider > 40% + locked % insider tinggi + cliff dekat → **risiko dump tinggi**.
- Community dominan + locked % rendah → **overhang suplai rendah, distribusi sehat**.
- TBD/untracked besar → **data tidak lengkap; beri catatan ketidakpastian** di laporan, jangan tarik kesimpulan kuat.
- Untuk lomba forecasting token-radar-01: porsi insider, locked %, dan cliff terdekat adalah tiga angka alokasi yang paling informatif untuk dimasukkan ke model/laporan.
