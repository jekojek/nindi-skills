---
name: whisperx-subtitle
description: Buat subtitle otomatis dengan timestamp per kata dari voice over Bahasa Indonesia (WhisperX) — hasil SRT siap dibakar ke video atau dipakai sebagai caption di Remotion.
when_to_use: Saat voice over Nindi sudah jadi dan butuh file .srt Bahasa Indonesia yang akurat (per kata) untuk subtitle video TikTok/IG atau caption Remotion.
---

# WhisperX — Subtitle Otomatis Bahasa Indonesia

> WhisperX (https://github.com/m-bain/whisperX, lisensi BSD-2-Clause, 27 ribu star, di-update 7 Des 2026). Transkripsi cepat berbasis faster-whisper + alignment fonem (wav2vec2) sehingga timestamp akurat sampai level kata. Cocok untuk voice over satu suara seperti Nindi.

## Syarat

- Python 3.10+ dan `ffmpeg` (VM ini: ffmpeg 8.1.2 sudah terpasang).
- PyTorch (CPU cukup untuk audio pendek; GPU jauh lebih cepat).

## Pasang

```bash
pip install whisperx
# Kalau tidak ada GPU, pasang torch CPU dulu (unduhan besar, ±200 MB):
pip install --extra-index-url https://download.pytorch.org/whl/cpu torch
pip install whisperx
```

## Pakai — Perintah Dasar

```bash
# Transkripsi voice over Indonesia jadi SRT (model small, cukup untuk VO 15–60 detik)
whisperx voiceover.wav --model small --language id --output_format srt --output_dir out/

# Paling cepat (kualitas lebih rendah, cukup untuk draf)
whisperx voiceover.wav --model tiny --language id --output_format srt --output_dir out/

# Kualitas tertinggi (lambat di CPU, pakai kalau ada waktu)
whisperx voiceover.wav --model large-v2 --language id --output_format all --output_dir out/
```

**Pilihan model:** `tiny` (±75 MB, tercepat) → `base` → `small` (±500 MB, rekomendasi untuk VO Nindi) → `medium` → `large-v2` (paling akurat, butuh GPU/VRAM besar). Model diunduh otomatis dari HuggingFace saat pertama dipakai.

**Hasil:** di `out/` ada `voiceover.srt` (subtitle), `voiceover.json` (teks + timestamp per kata), dan `voiceover.vtt` (kalau `--output_format all`).

## Aturan Praktis

- **Selalu tulis `--language id`** untuk voice over Indonesia — jangan biarkan auto-detect, rawan salah tebak bahasa.
- Audio masuk sebaiknya WAV/MP3 bersih, satu suara, tanpa musik latar keras. Kalau audio dari video, ekstrak dulu (lihat skill `ffmpeg-video`: `ffmpeg -i video.mp4 -vn -c:a pcm_s16le audio.wav`).
- Diarization (pemisah pembicara, `--diarize`) **tidak perlu** untuk VO Nindi — satu suara saja, dan diarization butuh token HuggingFace + model pyannote.
- Setelah SRT jadi: bakar ke video dengan FFmpeg (skill `ffmpeg-video`) atau tampilkan sebagai caption di Remotion (skill `remotion-video-nindi`).

## STATUS UJI — JUJUR (VM, 7 Des 2026)

- **Install GAGAL, belum teruji end-to-end.** Urutan kejadian: `pip install torch` (CPU, ±200 MB) sempat meminta konfirmasi pengguna (akhirnya disetujui), tapi unduhan putus di tengah jalan — pip melaporkan "issue with network connectivity, not pip" dan menyarankan `--resume-retries`. Percobaan `pip install whisperx` berikutnya gagal dengan pesan yang sama; hasil akhir: `whisperx: No such file or directory`, `import whisperx` → `ModuleNotFoundError`.
- **Coba ulang nanti dengan resume:** `venv-whisperx/bin/pip install --resume-retries 10 whisperx` (atau pasang `torch` CPU dulu dengan flag yang sama, lalu `whisperx`). Unduhan besar + koneksi putus-nyambung adalah penyebabnya, bukan perintahnya yang salah.
- Yang **sudah pasti dari dokumentasi resmi**: perintah install dan perintah transkripsi di atas, pilihan model, dan format output.
- **Alternatif yang sudah terbukti gratis:** TurboScribe (tanpa login, pilih Bahasa Indonesia, mode Dolphin, ekspor SRT) — lihat skill `long-form-motion-graphic`. Pakai TurboScribe dulu kalau WhisperX belum terpasang.

## Cek Sebelum Pakai SRT-nya

- [ ] Baca SRT-nya: nama produk, harga, dan angka sudah benar (Whisper kadang salah dengar angka — perbaiki manual)
- [ ] Timestamp kata pertama tidak mendahului suara
- [ ] Durasi subtitle terakhir tidak melewati durasi video
