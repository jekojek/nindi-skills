# Skill: PortSwigger IDOR / Broken Access Control

## Nama
`portswigger-idor` — Metodologi IDOR & Broken Access Control (PortSwigger Web Security Academy)

## Deskripsi
Metodologi sistematis untuk menemukan kerentanan Insecure Direct Object Reference (IDOR) dan broken access control pada aplikasi web, berdasarkan materi resmi PortSwigger Web Security Academy, panduan resmi "Testing for IDORs", dan OWASP WSTG (WSTG-ATHZ-02). Dipakai untuk latihan di lab PortSwigger dan — setelah menguasai lab — untuk pengujian pada target yang diizinkan (scope program bug bounty). Level pemakai skill ini: PEMULA; jangan klaim profesional sebelum 13 lab Access Control selesai dikerjakan sendiri.

## Kapan dipakai
- Latihan lab PortSwigger topik "Access control vulnerabilities".
- Menguji aplikasi web yang mengizinkan: apakah user A bisa mengakses data/fungsi milik user B atau admin.
- Menyiapkan laporan bug bounty untuk temuan akses kontrol (butuh bukti efek, bukan sekadar status 200).
- TIDAK dipakai untuk menyerang situs nyata tanpa izin tertulis.

## Konsep inti (PortSwigger)
- **Access control** = siapa boleh melakukan apa terhadap apa. Tergantung authentication + session management.
- **Vertikal:** fungsi sensitif hanya untuk peran tertentu (admin vs user biasa).
- **Horizontal:** sumber daya hanya untuk pemiliknya (rekening sendiri, bukan rekening orang lain).
- **Context-dependent:** urutan/state proses (tidak boleh ubah keranjang setelah bayar).
- **IDOR:** aplikasi memakai input yang dikontrol pengguna (id, nama file, username) untuk mengakses objek internal secara langsung, tanpa cek kepemilikan. CWE-639. Subkategori broken access control, A01 OWASP Top 10:2025.
- **Horizontal → vertikal:** IDOR ke akun admin (mis. password admin bocor di halaman profilnya) = account takeover = eskalasi vertikal.
- Bentuk lain yang satu keluarga: fungsi admin tak terlindungi (security by obscurity), peran dari cookie/parameter klien, bypass via header `X-Original-URL` / `X-Rewrite-URL`, bypass via ganti HTTP method, diskrepansi pencocokan URL (kapitalisasi, trailing slash, ekstensi), multi-step tanpa kontrol di satu langkah, kontrol berbasis `Referer`, kebocoran data di body redirect.

## Metodologi langkah-demi-langkah

### 0. Persiapan
1. Siapkan akun: **A** (user biasa = penyerang), **B** (user biasa = korban), **admin** (kalau lab menyediakan), dan **anonim** (tanpa session).
2. Buat matriks izin: fungsi × peran (anonim / A / B / admin) — apa yang SEHARUSNYA boleh. Tanpa ini, respons "salah" tidak bisa dikenali.
3. Target HANYA lab PortSwigger atau target dalam scope izin tertulis.

### 1. Petakan (Map)
- Jelajahi semua fitur sebagai A dengan Intercept Burp **mati**; semua request tercatat di Proxy → HTTP history.
- Inventarisasi: URL, parameter, cookie, header, endpoint API (termasuk yang hanya ada di JavaScript), dan semua referensi objek: `id=`, `user_id=`, `order_id=`, nama file (`2.txt`), GUID.
- Pola ID: berurutan (1,2,3) = mudah ditebak; username = mudah ditebak; GUID = cari kebocorannya di tempat lain di aplikasi (postingan, pesan, review).

### 2. Probe dengan Repeater (satu variabel sekali)
- Kirim request yang mengakses objek milik sendiri ke Repeater.
- Ubah SATU hal: ganti ID objek dengan milik B / admin → kirim → bandingkan respons dengan respons milik sendiri.
- Varian yang dicoba: ID ±1, 0, negatif, username lain, GUID bocor; hapus parameter ID; tambah/ubah parameter peran (`role`, `admin`, `isAdmin` di query/body/cookie/hidden field); ganti method (POST→GET); tambah header `X-Original-URL`, `X-Rewrite-URL`, `Referer` palsu; ubah path (kapitalisasi, trailing slash, ekstensi); lompat langsung ke langkah terakhir multi-step flow.

### 3. Uji A-B-A (tukar session)
- Request sama, ganti cookie session A → B. B mendapat data A = bocor (horizontal).
- Request fungsi admin dengan session A. Berhasil = eskalasi vertikal.
- Ulangi tanpa cookie sama sekali (anonim).

### 4. Skala dengan Intruder (Sniper) — metode resmi PortSwigger
1. Identifikasi parameter yang dicurigai IDOR.
2. Kirim request ke Intruder, pilih serangan **Sniper**, tandai parameter dengan `§`.
3. Isi Payloads dengan daftar nilai uji (mis. daftar username).
4. Start attack; pelajari respons — cari `200 OK` yang isi halamannya benar-benar termuat untuk ID orang lain.
5. Catatan Community Edition: Intruder di-throttle; pakai daftar kecil dan terarah, bukan wordlist besar.

### 5. Konfirmasi dari EFEK, bukan status
- Status 200 saja BUKAN bukti (banyak endpoint 200 tapi no-op).
- Bukti sah: data milik orang lain benar-benar terlihat di respons; aksi benar-benar terjadi di server (verifikasi dengan login ulang / cek sebagai pemilik).
- Perhatikan kebocoran halus: body redirect 302 yang masih berisi data target; pesan error berbeda untuk ID ada vs tidak ada; panjang/waktu respons berbeda.
- Hentikan pengujian begitu kerentanan terkonfirmasi (bukti minimal). Jangan "menyelam" ke data korban.

## Lab PortSwigger (topik Access Control) — urutan latihan
Apprentice: Unprotected admin functionality → Unprotected admin functionality with unpredictable URL → User role controlled by request parameter → User role can be modified in user profile → **User ID controlled by request parameter (lab IDOR inti)** → User ID controlled by request parameter, with unpredictable user IDs → ...with data leakage in redirect → ...with password disclosure → Insecure direct object references (file statis) → URL-based access control can be circumvented → Method-based access control can be circumvented.
Practitioner: Multi-step process with no access control on one step → Referer-based access control.
Total 13 lab (kondisi Des 2026). Kerjakan berurutan; JANGAN baca writeup sebelum mencoba sendiri. Kriteria lulus: menemukan IDOR sendiri + menjelaskan dengan kata sendiri kenapa server mengizinkannya + bukti berupa efek nyata.

## Tools
- **Burp Suite Community Edition (gratis):** unduh hanya dari `portswigger.net/burp/communitydownload`. Proxy default `127.0.0.1:8080`. Cara tercepat: browser bawaan Burp (Proxy → Intercept → Open browser) — sudah terkonfigurasi + percaya sertifikat. Browser sendiri: set manual proxy + import sertifikat CA dari `http://burp/`. Matikan Intercept saat browsing biasa. Set scope ke host lab. Community TIDAK punya Scanner otomatis; Intruder di-throttle.
- **Akun PortSwigger** (gratis) untuk mengakses lab; kredensial lab tercantum di halaman lab itu sendiri.
- **Yang butuh laptop bos (TERHALANG):** Burp adalah aplikasi GUI Java + lab butuh browser sungguhan — latihan lab nyata menunggu sesi laptop bos. Belum terverifikasi apakah Burp bisa jalan di VM ini.

## Batasan legal & etik
- HANYA lab yang dirancang untuk latihan (PortSwigger Academy, Juice Shop, DVWA, HTB, TryHackMe) atau target dalam scope program bug bounty dengan izin tertulis.
- JANGAN PERNAH arahkan teknik ini ke situs nyata tanpa izin — bisa jadi tindak pidana (CFAA, Computer Misuse Act, UU ITE).
- Laporkan hanya lewat jalur resmi program; jangan akses/ubah/simpan data pengguna asli; bukti minimal.
- Pencegahan (untuk laporan yang baik): deny by default; satu mekanisme application-wide; jangan percaya peran/ID dari klien; petakan session ke objek di server; UUID + tetap cek kepemilikan.

## Sumber
- https://portswigger.net/web-security/access-control
- https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/access-controls/testing-for-idors
- https://portswigger.net/web-security/all-labs#access-control-vulnerabilities
- https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/02-Testing_for_Bypassing_Authorization_Schema/
- Catatan belajar lengkap: `~/workspace/riset/catatan-idor-portswigger.md`
