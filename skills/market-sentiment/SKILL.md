Diadaptasi dari kukapay/crypto-skills (MIT).
---
name: market-sentiment
description: Agregasi berita crypto dari feed RSS publik, analisis sentimen tiap artikel, dan skor sentimen pasar -1 s.d. +1 dengan penjelasan berbasis bukti. Riset murni — bukan saran investasi atau rekomendasi trading.
when_to_use: Saat menilai sentimen pasar crypto dari berita terbaru, untuk riset atau memantau tren.
---

# Sentimen Pasar Crypto

> **Guard — baca dulu:** Riset murni. Skill ini hanya membaca berita publik dan menilai sentimennya. Bukan saran investasi, bukan rekomendasi beli/jual. Jangan jadikan skor ini sebagai perintah transaksi — pengguna tidak punya modal untuk trading. Jangan login ke situs berbayar/paywall, jangan kirim data ke pihak luar.

## Alur Kerja

1. **Pilih feed RSS** dari daftar di bawah (utamakan 4 feed primer).
2. **Ambil artikel terbaru** dari tiap feed (baca judul + ringkasan/isi secukupnya).
3. **Klasifikasi sentimen tiap artikel**: positif (+1), negatif (-1), atau netral (0) berdasarkan isi dan konteksnya.
4. **Hitung skor**: rata-rata skor semua artikel, rentang -1 (sangat negatif) s.d. +1 (sangat positif).
5. **Tulis penjelasan berbasis bukti**: per sumber, driver positif/negatif utama, dan implikasi pasarnya.

## Panduan Klasifikasi

- **Positif (+1)**: adopsi, peluncuran, kemitraan, persetujuan ETF, reli harga, kemenangan regulasi, terobosan teknologi.
- **Negatif (-1)**: hack, crash, penindakan regulator, likuidasi besar, penundaan, kritik tajam.
- **Netral (0)**: update faktual, hasil campuran, konten spekulatif tanpa arah jelas.

## Feed RSS

Feed primer:

- **CoinDesk** — https://www.coindesk.com/arc/outboundfeeds/rss/?outputType=xml (pasar, kebijakan, bisnis)
- **Cointelegraph** — https://cointelegraph.com/rss (berita, analisis, teknologi)
- **CryptoPotato** — https://cryptopotato.com/feed/ (berita, analisis pasar)
- **CryptoSlate** — https://cryptoslate.com/feed/ (analisis, makro, teknologi)

Feed tambahan: The Defiant (https://thedefiant.io/feed/), Bitcoinist (https://bitcoinist.com/feed/), NewsBTC (https://www.newsbtc.com/feed/), CryptoNews (https://cryptonews.com/news/feed/), Smart Liquidity (https://smartliquidity.info/feed/), Yahoo Finance (https://finance.yahoo.com/news/rssindex), CNBC (https://www.cnbc.com/id/10000664/device/rss/rss.html), Time Next Advisor (https://time.com/nextadvisor/feed/).

## Format Output

- **Skor sentimen**: angka -1 s.d. +1.
- **Penjelasan**: breakdown per sumber/feed, driver positif/negatif utama, dan implikasi pasar secara umum.
- Sertakan tanggal/jam artikel yang dipakai, dan sebut sumber tiap klaim penting.

## Catatan Adaptasi

- Skrip Python sumber (`sentiment_analyzer.py`) TIDAK diadaptasi — klasifikasi dilakukan dengan membaca artikel langsung, bukan menjalankan skrip repo.
- File `references/rss_feeds.md` yang dirujuk SKILL.md sumber tidak ada di repo; daftar feed di atas diambil dari `references/sentiment_examples.md` di repo yang sama.
