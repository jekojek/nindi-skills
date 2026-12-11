Diadaptasi dari transilienceai/communitytools (MIT).
---
name: injection
description: Pengujian kerentanan injeksi dalam scope bug bounty — SQL, NoSQL, OS Command, SSTI, XXE, dan LDAP/XPath injection, dari deteksi sampai bukti PoC.
when_to_use: Dipakai saat menguji input aplikasi web (parameter, header, cookie, field JSON) untuk kerentanan injeksi dalam scope program bug bounty resmi.
---

# Injection

> **Guard scope — baca dulu:** Hanya uji target dalam scope program bug bounty resmi / sistem yang nindi diizinkan uji. Jangan scan atau uji target di luar scope. Whitehat legal saja: jangan mencuri data, jangan merusak, jangan minta kredensial. Uji injeksi hanya dengan payload deteksi minimal dan ekstraksi terbatas yang cukup untuk membuktikan kerentanan — jangan mengunduh/mengeksfiltrasi data pengguna asli, jangan menghapus atau mengubah data, jangan menjalankan perintah destruktif di server target.

Uji kerentanan injeksi di semua vektor input. Mencakup SQL, NoSQL, Command, SSTI, XXE, dan LDAP injection.

## Teknik

| Jenis | Vektor kunci |
|------|-------------|
| **SQL Injection** | In-band (union, error), Blind (boolean, time), Out-of-band |
| **NoSQL Injection** | Operator injection, JavaScript injection, aggregation pipeline |
| **Command Injection** | Separator perintah OS, teknik blind, out-of-band |
| **SSTI** | Deteksi template engine, sandbox escape, rantai RCE |
| **XXE** | Entity expansion, SSRF via XXE, blind XXE, parameter entities |
| **LDAP/XPath** | Manipulasi filter, authentication bypass |

## Workflow

1. Identifikasi titik injeksi (parameter, header, cookie, field JSON).
2. Deteksi jenis injeksi dengan probe minimal.
3. Eksploitasi dengan payload yang sesuai konteks.
4. Eskalasi (ekstraksi data, RCE, baca file) — secukupnya untuk bukti.
5. Tangkap bukti dan tulis PoC.

## Decision Tree — pilih keluarga dari fingerprint

| Fingerprint | Keluarga | Mulai dari |
|---|---|---|
| Form login / klausa WHERE + respons terlihat | SQL auth-bypass, union-based | Tautologi + hitung kolom UNION |
| Error SQL verbose terlihat di respons HTTP | SQL error-based | CAST/CONVERT untuk membocorkan data |
| Respons berbeda berdasarkan boolean injeksi (tanpa error) | SQL boolean-blind | Boolean oracle + ekstraksi char-by-char |
| Tanpa perbedaan boolean, tanpa error, tanpa UNION | SQL time-based-blind | Oracle timing `SLEEP`/`pg_sleep`/`WAITFOR` |
| Query async / tanpa channel in-band | SQL out-of-band | Exfil DNS/HTTP via Collaborator |
| Input tersimpan lalu digabung tanpa aman | SQL second-order | Daftarkan payload + picu path kedua |
| Dukungan multi-statement (MSSQL/PG) | SQL stacked-queries | `;`-stacked INSERT/UPDATE/EXEC |
| WAF memblokir payload langsung | SQL WAF-bypass | Encoding, komentar, keyword nesting |
| Filter tersembunyi (mis. `published=1`) ditambahkan | SQL where-clause-filter-bypass | Tautologi OR untuk meniadakan filter |
| Header (User-Agent, X-Forwarded-For) mengalir ke query | SQL header-injection | Semprotkan marker ke semua custom header |
| Body JSON MongoDB `db.users.find(req.body)` | NoSQL mongo-operator-injection | `$ne`, `$gt`, `$regex` |
| Predikat JavaScript `$where` MongoDB | NoSQL mongo-where-jsinjection | Boolean blind dengan penutup `||'a'=='b` |
| String-concat MongoDB ke query | NoSQL mongo-syntax-injection | Tautologi cermin SQLi `' OR '1'='1` |
| Endpoint aggregate/pipeline MongoDB | NoSQL mongo-aggregation-pipeline | `$lookup` lintas koleksi, `$function` JS |
| Parser form `[bracket]` URL-encoded | NoSQL mongo-type-confusion | `password[$ne]=` menjadi `{$ne:""}` |
| SSRF yang mengizinkan `gopher://` | NoSQL redis-ssrf-gopher | Gopherus → webshell / SSH key / cron |
| Apache Cassandra di 9042 | NoSQL cassandra-cql | Kredensial default + UDF Java RCE |

**Referensi per-DBMS setelah keluarga teridentifikasi**: MySQL/MariaDB, PostgreSQL, Microsoft SQL Server, Oracle — masing-masing punya varian sintaks sendiri.

## Prinsip Sequencing

1. **Deteksi dulu, baru pilih kelas.** Semprotkan `'`, `"`, `1+1`, `{"$ne":""}`, `' OR '1'='1`. Amati perubahan bentuk respons sebelum berkomitmen pada satu teknik.
2. **In-band sebelum out-of-band.** UNION/error-based mengungkap data dalam satu request; blind butuh ratusan. Selalu konfirmasi apakah output terlihat sebelum fallback ke time-based.
3. **Fingerprint DBMS sebelum ekstraksi.** `@@version`, `version()`, `banner FROM v$version` — mengetahui dialek menghemat puluhan payload gagal.
4. **Uji SEMUA parameter, termasuk header.** Filter tersembunyi (`published=1`) dan header yang dicatat analytics (User-Agent → DB) adalah permukaan yang paling sering terlewat dan paling bernilai.
5. **Baca source code sebelum eksploitasi.** Bila bisa diakses, string query dan konteks sekitarnya lebih berharga dari 100 probe blind.
6. **Serangan time-based single-thread.** Concurrency default menghancurkan oracle timing — selalu batasi concurrent = 1.
7. **Encoding mengubah byte; libinjection memeriksa bentuk.** WAF modern memakai parser semantik — trik encoding gagal. Mutasi STRUKTUR query (mis. `SE/**/LECT`, alias `&&`) saat byte saja tidak cukup.
8. **Operator injection lebih umum dari syntax injection di MongoDB.** Kode Mongoose/Node modern memakai object query (operator injection bekerja) lebih dari string query.

## Gotcha Lintas Teknik

- MySQL `--` butuh spasi di akhir (`-- `) atau pakai `#`. `--` telanjang adalah operator pengurangan.
- Oracle SELECT butuh `FROM dual` untuk query literal.
- Stacked query biasanya dimatikan di MySQL/Oracle. Hanya MSSQL dan PostgreSQL yang native mendukung statement `;`. Uji dulu sebelum mengandalkan `;`.
- `secure_file_priv` memblokir MySQL `INTO OUTFILE` walau punya privilege FILE. Cek `SHOW VARIABLES LIKE 'secure_file_priv';` dulu.
- `xp_cmdshell` butuh sysadmin atau hak sp_configure di MSSQL, dan defaultnya nonaktif.
- PostgreSQL `COPY ... TO PROGRAM` butuh SUPERUSER (atau role `pg_execute_server_program` di PG13+).
- MongoDB `$where` nonaktif di MongoDB ≥ 4.4 secara default. Operator injection (`$ne`, `$regex`) tetap bekerja.
- `mongo-sanitize` menghapus key berawalan `$`. Bila diblokir di middleware, alihkan ke syntax injection di konteks string (jarang).
- Library validasi skema (Joi, Yup, Zod) menangkap type mismatch sebelum query jalan. Cari route yang tidak tervalidasi (API admin, endpoint internal).
- Beberapa app memakai `String(input)` yang memaksa objek menjadi `[object Object]`, merusak operator injection. Konfirmasi perilaku runtime, bukan hanya source.
- **Kredensial default masih ada** — `cassandra:cassandra`, `redis:` (tanpa auth), `mongo` (tanpa auth di versi awal). Selalu coba default sebelum injeksi — sebagai TEMUAN, bukan untuk dipakai masuk.
