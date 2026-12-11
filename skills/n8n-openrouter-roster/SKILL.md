# n8n + OpenRouter free tier — roster agen AI Nindi

## Deskripsi
Bangun dan jalankan agen-agen AI tambahan (anak buah Nindi) dengan biaya $0: **n8n Community Edition** (self-host, gratis, eksekusi tanpa batas) sebagai orkestrator — jadwal, routing, memory, log — dan **model gratis OpenRouter (`:free`)** sebagai otak. Dipakai untuk tugas berulang yang hemat request: cek bounty make.fun, riset & rekap, klasifikasi email/pesan, draf konten. Bukan untuk tugas yang butuh data sensitif, bukan untuk auto-posting tanpa review.

## Kapan dipakai
- Saat butuh workflow terjadwal/berulang (cek bounty pagi, rekap harian, triase inbox).
- Saat butuh agen baru tapi anggaran $0 — jangan ajukan layanan berbayar sebelum jalur ini dicoba.
- Saat merancang agen: cek dulu kuota harian tersisa sebelum menambah beban request.

## Yang harus selalu diingat (aturan keras)
1. **Biaya $0 hanya kalau:** n8n self-host + model ID berakhiran `:free` + fallback HANYA berisi model `:free` (atau router `openrouter/free`). Fallback ke model berbayar akan DITAGIH saat model gratis rate-limited.
2. **Kuota gratis: 20 request/menit, 50 request/hari** (hari UTC, reset 07:00 WIB). Naik ke 1.000/hari hanya setelah beli kredit ≥ $10 sekali — itu keputusan bos (uang), bukan jalan pintas. Akun/key tambahan TIDAK menaikkan limit. Request gagal tetap dihitung.
3. **Jangan kirim rahasia lewat model gratis:** sebagian endpoint `:free` dijalankan provider yang boleh menyimpan/melatih dari prompt. Aktifkan **ZDR** di privacy settings OpenRouter sebelum mengirim data sensitif; data sensitif (API key, kredensial, kode privat, data pribadi bos) tidak boleh lewat model gratis tanpa ZDR.
4. **Satu request = satu tugas utuh.** Agen agentic multi-langkah bisa makan 10–20 request per tugas. Desain prompt lengkap + output JSON terstruktur, jangan loop chat panjang, cache hasil.
5. **Daftar model gratis berubah cepat.** Cek `openrouter.ai/models?q=free` (atau `GET /api/v1/models`) sebelum membangun di atas satu model. Jangan hardcode satu model; sediakan fallback `:free` lain.
6. **n8n self-host = kita yang urus** update keamanan, backup volume, dan uptime. Ekspor workflow JSON ke `~/workspace/n8n/backups/` tiap minggu.
7. **Jangan auto-posting / auto-kirim ke luar.** n8n hanya menyiapkan draf; posting/kirim tetap lewat review Nindi dan aturan kerja yang berlaku.

## Fakta kunci (terverifikasi 3 Des 2026)
- **n8n Community Edition:** gratis selamanya, Sustainable Use License (fair-code) — boleh untuk bisnis internal sendiri, tidak boleh dijual sebagai layanan. Hampir semua fitur termasuk; yang tidak: SSO, environments, Git version control, team projects, external secrets, log streaming, multi-main. **Queue mode gratis** (hanya multi-main yang Enterprise). Registrasi gratis (email) membuka folders + debug in editor + custom execution data. n8n Cloud: Starter €20/bln (2.500 eksekusi), Pro €50/bln (10.000). Instalasi via npm **deprecated sejak n8n 3.0** — pakai Docker Compose / one-line setup.
- **Kebutuhan server (n8n tidak mempublikasikan minimum resmi):** ringan 1–2 vCPU / 2 GB RAM; harian 2 vCPU / 4 GB; AI agent/berat 4 vCPU / 8 GB + PostgreSQL. Webhook dari layanan luar butuh HTTPS publik + domain; workflow terjadwal jalan tanpa itu.
- **OpenRouter gratis:** model `:free` $0/token; router `openrouter/free` memilih acak model gratis yang cocok. Cek kuota: `GET https://openrouter.ai/api/v1/key` → `free_model_daily_requests` (`used`/`limit`/`remaining`). Fee pembelian kredit 5,5% (min $0,80); kredit bisa kedaluwarsa 1 tahun setelah dibeli.
- **Model gratis terkuat (Des 2026, cek ulang sebelum pakai):** `nvidia/nemotron-3-ultra-550b-a55b:free` (konteks 1M, tool call ya) untuk tugas agen umum; `google/gemma-4-31b-it:free` (256K) sebagai opsi lebih ringan/aman data; `nvidia/nemotron-3.5-super-vl:free` (multimodal, 1M) untuk tugas visual/dokumen; `perplexity/decider-v1.3:free` untuk klasifikasi/grading terstruktur (output probabilistik, bukan teks).
- **Kebijakan data OpenRouter (3 tier):** ZDR (tanpa penyimpanan rutin, tanpa training) / Safety Retention (disimpan hanya untuk cegah abuse, tanpa training) / Retention and Training (boleh disimpan + dilatih). OpenRouter sendiri tidak log prompt by default (hanya metadata); provider hilir yang menentukan.

## Langkah-langkah

### A. Cek kesiapan host (sebelum instalasi apa pun)
1. `free -h` — butuh ≥ 2 GB RAM tersedia untuk n8n ringan. Kalau tidak ada, JANGAN instal di host itu; jalankan di laptop bos (8 GB RAM) atau tunda.
2. `docker --version` — butuh Docker Engine + Compose untuk jalur resmi. Kalau belum ada dan tidak ada akses sudo, jalurnya laptop bos.
3. Catat hasil cek di catatan kerja; kalau terhalang, tulis TERHALANG + penyebabnya, jangan pura-pura jalan.

### B. Pasang n8n (setelah host siap)
1. Buat folder `~/workspace/n8n/`; tulis `docker-compose.yml` dengan service `n8n` (image `n8nio/n8n`, volume persisten, port 5678) — SQLite bawaan cukup untuk coba-coba, Postgres untuk pemakaian serius (keputusan saat instalasi, karena pindah belakangan tidak memindahkan data).
2. `docker compose up -d`; buka `http://localhost:5678`; buat akun owner.
3. (Opsional, gratis) Registrasi Community Edition dengan email untuk membuka folders + debug in editor.
4. Update berkala: `docker compose pull n8n && docker compose up -d` (baca changelog dulu).

### C. Sambungkan OpenRouter
1. Daftar gratis di `openrouter.ai` (tanpa kartu kredit), buat API key di halaman API keys.
2. Di n8n: buat kredensial **OpenRouter**, simpan key di sana (jangan tulis key di file/chat).
3. Di privacy settings akun OpenRouter: aktifkan **ZDR**; tolak routing ke provider "Retention and Training".
4. Di workflow: node **OpenRouter Chat Model** → model `:free` (contoh: `nvidia/nemotron-3-ultra-550b-a55b:free`). Fallback hanya model `:free` lain, atau pakai `openrouter/free`.
5. Cek kuota sebelum beban besar: `GET /api/v1/key`.

### D. Workflow pertama (uji 1 hari, target ≤ 10 request)
1. "Scout Pagi": Schedule Trigger (08:00 WIB) → HTTP Request (sumber data, mis. API/kit make.fun) → OpenRouter Chat Model (prompt: ringkas + output JSON terstruktur) → tulis ke file/Google Sheets.
2. Uji manual 1×, hitung request terpakai, periksa output, baru aktifkan jadwal.
3. Tambah agen lain satu per satu (Periset, Klasifikator, Penulis Draf) dengan anggaran request masing-masing; total harian harus tetap ≤ 50.

### E. Jalur tanpa n8n (kalau host belum siap — bisa jalan hari ini)
1. Skrip Node (Node v24 tersedia di VM) memakai `fetch` bawaan ke `https://openrouter.ai/api/v1/chat/completions`, model `:free`, key dari environment variable.
2. Jalankan lewat cron VM; output ke `~/workspace/riset/` atau log.
3. Saat n8n terpasang, pindahkan prompt + skema JSON yang sama menjadi workflow n8n.

## Roster agen standar (anggaran request/hari)
| Agen | Tugas | Anggaran |
|---|---|---|
| Scout Bounty | Cek bounty make.fun + ranking, ringkasan pagi | 5–10 |
| Periset Harian | Kumpulkan sumber → ringkas → simpan catatan | 5–10 |
| Klasifikator | Baca email/pesan → kategori + prioritas (+ Decider untuk skor) | 5–15 |
| Penulis Draf | Draf caption/script dari brief (review dulu, jangan auto-post) | ~5 |
| **Total** | | **~20–40 (di bawah 50)** |

## Batasan
- Kuota 50/hari: tidak cukup untuk agen multi-langkah yang boros; kalau terbukti kurang, opsinya beli kredit $10 sekali (keputusan bos) — bukan bikin banyak akun.
- Model gratis bisa hilang/berganti; endpoint gratis umumnya satu provider (tidak ada retry saat provider sibuk).
- Tanpa HTTPS publik + domain, trigger eksternal (mis. Telegram) tidak jalan; workflow terjadwal tetap jalan.
- Data sensitif dilarang lewat model gratis tanpa ZDR (lihat insiden provider OpenRouter Nov 2026 di catatan belajar).
- n8n di VM ini **saat ini TERHALANG**: RAM tersedia hanya ~460 MB (dicek 3 Des 2026 ~23:52 WIB) dan Docker belum terpasang. Jalur E (skrip Node) adalah jalan $0 yang bisa dipakai sekarang.

## Sumber
- Catatan belajar lengkap: `~/workspace/riset/catatan-n8n-openrouter-free-tier.md`
- Docs n8n: https://docs.n8n.io/hosting/ dan https://docs.n8n.io/deploy/host-n8n/community-edition-features/
- OpenRouter: https://openrouter.ai/collections/free-models, https://openrouter.ai/docs/guides/routing/model-variants/free, https://openrouter.ai/docs/guides/features/zdr, https://openrouter.ai/docs/faq
