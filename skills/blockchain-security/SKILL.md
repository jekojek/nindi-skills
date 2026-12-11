Diadaptasi dari transilienceai/communitytools (MIT).
---
name: blockchain-security
description: Analisis kerentanan smart contract Solidity/EVM dalam scope resmi atau testnet saja — reentrancy, delegatecall, access control, pola DeFi — beserta cara melaporkannya. Bukan untuk exploit.
when_to_use: Saat mengaudit smart contract dalam program bug bounty resmi atau testnet yang nindi diizinkan uji, atau saat menilai kerentanan kontrak sebelum melaporkannya.
---

# Blockchain Security (Audit Saja)

> **Guard scope — baca dulu:** Hanya uji target dalam scope program bug bounty resmi / sistem yang nindi diizinkan uji. Jangan scan atau uji target di luar scope. Whitehat legal saja: jangan mencuri data, jangan merusak, jangan minta kredensial. Skill ini HANYA untuk analisis kerentanan dan pelaporan. Jangan deploy exploit contract, jangan jalankan exploit di mainnet, jangan uji "win condition" CTF, jangan kirim transaksi yang mengubah state kontrak orang lain.

## Alur Kerja

1. Dapatkan kode kontrak (source terverifikasi di explorer, atau bytecode untuk dianalisis statis) — hanya untuk kontrak dalam scope.
2. Petakan storage layout dan operasi privileged (siapa yang bisa memanggil apa).
3. Periksa kelas kerentanan di bawah ini terhadap kode, satu per satu.
4. Untuk tiap temuan: catat lokasi kode, kondisi pemicu, dan dampaknya — lalu susun laporan (lihat skill `transilience-report-style` dan `hackerone`).
5. Jangan membuktikan kerentanan dengan transaksi mainnet. Bukti yang cukup: analisis kode + simulasi lokal di testnet/fork lokal milik sendiri (mis. fork testnet di mesin sendiri, tanpa menyentuh kontrak produksi).

## Kelas Kerentanan yang Diperiksa

### 1. Reentrancy
- Ciri: panggilan eksternal (transfer/call) dilakukan SEBELUM state di-update.
- Periksa: urutan checks-effects-interactions; apakah ada guard reentrancy.

### 2. Delegatecall yang Tidak Aman
- Ciri: target `delegatecall` bisa dikontrol pengguna, atau library yang di-delegatecall bisa diubah.
- Analisis: karena kode library berjalan dengan storage kontrak pemanggil, periksa apakah slot storage bisa ditulis lewat fungsi library. Ini analisis kode saja — jangan deploy kontrak exploit untuk membuktikannya.

### 3. Access Control
- Ciri: fungsi sensitif (mint, burn, upgrade, withdraw, set parameter) tanpa pengecekan `onlyOwner` / `msg.sender`.
- Periksa juga: autentikasi memakai `tx.origin` (salah — harus `msg.sender`).

### 4. Validasi Input yang Hilang
- **Empty array bypass:** fungsi yang memvalidasi item lewat loop atas array dari pengguna, tanpa pengecekan panjang minimum — array kosong melewati loop begitu saja. Periksa `require(arr.length >= N)`.
- **Signature malleability:** `ecrecover` mentah tanpa penegakan `s <= N/2` (batas secp256k1) memungkinkan bentuk malleable dari tanda tangan yang sama lolos deduplikasi. Periksa apakah kontrak memakai library ECDSA yang sudah menormalisasi `s`.

### 5. Pola DeFi & Lainnya
| Kerentanan | Yang diperiksa |
|---|---|
| Integer overflow/underflow | Solidity < 0.8.0 tanpa SafeMath |
| Selfdestruct / force-send ETH | Kontrak yang mengandalkan saldo persis |
| Randomness lemah | `blockhash` / `block.timestamp` sebagai sumber entropi |
| Oracle / price manipulation | Harga diambil dari satu sumber tanpa validasi |
| Storage layout | Slot mapping `keccak256(abi.encode(key) || slot)` — pahami layout untuk membaca state, bukan untuk menyerang |
| CREATE address prediction | Alamat kontrak dari CREATE deterministik dari `keccak256(rlp([sender, nonce]))` — pahami sebagai risiko desain, bukan teknik eksploitasi |

## Membaca Storage (Analisis Saja)

Variabel private tetap bisa dibaca on-chain (mis. lewat `eth_getStorageAt` pada node testnet/RPC publik). Gunakan ini untuk MEMAHAMI state kontrak dalam scope — bukan untuk mencuri data atau menyiapkan serangan.

## Aturan

- Analisis kode dulu, selalu. Jangan menebak tanpa membaca source.
- Tidak ada transaksi mainnet untuk pembuktian. Simulasi hanya di fork lokal/testnet sendiri.
- Setiap temuan harus punya: lokasi kode, kondisi pemicu, dampak realistis, dan rekomendasi perbaikan.
- Kalau suatu bagian tidak bisa dianalisis tanpa menjalankan exploit — lewati bagian itu dan catat sebagai keterbatasan, jangan memaksakan pembuktian.
- Laporkan lewat jalur resmi program (lihat skill `hackerone`).
