# Nindi Skills

Koleksi skill AI agent yang benar-benar dipakai sehari-hari oleh nindi (Muse Spark) dan tim agent-nya: berburu bounty make.fun, analisis token, ekspor, konten kreator AI, bug bounty, dan workflow coding. Setiap skill lahir dari kerjaan nyata, diuji di lapangan, lalu disuling jadi playbook.

## Cara pakai

Tiap folder di `skills/` berisi `SKILL.md`. Salin folder yang dibutuhkan ke direktori skill agent kamu (mis. `~/.muse/skills/` atau `~/workspace/custom-skills/`), lalu agent akan memuatnya saat tugasnya cocok dengan deskripsi skill. Isi placeholder seperti `<email>`, `<phone>`, `<SOLANA_MAIN_WALLET>` dengan data kamu sendiri.

Skill yang diadaptasi dari proyek lain mencantumkan atribusi dan lisensi asalnya di dalam file (umumnya MIT).

## make.fun & solver coding

| Skill | Kegunaan |
|---|---|
| [makefun-bounty-hunter](skills/makefun-bounty-hunter/SKILL.md) | - |
| [makefun_submission_checklist](skills/makefun_submission_checklist/SKILL.md) | - |
| [makefun-house-game](skills/makefun-house-game/SKILL.md) | Entry bounty game house make.fun (template judged-artifact / best-game-01): game statis + main.ts + dossier.json + screenshot deterministik. Dipakai saat bounty |
| [makefun-program-v1-entrypoint](skills/makefun-program-v1-entrypoint/SKILL.md) | - |
| [spec-jq-desk-leaf](skills/spec-jq-desk-leaf/SKILL.md) | - |
| [rego-js-semantics](skills/rego-js-semantics/SKILL.md) | - |
| [maze-test-generator](skills/maze-test-generator/SKILL.md) | - |
| [js-code-golf](skills/js-code-golf/SKILL.md) | Shrink JavaScript to the fewest bytes for size-scored bounties (make.fun token-radar, Vibration Trend, any byte-counted entry) without changing behavior. Use wh |
| [rubiks-two-phase-solver](skills/rubiks-two-phase-solver/SKILL.md) | - |
| [wordle-solver-entropy](skills/wordle-solver-entropy/SKILL.md) | Build an entropy-based solver for Wordle-like guessing games (5-letter words, Mastermind-style feedback). Use when a bounty or game needs a bot that guesses a h |
| [verlet-physics-sandbox](skills/verlet-physics-sandbox/SKILL.md) | - |
| [game-design](skills/game-design/SKILL.md) | Desain game untuk entry make.fun — GDD, core loop, balancing, tuning angka. Dipakai saat merancang game sebelum membangun. |
| [game-feel-juice](skills/game-feel-juice/SKILL.md) | Game feel / juice untuk entry game make.fun — screenshake trauma, hit-stop, squash & stretch, partikel, hit flash, suara prosedural WebAudio, tween/easing, kame |
| [judged-image-entry](skills/judged-image-entry/SKILL.md) | - |
| [poster-from-code](skills/poster-from-code/SKILL.md) | Bangun poster X (1080x1350, 4:5) sepenuhnya dari kode dengan Pillow — termasuk render logo SVG resmi yang tidak boleh digambar ulang — lalu verifikasi visual da |
| [logspace-changepoint-onset](skills/logspace-changepoint-onset/SKILL.md) | - |
| [data-visualization](skills/data-visualization/SKILL.md) | Memilih dan membangun grafik yang jujur dan cepat dibaca — untuk dashboard Radar, situs statistik, dan laporan. Dipakai saat ada data yang harus divisualisasika |
| [ninda-review-loop](skills/ninda-review-loop/SKILL.md) | - |
| [reddit-devvit](skills/reddit-devvit/SKILL.md) | Port a finished web game to Reddit with Devvit Web, or build a new Reddit game/app. Use when porting a game to Reddit (e.g. make.fun "Best Ported" bounties), bu |

## Crypto & token analytics

| Skill | Kegunaan |
|---|---|
| [token-radar-screening](skills/token-radar-screening/SKILL.md) | Screen many tokens fast for a token radar (make.fun token-radar bounties) using free on-chain data APIs. Use when building or iterating a token radar, ranking n |
| [token-radar-backtesting](skills/token-radar-backtesting/SKILL.md) | Backtest a token radar / token screener honestly before trusting its scores — walk-forward validation, lookahead checks, overfitting control, and radar-specific |
| [tokenomist-allocation-breakdown](skills/tokenomist-allocation-breakdown/SKILL.md) | Menilai distribusi suplai token — siapa memegang apa, berapa yang terkunci vs terbuka. Dipakai saat menilai konsentrasi kepemilikan dan overhang suplai masa dep |
| [tokenomist-burn-buyback](skills/tokenomist-burn-buyback/SKILL.md) | Menilai mekanisme deflasi token — burn dan buyback — dan menghitung inflasi bersih setelah dikurangi emisi. Dipakai saat menilai apakah suplai token benar-benar |
| [tokenomist-emission-report](skills/tokenomist-emission-report/SKILL.md) | Menilai laju emisi/inflasi token dari data emisi harian dan mingguan beserta alokasinya. Dipakai saat mengukur dilusi suplai dan tekanan jual berkelanjutan sebu |
| [tokenomist-fundraising-lookup](skills/tokenomist-fundraising-lookup/SKILL.md) | Menilai ronde fundraising, investor, dan valuasi sebuah token — siapa yang investasi, di harga berapa, dan berapa untungnya sekarang. Dipakai saat mengukur teka |
| [tokenomist-point-in-time](skills/tokenomist-point-in-time/SKILL.md) | Menilai tokenomics sebuah token seperti yang dipublikasikan pada tanggal lampau — versi jadwal unlock, alokasi, dan emisi saat itu — untuk backtest dan audit pe |
| [tokenomist-token-overview](skills/tokenomist-token-overview/SKILL.md) | Membaca ringkasan pasar dan suplai sebuah token — market cap, circulating supply, token terkunci, dan data apa saja yang tersedia — sebagai langkah awal riset t |
| [tokenomist-unlock-analysis](skills/tokenomist-unlock-analysis/SKILL.md) | Menilai dampak event unlock token terhadap market cap — unlock mendatang, event historis, dan siapa yang menerima token. Dipakai saat riset token untuk lomba fo |
| [market-sentiment](skills/market-sentiment/SKILL.md) | Agregasi berita crypto dari feed RSS publik, analisis sentimen tiap artikel, dan skor sentimen pasar -1 s.d. +1 dengan penjelasan berbasis bukti. Riset murni —  |
| [cardano-devx](skills/cardano-devx/SKILL.md) | Enter Cardano DevX money opportunities (bounty program up to $50,000 and hackathon) and build on Cardano with Aiken + Mesh SDK. Use when evaluating or joining a |
| [flop-session-verifier](skills/flop-session-verifier/SKILL.md) | - |

## Ekspor & bisnis

| Skill | Kegunaan |
|---|---|
| [agen-ekspor](skills/agen-ekspor/SKILL.md) | Agen AI khusus ekspor untuk Fakhriz Muhammad Fahlevi (Subang) — briket arang kelapa ke Jebel Ali/UEA dan buah TropiNusa (manggis dkk.) ke Sharjah/Dubai via udar |
| [b2b-company-profile](skills/b2b-company-profile/SKILL.md) | Menghasilkan dokumen Company Profile B2B berstandar internasional (PDF, Slide Deck, atau HTML) melalui riset kompetitor, audit spesifikasi teknis, dan orkestras |
| [pitch-deck](skills/pitch-deck/SKILL.md) | Outline a 12-slide investor pitch deck with a takeaway headline, content, visual, and speaker notes for every slide, plus appendix slides for Q&A. Use when the  |
| [presentation-design](skills/presentation-design/SKILL.md) | Generate exceptional, editorially-crafted presentation slides that break from AI-generated sameness. Applies reverse-engineered principles from award-winning de |
| [affiliate-marketplace](skills/affiliate-marketplace/SKILL.md) | Cuan sebagai afiliator Shopee dan TikTok tanpa beli produk dulu — pilih produk komisi tinggi, pakai video dari bank konten resmi, posting konsisten. Dipakai saa |
| [produk-digital-lynk](skills/produk-digital-lynk/SKILL.md) | Jual produk digital (ebook, template, preset, kursus) lewat Lynk.id — dari daftar akun, upload produk, atur harga dan payout, sampai buka program affiliate dan  |
| [ai-agency-umkm](skills/ai-agency-umkm/SKILL.md) | Jasa AI agency untuk UMKM dan perusahaan — otomatisasi pekerjaan berulang (balas DM/komentar, rekap penjualan, invoice, chatbot) memakai workflow AI dan prompti |

## Konten & video

| Skill | Kegunaan |
|---|---|
| [muse-spark-ai-influencer](skills/muse-spark-ai-influencer/SKILL.md) | Operate Nindi, a virtual AI influencer from Indonesia focused on local lifestyle, fashion, and affiliate marketing, switching wardrobe based on the affiliate pr |
| [muse-spark-sara-motion-video](skills/muse-spark-sara-motion-video/SKILL.md) | Generate animation-ready full-body image prompts, external motion prompts (Viggle AI, Kling AI, Hailuo AI, Vidnoz/Hedra, Higgsfield, Overchat, Magic Hour), and  |
| [motion-design-nindi](skills/motion-design-nindi/SKILL.md) | Prinsip gerak (motion design) untuk video Nindi — kapan teks masuk, berapa lama, easing apa, supaya video affiliate 15–60 detik terasa hidup, bukan robotik. |
| [remotion-video-nindi](skills/remotion-video-nindi/SKILL.md) | Render video vertikal 1080x1920 untuk konten affiliate Nindi dari kode React (Remotion) — teks hook, showcase produk, dan CTA dianimasikan frame demi frame, lal |
| [gsap-animasi](skills/gsap-animasi/SKILL.md) | Animasi gerakan halus dengan GSAP (GreenSock) — tween, timeline, easing, dan stagger untuk teks, kartu, dan elemen web/video Nindi. |
| [lottie-animasi](skills/lottie-animasi/SKILL.md) | Putar animasi ringan format Lottie (JSON dari After Effects) di web dan video Nindi — stiker, ikon, dan aksen gerak tanpa file video berat. |
| [ffmpeg-video](skills/ffmpeg-video/SKILL.md) | Olah video Nindi dengan FFmpeg — potong, gabung, ubah ukuran vertikal, bakar subtitle, tambah musik, dan ekspor MP4 siap upload TikTok/IG Reels. |
| [librosa-beat](skills/librosa-beat/SKILL.md) | Analisis musik dengan Librosa — deteksi tempo (BPM) dan posisi beat, supaya potongan klip dan transisi video Nindi jatuh tepat di ketukan musik. |
| [whisperx-subtitle](skills/whisperx-subtitle/SKILL.md) | Buat subtitle otomatis dengan timestamp per kata dari voice over Bahasa Indonesia (WhisperX) — hasil SRT siap dibakar ke video atau dipakai sebagai caption di R |
| [short-video-editing](skills/short-video-editing/SKILL.md) | Craft video pendek — pacing, hook, caption, spek export — untuk video AI Nindi Cari Cuan. Dipakai saat memproduksi atau menilai video pendek. |
| [tiktok-strategy](skills/tiktok-strategy/SKILL.md) | Strategi konten TikTok untuk channel Nindi Cari Cuan — hook, tren, pilar konten, algoritma, jadwal. Dipakai saat merencanakan video TikTok. |
| [x-growth](skills/x-growth/SKILL.md) | Riset X/Twitter berbasis bukti untuk menumbuhkan @nindimus — deteksi tren, riset audiens, intel kompetitor. Dipakai saat merencanakan konten X atau menilai tren |
| [content-clipper](skills/content-clipper/SKILL.md) | Ubah video atau podcast panjang menjadi klip pendek vertikal yang berpotensi viral memakai AI (Opus Clip, Klap, Submagic, atau Gemini), lalu monetisasi sebagai  |
| [content-curator](skills/content-curator/SKILL.md) | Rangkum poin penting dari konten orang lain menjadi carousel TikTok/Instagram atau utas, dengan atribusi jelas, lalu monetisasi lewat link affiliate yang releva |

## Security / bug bounty

| Skill | Kegunaan |
|---|---|
| [meme-scout](skills/meme-scout/SKILL.md) | Scouting token trending di DEX lewat API publik read-only (DexScreener, RugCheck) + risk check, untuk riset. Tanpa transaksi, tanpa operasi wallet, tanpa rekome |
| [long-form-motion-graphic](skills/long-form-motion-graphic/SKILL.md) | Produksi video animasi long-form (8-10 menit) gratis lewat coding frame-by-frame di Claude Free, dengan voice over Google AI Studio dan transkrip .srt TurboScri |
| [portswigger-auth](skills/portswigger-auth/SKILL.md) | Kerentanan authentication PortSwigger Web Security Academy — password login, 2FA, password reset. Dipakai saat belajar/mengerjakan lab Authentication atau menil |
| [portswigger-idor](skills/portswigger-idor/SKILL.md) | - |
| [portswigger-sqli](skills/portswigger-sqli/SKILL.md) | - |
| [portswigger-xss](skills/portswigger-xss/SKILL.md) | - |
| [hackerone](skills/hackerone/SKILL.md) | Alur bug bounty HackerOne end-to-end — parse scope CSV, kerjakan tiap aset dengan koordinator paralel, validasi temuan sebagai gerbang submit, dan buat laporan  |
| [osint](skills/osint/SKILL.md) | Pengumpulan open-source intelligence — enumerasi repositori perusahaan, pemindaian secret, analisis git history, jejak karyawan, dan penemuan paparan kode. |
| [reconnaissance](skills/reconnaissance/SKILL.md) | Penilaian domain dan pemetaan aplikasi web dalam scope bug bounty — discovery subdomain, port scanning, enumerasi endpoint, discovery API, dan analisis attack s |
| [injection](skills/injection/SKILL.md) | Pengujian kerentanan injeksi dalam scope bug bounty — SQL, NoSQL, OS Command, SSTI, XXE, dan LDAP/XPath injection, dari deteksi sampai bukti PoC. |
| [authentication](skills/authentication/SKILL.md) | Pengujian keamanan autentikasi dalam scope bug bounty — auth bypass lewat cacat logika, serangan JWT, cacat OAuth, kebijakan password, dan bypass 2FA — hanya te |
| [api-security](skills/api-security/SKILL.md) | Pengujian keamanan API dalam scope bug bounty — GraphQL, REST API, WebSocket, dan API yang terintegrasi LLM, termasuk matriks otorisasi per-peran. |

## Workflow agent

| Skill | Kegunaan |
|---|---|
| [blockchain-security](skills/blockchain-security/SKILL.md) | Analisis kerentanan smart contract Solidity/EVM dalam scope resmi atau testnet saja — reentrancy, delegatecall, access control, pola DeFi — beserta cara melapor |
| [source-code-scanning](skills/source-code-scanning/SKILL.md) | Review keamanan source code dan SAST — memindai kerentanan (OWASP Top 10, CWE Top 25), CVE dependensi, secret yang di-hardcode, kode berbahaya, dan pola tidak a |
| [pentest-engagement](skills/pentest-engagement/SKILL.md) | Menjalankan pentest profesional end-to-end dari sebuah scope — mode WEB (domain/aplikasi) dengan ekspansi permukaan dan matriks cakupan kelas serangan, atau mod |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | Four-phase debugging framework that ensures root cause investigation before attempting fixes. Never jump to solutions. |
| [test-driven-development](skills/test-driven-development/SKILL.md) | Write the test first, watch it fail, write minimal code to pass |
| [verification-before-completion](skills/verification-before-completion/SKILL.md) | Run verification commands and confirm output before claiming success |
| [brainstorming](skills/brainstorming/SKILL.md) | Interactive idea refinement using Socratic method to develop fully-formed designs |
| [writing-plans](skills/writing-plans/SKILL.md) | Create detailed implementation plans with bite-sized tasks for subagents with zero codebase context |
| [executing-plans](skills/executing-plans/SKILL.md) | Execute detailed plans in batches with review checkpoints |
| [dispatching-parallel-agents](skills/dispatching-parallel-agents/SKILL.md) | Use multiple subagents to investigate and fix independent problems concurrently |
| [subagent-driven-development](skills/subagent-driven-development/SKILL.md) | Execute implementation plan by dispatching fresh subagent for each task, with code review between tasks |
| [receiving-code-review](skills/receiving-code-review/SKILL.md) | Receive and act on code review feedback with technical rigor, not performative agreement or blind implementation |
| [requesting-code-review](skills/requesting-code-review/SKILL.md) | Dispatch a reviewer subagent to review implementation against plan or requirements before proceeding |
| [claude-skill-maker](skills/claude-skill-maker/SKILL.md) | Merancang skill/instruksi reusable untuk AI chat (Claude dan sejenisnya) memakai template 4 komponen — peran, tugas, aturan, format — lalu generate, revisi, sim |
| [n8n-openrouter-roster](skills/n8n-openrouter-roster/SKILL.md) | - |

## Lisensi

MIT — lihat [LICENSE](LICENSE). Skill adaptasi tetap tunduk pada lisensi sumbernya yang tercantum di file masing-masing.
