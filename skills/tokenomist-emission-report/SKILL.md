Diadaptasi dari tokenomist-ai/tokenomist-cli (MIT).

---
name: tokenomist-emission-report
description: Menilai laju emisi/inflasi token dari data emisi harian dan mingguan beserta alokasinya. Dipakai saat mengukur dilusi suplai dan tekanan jual berkelanjutan sebuah token.
when_to_use: Saat menganalisis inflasi token dari waktu ke waktu, membandingkan laju emisi antar periode, atau memahami alokasi mana yang menyumbang kenaikan suplai.
---

# Metode: Laporan Emisi Token

> **Catatan adaptasi:** Skill aslinya membutuhkan TOKENOMIST_API_KEY (gratis/berbayar tidak jelas dari dokumen) dan CLI `tok`; bagian API itu TIDAK dipasang. File ini hanya metodenya: cara membaca dan menilai data unlock/emisi/alokasi/fundraising yang sudah didapat dari sumber publik.

## Data yang dibutuhkan

Untuk satu token, kumpulkan dari sumber publik (dashboard tokenomics, Tokenomist/TokenUnlocks, whitepaper):

- **Emisi per periode** (harian dan mingguan): jumlah token yang dirilis per periode.
- **Nilai USD emisi** per periode (jumlah token × harga acuan).
- **Alokasi per periode**: berapa emisi yang masuk ke founderTeam, privateInvestors, community, publicInvestors, reserve, others.
- **Total kumulatif token yang sudah dibuka** (running total).
- **Market cap** token saat ini (untuk menilai dilusi).

## Metrik kunci

### 1. Laju emisi (unlockAmount per periode)

- Lihat **tren mingguan**: apakah emisi naik (akselerasi), turun (deselerasi), atau datar?
- **Akselerasi emisi** tanpa pertumbuhan permintaan yang sepadan = tekanan harga ke bawah.
- **Deselerasi emisi** (mis. setelah cliff besar lewat, atau jadwal vesting melambat) = tekanan suplai mereda.

### 2. Nilai emisi vs market cap (unlockValue ÷ market cap)

- Emisi mingguan senilai **> 1% market cap** = dilusi cepat; pemegang lama tergerus nilainya dengan cepat.
- Emisi mingguan **< 0,2% market cap** = dilusi lambat, relatif bisa diabaikan.

### 3. Emisi tahunan (annualized inflation)

- Jumlahkan emisi 52 minggu terakhir (atau proyeksikan dari laju saat ini × 52), bagi dengan circulating supply.
- **Inflasi > 20%/tahun** = tinggi; token harus punya permintaan/buyback yang kuat untuk mengimbanginya.
- **Inflasi < 5%/tahun** = rendah; suplai relatif stabil.

### 4. Komposisi alokasi emisi

- Emisi ke **privateInvestors / founderTeam** → tekanan jual lebih tinggi (penerima cenderung menjual).
- Emisi ke **community / ecosystem** → tekanan lebih rendah, sering dipakai untuk insentif, staking reward, atau likuiditas.
- Perubahan komposisi dari waktu ke waktu penting: mis. emisi investor berakhir dan tersisa emisi community = tekanan jual menurun.

## Cara menilai (langkah kerja)

1. **Ambil emisi mingguan** beberapa bulan terakhir; gambar trennya (naik/turun/datar).
2. **Hitung inflasi tahunan** dari laju emisi saat ini.
3. **Bandingkan nilai emisi vs market cap** tiap minggu; tandai minggu dengan dilusi > 1%.
4. **Pisahkan emisi cliff dan emisi linear**: cliff adalah event sekali besar (lihat skill tokenomist-unlock-analysis), emisi harian/mingguan adalah aliran steady. Jangan dijumlahkan dua kali untuk periode yang sama — cliff sudah termasuk dalam total inflow harian.
5. **Hitung inflasi bersih**: emisi − burn/buyback (lihat skill tokenomist-burn-buyback). Kalau burn melebihi emisi, token deflasioner bersih.
6. **Bandingkan antar token sejenis** (mis. sesama L1 atau sesama DeFi) — laju emisi relatif lebih bermakna daripada angka absolut.

## Peringatan penting

- **Emisi terjadwal ≠ suplai on-chain aktual.** Data emisi menunjukkan jadwal rilis; suplai aktual bisa berbeda karena relock, penundaan, atau rilis lebih awal.
- **Harga acuan memengaruhi nilai USD emisi.** Kalau harga token turun, nilai USD emisi ikut turun — tapi jumlah token yang masuk pasar tetap sama, jadi tekanan suplai dalam unit token tidak berubah.
- **Emisi community bukan otomatis netral.** Reward staking/insentif community pun akhirnya bisa dijual penerimanya; bedakan "emisi yang langsung bisa dijual" vs "emisi yang terkunci/staking".

## Kesimpulan yang bisa ditarik

- Inflasi tahunan tinggi + emisi dominan investor/tim → **sinyal bearish struktural** untuk forecast jangka menengah.
- Inflasi menurun + emisi bergeser ke community + burn mengimbangi → **tekanan suplai mereda**.
- Untuk lomba forecasting token-radar-01: laju emisi dan inflasi tahunan adalah fitur kuantitatif yang kuat — masukkan sebagai angka, bukan sekadar narasi.
