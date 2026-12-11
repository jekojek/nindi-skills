Diadaptasi dari transilienceai/communitytools (MIT).
---
name: authentication
description: Pengujian keamanan autentikasi dalam scope bug bounty — auth bypass lewat cacat logika, serangan JWT, cacat OAuth, kebijakan password, dan bypass 2FA — hanya terhadap akun uji sendiri.
when_to_use: Dipakai saat menguji mekanisme login, token, 2FA, dan OAuth pada target bug bounty resmi, menggunakan akun uji milik nindi.
---

# Authentication

> **Guard scope — baca dulu:** Hanya uji target dalam scope program bug bounty resmi / sistem yang nindi diizinkan uji. Jangan scan atau uji target di luar scope. Whitehat legal saja: jangan mencuri data, jangan merusak, jangan minta kredensial. **Semua pengujian di skill ini hanya terhadap akun uji milik nindi sendiri.** DILARANG: credential stuffing/brute force dengan kredensial bocor atau milik orang lain, bypass CAPTCHA, evasi bot-detection, pencurian sertifikat/token (mis. Golden SAML), serta menyimpan kredensial siapa pun. Bila menemukan kredensial, laporkan sebagai temuan — jangan dipakai, jangan disimpan.

Uji mekanisme autentikasi termasuk keamanan login, penanganan token, 2FA, dan OAuth.

## Teknik

| Jenis | Vektor kunci |
|------|-------------|
| **Auth Bypass** | Kredensial default (sebagai temuan), cacat logika, manipulasi respons |
| **JWT** | Algorithm confusion, injeksi key, manipulasi claim, pemalsuan token |
| **OAuth** | Manipulasi redirect, CSRF, kebocoran token, penyalahgunaan scope |
| **Password** | Kebijakan password, lockout/rate limit, bypass kebijakan (hanya akun uji sendiri) |
| **2FA Bypass** | Manipulasi respons, akses endpoint langsung, reuse kode, race condition |

## Workflow

1. Analisis implementasi auth (form, token, 2FA, OAuth).
2. Uji vektor bypass per jenis teknik — hanya pada akun uji nindi.
3. Tangkap bukti (screenshot, log jaringan, token uji).
4. Dokumentasikan temuan dengan PoC.

## Catatan per Teknik

- **Auth Bypass**: Uji cacat logika — mis. parameter `is_admin`/`role` yang bisa diubah di request, respons login yang hanya dicek di client, endpoint yang melewatkan pengecekan auth, dan kredensial default yang masih aktif (laporkan sebagai temuan; jangan dipakai untuk masuk ke akun orang lain).
- **JWT**: Uji algorithm confusion (`alg: none`, ganti RS256 → HS256 dengan public key sebagai secret HMAC), injeksi key (`jwk`/`jku` header), manipulasi claim (`exp`, `role`, `sub`), dan token yang tidak kedaluarsa. Semua token uji dibuat dari sesi akun uji nindi sendiri.
- **OAuth**: Uji manipulasi `redirect_uri` (open redirect / pencurian code — buktikan dengan redirect ke domain milik nindi, jangan ke korban), CSRF pada flow OAuth (parameter `state` hilang/ tidak divalidasi), kebocoran token lewat referrer/log, dan penyalahgunaan scope (minta scope lebih dari yang seharusnya untuk peranmu).
- **Password**: Uji kebijakan password (panjang/kompleksitas minimum), lockout dan rate limiting pada endpoint login, serta bypass kebijakan — SEMUA hanya terhadap akun uji nindi sendiri. Jangan melakukan brute force/stuffing terhadap akun siapa pun.
- **2FA Bypass**: Uji manipulasi respons (mengubah respons "2FA gagal" menjadi sukses di client), akses langsung ke endpoint pasca-2FA tanpa menyelesaikan 2FA, reuse kode 2FA, dan race condition pada verifikasi kode — hanya terhadap akun uji nindi sendiri. Jangan menonaktifkan atau melewati 2FA akun orang lain.

## Yang SENGAJA DIHAPUS dari sumber asli

Bagian berikut dari sumber asli TIDAK diadaptasi karena tidak dapat dibuat aman: credential stuffing / password spraying dengan kredensial bocor, CAPTCHA bypass, evasi bot-detection, serangan ADFS/Golden SAML (butuh pencurian sertifikat token-signing), dan tool penyimpanan kredensial (CredentialManager/PasswordGenerator). Jangan membangun kembali bagian-bagian itu.
