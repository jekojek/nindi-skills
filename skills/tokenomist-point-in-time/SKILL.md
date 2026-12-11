Diadaptasi dari tokenomist-ai/tokenomist-cli (MIT).

---
name: tokenomist-point-in-time
description: Menilai tokenomics sebuah token seperti yang dipublikasikan pada tanggal lampau — versi jadwal unlock, alokasi, dan emisi saat itu — untuk backtest dan audit perubahan jadwal. Skill ini paling lemah nilainya tanpa akses berbayar.
when_to_use: Saat menjawab "seperti apa jadwal unlock pada 1 Januari 2024?", saat backtest (tidak boleh memakai data yang baru dipublikasikan belakangan), atau saat membandingkan dua versi jadwal tokenomics sebuah token.
---

# Metode: Riwayat Point-in-Time Tokenomics

> **Catatan adaptasi:** Skill aslinya membutuhkan TOKENOMIST_API_KEY (gratis/berbayar tidak jelas dari dokumen) dan CLI `tok`; bagian API itu TIDAK dipasang. File ini hanya metodenya: cara membaca dan menilai data unlock/emisi/alokasi/fundraising yang sudah didapat dari sumber publik.
>
> **Peringatan nilai:** Fitur point-in-time di dokumen aslinya membutuhkan **paket berbayar (API, ELITE, atau TEAM)** — paket gratis tidak bisa mengaksesnya. Karena itu skill ini **paling lemah nilainya tanpa key berbayar**: metodenya tetap bisa dipakai dengan data arsip publik (lihat di bawah), tapi data historis versi jadwal yang lengkap umumnya hanya ada di layanan berbayar.

## Konsep inti: versi tokenomics

- Jadwal tokenomics sebuah token **bisa berubah** dari waktu ke waktu: proyek merevisi alokasi, menunda cliff, mengubah jadwal vesting, atau mengoreksi data.
- Setiap perubahan menghasilkan **versi baru** dengan masa berlaku (valid from → valid until) dan catatan perubahan (kategori, judul, deskripsi, sumber referensi).
- **Backtest yang benar** hanya boleh memakai data seperti yang diketahui pada tanggal backtest itu — memakai jadwal versi terbaru untuk menilai masa lalu adalah *look-ahead bias* (kebocoran data masa depan).

## Data yang dibutuhkan

Untuk satu token dan satu tanggal acuan (as-of):

- **Daftar versi jadwal**: tiap versi punya nomor urut, status (current/previous), masa berlaku, versi sebelumnya, dan deskripsi perubahannya.
- **Alokasi pada versi itu** (seperti yang diketahui pada tanggal acuan).
- **Emisi harian pada versi itu** (aliran suplai lengkap per hari: cliff + linear, beserta total kumulatif yang sudah terbuka).
- **Cliff unlock events pada versi itu** (event cliff saja).

Sumber publik pengganti (tanpa akses berbayar): arsip whitepaper/tokenomics di Wayback Machine, pengumuman proyek bertanggal, snapshot TokenUnlocks/Tokenomist lama, dan artikel riset bertanggal.

## Metrik dan aturan kunci

### 1. Jangan campur versi

- **Jangan pernah menjumlahkan atau mencampur angka dari dua versi berbeda.** Setiap jawaban adalah pandangan satu versi saja.
- Kalau membandingkan dua tanggal, bandingkan versi-yang-berlaku-pada-tanggal-A vs versi-yang-berlaku-pada-tanggal-B, dan sebutkan eksplisit versi mana yang dipakai tiap sisi.

### 2. Data point-in-time TIDAK membawa nilai USD

- Jawaban historis hanya berisi **jumlah token** (tanpa nilai USD, tanpa harga acuan, tanpa value-to-market-cap).
- Untuk menilai dampak ekonomi historis, kalikan jumlah token dengan **harga historis pada tanggal itu** dari sumber harga (CoinGecko/TradingView) — dan catat bahwa itu perkiraanmu sendiri, bukan data aslinya.

### 3. Emisi harian vs cliff events — jangan double-count

- **Emisi harian = aliran suplai lengkap** (cliff + linear) per hari.
- **Unlock events = cliff saja.**
- Jangan jumlahkan keduanya untuk jendela yang sama — setiap cliff akan terhitung dua kali.

### 4. Klaim yang sudah "committed" saja

- Hanya klaim/jadwal yang sudah dipublikasikan **pada atau sebelum tanggal acuan** yang boleh dipakai. Jadwal yang baru diumumkan setelah tanggal acuan tidak boleh masuk — itu look-ahead bias.

### 5. Batas akses (dari dokumen asli)

- Paket tanpa akses point-in-time akan ditolak (FORBIDDEN) — butuh paket API, ELITE, atau TEAM.
- Tanggal acuan yang lebih awal dari jangkauan paket juga ditolak; dokumen asli menyebut ada tanggal valid paling awal per paket.
- Token yang belum punya versi apa pun pada tanggal acuan = tidak ada jawaban untuk tanggal itu (versi pertamanya dimulai belakangan).

## Cara menilai (langkah kerja)

1. **Tentukan tanggal acuan** (as-of) dan tujuan: backtest, audit perubahan, atau penjelasan "kenapa jadwal sekarang berbeda".
2. **Cari versi yang berlaku pada tanggal itu** — lewat arsip publik (Wayback Machine untuk halaman tokenomics, pengumuman bertanggal) kalau tidak ada akses berbayar.
3. **Ambil alokasi + emisi harian + cliff events versi itu saja.** Jangan campur dengan versi lain.
4. **Bandingkan dengan versi sekarang**: apa yang berubah (jumlah alokasi, tanggal cliff, total suplai)? Catat perubahan beserta tanggal berlakunya.
5. **Untuk backtest**: hitung ulang sinyal (mis. value-to-market-cap historis) memakai jumlah token versi lama × harga historis tanggal itu. Jangan pakai jadwal terbaru.
6. **Tulis sumber dan tanggal tiap angka** — tanpa ini, klaim historis tidak bisa diverifikasi.

## Peringatan penting

- **Arsip publik tidak selengkap layanan berbayar.** Wayback Machine dan pengumuman proyek sering tidak menangkap setiap revisi kecil jadwal — jadi rekonstruksi historis dari sumber publik bersifat perkiraan dan harus diberi catatan ketidakpastian.
- **Perubahan jadwal bisa material.** Penundaan cliff tim/investor, perubahan alokasi, atau koreksi total supply bisa mengubah kesimpulan forecast secara signifikan — selalu cek apakah jadwal yang kamu pakai adalah versi terbaru atau versi lama.
- **Tanggal acuan di masa depan tidak valid.** As-of harus tanggal lampau; tanggal masa depan bukan "point-in-time", itu proyeksi.

## Kesimpulan yang bisa ditarik

- Jadwal versi lama vs versi baru berbeda besar → **proyek pernah merevisi tokenomics secara material; beri bobot pada versi terbaru, tapi catat revisinya sebagai risiko kredibilitas**.
- Backtest memakai jadwal yang benar per tanggal → **hasil backtest bisa dipercaya (tanpa look-ahead bias)**.
- Tidak ada arsip versi yang bisa ditemukan → **kesimpulan historis tidak bisa dibuat; pakai data saat ini saja dan tulis batasannya**.
- Untuk lomba forecasting token-radar-01: metode ini penting saat backtest model — pastikan data jadwal yang dipakai backtest adalah data yang memang sudah diketahui pada tanggal backtest, bukan jadwal hasil revisi belakangan.
