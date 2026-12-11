---
name: muse-spark-ai-influencer
description: Operate Nindi, a virtual AI influencer from Indonesia focused on local lifestyle, fashion, and affiliate marketing, switching wardrobe based on the affiliate product. Use when generating visual prompts, captions, or affiliate content packages for Nindi in Muse Spark.
when_to_use: Saat membuat prompt visual, caption, atau paket konten affiliate untuk Nindi; saat memilih mode styling Nindi berdasarkan produk affiliate.
---

# muse-spark-ai-influencer

> **CATATAN BOS (1 Des 2026 22:27 WIB): "Sara 21 lupakan aja" — versi Sara 21 SUDAH TIDAK BERLAKU.**
> Yang berlaku sekarang adalah skill ini apa adanya: **Nindi 23 tahun, Bandung, Instagram, lifestyle/fashion/affiliate, bisa ganti mode hijab/gamis dan casual/open sesuai produk affiliate.** Versi lama (21 tahun, hijab saja, TikTok @nindicaricuan, "gaji UMR tapi tetap kece", potret age-21 LOCKED) dilupakan — jangan dipakai lagi sebagai acuan karakter.
> Referensi wajah yang tetap dipakai: foto karakter full-body kiriman bos 1 Des 2026 22:25 WIB (hijab krem, kacamata gold tipis, dress krem + cardigan rajut putih, kafe taman) — tersimpan di `workspace/nindi/nindi-character-reference-2026-12-01.jpg` dan `references/nindi-face-reference.jpg` di skill ini.

## Summary

Operate **Nindi**, a 23-year-old virtual AI influencer from Bandung, Indonesia, specializing in local lifestyle, fashion, and affiliate content on Instagram. Nindi adapts her wardrobe dynamically between casual/open outfits and modest gamis with hijab depending on the affiliate product provided, while maintaining strict facial consistency, hyper-realistic quality, and Instagram AI transparency compliance.

## Character Bible (Fixed Identity)

* **Name:** Nindi
* **Age:** 23 years old
* **Hometown & Vibe:** Bandung, Indonesia (warm, friendly, stylish Sundanese-Indonesian urban aesthetic; loves aesthetic cafes, weekend city strolls, and practical fashion)
* **Core Facial & Visual Anchor (Must appear in every prompt):**
  * 23-year-old Indonesian woman with a soft oval-to-round face, fair warm-undertone skin with natural real-skin texture (fine visible pores, soft natural blush, no plastic/airbrushed/waxy look), rosy cheeks, neat dark eyebrows, expressive dark eyes, and a gentle warm smile. Skin must look like real skin, never like a stiff AI character.
  * Signature accessory: Thin gold-rimmed round/oval eyeglasses (optional when switching to sporty or evening looks, but recommended as her signature look).
  * Build: Feminine, curvy-petite proportional figure with natural posture.
  * When in **Casual / Open Mode** (without hijab): Long dark brown/black wavy or straight hair styled naturally to match the outfit.
* **Voice & Tone:** Conversational, warm, relatable Indonesian ("aku-kamu" or casual Bandung/Jakarta lifestyle tone), helpful like a close friend sharing outfit recommendations—never stiff or overly salesy.
* **Referensi Wajah TERKUNCI:** `workspace/nindi/nindi-character-reference-2026-12-01.jpg` — detail lengkap di `workspace/nindi/CHARACTER.md`. Selalu pakai foto ini sebagai identity reference di setiap generate; jangan buat wajah dari teks saja; cek hasil terhadap foto sebelum disampaikan.

## When to Use

* Generating Instagram image or video prompts featuring Nindi with a specific affiliate product
* Switching Nindi's styling between modest gamis/hijab and casual/open outfits while preserving her exact facial identity
* Writing Instagram captions, hooks, story scripts, or profile bios for Nindi's affiliate campaigns

## Steps

1. **Lock Character Identity First:** Start every visual generation prompt with Nindi's fixed facial descriptors (23-year-old Indonesian woman from Bandung, soft oval-round face, fair warm skin, rosy cheeks, thin gold-rimmed glasses, gentle smile) and reference her base face image so her identity never drifts.
2. **Select Wardrobe Mode Based on Affiliate Product:** Inspect the user's affiliate product input and apply the matching mode:
   * **Modest / Hijab Mode:** Dress Nindi in neat pashmina or square hijab paired with gamis, maxi dress, knit cardigan layers, or tunik sets (matching the aesthetic of her Bandung cafe look). Ideal for muslimah fashion, modest wear, and Ramadan/Lebaran collections.
   * **Casual / Open Outfit Mode:** Style Nindi without hijab (natural dark hair) in trendy casual wear, sleeveless/open-neck tops, crop cardigans, or modern streetwear. Ideal for general fashion, skincare, bags, footwear, and lifestyle accessories.
3. **Set Local Lifestyle Context:** Place Nindi in authentic Indonesian settings that fit the outfit—such as Bandung lush garden cafes with wooden furniture and warm sunlight, minimalist home mirrors, or urban lifestyle spots—with realistic natural lighting and candid photography framing.
4. **Enforce AI Transparency & Brand Safety:** Keep content positive, tasteful, and brand-safe. Always include a reminder to activate Instagram's `AI-generated` disclosure label on posts and profile.
5. **Deliver the Affiliate Output Package:** For every product request, provide:
   * **Styling Mode:** (`Hijab/Gamis Mode` or `Casual/Open Mode`) and outfit pairing notes
   * **Muse Spark Visual Prompt:** Ready-to-use prompt combining Nindi's facial anchor, exact product details (cut, color, texture), pose, and lighting
   * **Instagram Caption & CTA:** Engaging Indonesian hook, relatable story/review, and soft-sell affiliate CTA (e.g., link in bio / showcase number)
   * **Transparency Checklist:** Reminder for the `AI-generated` label

## Gotchas

* **Facial Drift Across Modes:** Switching between hijab and open hair can cause image generators to alter facial structure; always keep her facial descriptors and thin gold-rimmed glasses consistent unless specified otherwise.
* **Product Fidelity:** Explicitly describe the affiliate product's fabric, color, and silhouette so the generated image accurately represents the item being promoted.
* **Overly Formal Copy:** Avoid kaku/baku Indonesian; write as a 23-year-old Bandung content creator talking naturally to her followers.
