Diadaptasi dari transilienceai/communitytools (MIT).
---
name: api-security
description: Pengujian keamanan API dalam scope bug bounty — GraphQL, REST API, WebSocket, dan API yang terintegrasi LLM, termasuk matriks otorisasi per-peran.
when_to_use: Dipakai saat menguji endpoint API target bug bounty resmi — REST, GraphQL, WebSocket, atau API LLM — untuk cacat otorisasi, paparan data, dan kelemahan protokol.
---

# API Security

> **Guard scope — baca dulu:** Hanya uji target dalam scope program bug bounty resmi / sistem yang nindi diizinkan uji. Jangan scan atau uji target di luar scope. Whitehat legal saja: jangan mencuri data, jangan merusak, jangan minta kredensial. Uji otorisasi hanya terhadap objek/akun uji milik nindi atau akun yang dibuat untuk pengujian — jangan membaca, mengubah, atau menghapus data pengguna asli. Token sesi yang dipakai harus berasal dari akun uji nindi sendiri.

Uji endpoint API untuk kerentanan keamanan di REST, GraphQL, WebSocket, dan API yang terintegrasi LLM.

## Teknik

| Jenis | Vektor kunci |
|------|-------------|
| **GraphQL** | Introspection, serangan batching, DoS query bersarang, field suggestion |
| **REST API** | BOLA/IDOR, mass assignment, rate limiting, auth bypass, versioning |
| **WebSocket** | Cross-site hijacking, manipulasi pesan, cacat auth |
| **Web-LLM** | Prompt injection via API, excessive agency, eksfiltrasi data |

## Workflow

1. Temukan endpoint API dan dokumentasi (Swagger, skema GraphQL).
2. Petakan mekanisme autentikasi dan otorisasi.
3. Uji per jenis API dengan teknik yang sesuai.
4. Validasi paparan data dan cacat access control.
5. Tangkap bukti dengan log request/response HTTP.

## Catatan per Teknik

- **GraphQL**: Coba introspection query; bila introspection nonaktif, gunakan field suggestion (pesan error yang menyarankan nama field) untuk merekonstruksi skema. Uji batching (banyak query dalam satu request untuk bypass rate limit), query bersarang dalam (nested query DoS — uji dengan kedalaman wajar, jangan menjatuhkan server), dan akses field yang seharusnya tidak terlihat peranmu.
- **REST API**: Uji BOLA/IDOR dengan menukar ID objek ke objek milik akun uji lain (bukan pengguna asli); uji mass assignment (tambah field seperti `role`, `is_admin`, `price` pada body request); uji rate limiting pada endpoint sensitif; uji bypass auth (hapus token, pakai token peran lain); uji versioning API lama yang mungkin melewatkan kontrol baru.
- **WebSocket**: Uji cross-site WebSocket hijacking (apakah handshake memvalidasi Origin), manipulasi pesan (kirim pesan sebagai peran lain), dan cacat auth (apakah token dicek saat connect dan saat tiap pesan).
- **Web-LLM**: Uji prompt injection lewat API (instruksi yang disisipkan lewat input pengguna), excessive agency (apakah LLM bisa memicu aksi sensitif tanpa konfirmasi), dan eksfiltrasi data (apakah LLM membocorkan data dari konteks/dokumen lain yang bukan hak peranmu).

## API dalam Skala Besar (korpus offline / berbasis fixture)

Untuk permukaan API yang besar atau offline — Swagger 2000+ path, korpus Postman, tangkapan HAR — jangan bangun mesin cakupan manual per pengujian. Jalankan secara deterministik:

1. **Ingest korpus → fixture per-endpoint**: Normalisasi setiap operasi menjadi template request (method, URL dengan path param terisi, contoh body, `object_ref` untuk path param yang mirip ID, kebutuhan security) dan HAPUS auth yang ter-bake-in (harness menyuntikkan token sendiri). Inilah yang mengubah korpus besar menjadi matriks yang bisa dilanjutkan, bukan tumpukan yang tidak teruji.
2. **Peroleh sesi per-peran**: Gunakan sesi terautentikasi dari akun uji resmi nindi (satu akun per peran: user biasa, admin, tenant lain) — token disimpan di token store milik harness pengujian, bukan di file yang dibagikan.
3. **Replay matriks authz per-peran**: Replay setiap endpoint di bawah setiap peran (dan lintas tenant), tandai BOLA/BFLA bila suatu peran mendapat `authorized` pada objek/aksi yang seharusnya tidak boleh, dan catat `evidence_id` per (endpoint × peran). Batch ini bisa dilanjutkan (checkpoint hasil harness) supaya auth yang flapping tidak menghanguskan seluruh run — celah at-scale yang berulang. Jalankan matriks PENUH supaya hasil bersih adalah negatif yang ber-bukti, bukan permukaan yang tidak teruji.
4. **Authz spesifik protokol**: OData (enum `$metadata` + BOLA lintas tenant via `$filter`/`$orderby`/`$expand` & injeksi), Cognito (postur unauthenticated — self-signup/enumerasi — + sesi terautentikasi SRP), WebSocket terautentikasi (relay per-peran: BOLA/BFLA/otorisasi channel lewat socket).
