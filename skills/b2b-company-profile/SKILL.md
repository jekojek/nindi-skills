---
name: b2b-company-profile
description: Menghasilkan dokumen Company Profile B2B berstandar internasional (PDF, Slide Deck, atau HTML) melalui riset kompetitor, audit spesifikasi teknis, dan orkestrasi sub-agen paralel di Muse Spark.
---

# B2B Company Profile Architect (Muse Spark Edition)

## Prinsip Utama
1. **Zero-Hallucination Policy:** Buyer B2B melakukan verifikasi ketat terhadap kapasitas, legalitas, dan spesifikasi teknis. Jangan pernah mengarang angka MOQ, kapasitas bulanan, kadar spesifikasi (misal: ash content, moisture, calorie), atau nomor sertifikasi. Tandai data yang belum ada dengan `[DATA REQUIRED: ...]`.
2. **Parallel Sub-Agent Execution:** Gunakan mode *Contemplating* (penalaran paralel) untuk membagi tugas riset, penyusunan *copy*, dan pembuatan kode layout secara bersamaan.
3. **Actionable Deliverable:** Jangan hanya berhenti pada draf teks. Gunakan lingkungan eksekusi (Muse Secure VM / Terminal) untuk mengonversi hasil akhir menjadi file siap pakai (`.pdf`, `.pptx`, atau `.html`).

---

## Alur Kerja Eksekusi

### Langkah 1: Audit Data & Gap Analysis (Wajib di Awal)
Pindai semua dokumen, catatan, atau *file* yang dilampirkan pengguna (katalog, *price list*, NIB/legalitas, hasil uji lab/COA). Ekstrak ke dalam 6 pilar B2B:
1. **Entity & Legal Credibility:** Nama badan usaha, tahun berdiri, lokasi operasional/pabrik, dan izin ekspor/usaha.
2. **Core Value Proposition:** Masalah rantai pasok apa yang diselesaikan bagi *buyer* (misal: konsistensi kualitas, harga langsung dari sumber, atau kepatuhan regulasi).
3. **Technical Product Matrix:** Daftar produk beserta parameter teknis terukur, opsi pengemasan (*packaging* & *private label/OEM*), dan kapasitas suplai bulanan.
4. **Quality Control & Compliance:** Standar inspeksi pra-pengiriman (misal: surveyor pihak ketiga), sertifikasi, dan kepatuhan keamanan pengiriman.
5. **Logistics & Commercial Terms:** Pelabuhan muat (*port of loading*), *Incoterms* yang didukung (FOB, CIF, CNF), MOQ, kebijakan sampel, dan skema pembayaran (T/T, L/C).
6. **Direct Decision-Maker Contact:** Nama PIC, jabatan, WhatsApp Business, email korporat, dan situs web.

*Jika lebih dari 2 pilar krusial kosong, ajukan maksimal 4 pertanyaan klarifikasi singkat kepada pengguna sebelum melangkah ke Langkah 2.*

---

### Langkah 2: Orkestrasi Sub-Agen Paralel
Jalankan 3 alur kerja berikut secara paralel:
- **Sub-Agent A (Market & Competitor Positioning):** Gunakan *web search* untuk memetakan standar penawaran kompetitor di industri dan negara tujuan target pengguna. Rumuskan 3–4 keunggulan pembeda (*USP*) yang berbasis bukti.
- **Sub-Agent B (B2B Copywriting & Localization):** Tulis narasi profil perusahaan dalam bahasa target (default: Bahasa Inggris bisnis B2B yang tegas, ringkas, dan berorientasi pada mitigasi risiko *buyer*). Ubah fitur mentah menjadi jaminan bisnis.
- **Sub-Agent C (Visual & Layout Builder):** Rancang struktur dokumen 8–10 halaman/slide. Siapkan skrip HTML/CSS (untuk konversi ke PDF via WeasyPrint/Browser) atau skrip Python (`python-pptx`) agar hasilnya langsung berbentuk dokumen visual yang rapi dengan tabel spesifikasi yang mudah dipindai.

---

### Langkah 3: Struktur Wajib Output B2B
Pastikan dokumen final memuat urutan bagian berikut:
1. **Halaman 1 — Cover:** Nama Perusahaan, Tagline Industri (1 kalimat tajam), Visual Utama, dan Tahun Edisi.
2. **Halaman 2 — Corporate Overview & Governance:** Profil singkat, infrastruktur operasional, dan komitmen kepatuhan bisnis.
3. **Halaman 3 — Why Partner With Us:** 4 pilar keunggulan kompetitif dengan metrik pendukung (kapasitas, *lead time*, kontrol kualitas).
4. **Halaman 4–6 — Product Portfolio & Technical Specifications:** Tabel spesifikasi teknis per kategori produk, varian ukuran/grade, dan opsi kemasan (Plain vs. OEM/Custom Branding).
5. **Halaman 7 — End-to-End Quality Assurance & Supply Chain:** Diagram alur kerja mulai dari *raw material sourcing*, produksi, uji laboratorium/inspeksi, hingga *container loading*.
6. **Halaman 8 — Commercial Terms & Next Steps:** Tabel ringkasan MOQ, *Incoterms*, *Payment Terms*, prosedur permintaan sampel (*free sample policy*), dan kontak langsung tim ekspor/sales.

---

### Langkah 4: Validasi Akhir (Self-Check)
Sebelum menyerahkan file ke pengguna, verifikasi:
- Apakah semua tabel spesifikasi sejajar dan mudah dibaca di layar maupun saat dicetak?
- Apakah klaim kualitas didukung oleh proses QC yang jelas?
- Apakah file hasil render (`.pdf` atau `.pptx`) sudah tersimpan dan dapat diakses pengguna?
