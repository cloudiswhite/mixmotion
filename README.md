# MixMotion

Aplikasi VJ (video/visual jockey) yang berjalan langsung di browser, tanpa instalasi dan tanpa server. Seluruh aplikasi ada di satu file `index.html` (WebGL2, tanpa library).

Bagian dari keluarga aplikasi **MixDeck**. Aplikasi MixDeck lain bisa terhubung lewat [MixDeck Link](docs/LINK-PROTOCOL.md).

## Fitur

- Dua deck (A/B) dengan crossfader, 5 mode blend, dan transisi Fade, Wipe, Dissolve dan Iris yang durasinya mengikuti beat (1–16 beat).
- 9 generator visual bawaan di bank klip tiap deck.
- **Library media:** impor video, gambar atau kamera dari komputer (+ MEDIA, CAM, Shift+L, atau seret file ke Library). Dari Library, tombol +A / +B (atau seret ke deck) memasukkan media ke list klip deck A atau B tanpa langsung tayang; mainkan dari list deck seperti klip biasa. Klik kanan media di list deck untuk mengeluarkannya. Tombol P1, P2 … langsung mengirim media ke program tambahan. Label kecil di tiap media menunjukkan list dan program yang memakainya.
- **Pengaturan media (⚙ / klik dua kali):** LOOP, MUTE (suara video), timeline dengan putar/jeda dan geser posisi, crop (seret kotak kuning atau atur Kiri/Atas/Lebar/Tinggi), CERMIN, serta filter dan frame dengan pratinjau hasil. Timeline video juga tampil di bawah preview deck A dan B, dan bisa diklik untuk pindah posisi.
- **Multiview (tombol MULTIVIEW di monitor, Shift+M):** monitor tengah dibagi menjadi grid berisi Master, setiap program tambahan (deck hanya muncul bila dipakai sebagai sumber display). Setiap kotak menampilkan display yang memakainya (● = jendela output terbuka), jadi kamu bisa melihat isi semua layar sekaligus. Output tetap berjalan normal.
- **Kamera HP dan multicam (CAM HP di Library, atau REMOTE → KAMERA HP):** scan QR dengan satu atau beberapa HP, tekan MULAI KAMERA, dan tiap HP masuk Library sebagai kamera live sendiri (Kamera HP 1, 2, 3 … atau nama yang diketik di HP). Pakai seperti media lain: +A/+B ke list deck, atau langsung ke program. Di HP bisa pilih kamera depan/belakang, kualitas 480p/720p/1080p (bawaan 1080p) dan 30/60 fps. Video dikirim dengan H.264 dan bitrate awal tinggi supaya tidak pecah saat bergerak, dan diputar dengan buffer kecil supaya gerakannya halus. Kamera HP otomatis memakai **stabilizer digital** (geser dan putar dihaluskan, sedikit zoom untuk menyembunyikan tepi); kekuatannya diatur di ⚙ → Stabilizer, dan ada juga ⚙ → Ketajaman (bawaan 0,35 untuk kamera HP), dan bisa juga dipakai untuk video biasa; dari komputer tombol BALIK mengganti kamera HP dari jauh. Lampu tally di HP menyala merah (ON AIR) saat kamera itu tayang dan hijau saat siap di deck. Bila HP terputus gambarnya hitam, lalu otomatis tersambung lagi. Tombol CAM juga bisa ditekan berulang untuk menambah beberapa kamera USB / capture card di komputer.
- **Filter kamera dan media (⚙):** Hitam putih, Sepia, Vintage, Tajam & kontras, Dingin, Hangat, Night vision, Thermal, Komik, Duotone, Soft glow / beauty, Sketsa neon, VHS, dan Teal & orange, plus kekuatan, terang, kontras, saturasi dan warna.
- **Frame kamera dan media (⚙):** Border warna, Viewfinder REC (dengan jam), Broadcast (nama + LIVE), Foto polaroid, Neon yang ikut beat, Film strip, dan Lingkaran. Teks label bisa diganti. Filter dan frame menempel pada kamera atau media itu, jadi ikut ke deck atau program mana pun ia dipakai.
- **Efek sinematik (tombol SINEMA di panel Overlay, Shift+C):** tampilan ala konser dan film yang bisa dipilih per program lewat TERAPKAN KE (MASTER, P1, P2 …), jadi tidak langsung ke semua program: frame Letterbox 2.39:1, Neon, Panel LED, Viewfinder kamera dan Film; lampu panggung, laser, flare anamorfik, light leak, aberasi kromatik, piksel LED, vignette dan grain. Ada preset KONSER, SINEMA, LED WALL, NEON, KAMERA dan BERSIH, plus intensitas, warna lampu dan kecepatan. Efek ikut berdenyut dengan beat.
- **Hitamkan layar:** BLACKOUT (K) menggelapkan semua display sekaligus (master, program tambahan dan deck). Tiap program tambahan juga punya tombol **HITAM** sendiri (di panel PROGRAM dan di kotak multiview) untuk menggelapkan hanya display yang memakai program itu.
- **Multi program (PROGRAM, Shift+P):** selain Program master (mix A/B dengan efek), kamu bisa membuat sampai 8 program tambahan, masing-masing dengan sumber sendiri (generator atau media Library), kecepatan, warna, reaksi audio, dan tombol EFEK MASTER, SINEMA dan OVERLAY (partikel, asap, api, teks/logo 3D dan overlay custom) untuk memilih efek apa saja yang dipakai program itu. Setiap program bisa dipilih sebagai sumber output di DISPLAY.
- Efek master: kaleidoskop, feedback, zoom, putar, warp, RGB split, piksel, hue, saturasi, cermin, invert, strobo dan blackout.
- Deteksi beat dari file musik atau mikrofon/line-in: onset detection (spectral flux), estimasi BPM, dan phase lock ke clock. Ada juga TAP, ÷2, ×2, SYNC dan LOCK.
- Beat FX: denyut (saklar utama denyut beat di semua visual), kilat, lompat warna, kaleido per bar, auto klip, auto fade, dan kuantisasi klip.
- **Teks & logo 3D:** unggah logo (tersimpan di browser) dan/atau ketik teks. Keduanya tampil sebagai judul dengan kedalaman 3D (extrude), gerakan Diam, Putar 3D, Goyang 3D, Spin, Denyut, Melayang atau Glitch, material Plastik (warna asli logo), Pelangi, Ikut hue, Emas, Krom atau Neon. Render 3D-nya realistis, dengan bevel, cahaya studio, pantulan dan bayangan, serta bisa berkedip mengikuti beat.
- **Overlay:** partikel, asap, api, percikan, salju dan hujan di atas semua visual. Bisa digabung, intensitasnya diatur, dan bereaksi pada musik.
- **Overlay custom:** impor gambar (PNG/GIF/WebP) atau video (MP4/WebM) sendiri lewat tombol CUSTOM di panel Overlay. Atur blend (Normal, Add, Screen, Multiply, Hapus hitam, Green screen), opacity, ukuran, posisi, putaran, warna, batas key dan kecepatan video, plus opsi DENYUT mengikuti beat. Klik kanan item untuk menghapus.
- 8 scene (F1–F8), MIDI learn, dan rekam ke WebM.
- **Multi-display (DISPLAY):** satu output per layar atau proyektor. Layar yang terhubung terdeteksi otomatis (Chrome/Edge). Area tiap output bisa diatur dengan seret kotak di peta, dan ada preset Duplikat, Bentang ↔ dan Bentang ↕. Tersedia mode skala Regang, Pas atau Penuh, balik horizontal/vertikal, kecerahan per output, dan pola uji. Tiap output bisa memilih **sumber** sendiri: Program, Deck A, Deck B, Deck A + efek, atau Deck B + efek. Jadi tiap layar bisa menampilkan gambar yang berbeda. Resolusi **Span** mengikuti total ukuran semua layar.
- **Remote HP (REMOTE):** scan QR, lalu kendalikan crossfader, klip, efek, beat FX, scene, strobo dan blackout dari HP. Ada juga preview video opsional. Koneksinya peer-to-peer lewat WebRTC (PeerJS), jadi tidak perlu server sendiri.
- Kalau dibuka langsung di HP, muncul pemberitahuan bahwa MixMotion khusus desktop/laptop, beserta petunjuk memakai REMOTE.
- Saat dibuka, kedua deck berisi klip **Hitam**, jadi output gelap sampai kamu memilih klip.
- **Dukungan 4K:** resolusi Auto mengikuti layar sampai 4K (3840×2160), atau pilih 4K/1440p/1080p/720p/540p. Bila FPS turun, kualitas render deck turun dulu, lalu resolusi auto turun bertahap. Span multi-display bisa sampai ±8 MP. Tekstur teks/logo 3D otomatis jadi 2048 px di resolusi tinggi.
- **Mode Gereja (tab GEREJA di kiri atas):** tampilan operator ala ProPresenter.
  - Kiri: **Ibadah** (susunan lagu/teks untuk satu ibadah, bisa diurutkan ↑↓) dan **Lagu & teks** (pencarian, + BARU, IMPOR file .txt).
  - Tengah: semua slide lagu terpilih. Klik slide untuk menayangkannya; label bagian berwarna (Bait biru, Reff merah, Bridge ungu, Intro abu-abu).
  - Kanan: monitor program, slide BERIKUTNYA, tombol HAPUS SEMUA (F1), HAPUS TEKS (F2), HAPUS LATAR (F3), LOGO (F4), pilihan latar (generator atau media Library, dengan crossfade), gaya teks (huruf, posisi tengah/bawah/atas/lower third, warna, ukuran, bayangan, garis, kotak, kapital, durasi fade) dan **Teks cepat** untuk ayat atau pengumuman beserta referensinya.
  - Latar: + MEDIA (impor video/gambar langsung dari tab Gereja), CAM, atau pilih media Library dan generator; klik kanan media untuk loop, mute dan crop.
  - Overlay di tab Gereja: partikel, asap, api, percikan, salju, hujan, overlay custom (CUSTOM), sinematik (SINEMA) dan intensitas.
  - Animasi lirik: Fade, Naik, Zoom, Geser, Sapuan, Blur, dengan durasi 0,25–1,2 s, plus gerak saat tampil: Melayang, Denyut beat, Bernapas.
  - Keyboard: Spasi / → / ↓ / PageDown = slide berikutnya (di akhir lagu lanjut ke item ibadah berikutnya), ← / ↑ / PageUp = sebelumnya, Home = slide pertama.
  - Format lirik: baris kosong memisahkan slide, [Bait 1], [Reff], [Bridge] memberi label. Bisa juga dipecah otomatis tiap 1–4 baris. Lagu, susunan ibadah dan gaya teks tersimpan di browser.
  - Teks tampil di master dan di program yang OVERLAY-nya menyala, jadi bisa ada program bersih tanpa teks (misalnya untuk livestream).
  - **Stage display:** di DISPLAY pilih sumber "Stage display (gereja)" untuk layar pemusik/pembicara: slide sekarang, slide berikutnya dan jam.
- **Render adaptif (bawaan aktif):** bila GPU tidak kuat, resolusi render turun bertahap (85% → 50%) supaya gerakan tetap mulus di master, program dan semua output, lalu naik lagi saat GPU longgar. Label FPS menampilkan waktu GPU per frame ("GPU 12.3 ms") dan persentase render. Bisa dimatikan di bantuan (H) → RENDER: Tetap (tajam). Versi app terlihat di sana dan di tooltip label FPS. Rekaman (REC) mengambil tepat satu frame per render, dan nama filenya memuat versi app.
- **Skala tampilan:** UI otomatis membesar di layar 1440p (125%) dan 4K (200%), atau atur manual di panel bantuan (H).
- **Siap dipakai live:** label LIVE/PREVIEW di tiap deck menunjukkan deck mana yang sedang tampil di program; BLACKOUT darurat ada di samping AUTO; layar tidak tidur selama aplikasi dipakai (Wake Lock); browser meminta konfirmasi sebelum tab ditutup saat ada output, rekaman atau media terbuka.

## Menjalankan

- **Lokal:** buka `index.html` di Chrome atau Edge.
- **GitHub Pages:** buka Settings → Pages, pilih branch `main` dan folder `/ (root)`, lalu buka URL yang diberikan.

Kamera, mikrofon, MIDI, DISPLAY dan REMOTE butuh halaman yang dibuka langsung, atau dihosting lewat HTTPS seperti GitHub Pages. Untuk remote HP dan kamera HP, pakai GitHub Pages (atau hosting HTTPS lain) supaya link di QR bisa dibuka dari HP. Remote dan multi-display tidak jalan di dalam iframe yang dibatasi.

Remote dan kamera HP memakai server sinyal publik PeerJS dan library dari jsDelivr, jadi komputer dan HP perlu internet. Di jaringan yang sangat ketat (tanpa TURN), koneksi peer-to-peer bisa gagal.

## Pintasan keyboard

| Tombol | Fungsi |
|---|---|
| 1–9 / Q–O | Klip deck A / deck B |
| , / . (Shift untuk deck B) | Klip sebelum / berikut |
| Z / X / C | Crossfader ke A / tengah / B |
| ← → (Shift = halus) | Geser crossfader |
| A / Enter | Transisi AUTO |
| B (Shift = mundur) | Ganti mode blend |
| V / Shift+V | Ganti jenis / durasi transisi |
| Spasi | Tap tempo |
| [ / ] (Shift = 0.1) | BPM −1 / +1 |
| \ | SYNC (ketukan berikut = 1) |
| L | Lock BPM |
| S | Strobo: tahan = sesaat, ketuk = nyala terus, ketuk lagi = mati (juga berlaku di output program). Shortcut keyboard tetap jalan setelah memakai dropdown, dan juga bisa ditekan dari jendela output. |
| K | Blackout |
| M / N | Cermin / invert |
| ↑ ↓ | Kecerahan master |
| 0 | Reset efek |
| G / Shift+G | Teks / logo tampil |
| Shift+8 | Ganti gerakan teks & logo |
| Shift+9 | Matikan semua overlay |
| Shift+0 | Tampilkan/sembunyikan overlay custom |
| Shift+C | Efek sinematik tampil/sembunyi |
| Shift+M | Multiview di monitor tengah |
| Shift+L | Impor media ke Library |
| Shift+P | Panel program output |
| Shift+1–7 | Beat FX: denyut, kilat, warna, kaleido, auto klip, auto fade, kuantisasi |
| F1–F8 / Shift+F1–F8 | Panggil / simpan scene |
| D / Shift+D | Panel multi-display / buka semua output |
| P | Pola uji di semua output |
| J | Remote HP |
| Shift+R | Rekam mulai / berhenti |
| F | Layar penuh |
| H / ? | Bantuan |

## Struktur

```
index.html              aplikasi lengkap
docs/LINK-PROTOCOL.md   format pesan antar-aplikasi MixDeck
```
