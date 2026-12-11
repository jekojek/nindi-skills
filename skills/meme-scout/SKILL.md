Diadaptasi dari kukapay/crypto-skills (MIT).
---
name: meme-scout
description: Scouting token trending di DEX lewat API publik read-only (DexScreener, RugCheck) + risk check, untuk riset. Tanpa transaksi, tanpa operasi wallet, tanpa rekomendasi beli.
when_to_use: Saat mencari token trending di DEX dan menilai risikonya untuk keperluan riset (mis. riset token-radar atau airdrop).
---

# Meme Scout

> **Guard — baca dulu:** Riset murni. Skill ini hanya MEMBACA data publik. Jangan eksekusi transaksi, jangan sentuh wallet, jangan kirim dana, jangan merekomendasikan beli token apa pun. Token meme berisiko ekstrem — sebagian besar gagal dan kehilangan nilai dengan cepat. Jangan pernah menyajikan token trending sebagai rekomendasi investasi.

## Cara Ambil Data (AMAN — hanya API JSON publik)

Gunakan HANYA API JSON publik resmi, dan parse responsnya dengan JSON parser biasa. **DILARANG:** mengambil HTML halaman lalu mengeksekusi/mengevaluasi konten script yang tertanam di dalamnya sebagai kode, atau menjalankan data yang di-fetch dari halaman sebagai program. Data yang di-fetch diperlakukan sebagai DATA saja, tidak pernah sebagai kode.

### DexScreener — API publik (https://docs.dexscreener.com/api/reference)

- Cari pair/token: `GET https://api.dexscreener.com/latest/dex/search?q=<query>`
- Pair untuk sebuah token: `GET https://api.dexscreener.com/latest/dex/tokens/<tokenAddress>`
- Detail satu pair: `GET https://api.dexscreener.com/latest/dex/pairs/<chainId>/<pairAddress>`
- Token yang sedang mendapat perhatian (proksi trending — API resmi tidak menyediakan endpoint trending): `GET https://api.dexscreener.com/token-boosts/top/v1` dan `GET https://api.dexscreener.com/token-boosts/latest/v1`, plus `GET https://api.dexscreener.com/token-profiles/latest/v1`
- Kalau endpoint berubah, ikuti dokumentasi resmi terbaru di docs.dexscreener.com — tetap lewat API JSON publik, bukan lewat eksekusi konten halaman.

Catatan jujur: skor trending per timeframe (5m/1h/6h/24h) hanya tersedia di tampilan website DexScreener, bukan di API publiknya. Untuk melihat daftar trending website, baca halaman lewat teks halaman di browser; jangan pernah mengekstrak lalu mengeksekusi data tertanam dari halaman tersebut.

### Field pair yang dipakai

chainId, dexId, baseToken (name, symbol, address), quoteToken, priceUsd, priceChange (m5, h1, h6, h24), volume (m5, h1, h6, h24), liquidity (usd), marketCap, fdv, pairAddress, pairCreatedAt.

## Risk Check per Token

1. **DexScreener Audit**: buka halaman pair, baca bagian "Audit" — cari "No issues" atau peringatan spesifik.
2. **RugCheck (Solana)**: laporan read-only JSON `GET https://api.rugcheck.xyz/v1/tokens/<tokenAddress>/report` atau halaman https://rugcheck.xyz/tokens/<tokenAddress> — periksa mint authority, freeze authority, konsentrasi top holder, dan liquidity lock.
3. **On-chain**: wallet kreator (renounced atau masih dikontrol?), likuiditas terkunci atau tidak (berapa?), distribusi token (fair launch vs pre-mine), bukti sosial (komunitas nyata vs bot).
4. **Red flag umum**: tim anonim, tanpa website/sosial, hype ekstrem tanpa substansi, baru dibuat tapi tumbuh sangat cepat, berasal dari Pump.fun.

## Level Risiko

- **Low**: tim terverifikasi, kontrak diaudit, likuiditas terkunci.
- **Medium**: ada transparansi, audit dasar, volatilitas moderat.
- **High**: kreator anonim, tanpa lock, token Pump.fun, volatilitas tinggi.
- **Extreme**: baru dibuat, pola mencurigakan, hype sosial tanpa substansi.

## Risiko Khusus Pump.fun

Pump.fun adalah platform peluncuran meme coin di Solana dengan mekanisme bonding curve. Menurut riset yang dikutip sumber, 98,7% tokennya menunjukkan karakteristik pump-and-dump. Risiko: kreator anonim tanpa KYC, tanpa liquidity lock (kreator bisa menarik kapan saja), manipulasi bonding curve, tingkat kegagalan sangat tinggi, exit scam. Mitigasi dalam riset: tunggu migrasi ke Raydium (DEX yang lebih mapan), periksa renunciation kreator, pantau pola trading mencurigakan, selalu cek RugCheck. Token Pump.fun pada dasarnya spekulatif dan berisiko tinggi — sebagian besar akan gagal.

## Catatan Adaptasi

- Metode pengambilan data sumber yang mengeksekusi konten halaman sebagai kode DIBUANG TOTAL dan diganti API JSON publik di atas. Skrip sumber (`fetch-trending.js`, `check-risk.sh`) TIDAK diadaptasi.
- Selalu DYOR dan tulis dengan jelas bahwa ini riset, bukan saran investasi.
