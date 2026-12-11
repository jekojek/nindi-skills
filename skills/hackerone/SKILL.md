Diadaptasi dari transilienceai/communitytools (MIT).
---
name: hackerone
description: Alur bug bounty HackerOne end-to-end — parse scope CSV, kerjakan tiap aset dengan koordinator paralel, validasi temuan sebagai gerbang submit, dan buat laporan siap submit dari temuan yang VALID saja.
when_to_use: Saat mengerjakan program HackerOne — termasuk draf laporan PayPal nindi yang masih menunggu — dari scope CSV sampai laporan siap submit.
---

# HackerOne Bug Bounty

> **Guard scope — baca dulu:** Hanya uji target dalam scope program bug bounty resmi / sistem yang nindi diizinkan uji. Jangan scan atau uji target di luar scope. Whitehat legal saja: jangan mencuri data, jangan merusak, jangan minta kredensial. Jangan pernah submit temuan yang belum lolos validasi.

Alur: parse scope → pengujian paralel per aset → **validasi temuan yang otoritatif** → laporan submit.

## Mulai Cepat

1. Input: URL program HackerOne atau scope CSV.
2. Parse scope dan panduan program.
3. Jalankan satu koordinator per aset yang eligible (paralel, via subagent.spawn).
4. Tiap koordinator mengikuti alur engagement standar (lihat skill `coordination`).
5. Jalankan **validasi temuan per aset** sebagai gerbang submit yang otoritatif. Buat laporan HackerOne HANYA dari temuan yang tervalidasi — jangan pernah submit temuan yang tidak `VALID`/`REPAIRED`.

## Format Scope CSV

Kolom yang diharapkan:
- `identifier` — URL/domain aset.
- `asset_type` — URL, WILDCARD, API, CIDR.
- `eligible_for_submission` — harus `true`.
- `max_severity` — critical / high / medium / low.
- `instruction` — catatan khusus per aset.

Parse CSV scope dengan langkah kata-kata biasa (baca baris demi baris, tanpa tool repo). Filter hanya yang `eligible_for_submission=true`.

## Deployment Agen

Satu koordinator per aset, dijalankan paralel via subagent.spawn (10 aset → 10 koordinator paralel; ~2–4 jam vs 20–40 jam berurutan). Tiap koordinator mengikuti skill `coordination`.

## Validasi Temuan (Gerbang Submit yang Otoritatif)

Setiap temuan memerlukan: skrip PoC yang bisa dieksekusi (`poc.py`), bukti eksekusi bertimestamp (`poc_output.txt`), langkah reproduksi manual, dan bukti pendukung (screenshot / tangkapan HTTP / video).

**Setelah koordinator tiap aset kembali, jalankan validasi temuan untuk aset itu, dan submit HANYA temuan yang dinyatakan `VALID` atau `REPAIRED`.** Validasi yang otoritatif harus mencakup:

- Verifikasi tiap CVE terhadap **NVD + skor CVSS yang dihitung ulang dari vector + CISA KEV + advisory vendor**.
- **Menjalankan (dan memperbaiki bila rusak) setiap PoC** sampai menghasilkan bukti yang membuktikan masalahnya.
- **Menghitung ulang risiko/severity**, menguatkan setiap klaim terhadap bukti mentah, dan membunuh false positive lewat **refutasi adversarial** (minimal 3 peninjau independen yang mencoba membantah temuan; satu gerbang gagal → REJECTED).
- Koordinator boleh memakai validator per-temuan saat temuan baru muncul sebagai self-check sementara; verdict validasi mandiri inilah yang otoritatif untuk submit.
- Temuan `REJECTED` adalah false positive — tidak pernah masuk submit, lampiran, atau hitungan; satu-satunya catatannya adalah file false-positive-nya. Kandidat yang dibuang koordinator (DEMOTED yang tidak sembuh) juga tidak pernah disubmit.

Kontrak PoC HackerOne adalah superset dari kontrak temuan standar (lihat skill `coordination`).

## Format Laporan Submit

Susun tiap laporan HANYA dari temuan yang tervalidasi. Bagian wajib per standar HackerOne:
1. Summary (2–3 kalimat).
2. Severity (CVSS + dampak bisnis; v4.0 utama, fallback v3.1 → v3.0 → v2.0) — pakai skor yang dihitung ulang dari vector dan bucket risiko hasil validasi, bukan angka yang diketik manual.
3. Steps to Reproduce (bernombor, jelas) — cerminkan skrip verifikasi yang tervalidasi.
4. Visual Evidence (dari bukti validasi).
5. Impact (skenario serangan yang realistis).
6. Remediation (perbaikan yang bisa ditindaklanjuti).

Validasi FORMAT laporan terhadap 6 bagian wajib di atas sebelum submit — ini melengkapi validasi temuan (yang memvalidasi isi temuannya).

## Struktur Output

```
{OUTPUT_DIR}/
├── findings/
│   └── finding-NNN/evidence/validation/   # paket bukti validasi
├── reports/
│   ├── submissions/                        # dibuat HANYA dari temuan tervalidasi
│   │   ├── H1_CRITICAL_001.md
│   │   └── H1_HIGH_001.md
│   ├── validation-report.md                # laporan validasi per aset
│   └── SUBMISSION_GUIDE.md
├── recon/
├── logs/
└── artifacts/
    ├── validated/          # temuan VALID — ini yang disubmit
    └── false-positives/    # temuan REJECTED — jangan pernah disubmit
```

## Pemilihan Program

**Bernilai tinggi:** program baru (< 30 hari), respons cepat (< 24 jam), bounty besar, permukaan serangan luas. **Hindari:** respons lambat (> 1 minggu), bounty rendah, scope terlalu restriktif.

## Checklist Submit

- [ ] Verdict validasi = `VALID` atau `REPAIRED` (catatan validasi ada).
- [ ] CVSS **dihitung ulang dari vector** (v4.0 utama; fallback v3.1 → v3.0 → v2.0) dan cocok dengan NVD bila ada CVE.
- [ ] PoC yang bekerja dengan `poc_output.txt` (validator sudah menjalankan ulang dan mengonfirmasi bukti).
- [ ] Langkah reproduksi langkah demi langkah.
- [ ] Bukti visual.
- [ ] Dampak realistis (skor/bucket risiko dari penilaian validasi).
- [ ] Panduan remediasi.
- [ ] Data sensitif sudah disanitasi.
- [ ] Aset `eligible_for_submission=true`.

## Penolakan Umum (Cegah Sejak Awal)

| Penolakan | Pencegahan |
|-----------|------------|
| Out of Scope | Verifikasi `eligible_for_submission=true` dan kecocokan tipe aset |
| Cannot Reproduce | Validasi menjalankan ulang (dan memperbaiki) PoC 3× dan mensyaratkan bukti sesuai kelas kerentanan — hanya temuan yang bisa direproduksi yang lolos |
| Duplicate | Cari laporan yang sudah di-disclose sebelum submit; submit secepatnya |
| Insufficient Impact | Dokumentasikan skenario serangan realistis; validasi menghitung ulang risiko/severity sehingga rating bisa dipertahankan |
| Incorrect severity / CVSS | Validasi menghitung ulang skor dasar dari vector dan cross-check NVD + KEV; ketidakcocokan ditandai sebelum submit |
