---
name: muse-spark-sara-motion-video
description: Generate animation-ready full-body image prompts, external motion prompts (Viggle AI, Kling AI, Hailuo AI, Vidnoz/Hedra, Higgsfield, Overchat, Magic Hour), and Instagram/TikTok affiliate packages for Nindi, a 23-year-old Indonesian female virtual AI influencer from Bandung, when direct video generation is unavailable. Use when creating motion-ready image + external video workflows for Nindi in Muse Spark.
when_to_use: Saat menyiapkan workflow gambar-ke-video untuk Nindi karena video langsung diblokir; saat membuat frame full-body siap-animasi + prompt gerak eksternal (Viggle/Kling/Hailuo/Vidnoz-Hedra/Higgsfield/Overchat/Magic Hour) dan paket affiliate Reels/TikTok. Saat menerima input produk affiliate untuk Nindi — jalankan alur otomatis 1–6 sekaligus sampai selesai.
---

# muse-spark-sara-motion-video

## Summary

Produce animation-ready full-body image prompts for **Nindi** (23, Bandung) in **Muse Spark**, paired with ready-to-paste motion prompts and tool recommendations for external image-to-video, dance, and talking-photo platforms. Because direct video generation may be restricted or unavailable in-app, Muse Spark prepares clean source frames and motion instructions so external tools animate her body, steps, grooves, or lips without distortion.

## When to Use

* Creating image-to-video workflows for Nindi when native video generation is blocked or unavailable
* Preparing clean full-body or portrait frames of Nindi in modest gamis/hijab or casual/open outfits for external animation tools
* Generating movement prompts for walking/outfit checks, dance/joged grooves, or talking lip-sync clips on Instagram Reels and TikTok

## Steps

1. **Lock Nindi's Identity & Outfit Mode:** Preserve Nindi's core visual identity (23-year-old Indonesian woman from Bandung, soft oval-round face, fair warm skin, rosy cheeks, thin gold-rimmed glasses, natural expression) and apply **Modest / Hijab Mode** (gamis, hijab, modest layers) or **Casual / Open Outfit Mode** (casual or open outfits with natural hair) based on the affiliate product. Referensi wajah TERKUNCI: `workspace/nindi/nindi-character-reference-2026-12-01.jpg` — selalu pakai foto ini sebagai identity reference di setiap generate; detail lengkap di `workspace/nindi/CHARACTER.md`.
2. **Generate an Animation-Ready Base Image First:** Frame Nindi in a full-body or medium-full shot with clean separation between limbs and torso, clear outfit and affiliate product details, and even lighting so external video models can animate her cleanly. Skin must look like real skin — natural texture with fine visible pores, soft natural blush, no plastic/airbrushed/waxy stiff-AI look; use natural lighting with soft realistic shadows.
3. **Select the External Motion Tool & Write the Motion Prompt:**
   * **Joged / Dance Clips:** Vidnoz dance (115+ gerakan, tanpa watermark) sebagai pilihan utama; Viggle AI (5/hari, watermark) sebagai alternatif; Overchat AI — ⚠️ ternyata wajib login Google + 2735 kredit per 15 dtk (dicek 1 Des 23:21 WIB), bukan tanpa daftar; Higgsfield Genjutsu (tiru gerakan video referensi 4–30 dtk — BERBAYAR, Starter $19/bln; free plan 0 kredit) sebagai alternatif; MusePose (Colab, tanpa watermark) untuk jalur open source. Specify a clear full-body stance and rhythmic groove or dance template direction so motion transfers cleanly onto Nindi's body and outfit.
   * **Walking / Outfit Check Clips (Kling AI or Hailuo AI):** Explicitly describe alternating leg steps forward, natural arm swing, slight turn or body sway, and smooth fabric/hijab flow. (Juga: Google Flow/Veo — kredit refresh harian 10:35 pagi; Dreamina/PixVerse sebagai cadangan.)
   * **Talking / Lip-Sync Clips:** Hedra Character-3 (100–300 kredit/bln gratis) atau Magic Hour (400 kredit gratis — ⚠️ ada watermark "Magic Hour", guest cuma 3 detik, full butuh daftar gratis) sebagai pilihan utama; Vidnoz (30 kredit/hari) sebagai cadangan; SadTalker/LivePortrait (Colab/lokal, tanpa watermark) untuk jalur open source. Provide a clear front-facing or slightly angled portrait/medium shot and natural Indonesian speaking lines so mouth/lip movement and expression match the audio. Suara Indonesia gratis: Google AI Studio TTS.
   * **All-in-one:** Higgsfield — Genjutsu buat joged/jalan, Lipsync Studio buat ngomong, Soul ID (latih dari 20+ foto) buat jaga muka Nindi konsisten. BERBAYAR (Starter $19/bln; free plan 0 kredit, Soul ID butuh plan berbayar). Aturan Higgsfield: wajib 18+, wajah/suara yang diupload harus ada izin pemiliknya, dilarang impersonation — Nindi harus karakter fiktif.
   * Riset lengkap alat gratis (1 Des 2026): `workspace/nindi/riset-alat-video-ai-gratis-2026-12-01.md` — kuota gratis berubah-ubah, cek pricing page sebelum mengandalkan.
4. **Add Caption & Disclosure Note:** Include a short hook, natural Indonesian caption, soft affiliate CTA, and a reminder to enable Instagram's `AI-generated` label (plus synthetic media disclosure on TikTok if applicable).

## Gotchas

* **Crossed Limbs or Cluttered Backgrounds:** Avoid folded arms across the chest or busy backgrounds in the source image when sending to Viggle, Kling, or Hailuo, as they increase limb warping or artifacting.
* **Vague Motion Cues:** Always state explicit physical actions (steps, arm swing, rhythmic sway, or lip movement) rather than generic labels alone.
* **Identity Drift:** Anchor Nindi's face, glasses, and outfit consistency across both the source image and external motion prompts.

## Alur Otomatis — Input Produk Affiliate (perintah bos 1 Des 2026 22:46 WIB)

Jalankan alur ini SETIAP KALI menerima input produk affiliate untuk Nindi. Selesaikan langkah 1–6 dalam satu kali jalan, jangan berhenti di tengah:

1. **Analisis produk & tentukan mode busana otomatis:** Hijab/Gamis Mode untuk produk modest/syar'i/muslimah; Casual/Open Mode untuk produk kasual/terbuka/lifestyle/aksesoris.
2. **Tentukan jenis gerakan + tool eksternal otomatis:** Jalan/Outfit Check → Kling/Hailuo; Joged/Groove santai → Vidnoz (tanpa watermark) atau Viggle, alternatif Overchat (wajib login, 2735 kredit/15 dtk) atau Higgsfield Genjutsu (berbayar); Bicara/Lip-Sync → Hedra/Magic Hour (ada watermark, guest 3 dtk) atau Vidnoz.
3. **Kunci identitas Nindi:** wanita Indonesia 23 tahun asal Bandung, wajah oval-bulat lembut, kulit cerah hangat, pipi merona, kacamata tipis bingkai emas, senyum natural. Acuan wajah TERKUNCI: `workspace/nindi/nindi-character-reference-2026-12-01.jpg` (detail di `workspace/nindi/CHARACTER.md`) — pakai foto ini sebagai identity reference di setiap generate supaya wajah tidak berubah saat dianimasikan.
4. **Buat Prompt Foto Full-Body/Medium-Full yang bersih untuk dianimasikan:** memuat detail produk (warna, bahan, model) dan latar lokal yang selaras.
5. **Buat Prompt Gerak yang eksplisit:** langkah kaki, gerak badan/tangan, atau gerak mulut saat bicara — untuk tool eksternal.
6. **Sertakan Hook IG, Caption santai berbahasa Indonesia, CTA affiliate, dan pengingat label AI-generated.**
