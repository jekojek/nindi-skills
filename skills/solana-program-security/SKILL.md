---
name: solana-program-security
description: Checklist audit program Solana/Anchor — arbitrary CPI, validasi PDA, signer/ownership check, sysvar spoofing, invariant. Dipakai saat menilai program launchpad/token atau belajar audit smart contract.
when_to_use: Saat mengaudit program Solana, menilai risiko program launchpad untuk hackathon/token radar, atau menyiapkan temuan audit yang butuh bukti.
---

# Solana Program Security

> Ditulis ulang dengan kata sendiri terinspirasi pola dari trailofbits/skills (CC-BY-SA-4.0) `solana-vulnerability-scanner` https://github.com/trailofbits/skills dan 57blocks/ai-security-audit (Apache-2.0) `sec-web3-solana` https://github.com/57blocks/ai-security-audit. File ini dibagikan dengan atribusi dan lisensi CC-BY-SA-4.0 mengikuti sumber Trail of Bits.

## Model mental

Program Solana tidak punya state tersembunyi: semua akun yang disentuh instruksi diserahkan pemanggil. Karena itu hampir semua bug kritis adalah **validasi akun yang kurang** — program percaya akun yang diberikan penyerang.

## Enam pola kritis yang dicek pertama

1. **Arbitrary CPI:** program memanggil program lain dari akun yang diserahkan pemanggil tanpa memeriksa program id tujuan. Penyerang mengganti tujuan CPI dengan programnya sendiri.
2. **Validasi PDA lemah:** seed/bump tidak diverifikasi ulang, atau bump diambil dari input pemanggil sehingga PDA bisa dipalsukan untuk akun lain.
3. **Missing signer check:** otoritas (admin, pemilik vault, creator) tidak diwajibkan menandatangani; siapa pun bisa memanggil instruksi istimewa.
4. **Missing ownership check:** akun data tidak diperiksa pemilik programnya; akun palsu dengan layout sama diterima sebagai state asli.
5. **Sysvar spoofing:** akun sysvar (clock, rent, instructions) diterima dari pemanggil tanpa memeriksa alamat resminya.
6. **Account confusion / type cosplay:** dua tipe akun dengan layout mirip tertukar karena tidak ada discriminator yang dicek.

## Di luar enam itu

- **Invariant state:** tulis invariant yang harus selalu benar (total supply = jumlah saldo, vault tidak pernah negatif, rasio pool terjaga), lalu cari fungsi yang bisa melanggarnya.
- **Token-2022:** extension (transfer hook, freeze authority, permanent delegate) mengubah asumsi keamanan token biasa — cek mint authority dan freeze authority masih hidup atau sudah dicabut.
- **Launchpad:** siapa bisa mengubah fee/parameter bonding curve, apakah likuiditas bisa ditarik sepihak, apakah migrasi pool bisa digagalkan/dibajak.
- **Aritmetika:** overflow/underflow dan pembulatan yang menguntungkan penyerang dalam jumlah kecil berulang.

## Disiplin bukti

- Klasifikasikan evidence sebelum severity: temuan HIGH/CRITICAL wajib punya reproducer atau jalur serangan konkret langkah demi langkah.
- Pahami asumsi dan garansi tiap fungsi sebelum berburu bug (audit context), supaya temuan tidak asal.
- Laporkan cakupan dan batas audit dengan jujur; "tidak ditemukan" bukan "aman".
- Ini skill audit/belajar: tidak ada eksploitasi ke program pihak lain di luar scope yang diizinkan.
