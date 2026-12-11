Diadaptasi dari tokenomist-ai/tokenomist-cli (MIT).

---
name: tokenomist-token-overview
description: Membaca ringkasan pasar dan suplai sebuah token — market cap, circulating supply, token terkunci, dan data apa saja yang tersedia — sebagai langkah awal riset token. Dipakai sebelum analisis tokenomics yang lebih dalam.
when_to_use: Saat mulai meriset sebuah token, membandingkan market cap antar token, atau mengecek data apa saja (alokasi, fundraising, burn, buyback) yang tersedia untuk token itu.
---

# Metode: Ringkasan Token (Token Overview)

> **Catatan adaptasi:** Skill aslinya membutuhkan TOKENOMIST_API_KEY (gratis/berbayar tidak jelas dari dokumen) dan CLI `tok`; bagian API itu TIDAK dipasang. File ini hanya metodenya: cara membaca dan menilai data unlock/emisi/alokasi/fundraising yang sudah didapat dari sumber publik.

## Data yang dibutuhkan

Untuk satu atau beberapa token, kumpulkan dari sumber publik (CoinGecko, CoinMarketCap, Tokenomist/TokenUnlocks, whitepaper):

- **Nama dan simbol** token.
- **Market cap** saat ini (USD; bisa null kalau tidak tersedia).
- **Circulating supply** — suplai yang beredar di pasar.
- **Total locked amount** — token yang masih terkunci.
- **Unlocked amount** — token yang sudah terbuka.
- **Ketersediaan data**: apakah ada data alokasi standar, fundraising, burn, dan buyback untuk token ini (ya/tidak per jenis).

## Metrik kunci

### 1. Market cap vs fully diluted valuation (FDV)

- **FDV = harga sekarang × max/total supply.** Bandingkan dengan market cap.
- **FDV ÷ market cap** (rasio):
  - **< 2×** = sebagian besar suplai sudah beredar; dilusi masa depan kecil.
  - **2–5×** = dilusi menengah; masih banyak suplai terkunci yang akan masuk.
  - **> 5×** = dilusi masa depan sangat besar; harga bisa tertekan berat saat suplai terkunci terbuka, kecuali permintaan tumbuh secepat itu.
- Rasio FDV/market cap adalah cek cepat paling berguna dari ringkasan ini.

### 2. Circulating supply vs unlocked amount — JANGAN disamakan

- **Circulating supply** = token yang beredar dan bisa diperdagangkan.
- **Unlocked amount** = token yang sudah terbuka dari jadwal vesting — tapi bisa masih dipegang tim, dikunci di DeFi, atau belum masuk exchange.
- **Unlocked tapi tidak beredar** = overhang tersembunyi: token itu bisa masuk pasar kapan saja tanpa perlu event unlock baru.
- Selisih (unlocked − circulating) yang besar = waspada, ada suplai "siap jual" yang belum terlihat di pasar.

### 3. Locked amount vs market cap

- Nilai USD token terkunci ÷ market cap = ukuran overhang masa depan.
- **Overhang > 100% market cap** (nilai token terkunci melebihi seluruh market cap saat ini) = tekanan dilusi ekstrem; proyek harus tumbuh berkali-kali lipat hanya untuk menyerap suplainya sendiri.

### 4. Ketersediaan data (cek sebelum analisis lanjutan)

Sebelum memakai skill lanjutan, cek data apa yang tersedia untuk token itu:

| Data ada? | Kalau ya → | Kalau tidak → |
|---|---|---|
| Alokasi standar | Pakai skill tokenomist-allocation-breakdown | Jangan berasumsi distribusinya; catat sebagai data hilang |
| Fundraising | Pakai skill tokenomist-fundraising-lookup | Tidak bisa menilai tekanan jual investor |
| Burn | Pakai skill tokenomist-burn-buyback | Inflasi bersih = emisi kotor (tanpa pengurang) |
| Buyback | Pakai skill tokenomist-burn-buyback | Tidak ada mekanisme dukungan harga dari buyback |

Jangan memaksakan analisis yang datanya tidak ada — catat kekosongannya di laporan.

## Cara menilai (langkah kerja)

1. **Mulai dari sini untuk setiap token baru**: kumpulkan market cap, circulating supply, locked/unlocked, dan cek ketersediaan data.
2. **Hitung rasio FDV/market cap** — saring token dengan rasio ekstrem (> 5×) sebagai berisiko dilusi tinggi.
3. **Hitung selisih unlocked − circulating** — tandai overhang tersembunyi.
4. **Bandingkan market cap antar token sejenis** (mis. sesama L1, sesama DEX) untuk konteks valuasi relatif.
5. **Lanjut ke skill yang datanya tersedia**: unlock → tokenomist-unlock-analysis, emisi → tokenomist-emission-report, alokasi → tokenomist-allocation-breakdown, fundraising → tokenomist-fundraising-lookup, burn/buyback → tokenomist-burn-buyback.

## Peringatan penting

- **Market cap bisa null/tidak tersedia** untuk token kecil atau baru listing — jangan isi dengan tebakan; catat tidak tersedia.
- **Max supply null** (suplai tidak terbatas) = FDV tidak terdefinisi; pakai laju emisi tahunan (skill tokenomist-emission-report) sebagai gantinya.
- **Data ringkasan adalah snapshot saat ini.** Market cap dan harga berubah tiap menit; catat tanggal/jam pengambilan data di laporan.
- **Token dengan nama/simbol sama bisa berbeda.** Verifikasi identitas token (alamat kontrak / chain) sebelum membandingkan — jangan tertukar token yang namanya mirip.

## Kesimpulan yang bisa ditarik

- FDV/market cap rendah + unlocked ≈ circulating + data lengkap → **token transparan, overhang kecil, layak dianalisis lebih dalam**.
- FDV/market cap > 5× atau overhang terkunci > market cap → **risiko dilusi tinggi; beri bobot negatif di forecast**.
- Data banyak kosong (tanpa alokasi/fundraising/burn) → **riset terbatas; kesimpulan harus dibatasi dan kekurangan datanya ditulis eksplisit**.
- Untuk lomba forecasting token-radar-01: ringkasan ini adalah gerbang screening — pakai rasio FDV/market cap dan overhang untuk menyaring token sebelum analisis mendalam.
