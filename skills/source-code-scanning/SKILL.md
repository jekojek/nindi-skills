Diadaptasi dari transilienceai/communitytools (MIT).
---
name: source-code-scanning
description: Review keamanan source code dan SAST — memindai kerentanan (OWASP Top 10, CWE Top 25), CVE dependensi, secret yang di-hardcode, kode berbahaya, dan pola tidak aman, termasuk analisis APK/IPA.
when_to_use: Dipakai saat nindi diberi source code, path repo, atau binary aplikasi dan diminta mengaudit, memindai, mereview keamanan kode, atau memeriksa dependensi terhadap CVE.
---

# Source Code Security Review

> **Guard scope — baca dulu:** Hanya uji target dalam scope program bug bounty resmi / sistem yang nindi diizinkan uji. Jangan scan atau uji target di luar scope. Whitehat legal saja: jangan mencuri data, jangan merusak, jangan minta kredensial. **Jangan pernah mengeksekusi kode yang tidak dipercaya selama review.** Secret/kredensial yang ditemukan hanya DILAPORKAN sebagai temuan — tidak pernah dipakai untuk login atau mengakses sistem apa pun.

## Quick Start

1. **Identify** — bahasa, framework, package manager yang ada.
2. **Automated SAST** — jalankan tool yang sesuai stack.
3. **Dependency CVEs** — scan lockfile/manifest untuk CVE yang dikenal.
4. **Secrets scan** — deteksi kredensial/token yang di-hardcode.
5. **Manual review** — telusuri sink berisiko tinggi (exec, eval, query, deserialize).
6. **Malicious code** — cek backdoor, obfuscation, panggilan jaringan mencurigakan.
7. **Report** — temuan dengan referensi CWE/CVE, severity, PoC, remediasi.

## Workflow

### Fase 1: Enumerate
```
- Bahasa: ls **/*.{py,js,ts,java,go,rb,php,cs,rs}
- Package: cari package.json, requirements.txt, go.mod, pom.xml, Gemfile, composer.json, Cargo.toml
- Entry point: main(), index.*, app.*, server.*
- File konfigurasi: .env*, config.*, settings.*, *.yaml, *.toml
```

### Fase 2: Automated SAST
| Stack | Tool |
|---|---|
| Multi-bahasa | Semgrep (`semgrep --config=auto .`) |
| Python | Bandit (`bandit -r . -f json`) |
| JavaScript/TS | ESLint security plugin, njsscan |
| Java | SpotBugs + FindSecBugs |
| Go | gosec (`gosec ./...`) |
| PHP | PHPCS Security Audit |
| Ruby | Brakeman (`brakeman -o report.json`) |
| Semua | CodeQL (via `gh codeql`) |

### Fase 3: Dependency CVE Scan
| Ekosistem | Command |
|---|---|
| npm/yarn | `npm audit --json` / `yarn audit` |
| Python | `pip-audit -r requirements.txt` |
| Java | `dependency-check --scan .` |
| Go | `govulncheck ./...` |
| Ruby | `bundle audit` |
| Generik | `trivy fs .` / `grype dir:.` |

### Fase 4: Secrets Detection
```bash
trufflehog filesystem . --json
gitleaks detect --source . -v
```

### Fase 5: Manual Review
Fokus pada sink berisiko tinggi:
- Injection sink: `exec`, `eval`, `query`, `system`, `popen`.
- Deserialization: `pickle.loads`, `ObjectInputStream`, `unserialize`.
- Crypto: key yang di-hardcode, algoritma lemah (MD5, SHA1, DES, ECB).
- Auth: validasi JWT, manajemen sesi, penegakan RBAC.
- Operasi file: konstruksi path dari input pengguna.

### Fase 6: Malicious Code
- String yang diobfuscate (base64, hex, charCode).
- Panggilan jaringan tak terduga di kode library.
- Indikator typosquatting.
- Penyalahgunaan skrip postinstall/lifecycle.
- Backdoor tersembunyi di dependensi.

## Pola Spesifik Bahasa
Periksa pola tidak aman per bahasa untuk Python, JS, Java, Go, PHP, Ruby — terutama cara masing-masing bahasa menangani query, template, deserialisasi, dan crypto.

## Pemetaan Severity

| Severity | CVSS | Contoh |
|---|---|---|
| Critical | 9.0+ | RCE, SQLi dengan eksfiltrasi, auth bypass |
| High | 7.0–8.9 | Stored XSS, SSRF, deserialisasi tidak aman |
| Medium | 4.0–6.9 | Reflected XSS, info disclosure, IDOR |
| Low | 0.1–3.9 | Header hilang, error verbose |

## Format Output

```
findings/
  <severity>-<vuln-type>-<location>.md   # Satu file per temuan
evidence/
  <tool>-output.json                      # Output mentah tool
summary-report.md                         # Ringkasan eksekutif
```

Setiap temuan: ID CWE/CVE | File:Baris | Severity | PoC | Remediasi.

## Analisis Aplikasi Mobile (APK/IPA)

Saat diberi binary aplikasi mobile:
1. **Extract**: `unzip app.apk -d extracted/` (APK adalah arsip ZIP).
2. **Identifikasi framework**: React Native (`assets/index.android.bundle`), Flutter (`libflutter.so`), Xamarin, atau native.
3. **React Native**: JS bundle berupa plaintext — cari secret, API key, objek konfigurasi, token yang di-hardcode.
4. **Secret ter-encode**: Cari prefix base64 dari format secret/flag yang dikenal (mis. `RkxBR` = base64 dari `FLAG`). Objek konfigurasi sering menyimpan secret sebagai base64 di field `debug`, `secret`, `apiKey`.
5. **Native**: Gunakan `jadx` untuk dekompilasi Java/Kotlin, cek `AndroidManifest.xml`, `strings.xml`, `BuildConfig`.
6. **Shared lib**: Cek file `.so` dengan `strings` untuk kredensial yang di-hardcode.

## Aturan Kritis
- Jangan pernah mengeksekusi kode yang tidak dipercaya selama review.
- Perlakukan semua temuan sebagai potensial sampai terverifikasi.
- Selalu cross-check CVE dengan versi yang benar-benar dipakai.
- Laporkan masalah supply chain secara terpisah (berdampak ke semua pengguna).
