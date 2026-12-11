---
name: portswigger-auth
description: Kerentanan authentication PortSwigger Web Security Academy — password login, 2FA, password reset. Dipakai saat belajar/mengerjakan lab Authentication atau menilai laporan bug bounty authentication.
when_to_use: Saat mengerjakan lab Authentication PortSwigger, mempelajari brute-force/2FA/reset-password, atau menilai kerentanan authentication di program bounty.
---

# PortSwigger Authentication

> Lanjutan dari `portswigger-idor` (authorization). Topik ini = authentication: membuktikan identitas. Dampak: akun takeover, termasuk admin = kendali penuh. Semua pengujian HANYA di lab resmi PortSwigger — jangan pernah ke situs produksi tanpa izin tertulis.

## Dua akar penyebab

1. **Mekanisme lemah** — gagal menahan brute-force (tanpa rate limit, kredensial bisa ditebak).
2. **Logic flaw** — mekanisme bisa dilewati sepenuhnya (broken authentication).

## Keluarga kerentanan (ringkas)

### Password-based login
- **Username enumeration** — respons login berbeda untuk username valid vs tidak (teks, status, panjang, WAKTU). Uji: Intruder Sniper atas shortlist username PortSwigger; urutkan hasil by Length/Status — outlier = valid. Varian: respons jelas, halus, timing, account lock.
- **Brute-force password** — setelah username valid ketemu, Sniper atas shortlist password.
- **Broken brute-force protection, IP block** — blokir per IP dilewati lewat header `X-Forwarded-For`.
- **Multiple credentials per request** — endpoint terima JSON array banyak kredensial dalam 1 request; rate limit hitung 1 request padahal mencoba puluhan password.

### Multi-factor authentication (2FA)
- **2FA simple bypass** — sesi "login" dibuat SETELAH password benar, SEBELUM kode 2FA. Uji: login benar → langsung navigasi ke `/my-account` tanpa isi kode.
- **2FA broken logic** — kode terikat ke cookie/parameter username yang bisa diubah. Uji: ubah username di `GET /login2` jadi `carlos` → brute-force kode 4 digit (0000–9999) via Intruder.
- **Brute-force kode 2FA** — kode 4–6 digit tanpa rate limit; perhatikan lockout setelah N gagal.
- **Bypass penuh** — 2FA langkah opsional, bukan gerbang wajib; coba akses fungsi terautentikasi tanpa challenge.

### Password reset (keluarga paling "menghasilkan")
- **Broken logic** — form reset menampilkan username yang akan diubah passwordnya; ganti username jadi `carlos` → password carlos berubah.
- **Predictable token** — token sekuensial / berbasis timestamp / hash input yang bisa ditebak. Minta token akun sendiri, pelajari struktur, prediksi token korban.
- **Reset poisoning (basic)** — link reset dibuat dari header `Host`; kirim `Host: attacker.com` saat minta reset untuk carlos → token bocor ke server penyerang saat korban klik.
- **Poisoning via X-Forwarded-Host** — middleware percaya header ini; pakai Burp Collaborator sebagai domain penyerang, cek token yang masuk.
- **Dangling markup (Expert)** — injeksi markup yang membuat browser korban mengirim token saat halaman dimuat.

### Mekanisme lain
- **Stay-logged-in cookie** — kadang `base64(username + md5(password))`; didapat lewat XSS + Collaborator → crack offline.
- **Change password lebih lemah dari login** — kadang tanpa rate limit / tanpa minta password lama.

## Urutan lab (Apprentice → Practitioner → Expert)

**Apprentice:** (1) Username enumeration via different responses · (2) 2FA simple bypass · (3) Password reset broken logic · (4) Basic password reset poisoning.
**Practitioner:** (5) Username enumeration via subtly different responses · (6) via response timing · (7) Broken brute-force protection, IP block · (8) multiple credentials per request · (9) Username enumeration via account lock · (10) Bypassing two-factor authentication · (11) 2FA broken logic · (12) Offline password cracking · (13) Password reset poisoning via middleware.
**Expert:** Password reset poisoning via dangling markup.

## Alur kerja standar di Burp

1. Tangkap login di Proxy → kirim ke Intruder.
2. Tandai posisi payload; Sniper; wordlist = shortlist PortSwigger dulu.
3. Urutkan hasil by Length / Status / Response time — cari outlier.
4. Konfirmasi dari EFEK (bisa masuk / password berubah / token sampai di Collaborator), bukan status 200.
5. Satu variabel berubah per percobaan.

## Perbaikan yang benar (penilai laporan + kode sendiri)

- Token reset: acak kriptografis, sekali pakai, kedaluwarsa singkat, ke email terdaftar.
- Jangan percaya `Host` / `X-Forwarded-Host` untuk membangun URL — pakai domain terkonfigurasi.
- Rate limit per AKUN (bukan cuma per IP) + lockout; respons login identik untuk username valid/tidak (teks, status, panjang, timing).
- 2FA: sesi penuh HANYA setelah faktor kedua lolos; halaman terautentikasi cek status 2FA.
- Password: hash kuat (bcrypt/argon2); jangan simpan hash lemah (MD5) di cookie.

## Status kita

- Teori + metodologi selesai 9 Des 2026. Lab nyata TERHALANG sesi laptop bos (Burp Suite GUI + browser).
- Target: 4 lab Apprentice setelah IDOR selesai.

## Sources

- Full study note: `~/workspace/riset/catatan-authentication-portswigger.md`
- https://portswigger.net/web-security/authentication
