---
name: game-feel-juice
description: Game feel / juice untuk entry game make.fun — screenshake trauma, hit-stop, squash & stretch, partikel, hit flash, suara prosedural WebAudio, tween/easing, kamera. Dipakai saat membangun atau memoles game bounty HTML5/Three.js supaya terasa hidup dan menyenangkan, bukan sekadar berfungsi.
when_to_use: Saat membangun game baru untuk bounty make.fun (best-game, best-survival-game, best-racing-game, dll.) — juice dibangun BERSAMA mekanik, bukan ditempel di akhir. Juga saat review: audit juice per event pemain.
---

# Game Feel / Juice

> Dipelajari dari: "Juice It or Lose It" (Jonasson & Purho, GDC Europe 2012), "The Art of Screenshake" (Nijman, Vlambeer, GDC 2013), "Secrets of Game Feel and Juice" (Mark Brown, GMTK), Steve Swink *Game Feel* (2009), skill `game-feel` dari gamedev-skills/awesome-gamedev-agent-skills (Apache-2.0), dan panduan suara prosedural WebAudio. Metode dipelajari, bukan code yang di-copy. Detail lengkap + semua URL sumber: `~/workspace/riset/catatan-game-feel-juice.md`.

## Prinsip inti

- **Game feel** = sensasi moment-to-moment bermain: (1) kontrol real-time, (2) ruang simulasi yang bisa diprediksi, (3) polish. Urutan penting — kontrol jelek tidak bisa diselamatkan efek sebanyak apa pun.
- **Juice** = lapisan polish: respons yang dilebih-lebihkan terhadap aksi pemain. Prinsip Jonasson & Purho: **"maximum output for minimum input"** — satu input kecil dibalas output berlimpah.
- **Satu event = minimal 3 channel dalam 100 ms** (visual + audio + fisik). Satu channel = terasa; tiga = memuaskan; lima = juicy. Satu pukulan yang memuaskan biasanya 5–8 respons kecil yang menyala bersamaan.
- **Skala juice dengan pentingnya event.** Footstep ≠ kematian boss. Over-juice = noise: pemain tidak bisa membaca state game.
- **Juice selalu kembali ke posisi diam.** Skala yang tidak kembali / shake yang tidak meluruh menjadi "normal baru" dan berhenti terbaca sebagai feedback.

## Alur kerja

1. **Pastikan event hook ada.** Juice menempel pada event diskrit: `on_hit`, `on_land`, `on_pickup`, `on_death`, `on_fire`, `on_win`. Kalau mekanik tidak memancarkan event, tambahkan dulu — jangan polling.
2. **Tetapkan tier tiap event** (tabel di bawah), lalu tembakkan satu bundle `feedback(tier, posisi)` per event supaya intensitas konsisten di seluruh game.
3. **Mulai dari 2–3 channel per event** (suara, partikel, shake), mainkan, tambah sampai terbaca, lalu berhenti.
4. **Ease semua yang bergerak.** Overshoot (`back`/`elastic`) untuk pop, ease-out untuk settle, ease-in hanya untuk antisipasi. Nol gerakan linear.
5. **Simpan hit-stop & shake untuk benturan.** Keduanya alat terkuat dan paling gampang disalahgunakan — durasi pendek, skala dengan pentingnya, jangan di aksi rutin.
6. **Jaga feedback di luar simulasi kritis.** Shake menggerakkan kamera/visual, bukan body pemain. Hit-stop memakai time scale / jeda real-time, bukan menghentikan logika game.
7. **Verifikasi dengan bermain.** Picu event berulang kali; pastikan feedback menyala, kembali ke diam, tidak memuakkan, dan input tetap jalan selama hit-stop.

## Tier feedback (angka dari skill game-feel, terverifikasi)

| Tier | Trauma (shake) | Hit-stop | Partikel | Tambahan | Contoh event |
|---|---|---|---|---|---|
| small | 0,10–0,20 | — | 0–4 | SFX tick | footstep, koin, UI hover |
| medium | 0,30–0,50 | 0,04–0,06 dtk | 6–12 | flash | pukulan biasa, mendarat, pickup |
| large | 0,70–1,00 | 0,10–0,15 dtk | 20–40 | flash, zoom, angka | crit, boss, mati, ledakan |

## Teknik (urut prioritas, termurah dulu)

### 1. Suara prosedural WebAudio — dampak TERBESAR, biaya TERKECIL
- Purho: suara "the most cost effective thing you can add". Dua lingkaran yang tampak menembus terlihat seperti memantul begitu ada suara di momen kontak.
- Tanpa file audio: oscillator (sine = lembut, square = retro, sawtooth = kasar) + gain node (envelope: naik cepat lalu decay) + noise putih terfilter (lowpass/bandpass = tabrakan, ledakan).
- Aturan: buat `AudioContext` saat interaksi pertama (browser memblokir suara sebelum klik/tekan tombol). Satu bus master (high-pass 35 Hz → kompresor → limiter/soft clipper) supaya suara bertumpuk tidak clipping. Tiap suara yang diulang: **variasi pitch acak ±10%**. Combo/koin beruntun: pitch naik tiap ulangan. Satu buffer noise putih (2 detik) dibuat sekali, dipakai ulang. Envelope eksponensial ramp ke 0,0001, bukan 0.
- SFX wajib: tembak/pukul, kena hit, pickup/koin, mati, menang/kalah, klik UI.

### 2. Squash & stretch
- Lompat = regang vertikal (~1,2×); mendarat = gepeng (~1,3× lebar); kembali dengan ease-out-back/elastic, durasi ~0,18–0,25 dtk. Jaga volume: satu sumbu melar, sumbu lain mengecil. Origin di kaki (bukan tengah) supaya karakter "menginjak" lantai. Berlaku juga untuk tombol UI saat ditekan.
- Pinjaman langsung dari 12 prinsip animasi Disney (Thomas & Johnston, *The Illusion of Life*).

### 3. Partikel
- Burst di titik event: mendarat = debu (4–8), hit = percikan searah benturan (8–15), mati = ledakan (30+). Pool sederhana, tanpa aset. Partikel memberi massa & konsekuensi pada gerakan dan benturan.

### 4. Hit flash
- Objek jadi putih 1 frame saat kena hit, lalu kembali (Nuclear Throne: 1 frame putih + 2 frame "terkena"). Jonasson & Purho: ini saja sudah membuat game terasa "way better".

### 5. Tween / easing
- UI masuk ease-out-cubic; pop pakai ease-out-back; benda memantul ease-out-bounce. Skor/HP di HUD count-up 300–600 ms, bukan snap. Damage number: melayang naik + scale-pop + fade.

### 6. Screen shake (trauma)
- Simpan trauma 0–1; shake = trauma² (pukulan ringan nyaris tak bergerak, pukulan berat menghantam). Decay ~1,2/detik. Offset digerakkan sinus halus / noise tersampel — JANGAN random tiap frame (itu "buzz"). Amplitudo 4–16 px, durasi 100–300 ms, decay eksponensial. Tambah sedikit roll kamera (maks ~0,1 rad).
- **Hanya di kamera/visual, JANGAN di body pemain** — shake pada transform simulasi merusak collision & aim.

### 7. Hit-stop / freeze frame
- Bekukan simulasi 30–80 ms di benturan bermakna (Nuclear Throne: 10–20 ms tiap kena; medium 40–60 ms; large 100–150 ms). Makin besar hit, makin lama stop — terbaca sebagai "berat".
- WAJIB pakai timer **real-time** (yang mengabaikan time scale). Timer yang ikut time scale tidak pernah lanjut saat time scale 0. Hit-stop yang tumpang tindih: hanya panggilan terbaru yang boleh mengembalikan time scale. Picu 1× per benturan — jangan tiap frame saat serangan ditahan.

### 8. Knockback & recoil
- Musuh terdorong searah benturan (Nuclear Throne: 3 px/frame). Pemain recoil sedikit saat menembak — memberi alasan untuk tidak menembak terus-menerus dan membuat pemain "merasakan" tembakannya.

### 9. Antisipasi + follow-through
- Aksi besar: wind-up 50–150 ms (glow, tarik ke belakang, charge) sebelum aksi, lalu settle (recoil, overshoot) sesudahnya. Serangan tanpa wind-up terasa tanpa bobot. Contoh: kapak God of War (2018) menancap beberapa frame sementara tubuh terus bergerak, lalu terlepas.

### 10. Kamera: lerp, lead, kick, FOV kick
- Kamera mengikuti pemain dengan lerp halus + sedikit "lead" ke arah gerak/pandangan. Jangan tempel pemain di tengah layar — setengah layar terbuang untuk tanah yang sudah dilewati.
- Camera kick: kamera terdorong berlawanan arah tembakan (Nuclear Throne: 6 px). Punch-in di momen besar: zoom 1,03–1,08× selama ~100 ms. Di game 3D: FOV naik sebentar saat dash/kecepatan tinggi.

### 11. Trail / afterimage
- Garis memudar di belakang proyektil, dash, atau ayunan pedang. Murah, besar dampak untuk benda cepat.

### 12. Permanence
- Jejak tertinggal: puing, bekas ledakan, noda. Jangan biarkan sesuatu hilang tanpa jejak — pemain melihat progres dan "nostalgia jangka pendek" dari apa yang sudah dilakukan.

### 13. Transisi & animasi UI
- Layar mulai/menang/kalah masuk dengan tween. Tombol squash saat ditekan. Skor "meledak" saat combo.

## Fondasi (sebelum juice apa pun)
- **Respons instan:** akselerasi/deselerasi cepat (Celeste: kecepatan penuh ~6 frame, berhenti ~3 frame). Target latensi input-ke-respons < 50 ms di 60 fps. [PERKIRAAN]
- **Pengampunan diam-diam:** coyote time (boleh lompat beberapa frame setelah meninggalkan tepi), input buffering (tekanan tombol diingat beberapa frame), hitbox musuh sedikit lebih kecil dari visual. Pemain merasa jago; judge merasa game-nya adil.
- **Gerakan dua gravitasi:** gravitasi ringan saat naik, berat saat turun + lompatan dipotong saat tombol dilepas = lompatan snappy, tidak melayang.

## Pitfall (jangan dilakukan)
- Shake di setiap footstep / aksi rutin → mual, dampak nyata hilang.
- Hit-stop tiap frame pada serangan yang ditahan → game terkunci.
- Shake random tiap frame → buzz seperti statik.
- Shake pada body pemain, bukan kamera → collision & aim rusak.
- Hit-stop dengan timer yang ikut time scale → game tidak pernah lanjut.
- Juice menutupi informasi (posisi musuh, HP, tujuan) → pemain tidak bisa membuat keputusan berikutnya.
- Slow-mo panjang → judge bisa mengira game nge-lag/rusak.
- Juice yang tidak kembali ke diam (scale drift, shake tak berujung) → berhenti terbaca sebagai feedback.
- Feedback yang memblokir input (freeze panjang, animasi tak bisa dibatalkan) → responsivitas rusak.
- Sediakan opsi "kurangi shake/flash" bila memungkinkan (aksesibilitas).

## Aturan khusus bounty bos
- **Verifikasi orientasi kiri/kanan** (gerakan, kamera, tombol) sebelum selesai — pernah ketuker.
- **Kontrol sesederhana mungkin:** tembak cukup klik kiri mouse, jangan pakai keyboard untuk aksi inti.
- Juice dibangun BERSAMA mekanik (satu commit yang sama), bukan ditempel di akhir.
- Game harus tetap bisa dimainkan & dimenangkan dengan semua juice dimatikan (satu flag) — juice bukan mekanik.
- Desain harus bisa dinilai server make.fun: mekanik yang terlihat dan terukur (skor, misi selesai, progres) lebih baik daripada yang abstrak.
- Jangan meniru game orang lain — pelajari metodenya, tulis mekanik sendiri.

## Checklist cepat per bounty game
- [ ] SFX prosedural untuk semua event utama (pitch acak ±10%)
- [ ] Squash & stretch di aksi utama + tombol UI
- [ ] Partikel di tiap event (budget sesuai tier)
- [ ] Hit flash putih saat kena hit
- [ ] Semua gerakan pakai easing (nol gerakan linear); skor count-up
- [ ] Kamera lerp + lead; verifikasi kiri/kanan
- [ ] Screen shake trauma sesuai tier; hit-stop timer real-time 40–80 ms
- [ ] Knockback + recoil; trail untuk benda cepat; damage number
- [ ] Antisipasi untuk aksi besar; FOV kick / zoom punch-in di momen besar (3D)
- [ ] Playtest 2 menit dengan semua juice nyala; turunkan tier yang berlebihan
- [ ] Rekam video trial: cek juice terbaca di video (judge menonton rekaman juga)
