Diadaptasi dari transilienceai/communitytools (MIT).
---
name: reconnaissance
description: Penilaian domain dan pemetaan aplikasi web dalam scope bug bounty — discovery subdomain, port scanning, enumerasi endpoint, discovery API, dan analisis attack surface.
when_to_use: Dipakai di awal pengujian sebuah target bug bounty, sebelum menguji kerentanan apa pun, untuk memetakan permukaan serangan target.
---

# Reconnaissance

> **Guard scope — baca dulu:** Hanya uji target dalam scope program bug bounty resmi / sistem yang nindi diizinkan uji. Jangan scan atau uji target di luar scope. Whitehat legal saja: jangan mencuri data, jangan merusak, jangan minta kredensial. Pemindaian aktif (port scan, fuzzing) hanya terhadap target yang scope-nya secara eksplisit mengizinkan pengujian aktif.

Penilaian domain dan pemetaan aplikasi web. Menemukan subdomain, port terbuka, endpoint, API, dan rute JavaScript untuk membangun inventaris attack surface.

## Fase

### 1. Penilaian Domain
1. **Subdomain Discovery** — Passive DNS, certificate transparency (crt.sh, certspotter), DNS brute-forcing, zone transfer (hanya bila diizinkan scope).
2. **Port Scanning** — nmap/masscan (top 1000/10000/semua), deteksi layanan, OS fingerprinting.
3. **Service Enumeration** — Deteksi versi, banner grabbing, enumerasi spesifik protokol.

### 2. Pemetaan Aplikasi Web
0. **Software Inventory** — Dependensi, framework, pembuatan SBOM.
1. **Active Scanning** — ffuf, gobuster, nikto, spider (ZAP) untuk direktori/file.
2. **API Discovery** — REST, GraphQL, SOAP, WebSocket, dokumen Swagger/OpenAPI.
3. **JavaScript & SPA** — Rute client-side, skrip dinamis, browser storage.
4. **Surface Analysis** — Kategorikan attack surface, prioritaskan berdasarkan risiko.

## Output

```
inventory/  — JSON: subdomain, port, endpoint, API, SBOM
analysis/   — MD: attack-surface, testing-checklist
raw/        — Output mentah tool (nmap, ffuf, ZAP, subfinder)
```

## Tool

subfinder, amass, certspotter, crt.sh, nmap, masscan, nuclei, sslscan, ffuf, gobuster, nikto, ZAP, Playwright.

## Skill Terkait

- Gunakan skill osint secara paralel selama fase 2 untuk enumerasi repositori, pemindaian secret, dan analisis git history.

## Aturan

1. Discovery pasif dulu sebelum pemindaian aktif.
2. Selalu jalankan skill osint secara paralel selama fase 2.
3. Hormati rate limit target.
4. Verifikasi subdomain benar-benar live sebelum port scanning.
5. Simpan semua output mentah tool.
6. **Kebocoran vhost di HTTP response header**: Selalu cek response header pada IP mentah (`curl -sI http://IP/`). Header seperti `X-Backend-Server`, `X-Forwarded-Host`, `X-Served-By`, `X-Upstream` sering membocorkan hostname internal/vhost yang tidak bisa ditemukan lewat DNS atau brute-force. Catat hostname yang ditemukan ke inventaris.
7. **Wildcard SSL cert** (`*.domain.tld` di SAN) = indikator kuat adanya vhost tersembunyi. Selalu jalankan vhost brute-force dengan `ffuf -u https://IP -k -H "Host: FUZZ.domain.tld" -w subdomains.txt -mc all -fs <default_size>` saat wildcard SAN terdeteksi. Bandingkan ukuran/status respons dengan vhost default untuk mengenali subdomain valid.
8. **Enumerasi vhost tanpa ffuf**: Bila ffuf/gobuster tidak tersedia, gunakan shell loop: `for sub in admin dev api portal dashboard staging git; do code=$(curl -s -o /dev/null -w "%{http_code}:%{size_download}" -H "Host: ${sub}.DOMAIN" http://IP); echo "$sub: $code"; done` — filter berdasarkan perbedaan ukuran respons dari halaman default.
9. **Panel manajemen web**: Saat menemukan vhost admin (admin.*, panel.*, manage.*), cek UI manajemen yang dikenal: Nginx UI (`manifest.json` → "Nginx UI"), Cockpit, Webmin, phpMyAdmin. Panel ini sering punya endpoint API tanpa autentikasi atau CVE yang dikenal. Untuk Nginx UI khususnya cek `/api/backup`, `/api/settings`, `/api/install`.
10. **Download client mobile/native**: Bila tier web publik punya tautan unduhan `.apk` / `.dmg` / `.exe` / `.ipa`, endpoint API "asli" beserta header wajibnya biasanya **hanya bisa dijangkau dari client itu**. HTML web tidak menunjukkan apa-apa; API dijaga oleh User-Agent/Host statis yang di-hardcode di binary. Selalu ambil client dan ekstrak sebelum menganggap target hanya halaman statis. Untuk Android React Native: `unzip <app>.apk -d ext/ && file ext/assets/index.android.bundle`. Bundle biasanya gaya obfuscator.io (decoder `function _0xNNNN(idx)` + array + IIFE). Jangan reverse manual — ekstrak decoder + array literal + IIFE ke file Node.js mandiri dan dump semua indeks, lalu rekonstruksi literal objek dari pemanggilan API (URL = gabungan 4–7 fragmen pendek, header juga) dan replay dengan nilai yang dipulihkan apa adanya.
11. **Port scan AD terfokus untuk target Windows**: Bila fingerprinting awal menunjukkan arketipe Windows DC (salah satu dari 53/135/139/445/389 terbuka), lewati `-p-` dan jalankan scan terfokus pada 13 port AD dulu — selesai dalam hitungan detik dan mencakup semua yang penting:
    ```bash
    nmap -Pn -sC -sV -p 53,88,135,139,389,445,464,593,636,3268,3269,5985,5986,9389 -oA recon/ad-focused TARGET
    ```
    Alasan port: 53 DNS, 88 Kerberos, 135 RPC, 139/445 SMB, 389/636 LDAP/LDAPS, 464 kpasswd, 593 RPC-over-HTTPS, 3268/3269 GC/GC-LDAPS, 5985 WinRM (HTTP), 5986 WinRM (HTTPS — cert auth), 9389 AD Web Services. Selalu probe 5985 DAN 5986 — saat 5985 terfilter, 5986 dengan client-cert auth adalah jalur foothold yang umum. Baru fallback ke `-p-` bila (a) tidak ada layanan yang menghasilkan temuan di scan terfokus, atau (b) dicurigai ada app non-standar di port tinggi. Jangan habiskan 30 menit untuk full TCP sweep saat arketipe AD sudah jelas.
12. **Enumerasi CT-log WAJIB**: Enumerasi CT-log (crt.sh / certspotter / subfinder) WAJIB di setiap pengujian yang menyebut apex domain, TERMASUK pengujian grey-box di mana hostname sudah diberikan — hostname yang diberikan adalah seed, bukan permukaan. Target yang di-front oleh CDN/WAF tambahan mendapat pass origin-discovery (endpoint cloud langsung, archive.org CDX, historical DNS).
