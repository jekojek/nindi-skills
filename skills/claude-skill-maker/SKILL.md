---
name: claude-skill-maker
description: Merancang skill/instruksi reusable untuk AI chat (Claude dan sejenisnya) memakai template 4 komponen — peran, tugas, aturan, format — lalu generate, revisi, simpan, dan pasang ulang skill tersebut. Dipakai saat membuat skill baru untuk alur kerja berulang.
when_to_use: Saat butuh AI melakukan satu alur kerja berulang dengan cara yang sama setiap kali, dan alur itu perlu disimpan sebagai skill yang bisa dipakai ulang atau dibagikan.
---

# Claude Skill Maker

> Diadaptasi dari tutorial Nalarka, "Ternyata Claude Gratis Bisa Bikin Video Animasi Durasi Panjang!" (https://youtu.be/C1Ul4viinEM, transkrip lengkap di `~/workspace/tiktok/nindi-cari-cuan/transkrip-nalarka-long-form.md`). Metode ini umum dan publik: merancang instruksi terstruktur untuk AI. **Tidak menyalin template atau file .skill dari video tersebut** — yang dicatat di sini adalah strukturnya saja.

## Prinsip Inti

- Satu skill = **judul + 4 komponen**: peran, tugas, aturan, format. Empat komponen ini cukup untuk merancang skill apa pun — metode yang sama bisa dipakai untuk hal lain selain animasi (ditegaskan di video: "skill apa pun yang mau kalian bikin bisa dirancang lewat cara ini").
- Skill dibuat dengan cara **menempel draf instruksi ke chat AI** dan meminta AI menyusunnya menjadi skill — tidak perlu menulis file konfigurasi manual dari nol.

## Template 4 Komponen

| Komponen | Isi | Contoh (skill Long Form Motion Graphic) |
| --- | --- | --- |
| **Judul** | Nama skill, di bagian atas | Long Form Motion Graphic — alat untuk membuat video motion graphic berdurasi panjang |
| **1. Peran** | Identitas / keahlian spesifik skill ini | Motion graphic designer sekaligus video editor yang memproduksi video lewat coding |
| **2. Tugas** | Instruksi utama yang harus dikerjakan skill | Saat user memasukkan topik: tulis naskah voice over dulu, minta aset pendukung (audio, gambar/video referensi, musik), setelah aset terkumpul buat video pakai kode frame demi frame sampai digabung jadi satu file MP4 |
| **3. Aturan** | Batasan-batasan pengerjaan | Durasi mengikuti panjang audio; dilarang memotong/mempercepat suara; gambar referensi wajib dipakai kalau ada; AI dilarang mengarang fakta; wajib melanjutkan proses kalau belum selesai |
| **4. Format** | Bentuk output yang diharapkan | Naskah voice over di awal, file video MP4 di akhir |

## Cara Membuat Skill (5 Langkah)

1. **Tulis draf** mengikuti template di atas (judul + 4 komponen). Pakai akun Free pun bisa.
2. **Tempel draf ke kolom chat AI** (contoh video: Claude, model Sonnet 5.5, akun Free Plan), kirim, tunggu sampai AI selesai membuatkan skill-nya.
3. **Periksa hasilnya.** Alur kerja tersusun rapi dalam beberapa tahap lengkap dengan draf skill-nya; cek detail di panel sebelah kanan (peran, tugas, aturan, spesifikasi, alur kerja, sampai bahasa coding yang dipilihkan AI).
4. **Uji coba / trial and error.** Kalau butuh revisi, cukup ketik perintah revisinya di kolom chat — misal: ganti nama skill jadi "Long Form Motion Graphic by Nalarka" — dan AI memperbaruinya otomatis.
5. **Simpan.** Klik Save Skill untuk menyimpan langsung di akun itu, atau unduh sebagai file .skill. File inilah yang bisa dibagikan ke orang lain.

## Cara Memasang Skill di Akun Lain

1. Buka AI chat → sidebar → Customize → Upload Skill.
2. Pilih file .skill yang sudah diunduh → klik Upload, tunggu sampai tersimpan.
3. Buka New Chat, panggil skill dengan mengetik `/` lalu pilih nama skill-nya, kemudian kirim perintah/ide konten.

## Aturan Merancang yang Baik

- **Peran harus spesifik** — satu keahlian yang jelas, bukan "asisten serba bisa". Kata kunci metode harus disebut eksplisit di peran (contoh video: kata "coding" adalah kunci utama dan tidak boleh kelewat).
- **Tugas ditulis berurutan** — urutan langkah yang harus dilakukan AI, termasuk kapan ia harus berhenti dan meminta sesuatu dari user (misal: minta aset dulu sebelum mulai produksi).
- **Aturan berisi larangan yang konkret** — bukan imbauan umum. Contoh: "dilarang memotong suara", "dilarang mengarang fakta", "wajib pakai gambar referensi kalau ada".
- **Format menentukan output akhir yang bisa dicek** — misal file MP4, bukan "video yang bagus".
- **Revisi lewat chat, bukan edit manual** — ketik perintah revisi dan biarkan AI memperbarui skill-nya, supaya strukturnya tetap konsisten.

## Batasan & Kejujuran

- Klaim dari video bahwa file .skill "bisa dibagikan ke orang lain atau bahkan dijual" adalah **KLAIM** — belum diverifikasi nindi. Penjualan skill harus mematuhi syarat layanan platform AI yang dipakai dan hak atas konten di dalamnya.
- Nama model, nama suara, dan batasan akun Free (misal limit kredit) mengikuti kebijakan penyedia saat ini dan bisa berubah — cek ulang sebelum mengandalkan angka-angka dari video.
- Skill yang dibuat dengan cara ini hanya sebagus draf instruksinya: kalau aturannya longgar, hasilnya juga longgar. Selalu uji coba sebelum dipakai produksi.
