# Skill: PortSwigger SQL Injection

## Nama
`portswigger-sqli` — Metodologi SQL Injection (PortSwigger Web Security Academy)

## Deskripsi
Metodologi sistematis menemukan dan mengeksploitasi SQL injection pada
aplikasi web, berdasarkan materi resmi PortSwigger Web Security Academy dan
cheat sheet resminya. Lanjutan dari skill `portswigger-idor` dan
`portswigger-auth`. Level pemakai skill ini: PEMULA; jangan klaim
profesional sebelum lab SQLi selesai dikerjakan sendiri. Hanya untuk lab
PortSwigger dan target dalam scope izin tertulis.

## Kapan dipakai
- Latihan lab PortSwigger topik "SQL injection" (18 lab).
- Menguji apakah input aplikasi digabung ke query SQL tanpa parameterisasi.
- Menyiapkan laporan bug bounty untuk temuan SQLi (butuh bukti data yang
  benar-benar terbaca, bukan sekadar error).
- TIDAK dipakai untuk menyerang situs nyata tanpa izin tertulis.

## Konsep inti
- **SQLi** = input pengguna mengubah struktur query SQL (data diperlakukan
  sebagai kode). Akar: string concatenation, bukan parameterized query.
- **Perbaikan:** prepared statement (`?` + `setString`); nama tabel/kolom
  dan `ORDER BY` tidak bisa diparameterisasi → whitelist.
- **Lokasi:** `WHERE` di `SELECT` paling umum; bisa juga `UPDATE`,
  `INSERT`, nama tabel/kolom, `ORDER BY`, body JSON/XML.
- **Second-order:** payload disimpan aman, dieksekusi saat dibaca kembali
  di request lain.

## Metodologi langkah-demi-langkah

### 0. Deteksi (tiap entry point)
1. Kirim `'` → cari error/anomali.
2. Kirim sintaks yang bernilai sama vs beda dari nilai asli → cari
   perbedaan sistematis di respons.
3. `OR 1=1` vs `OR 1=2` (hati-hati: bisa sampai ke UPDATE/DELETE).
4. Time-delay dan OAST bila respons tidak membedakan.

### 1. Tentukan jenisnya
- Hasil query tampil di halaman → **UNION**.
- Respons beda tapi data tidak tampil → **blind boolean** (conditional
  response) atau **blind error** (conditional error 500).
- Tidak ada perbedaan sama sekali → **blind time** atau **OAST**.

### 2. UNION attack
1. Jumlah kolom: tambah `NULL` satu per satu sampai tidak error
   (atau `ORDER BY n` sampai error).
2. Kolom yang tampil: ganti `NULL` dengan string sampai muncul di halaman.
3. Fingerprint DB dari sintaks yang jalan (versi: Oracle `v$version`,
   MSSQL/MySQL `@@version`, PostgreSQL `version()`).
4. Daftar tabel/kolom: `information_schema.tables` / `.columns`
   (Oracle: `all_tables` / `all_tab_columns`).
5. Ekstrak: `' UNION SELECT username, password FROM users--`.

### 3. Blind (ekstraksi per karakter)
- Boolean: `... AND SUBSTR(password,1,1)='a'` → respons beda bila benar.
- Error: `CASE WHEN (kondisi) THEN TO_CHAR(1/0) ELSE NULL END` → 500
  hanya bila benar (per DB lihat cheat sheet).
- Time: `IF(kondisi, SLEEP(10), 'a')` / `pg_sleep(10)` / `WAITFOR DELAY`.
- OAST: picu DNS ke Burp Collaborator; data bisa ikut di subdomain.
- Cari panjang dulu (`LENGTH(password)>N`, binary search), lalu ekstrak
  per karakter; otomatisasi dengan Intruder Sniper/Cluster Bomb.

### 4. Konfirmasi dari EFEK
- Data tabel lain benar-benar terbaca di respons, atau password admin
  benar-benar terekstrak dan bisa dipakai login.
- Error saja bukan bukti eksploitasi penuh — lanjutkan sampai data keluar.

## Cheat sheet ringkas (per DB)
- Concat: Oracle/PG `||`; MSSQL `+`; MySQL spasi/`CONCAT()`.
- Komentar: `--` (MySQL butuh spasi: `-- `), `#` (MySQL), `/* */`.
- Delay: Oracle `dbms_pipe.receive_message(('a'),10)`; MSSQL
  `WAITFOR DELAY '0:0:10'`; PG `pg_sleep(10)`; MySQL `SLEEP(10)`.
- Bypass filter: ubah case (`SeLeCT`), inline comment ganti spasi
  (`SELECT/**/x`), MySQL versioned comment (`/*!SELECT*/`).
- Batched query: Oracle TIDAK dukung; MSSQL/PG dukung `;`.

## Lab PortSwigger — urutan latihan
Apprentice: WHERE clause hidden data → login bypass → UNION jumlah kolom
→ UNION kolom tampil → UNION ambil tabel lain → UNION banyak kolom →
Blind conditional response → Blind conditional error → Blind time delay →
Blind OAST → Visible error → Second-order → konteks JSON/XML → filter
bypass. Practitioner/Expert: lanjutan blind + filter + OAST exfil.

## TERHALANG
Lab nyata butuh sesi laptop bos (Burp Suite + browser). Metodologi ini
cukup untuk memahami write-up SQLi dan menyiapkan sesi lab berikutnya.

## File
- Catatan: `~/workspace/riset/catatan-sql-injection-portswigger.md`
- Sumber: https://portswigger.net/web-security/sql-injection dan
  https://portswigger.net/web-security/sql-injection/cheat-sheet
