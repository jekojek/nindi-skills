# Skill: PortSwigger Cross-Site Scripting (XSS)

## Nama
`portswigger-xss` — metodologi XSS (PortSwigger Web Security Academy),
dipelajari 11 Des 2026. Lanjutan `portswigger-idor`, `portswigger-auth`,
`portswigger-sqli`. Level PEMULA; jangan klaim profesional sebelum lab
XSS selesai dikerjakan sendiri. Hanya lab + target scope izin tertulis.
Catatan: `~/workspace/riset/catatan-xss-portswigger.md`.

## Kapan dipakai
- Latihan lab PortSwigger topik XSS; menilai pantulan input di aplikasi.
- Menyiapkan laporan bounty XSS (wajib bukti eksekusi, bukan pantulan).

## Tiga jenis
- **Reflected**: payload dari request ini, dipantulkan di respons ini;
  korban membuka URL jebakan.
- **Stored**: payload disimpan (DB/komentar/log/email yang ditampilkan),
  jalan untuk tiap pengunjung. Dampak terbesar.
- **DOM-based**: source tak tepercaya (umumnya URL/`location`) ditulis JS
  halaman ke sink (`innerHTML`, `eval`, `document.write`, `setTimeout`
  string); data tak perlu ke server, log bisa bersih.

## Metodologi
1. String unik alfanumerik ke tiap entry point.
2. Temukan semua lokasi kemunculan kembali (respons / DOM via DevTools).
3. Tentukan KONTEKS tiap lokasi (HTML, atribut berkutip/tidak, JS string,
   href) — konteks menentukan payload.
4. Buktikan eksekusi: `alert(document.domain)`; iframe cross-origin
   Chrome ≥92 blokir alert → pakai `print()`.
5. DOM: petakan source→sink (Burp DOM Invader); source non-URL dan sink
   non-HTML hanya ketemu via review kode JS.

## Pertahanan & celah
- Encode output SESUAI KONTEKS = pertahanan utama; filter input ketat;
  `Content-Type` + `nosniff`; CSP lapis terakhir (bisa dilewati, mis.
  `form-action` hilang → form hijacking/dangling markup curi CSRF token
  walau script diblokir).

## Aturan laporan
Pantulan tanpa eksekusi BUKAN temuan. Sebutkan konteks, jenis, dan korban
yang terkena. TERHALANG lab nyata: sesi laptop bos (Burp + browser).
