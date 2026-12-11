---
name: token-holder-analysis
description: Analisis distribusi holder token Solana — konsentrasi Top-N, Gini, HHI, pola insider/bundler sebagai sinyal rug dan survival. Dipakai untuk token radar dan dashboard launchpad.
when_to_use: Saat menilai token baru/launchpad dari sisi siapa yang memegang supply, atau memberi skor risiko/survival token.
---

# Token Holder Analysis

> Diadaptasi dari agiprolabs/claude-trading-skills (MIT), `skills/token-holder-analysis/SKILL.md`, https://github.com/agiprolabs/claude-trading-skills — ditulis ulang ringkas; script bawaan repo sumber tidak diambil.

## Kenapa penting

Konsentrasi holder adalah sinyal survival paling jujur: supply yang dikuasai segelintir wallet bisa dibuang kapan saja dan membunuh likuiditas. Harga dan volume bisa dipalsukan lebih mudah daripada distribusi.

## Sumber data

- Solana RPC `getTokenLargestAccounts`: top 20 holder + supply, tanpa layanan tambahan.
- Helius DAS: data holder terparse + metadata (API key dari environment).
- Birdeye token security: persentase top 10, saldo creator, status mint/freeze authority.
- API key hanya dari environment variable; jangan pernah masuk repo/log.

## Metrik

1. **Top-N percentage:** persentase supply dipegang 1/5/10/20 wallet terbesar. Pisahkan wallet pool/LP dan wallet burn dari hitungan "holder manusia" — mencampurnya membuat token sehat terlihat terkonsentrasi dan sebaliknya.
2. **HHI (Herfindahl):** jumlah kuadrat pangsa tiap holder; makin tinggi makin terkonsentrasi. Berguna membandingkan antar token dalam kohort launch yang sama.
3. **Gini:** ketimpangan distribusi keseluruhan; sensitif terhadap banyak wallet debu, jadi laporkan bersama Top-N, bukan sendirian.
4. **Nakamoto coefficient:** jumlah wallet terkecil yang bersama-sama menguasai >50% supply.
5. **Creator/dev wallet:** pangsa dan riwayat jualnya; dev yang masih memegang besar + mint authority hidup = risiko struktural.

## Pola insider

- Banyak wallet baru lahir di blok/waktu berdekatan yang membeli di awal (bundler/sniper cluster).
- Wallet berbeda yang didanai dari sumber yang sama sebelum launch.
- Holder besar yang tidak pernah berinteraksi selain token ini.

## Cara melaporkan

Skor konsentrasi selalu disertai: jumlah holder, pangsa pool, status mint/freeze authority, dan timestamp snapshot. Satu angka tanpa konteks itu menyesatkan; tren konsentrasi dari launch ke hari ke-7/30 lebih informatif daripada snapshot tunggal.
