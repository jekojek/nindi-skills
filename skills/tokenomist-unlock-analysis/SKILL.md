Diadaptasi dari tokenomist-ai/tokenomist-cli (MIT).

---
name: tokenomist-unlock-analysis
description: Menilai dampak event unlock token terhadap market cap — unlock mendatang, event historis, dan siapa yang menerima token. Dipakai saat riset token untuk lomba forecasting atau sebelum menilai tekanan jual.
when_to_use: Saat memeriksa unlock token yang akan datang, menilai apakah sebuah unlock cukup besar untuk menggerakkan harga, atau meninjau jadwal unlock historis sebuah token.
---

# Metode: Analisis Unlock Token

> **Catatan adaptasi:** Skill aslinya membutuhkan TOKENOMIST_API_KEY (gratis/berbayar tidak jelas dari dokumen) dan CLI `tok`; bagian API itu TIDAK dipasang. File ini hanya metodenya: cara membaca dan menilai data unlock/emisi/alokasi/fundraising yang sudah didapat dari sumber publik.

## Sumber data gratis yang terverifikasi (dicek 8 Des 2026, tanpa API key, tanpa daftar)

| Sumber | Yang bisa dipakai gratis | Yang terkunci |
|---|---|---|
| **Tokenomist** — halaman per token, mis. https://tokenomist.ai/arbitrum | Tanggal unlock berikut, jumlah token, nilai USD, penerima, released %, alokasi, FDV. Paket web Free: 3 event lampau + 1 event mendatang per token. Halaman TERBACA lewat browser/fetch (bukan curl polos). | curl langsung kena HTTP 403 (proteksi bot). API (`https://api.tokenomist.ai` v5, header `x-api-key`) butuh paket Pro $99/bln; free trial 1.000 credit / 50 token / unlock 7 hari ke depan hanya via formulir Google (butuh daftar). |
| **CoinGecko Public API** — `GET /simple/price?ids=...&vs_currencies=usd&include_market_cap=true` | Harga + market cap + volume 24j, **keyless, terverifikasi HTTP 200**. Dipakai untuk penyebut value-to-market-cap dan menghitung ulang nilai USD unlock dari harga terkini. | Tidak ada endpoint unlock gratis di API publik. |
| **CryptoRank** — halaman vesting per token, mis. https://cryptorank.io/price/nillion/vesting | Tabel alokasi (total/unlocked/locked) + next unlock (jumlah, % total supply, nilai USD, **% market cap — sudah dihitung**) + tanggal. Bagus untuk verifikasi silang hitungan sendiri. | API unlock (`api.cryptorank.io/v3/...`) butuh key + paket Pro. |
| **TokenToria** — https://tokentoria.com/en/unlocks/ | Kalender unlock gratis (155 token, dicek 8 Des 2026): tanggal, % supply, nilai USD, cliff/linear + kadensi. | Cakupan kecil; tanggal bisa beda 1 hari dari Tokenomist (selisih zona waktu) — catat, jangan diam-diam dipilih yang cocok. |
| **CryptoKeyhole** — https://cryptokeyhole.com/token-unlocks/ | Kalender harian gratis + cara verifikasi tiap jadwal (published schedule vs contract terms read on-chain). | Cakupan token kecil; tidak ada API. |
| **Vestream** | Menurut perbandingan 26 Nov 2026: free key 250 call/bulan, data vesting dari kontrak. | Butuh daftar + API key (gratis) — belum dicoba; jangan jadikan andalan sebelum key diuji. |

Catatan akses: TokenUnlocks (alamat lama `token.unlocks.app`) sudah dialihkan ke tokenomist.ai sejak Nov 2024 — produk yang sama, nama baru. Jangan pakai alamat lama di kode baru.

## Contoh perhitungan nyata (terverifikasi 8 Des 2026 ~16:52 UTC)

Harga + market cap dari CoinGecko Public API (keyless); jadwal dari halaman Tokenomist.

**Arbitrum (ARB) — RISIKO SEDANG–TINGGI**
- Unlock berikut: **16 Des 2026, 92,65 juta ARB, cliff**, ke **Team, Future Team + Advisors, dan Investors**. Nilai ~$9,60 juta (Tokenomist); hitungan sendiri 92,65 jt × $0,103416 = $9,58 juta ✓.
- Market cap: $723.679.811 → **value-to-market-cap = 1,33% (> 1% → berpotensi menggerakkan pasar)**.
- Released: 61,63% total supply. FDV $1.035.370.000. Verifikasi silang: TokenToria $9,80 juta / +1,32% supply; CryptoKeyhole 16 Des, $9,76 juta.
- Diskrepansi dicatat: Tokenomist menulis released 6,163 miliar vs circulating 6,998 miliar (selisih ~834 juta token) — definisi "released" mereka hanya menghitung unlock terlacak jadwal; tidak memengaruhi rasio karena penyebut memakai market cap CoinGecko.

**Sui (SUI) — RISIKO RENDAH untuk event ini**
- Unlock berikut: **1 Jan 2027, 12,84 juta SUI, cliff**, ke **Early Contributors, Community Reserve, Mysten Labs Treasury**. Nilai ~$7,51 juta; hitungan sendiri 12,84 jt × $0,585575 = $7,52 juta ✓.
- Market cap: $2.435.665.718 → **value-to-market-cap = 0,31% (< 0,5% → bisa diabaikan)**.
- TAPI released hanya 41,59% → 58,41% supply masih terkunci, jadwal sampai 2030 — overhang jangka panjang besar. Event kecil ≠ token overhang rendah.

## Cara memasukkan unlock ke skor radar (rancangan, bukan kutipan sumber)

Untuk tiap token pada hari penilaian D, atas semua event unlock dalam 30 hari ke depan:

```
unlock_risk(D) = Σ_event [ (nilai_USD_event / market_cap_D) × w_penerima × w_mekanisme ]
```

- `w_penerima`: founderTeam/privateInvestors = 1,0; publicInvestors = 0,6; community/ecosystem/reserve = 0,3. Bila rincian penerima tidak ada, pakai 1,0 (konservatif) dan catat.
- `w_mekanisme`: cliff = 1,0; linear = 0,3.
- `nilai_USD_event` = jumlah token × harga CoinGecko hari D (hitung ulang tiap hari; jangan hardcode nilai USD).

Penalti pada skor 0–100 (setelah normalisasi persentil): unlock_risk < 0,5% → 0; 0,5–<1% → −2; 1–<5% → −5; ≥ 5% → −10. Bonus +2 bila released % > 80% DAN tidak ada event >1% dalam 90 hari ke depan. Contoh: ARB 1,33% × 1,0 × 1,0 → −5 poin; SUI ~0,20% → 0 poin.

Keterbatasan yang harus ditulis jujur di laporan: paket gratis hanya menampilkan 1 event mendatang per token (event ke-2+ dalam 30 hari tidak terlihat); bila token tidak ada di Tokenomist, tandai `unlock_unknown: true`, jangan isi 0. Backtest historis penuh butuh jadwal masa lalu — paket gratis hanya menampilkan 3 event lampau; Tokenomist point-in-time history adalah paket Elite (berbayar). Jalan gratis yang benar: kumpulkan snapshot unlock harian mulai sekarang (Tokenomist + CoinGecko → JSON lokal), lalu uji ablasi (skor tanpa vs dengan penalti unlock, precision@10, walk-forward) pada data yang terkumpul — butuh ~30–60 hari, jadi untuk submission terdekat penalti ini adalah prior berbasis alasan, bukan fitur tervalidasi backtest. Jangan klaim sebaliknya.

## Data yang dibutuhkan

Untuk satu token, kumpulkan dari sumber publik (dashboard tokenomics proyek, Tokenomist/TokenUnlocks/CoinGecko, whitepaper, pengumuman tim):

- **Tanggal unlock** tiap event (cliff) dan jumlah token yang terbuka.
- **Nilai unlock dalam USD** (jumlah token × harga acuan saat itu).
- **Market cap** token saat ini.
- **Released percentage** — berapa persen total supply yang sudah dirilis.
- **Allocation breakdown** — alokasi mana yang membuka token (founderTeam, privateInvestors, publicInvestors, community, reserve, others).

## Metrik kunci

### 1. Value-to-market-cap (unlock value ÷ market cap)

Metrik paling penting. Hitung: nilai USD unlock dibagi market cap saat ini.

- **> 1% dari market cap** — berpotensi menggerakkan pasar; tandai sebagai event berisiko.
- **> 5%** — event besar; ekspektasi tekanan jual tinggi kecuali penerima dikenal tidak menjual (mis. alokasi community/ecosystem yang dikunci ulang atau di-staking).
- **< 0,5%** — biasanya bisa diabaikan pasar.

### 2. Cliff vs linear

- **Cliff unlock**: sejumlah besar token terbuka sekaligus pada satu tanggal — risiko tekanan jual terkonsentrasi di tanggal itu.
- **Linear/continuous emission**: token terbuka sedikit demi sedikit tiap hari/minggu — tekanan tersebar, lebih mudah diserap pasar.
- Bedakan keduanya saat menilai: satu cliff 5% lebih berbahaya daripada emisi linear 5% yang tersebar setahun.

### 3. Siapa penerimanya

- **privateInvestors / founderTeam** membuka token → tekanan jual paling tinggi (mereka cenderung merealisasikan keuntungan).
- **community / ecosystem / reserve** → tekanan lebih rendah, sering dipakai untuk insentif dan pertumbuhan.
- **publicInvestors** → menengah; cek apakah mereka sudah lama memegang.

### 4. Released percentage

- Persentase sudah dirilis rendah (< 30%) + banyak cliff besar di depan = overhang suplai besar, hati-hati untuk proyeksi harga jangka menengah.
- Persentase sudah dirilis tinggi (> 80%) = sebagian besar tekanan unlock sudah lewat.

## Cara menilai (langkah kerja)

1. **Susun kalender unlock mendatang** untuk token itu: tanggal, jumlah token, nilai USD, alokasi penerima.
2. **Hitung value-to-market-cap** tiap event; urutkan dari yang terbesar.
3. **Tandai event > 1% market cap** sebagai event yang berpotensi menggerakkan harga.
4. **Periksa alokasi penerima** tiap event besar — investor/tim = risiko jual lebih tinggi.
5. **Bandingkan dengan jadwal historis**: apakah unlock sebelumnya diikuti penurunan harga, atau diserap pasar tanpa gejolak? (Harga historis dari CoinGecko/TradingView.)
6. **Gabungkan dengan data emisi** (skill tokenomist-emission-report) untuk gambaran suplai lengkap: cliff + emisi harian.

## Peringatan penting

- **Unlocked ≠ circulating.** Token yang sudah terbuka belum tentu beredar di pasar — bisa masih dipegang tim, dikunci di DeFi, atau belum dipindah ke exchange. Jadi value-to-market-cap adalah batas atas tekanan jual, bukan kepastian.
- **Jadwal bisa berubah.** Jadwal unlock mengandung asumsi dan bisa direvisi proyek (penundaan, relock). Cek pengumuman terbaru proyek sebelum menarik kesimpulan.
- **Harga acuan berubah.** Nilai USD unlock dihitung dari harga saat penilaian; kalau harga token jatuh, nilai unlock ikut mengecil — hitung ulang dengan harga terkini.

## Kesimpulan yang bisa ditarik

- Token dengan cliff besar (> 1% market cap) dari investor/tim dalam 30–90 hari ke depan → **hindari proyeksi bullish jangka pendek**; beri bobot negatif pada forecast.
- Token dengan unlock tersebar, penerima dominan community, dan released percentage tinggi → **overhang suplai rendah**.
- Untuk lomba forecasting token-radar-01: masukkan tanggal unlock besar + value-to-market-cap sebagai fitur/sinyal dalam model, dan sebutkan eksplisit di laporan sebagai faktor risiko.
