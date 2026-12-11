Diadaptasi dari transilienceai/communitytools (MIT).
---
name: osint
description: Pengumpulan open-source intelligence — enumerasi repositori perusahaan, pemindaian secret, analisis git history, jejak karyawan, dan penemuan paparan kode.
when_to_use: Dipakai bersama skill reconnaissance untuk mengumpulkan intelijen pasif tentang target dari sumber publik sebelum atau selama pengujian aktif.
---

# OSINT

> **Guard scope — baca dulu:** Hanya uji target dalam scope program bug bounty resmi / sistem yang nindi diizinkan uji. Jangan scan atau uji target di luar scope. Whitehat legal saja: jangan mencuri data, jangan merusak, jangan minta kredensial. Semua sumber di sini publik — jangan mengakses sistem privat. **Secret/kredensial yang ditemukan hanya DILAPORKAN sebagai temuan, tidak pernah dipakai untuk login atau mengakses sistem apa pun.**

Pengumpulan intelijen pasif dan semi-pasif yang berfokus pada repositori kode, jejak developer, dan secret yang terekspos di platform publik.

## Fase

### 1. Organization Discovery
- Enumerasi org GitHub/GitLab/Bitbucket untuk varian nama perusahaan target (`company-name`, `companyname`, `company_name`, `company-eng`, `company-dev`, brand/product/codename).
- Temukan akun personal karyawan yang terhubung ke org target.
- Identifikasi repositori yang diarsipkan, di-fork, dan dihapus.

### 2. Repository Analysis
- Petakan semua repo: tech stack, bahasa, CI/CD, dependensi.
- Identifikasi hostname internal, IP, endpoint, nama environment.
- Cek `.env`, file konfigurasi, dan secret di kode saat ini.

### 3. Secret & Credential Scanning
- Scan kode saat ini dengan `gitleaks` / `trufflehog`.
- Scan seluruh git history (secret yang dihapus di commit tetap bisa diakses).
- Cari dengan dork yang ditargetkan (lihat bagian Dork di bawah).

### 4. Code Intelligence
- Ekstrak endpoint API, pola autentikasi, nama layanan internal.
- Review Dockerfile, konfigurasi CI, IaC untuk detail infrastruktur.
- Cek file dependensi untuk kandidat CVE spesifik versi.

## Output

```
data/reconnaissance/repositories.json   # Inventaris repo + temuan
reports/reconnaissance_report.md        # Bagian OSINT ditambahkan
raw/osint/                              # Output mentah tool
```

## Tool

`trufflehog`, `gitleaks`, `gitrob`, pencarian GitHub/GitLab, `gh` CLI, `git log`.

## Dork Pencarian Kode (GitHub search)

**Secret bernilai tinggi** (ganti TARGET dengan org target):
```
org:TARGET "api_key" / "api_secret" / "AWS_ACCESS_KEY_ID" / "AWS_SECRET_ACCESS_KEY"
org:TARGET "password" filename:.env
org:TARGET "private_key" extension:pem
org:TARGET "BEGIN RSA PRIVATE KEY" / "BEGIN OPENSSH PRIVATE KEY"
org:TARGET "token" filename:config
org:TARGET "jdbc:mysql" / "mongodb+srv" / "redis://" / "Authorization: Bearer"
org:TARGET "internal" filename:docker-compose.yml
org:TARGET extension:sql "INSERT INTO users"
```

**Infrastruktur**:
```
org:TARGET "10.0." OR "192.168." OR "172.16."
org:TARGET ".internal" OR ".corp" OR ".local"
org:TARGET "staging" OR "dev" OR "preprod" filename:.env
org:TARGET "DATABASE_URL" / "SLACK_WEBHOOK" / "STRIPE_SECRET" / "SENDGRID_API_KEY"
```

## Pemindaian Secret

```bash
# TruffleHog — terbaik untuk git history
trufflehog git https://github.com/ORG/REPO --json > raw/osint/trufflehog-REPO.json
trufflehog github --org=TARGET --json > raw/osint/trufflehog-org.json
trufflehog git https://github.com/ORG/REPO --only-verified

# Gitleaks
gitleaks detect --source /path/to/repo --report-format json --report-path raw/osint/gitleaks-REPO.json
gitleaks detect --source /path/to/repo --log-opts="HEAD~1000..HEAD" --report-format json --report-path raw/osint/gitleaks-history.json
```

## Code Intelligence dari Repo yang Di-clone

```bash
git clone https://github.com/ORG/REPO /tmp/repo-scan

# Hostname internal
grep -rE '(https?://[a-z0-9.-]+\.(internal|corp|local|dev|staging))' /tmp/repo-scan/
# IP RFC1918 yang di-hardcode
grep -rE '\b(10\.|192\.168\.|172\.(1[6-9]|2[0-9]|3[01])\.)' /tmp/repo-scan/
# Literal autentikasi
grep -rE '(Authorization|Bearer|apikey|api_key|secret|password)\s*[=:]\s*["\x27][^"\x27]{8,}' /tmp/repo-scan/
```

**File CI/CD yang perlu direview**: `.github/workflows/*.yml` (secret, deploy key, env var), `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci/config.yml`, `.travis.yml`, `Dockerfile`/`docker-compose.yml`, `terraform/`/`*.tf`.

## Catatan Penting

- **`.git/` yang terekspos**: Bila `https://<vhost>/.git/HEAD` mengembalikan 200, objek git bisa di-walk langsung (`.git/objects/<sha[:2]>/<sha[2:]>`, zlib-decompressed). Setelah dump, SELALU jalankan `git log -p <file-terkait-auth>` — developer sering meregresi secret yang sudah diredaksi di commit-commit awal.
- **Portal git internal**: GitBucket, Gitea, Gogs sering membiarkan anonymous clone aktif. Cari lewat REST API portal, clone semua repo, lalu gali kredensial yang dihapus-tapi-belum-dirotasi dengan `git log --all --full-history -p` pada `*.cfg`, `*.env`, `.htpasswd`, `docker-compose*`, `haproxy.cfg`, `nginx.conf`. Kredensial yang dihapus TETAP VALID sampai dirotasi — laporkan, jangan dipakai.
- **Kredensial staging/dev yang ditemukan** tetap temuan (severity Medium), bukan undangan untuk login.

## Panduan Severity

| Temuan | Severity |
|---|---|
| Cloud key aktif (AWS/GCP/Azure) terverifikasi | CRITICAL |
| Connection string database dengan kredensial | CRITICAL |
| Private SSH/TLS key | CRITICAL |
| API key pembayaran/auth (Stripe, Twilio, …) | HIGH |
| Hostname/IP internal + versi layanan | MEDIUM |
| Kredensial staging/dev yang di-hardcode | MEDIUM |
| Tech stack / versi dependensi | LOW |
| Path endpoint internal | LOW / INFO |

## Aturan

1. Discovery pasif dulu (search API, halaman publik) sebelum cloning apa pun.
2. Scan git history — secret yang dihapus tetap ada di objek commit.
3. Cek akun personal karyawan, bukan hanya akun org.
4. Dokumentasikan setiap kredensial/secret yang ditemukan segera sebagai temuan — dan JANGAN PERNAH menggunakannya untuk login.
5. Semua output disimpan ke direktori kerja pengujian.
