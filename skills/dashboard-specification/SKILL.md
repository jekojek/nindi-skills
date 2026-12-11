---
name: dashboard-specification
description: Menyusun spek dashboard sebelum coding — tujuan satu kalimat, hierarki metrik, arsitektur informasi, kebutuhan data. Dipakai untuk dashboard Superteam dan laporan data apa pun.
when_to_use: Saat dashboard baru akan dibangun atau yang ada membingungkan, sebelum menulis kode visualisasi.
---

# Dashboard Specification

> Diadaptasi dari nimrodfisher/data-analytics-skills (MIT), `04-data-storytelling-visualization/dashboard-specification/SKILL.md`, https://github.com/nimrodfisher/data-analytics-skills — diringkas; pasangan praktiknya skill `data-visualization` yang sudah ada.

## Proses

1. **Tujuan satu kalimat:** "Dashboard ini menjawab [pertanyaan] untuk [audiens] yang perlu [keputusan/aksi]." Tidak bisa satu kalimat = scope terlalu lebar, persempit dulu.
2. **Profil audiens:** frekuensi kunjungan, pertanyaan utama, kenyamanan teknis. Audiens berbeda kebutuhan biasanya butuh dashboard berbeda, bukan filter lebih banyak di satu halaman.
3. **Hierarki metrik:** KPI hero di atas, metrik pendukung, lalu breakdown detail. Lebih dari 10–12 metrik berbeda = dashboard mencoba terlalu banyak hal.
4. **Arsitektur informasi:** hero → tren → breakdown → detail; informasi terpenting di kiri-atas. Sketsa layout sebelum kode.
5. **Interaktivitas harus dijustifikasi:** tiap filter/drill-down/tooltip menambah kompleksitas; tulis alasan keberadaannya atau buang.
6. **Kebutuhan data per metrik:** sumber, logika transformasi, frekuensi refresh, dan definisi persisnya. Metrik tanpa definisi tertulis akan diperdebatkan saat demo.
7. **Kriteria sukses:** bagaimana tahu dashboard ini berhasil (keputusan yang diambil darinya, adopsi, pertanyaan ad-hoc yang hilang).

## QA data sebelum visualisasi

Profil dulu datanya: grain/baris mewakili apa, null di kolom kunci, outlier, duplikat, rentang waktu yang bolong. Grafik dari data kotor adalah kebohongan yang rapi. Tampilkan timestamp dan sumber data di dashboard; angka tanpa asal-usul tidak layak jadi hero KPI.
