---
name: librosa-beat
description: Analisis musik dengan Librosa — deteksi tempo (BPM) dan posisi beat, supaya potongan klip dan transisi video Nindi jatuh tepat di ketukan musik.
when_to_use: Saat memilih/menyesuaikan musik latar video Nindi; saat mau memotong klip atau menaruh transisi teks tepat di beat musik.
---

# Librosa — Deteksi Beat Musik

> Librosa (https://github.com/librosa/librosa, lisensi ISC, 9,7 ribu star, di-update 7 Des 2026). Library Python untuk analisis audio/musik. **Teruji di VM ini 7 Des 2026: Librosa 1.0.1 terpasang; tempo click track 120 BPM terdeteksi 117,45 BPM dengan 15/16 beat tepat waktu.**

## Pasang

```bash
python3 -m venv venv-librosa
venv-librosa/bin/pip install librosa soundfile
```

```python
import librosa
import numpy as np
```

## Pakai — Deteksi Tempo & Beat (teruji)

```python
import numpy as np, librosa

# 1. Muat musik (mono, sample rate 22050 — cukup untuk deteksi beat)
y, sr = librosa.load('musik.mp3', sr=22050, mono=True)

# 2. Deteksi tempo + posisi beat (dalam detik)
#    start_bpm = perkiraan kasarmu (mis. 120) — sangat membantu akurasi
tempo, beats = librosa.beat.beat_track(y=y, sr=sr, start_bpm=120, units='time')

#    Di Librosa 1.x, tempo bisa berupa array — ambil elemen pertama:
tempo = float(np.atleast_1d(tempo)[0])
print('Tempo:', round(tempo, 1), 'BPM')
print('Beat (detik):', [round(float(b), 2) for b in beats])

# 3. Deteksi onset (awal tiap ketukan/bunyi) — alternatif kalau beat_track kurang cocok
onsets = librosa.onset.onset_detect(y=y, sr=sr, units='time')
```

Hasil uji di VM: click track 120 BPM (8 detik, dibuat dengan `librosa.clicks`) → tempo terdeteksi **117,45 BPM**, beat terdeteksi di 0.51, 1.02, 1.51, 2.02, … 7.52 (15 dari 16 ketukan). `onset_detect` menemukan semua onset dengan tepat (0.51, 1.02, 1.51, …).

## Memakai Hasilnya untuk Video Nindi

- **Potong klip di beat:** tiap nilai `beats` adalah detik pemotongan — potong dengan FFmpeg (`ffmpeg -ss <detik> -t <durasi>`, lihat skill `ffmpeg-video`).
- **Transisi teks tepat di beat:** di Remotion, frame beat = `detik_beat × fps` — taruh perubahan teks/animasi di frame itu (lihat skill `remotion-video-nindi`).
- **Pilih musik yang cocok:** lagu TikTok umumnya 90–130 BPM. Hook cepat → 120+ BPM; showcase elegan → 90–100 BPM.
- **Durasi klip = kelipatan beat:** mis. tempo 120 BPM → 1 beat = 0,5 detik; potong klip 2 detik (= 4 beat) atau 4 detik (= 8 beat) supaya enak didengar.

## Catatan Jujur dari Pengujian

- Tes pertama nindi **gagal** (tempo 0.0, 0 beat): sinyal klik buatan tangan sepanjang 9 ms terlalu pendek/lemah untuk dideteksi. Pelajaran: Librosa butuh audio musik asli (atau klik standar `librosa.clicks`), bukan bunyi bip super-pendek.
- Selalu beri `start_bpm` (perkiraan) — tanpa itu hasil bisa meleset jauh pada musik yang ritmenya tidak tegas.
- Audio yang dianalisis sebaiknya minimal 8–15 detik; potongan 2–3 detik terlalu pendek untuk estimasi tempo yang stabil.
- `librosa.load` butuh `soundfile` (atau `audioread`) untuk membaca MP3 — sudah ikut terpasang lewat perintah di atas.
