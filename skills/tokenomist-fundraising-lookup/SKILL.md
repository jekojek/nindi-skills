Diadaptasi dari tokenomist-ai/tokenomist-cli (MIT).

---
name: tokenomist-fundraising-lookup
description: Menilai ronde fundraising, investor, dan valuasi sebuah token — siapa yang investasi, di harga berapa, dan berapa untungnya sekarang. Dipakai saat mengukur tekanan jual investor dan kualitas dukungan proyek.
when_to_use: Saat mencari tahu siapa yang berinvestasi di sebuah token, di valuasi/harga berapa ronde-ronde itu terjadi, atau seperti apa portofolio seorang investor.
---

# Metode: Lookup Fundraising

> **Catatan adaptasi:** Skill aslinya membutuhkan TOKENOMIST_API_KEY (gratis/berbayar tidak jelas dari dokumen) dan CLI `tok`; bagian API itu TIDAK dipasang. File ini hanya metodenya: cara membaca dan menilai data unlock/emisi/alokasi/fundraising yang sudah didapat dari sumber publik.

## Data yang dibutuhkan

Untuk satu token, kumpulkan dari sumber publik (CryptoRank, Crunchbase, pengumuman proyek, Tokenomist):

- **Total amount raised** (USD) di semua ronde.
- Per ronde: **nama ronde** (Seed, Series A, dst.), **amount raised**, **valuasi**, **price per token**, **tanggal**, dan **daftar investor**.
- **Investor released percentage** — berapa persen alokasi investor yang sudah terbuka.
- Untuk investor tertentu: **daftar token di portofolionya**, apakah dia **lead investor** di tiap ronde, dan ukuran ronde yang diikutinya.

## Metrik kunci

### 1. Price per token investor vs harga pasar sekarang (investor ROI)

- Hitung: **harga pasar sekarang ÷ price per token ronde** = kelipatan (multiple) investor.
- **Multiple > 10×** (mis. seed di $0,01, sekarang $0,15) = investor sangat untung; insentif menjual saat unlock sangat tinggi.
- **Multiple < 1×** (harga sekarang di bawah harga ronde terakhir) = investor rugi di atas kertas; tekanan jual lebih rendah, tapi juga sinyal proyek dinilai pasar lebih rendah dari valuasi fundraising-nya.
- Bandingkan per ronde: investor seed biasanya dapat harga jauh lebih murah daripada investor Series A/B — tekanan jual terbesar datang dari ronde paling awal.

### 2. Investor released percentage

- **Tinggi (> 80%)** = sebagian besar token investor sudah terbuka; overhang investor di masa depan kecil.
- **Rendah (< 30%)** = sebagian besar token investor masih terkunci; tekanan jual masih di depan — cek tanggal unlock-nya (skill tokenomist-unlock-analysis).

### 3. Progresi valuasi antar ronde

- Valuasi naik dari ronde ke ronde (Seed → A → B) = trajektori pendanaan sehat, kepercayaan investor bertumbuh.
- Valuasi ronde terakhir **turun** (down round) atau datar lama = sinyal masalah; pasar mungkin menilai proyek lebih rendah dari valuasi terakhirnya.
- **Valuasi ronde terakhir vs market cap sekarang**: kalau market cap jauh di bawah valuasi ronde terakhir, investor terakhir sedang rugi — mereka mungkin menahan (menunggu) atau justru menjual untuk memotong kerugian.

### 4. Kualitas dan konsentrasi investor

- **Investor ternama** (VC besar, reputasi panjang) = sinyal kualitas dan dukungan lanjutan; tapi bukan jaminan — VC besar juga menjual.
- **Lead investor** di sebuah ronde biasanya paling berkomitmen (dan paling besar alokasinya); cek portofolionya — apakah dia juga lead di banyak proyek sejenis (spesialisasi) atau sekadar ikut-ikutan.
- **Konsentrasi**: satu investor memegang porsi sangat besar dari satu ronde = risiko dump terpusat saat unlock-nya tiba.

## Cara menilai (langkah kerja)

1. **Susun tabel ronde**: tanggal, jumlah raised, valuasi, price per token, investor utama.
2. **Hitung multiple investor per ronde** terhadap harga pasar sekarang.
3. **Cek investor released percentage** — berapa overhang investor yang masih tersisa.
4. **Lihat portofolio investor kunci**: investor yang sama muncul di banyak proyek bagus = sinyal positif; investor yang portofolionya banyak proyek mati = hati-hati.
5. **Silangkan dengan jadwal unlock** (skill tokenomist-unlock-analysis): ronde dengan multiple tinggi + unlock dekat = kombinasi tekanan jual paling kuat.

## Peringatan penting

- **Data fundraising sering tidak lengkap.** Ronde privat mungkin tidak diumumkan, harga per token kadang tidak dipublikasikan. Sebutkan apa yang tidak diketahui.
- **Valuasi ≠ market cap.** Valuasi ronde dihitung dari fully diluted valuation (FDV) atau dari harga × total supply, bukan dari market cap beredar — jangan bandingkan langsung tanpa menyesuaikan basisnya.
- **Investor besar ≠ tidak menjual.** Bahkan VC ternama menjual saat unlock; yang membedakan adalah mereka cenderung menjual bertahap (OTC, bertahap) daripada dump sekaligus — tetap tekanan, tapi lebih tersebar.
- **Harga per token ronde awal bisa menyesatkan** kalau ada perubahan tokenomics (redenominasi, perubahan supply) setelah ronde itu.

## Kesimpulan yang bisa ditarik

- Multiple investor awal tinggi + released % rendah + unlock dekat → **tekanan jual investor tinggi**.
- Released % tinggi + harga sekarang di bawah harga ronde terakhir → **overhang investor kecil; investor terakhir justru "tersangkut"**.
- Ronde terakhir di valuasi jauh di atas market cap sekarang → **hati-hati: pasar menilai proyek lebih rendah dari investor terakhirnya**.
- Untuk lomba forecasting token-radar-01: multiple investor seed/awal dan investor released % adalah dua angka fundraising yang paling berguna sebagai sinyal tekanan jual.
