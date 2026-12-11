---
name: ffmpeg-video
description: Olah video Nindi dengan FFmpeg — potong, gabung, ubah ukuran vertikal, bakar subtitle, tambah musik, dan ekspor MP4 siap upload TikTok/IG Reels.
when_to_use: Setiap kali ada file video/audio Nindi yang perlu dipotong, digabung, diberi subtitle/musik, atau diekspor ulang ke format TikTok/IG.
---

# FFmpeg — Olah Video Nindi

> FFmpeg (https://github.com/FFmpeg/FFmpeg, 69 ribu star, di-update 7 Des 2026). Tool baris perintah gratis untuk segala olah video/audio. **Teruji di VM ini 7 Des 2026: FFmpeg 8.1.2 sudah terpasang; semua perintah di bawah ini sudah dijalankan dan berhasil.**

## Perintah yang Sudah Teruji

```bash
# 1. Buat video vertikal tes 1080x1920, 3 detik (untuk cek alur)
ffmpeg -y -f lavfi -i "testsrc2=size=1080x1920:rate=30:duration=3" \
  -f lavfi -i "sine=frequency=440:duration=3" -shortest \
  -c:v libx264 -pix_fmt yuv420p -c:a aac test-vertikal.mp4

# 2. Potong — ambil 1 detik mulai detik ke-1 (cepat, tanpa re-encode)
ffmpeg -y -ss 1 -i test-vertikal.mp4 -t 1 -c copy potong-1dtk.mp4

# 3. Bakar subtitle SRT ke dalam video (subtitle jadi bagian gambar)
ffmpeg -y -i test-vertikal.mp4 \
  -vf "subtitles=tes.srt:force_style='FontSize=28'" \
  -c:a copy -t 2 test-subtitle.mp4

# 4. Cek info file (durasi, resolusi, codec)
ffprobe -v error -show_entries format=duration \
  -show_entries stream=codec_name,width,height \
  -of default=noprint_wrappers=1 video.mp4
```

Hasil tes: video 1080x1920 H.264 + AAC durasi 3,000 detik; potong dan bakar subtitle berhasil; filter `subtitles` (libass) tersedia.

## Perintah Andalan Lain (resep standar, sesuaikan nama file)

```bash
# Ubah video landscape jadi vertikal 1080x1920 (crop tengah + scale)
ffmpeg -y -i masuk.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" \
  -c:a copy vertikal.mp4

# Gabung beberapa klip (tulis daftar dulu, satu file per baris: file 'klip1.mp4')
printf "file 'klip1.mp4'\nfile 'klip2.mp4'\n" > daftar.txt
ffmpeg -y -f concat -safe 0 -i daftar.txt -c copy gabung.mp4

# Tambah musik latar (volume 20%) + potong sepanjang video
ffmpeg -y -i video.mp4 -i musik.mp3 -filter_complex \
  "[1:a]volume=0.2[mus];[0:a][mus]amix=inputs=2:duration=first[a]" \
  -map 0:v -map "[a]" -c:v copy -c:a aac -shortest hasil.mp4

# Fade in 0,5 detik di awal + fade out 0,5 detik di akhir (video 30 detik)
ffmpeg -y -i masuk.mp4 -vf "fade=t=in:st=0:d=0.5,fade=t=out:st=29.5:d=0.5" \
  -af "afade=t=in:st=0:d=0.5,afade=t=out:st=29.5:d=0.5" keluar.mp4

# Ekstrak audio jadi WAV untuk WhisperX (lihat skill whisperx-subtitle)
ffmpeg -y -i video.mp4 -vn -c:a pcm_s16le audio.wav

# Ekspor final siap TikTok/IG: H.264 + AAC, 30 fps, faststart (putar cepat)
ffmpeg -y -i masuk.mp4 -c:v libx264 -pix_fmt yuv420p -r 30 -crf 20 \
  -c:a aac -b:a 128k -movflags +faststart final.mp4
```

## Aturan Praktis

- Selalu pakai `-y` (timpa file lama tanpa tanya) saat perintah dijalankan otomatis.
- `-c copy` = potong/gabung tanpa re-encode (cepat, kualitas utuh) — tapi hanya bisa potong di keyframe; kalau potongan harus presisi, hapus `-c copy` supaya re-encode.
- Subtitle SRT yang dibakar: atur `FontSize` (28 untuk 1080x1920) dan pastikan file `.srt` satu folder dengan videonya (atau tulis path lengkap).
- Cek hasil dengan `ffprobe` (durasi + resolusi) sebelum upload — jangan percaya nama file saja.

## Cek Sebelum Upload

- [ ] Resolusi 1080x1920, durasi 15–60 detik
- [ ] Suara ada dan tidak pecah; musik tidak menenggelamkan voice over
- [ ] Subtitle terbaca (tidak terpotong, tidak menutupi produk)
- [ ] File diputar penuh dari awal sampai akhir
