Diadaptasi dari tokenomist-ai/tokenomist-cli (MIT).

---
name: tokenomist-burn-buyback
description: Menilai mekanisme deflasi token — burn dan buyback — dan menghitung inflasi bersih setelah dikurangi emisi. Dipakai saat menilai apakah suplai token benar-benar menyusut atau hanya terlihat deflasioner.
when_to_use: Saat menganalisis mekanisme deflasi — berapa banyak token yang dibakar permanen atau dibeli kembali dari pasar — dan menghitung inflasi bersih sebuah token.
---

# Metode: Burn & Buyback

> **Catatan adaptasi:** Skill aslinya membutuhkan TOKENOMIST_API_KEY (gratis/berbayar tidak jelas dari dokumen) dan CLI `tok`; bagian API itu TIDAK dipasang. File ini hanya metodenya: cara membaca dan menilai data unlock/emisi/alokasi/fundraising yang sudah didapat dari sumber publik.

## Data yang dibutuhkan

Untuk satu token, kumpulkan dari sumber publik (dashboard proyek, explorer on-chain, Tokenomist, pengumuman buyback):

- **Total burn amount** (token) dan **total burn value** (USD) — sepanjang masa dan per periode.
- Per event burn: **tanggal**, **jumlah**, **harga per token/nilai USD**, **tipe burn**, dan **alasan burn** (mis. burn fee, burn terjadwal, burn dari revenue).
- **Total buyback amount** (token) dan **total buyback value** (USD).
- Per event buyback: **tanggal**, **jumlah token**, **harga/nilai**, dan **apa yang dibelanjakan** (mis. USDC dari revenue proyek).
- Data emisi token yang sama (skill tokenomist-emission-report) untuk menghitung inflasi bersih.

## Metrik kunci

### 1. Inflasi bersih (net inflation)

Rumus: **emisi − burn = inflasi bersih** (dalam token, per periode yang sama).

- **Burn > emisi** → token **deflasioner bersih**; suplai menyusut.
- **Burn < emisi** → token tetap inflasioner, burn hanya memperlambat laju inflasi.
- Hitung juga dalam persentase terhadap circulating supply agar bisa dibandingkan antar token.

### 2. Burn rate vs market cap

- Total burn value ÷ market cap: burn tahunan senilai **> 2% market cap** = deflasi bermakna.
- Burn kecil (< 0,2% market cap/tahun) = lebih simbolis daripada berdampak.

### 3. Sumber burn/buyback — apakah berkelanjutan?

- **Burn dari revenue/fee nyata** (mis. sebagian fee protokol dipakai buyback lalu burn) = berkelanjutan selama protokol menghasilkan revenue.
- **Burn dari treasury/reserve** = tidak berkelanjutan; treasury bisa habis.
- **Burn terjadwal sekali (one-off)** = efek sekali saja, jangan diproyeksikan ke depan.
- **Buyback tanpa burn** (token dibeli lalu disimpan di treasury) = BUKAN pengurangan suplai permanen; token itu bisa dijual lagi nanti. Bedakan dari buyback + burn.

### 4. Burn dari suplai terkunci vs beredar

- **Burn dari suplai beredar** → mengurangi circulating supply, dampak langsung ke harga (semua lain sama).
- **Burn dari suplai terkunci** → hanya mengurangi suplai potensial masa depan; tidak mengubah circulating supply sekarang. Jangan dihitung sebagai deflasi saat ini.

## Cara menilai (langkah kerja)

1. **Kumpulkan total burn dan buyback** sepanjang masa + per periode (bulanan/kuartalan).
2. **Hitung inflasi bersih**: emisi periode yang sama − burn periode yang sama.
3. **Periksa sumber dana burn/buyback**: revenue/fee, treasury, atau one-off. Nilai keberlanjutannya.
4. **Periksa apakah buyback diikuti burn**: kalau token hasil buyback disimpan (tidak diburn), jangan hitung sebagai pengurangan suplai.
5. **Bandingkan antar token sejenis**: burn rate relatif terhadap market cap lebih bermakna daripada angka absolut.
6. **Cek konsistensi**: apakah burn terjadi rutin (mis. mingguan dari fee) atau hanya sesekali saat ada pengumuman? Burn rutin = mekanisme hidup; burn sesekali = lebih mirip aksi PR.

## Peringatan penting — jebakan double-counting

- **Buyback + burn berurutan adalah SATU event deflasi, bukan dua.** Token yang dibeli kembali lalu dibakar hanya mengurangi suplai sekali. Jangan jumlahkan buyback dan burn untuk token yang sama.
- **Periode tanggal harus konsisten.** Kalau membandingkan burn dan emisi, pakai jendela tanggal yang sama. Event di hari terakhir jendela bisa terlewat tergantung definisi batas (00:00 UTC) — catat jendela yang dipakai.
- **Nilai USD burn bisa null/0** kalau tidak ada harga tercatat pada saat burn — pakai jumlah token sebagai ukuran utama, nilai USD sebagai pelengkap.
- **Verifikasi on-chain kalau bisa.** Klaim burn/buyback proyek sebaiknya dicek ke alamat burn (dead address) atau transaksi buyback di explorer — jangan percaya pengumuman saja.

## Kesimpulan yang bisa ditarik

- Burn rutin dari revenue + burn > emisi → **deflasioner bersih dan berkelanjutan** — sinyal positif kuat.
- Buyback tanpa burn, atau burn dari treasury yang menipis → **deflasi semu; jangan beri bobot besar**.
- Burn kecil dan sporadis → **dampak harga minimal; jangan jadikan alasan utama bullish**.
- Untuk lomba forecasting token-radar-01: inflasi bersih (emisi − burn) adalah angka suplai yang paling jujur — pakai itu, bukan emisi kotor atau burn saja.
