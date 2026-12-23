# MixMotion

Aplikasi VJ (video/visual jockey) yang berjalan langsung di browser, tanpa instalasi dan tanpa server. Seluruh aplikasi ada di satu file `index.html` (WebGL2, tanpa library).

Bagian dari keluarga aplikasi **MixDeck**. Aplikasi MixDeck lain bisa terhubung lewat [MixDeck Link](docs/LINK-PROTOCOL.md). Mixdeck di HP atau perangkat lain tersambung lewat kode/QR di tombol LINK (perlu internet).

## Fitur

- **Mode ARENA (tab VJ | ARENA | GEREJA):** tampilan komposisi ala aplikasi VJ pro. Grid **layer × kolom**: tiap baris adalah layer yang ditumpuk dari bawah ke atas, tiap kolom adalah satu bagian/scene. Klik slot = klip main di layer itu; klik judul kolom (atau tombol 1–9) = semua layer berganti sekaligus. Dibangun di atas mesin yang sama, jadi crossfader, efek master, overlay, teks, DISPLAY, program, multiview dan REC tetap bekerja.
  - **Layer:** opacity (bisa MIDI), 10 mode blend (Normal, Add, Screen, Multiply, Overlay, Difference, Lighten, Darken, Subtract, Luma key), bypass, solo, stop, sisi crossfader (A|B, A, B), transisi per layer (Cut, Fade, Wipe, Zoom, Dissolve) dengan durasi dalam beat, autopilot (berikutnya / acak tiap N beat), preview live, naik/turun, ganti nama, hapus. Sampai 16 layer dan 64 kolom.
  - **Efek per layer dan per klip:** zoom, rotasi, putar terus, geser X/Y (untuk picture-in-picture), kaleido, cermin, piksel, RGB split, hue, saturasi, terang, kontras, invert, denyut zoom dan denyut opacity mengikuti beat. Efek klip ditumpuk di atas efek layer.
  - **Klip:** kecepatan, warna, reaksi audio, video mulai dari awal saat dipicu, duplikat, kosongkan. KUANTISASI membuat klip/kolom berganti tepat di ketukan berikutnya.
  - **Sumber:** generator, media dan kamera bisa diklik ke slot terpilih atau diseret ke slot mana saja; file dari komputer bisa langsung dijatuhkan ke slot; slot bisa dipindah (Ctrl = salin).
  - **Komposisi:** tersimpan otomatis di browser, bisa EKSPOR/IMPOR sebagai file `.mixarena.json` (media dicocokkan lewat nama). Tab KOMPOSISI berisi efek master, beat FX, audio, overlay, teks dan scene.
  - **Dari HP:** di remote HP (REMOTE → scan QR) ada tab **ARENA**: grid slot dengan gambar kecil, tombol kolom, ◀ KOLOM / KOLOM ▶, STOP SEMUA, dan per layer sisi crossfader, bypass, solo, stop serta slider opacity. Bila laptop belum di mode Arena, HP bisa membukanya.
  - **Pintasan Arena:** 1–9 kolom, Q–O pilih layer, , / . kolom sebelum/berikut, Backspace stop layer (Shift = semua). Semua tombol slot, kolom, layer dan slider efek bisa di-MIDI learn.
- **Logo dan warna tema:** logo MixMotion (huruf M biru dengan tombol play) dipakai sebagai ikon tab dan di bilah atas. Warna tema mengikuti logo: biru untuk tombol utama, tab dan pilihan aktif; merah tetap dipakai untuk tanda LIVE/ON AIR, REC dan hapus supaya mudah dibedakan.

- Dua deck (A/B) dengan crossfader, 5 mode blend, dan transisi Fade, Wipe, Dissolve dan Iris yang durasinya mengikuti beat (1–16 beat).
- 9 generator visual bawaan di bank klip tiap deck.
- **Library media:** impor video, gambar atau kamera dari komputer (+ MEDIA, CAM, Shift+L, atau seret file ke Library). Dari Library, tombol +A / +B (atau seret ke deck) memasukkan media ke list klip deck A atau B tanpa langsung tayang; mainkan dari list deck seperti klip biasa. Klik kanan media di list deck untuk mengeluarkannya. Tombol P1, P2 … langsung mengirim media ke program tambahan. Label kecil di tiap media menunjukkan list dan program yang memakainya.
- **Pengaturan media (⚙ / klik dua kali):** LOOP, MUTE (suara video), timeline dengan putar/jeda dan geser posisi, crop (seret kotak kuning atau atur Kiri/Atas/Lebar/Tinggi), CERMIN, serta filter dan frame dengan pratinjau hasil. Timeline video juga tampil di bawah preview deck A dan B, dan bisa diklik untuk pindah posisi.
- **Multiview (tombol MULTIVIEW di monitor, Shift+M):** monitor tengah dibagi menjadi grid berisi Master, setiap program tambahan (deck hanya muncul bila dipakai sebagai sumber display). Setiap kotak menampilkan display yang memakainya (● = jendela output terbuka), jadi kamu bisa melihat isi semua layar sekaligus. Output tetap berjalan normal.
- **Kamera HP dan multicam (CAM HP di Library, atau REMOTE → KAMERA HP):** scan QR dengan satu atau beberapa HP, tekan MULAI KAMERA, dan tiap HP masuk Library sebagai kamera live sendiri (Kamera HP 1, 2, 3 … atau nama yang diketik di HP). Pakai seperti media lain: +A/+B ke list deck, atau langsung ke program. Di HP bisa pilih kamera depan/belakang, kualitas 480p/720p/1080p (bawaan 1080p) dan 30/60 fps. Video dikirim dengan H.264 dan bitrate awal tinggi supaya tidak pecah saat bergerak, dan diputar dengan buffer kecil supaya gerakannya halus. Kamera HP otomatis memakai **stabilizer digital** (geser dan putar dihaluskan, sedikit zoom untuk menyembunyikan tepi); kekuatannya diatur di ⚙ → Stabilizer, dan ada juga ⚙ → Ketajaman (bawaan 0,35 untuk kamera HP), dan bisa juga dipakai untuk video biasa; dari komputer tombol BALIK mengganti kamera HP dari jauh. Lampu tally di HP menyala merah (ON AIR) saat kamera itu tayang dan hijau saat siap di deck. Bila HP terputus gambarnya hitam, lalu otomatis tersambung lagi. Tombol CAM juga bisa ditekan berulang untuk menambah beberapa kamera USB / capture card di komputer.
- **Di halaman kamera HP:** tombol LAYAR PENUH (atau ketuk dua kali video) menampilkan kamera satu layar dengan tally, zoom dan tombol. Zoom lewat cubit, slider atau tombol 0.5×/1×/2×/3×/5×; memakai zoom asli HP bila browser mendukung, selain itu zoom digital (MixMotion memotong gambar). PENGATURAN MANUAL menampilkan exposure, shutter, ISO, fokus, white balance dan senter sesuai dukungan HP (iPhone/Safari biasanya hanya zoom), plus KOREKSI GAMBAR (terang, kontras, saturasi) yang diterapkan di MixMotion untuk semua HP.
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
  - **ALKITAB (Shift+B):** ketik referensi (Yoh 3:16-18, Mazmur 23, 1 Kor 13:4-7) atau kata kunci, pilih terjemahan (TB dan lainnya), pilih ayat (klik, Shift+klik untuk rentang), atur 1–3 ayat per slide, lalu TAYANG atau SIMPAN KE IBADAH. Teks dari bolls.life (butuh internet).
  - **CARI LIRIK (Shift+L):** cari lirik online berdasarkan judul, penyanyi atau kata kunci (lrclib.net), lihat dan rapikan, lalu SIMPAN atau SIMPAN + IBADAH. Tombol GOOGLE membuka pencarian di tab baru untuk lagu yang belum ada; tempel liriknya di kotak kanan.
  - **Navigasi cepat:** 1–9/0 langsung ke slide 1–10 (ketik 1 lalu 2 dengan cepat = slide 12), V/C/P/B = Bait/Reff/Pre-chorus/Bridge berikutnya, I/E/T = Intro/Ending/Tag, Home/End, Shift+→/← = lagu berikut/sebelumnya, / atau Ctrl+F = cari lagu. Daftar lengkap di tombol PINTASAN.
  - **SLIDE PASTOR (tab di panel kiri):** IMPOR file **PDF** atau **PowerPoint (.pptx)**. Tiap halaman/slide jadi gambar penuh dan tersimpan di browser (IndexedDB), jadi tetap ada setelah app dibuka lagi. Bisa dimasukkan ke susunan ibadah, ditayangkan dengan klik / Spasi / angka, memakai animasi transisi yang sama, dan stage display menampilkan slide sekarang, slide berikutnya serta catatan pembicara (speaker notes dari PPTX). PDF tampil persis seperti aslinya. PPTX dibaca sederhana (latar, gambar, kotak teks, bentuk berwarna, grup); tabel, grafik, SmartArt dan efek animasi PowerPoint tidak ikut, jadi untuk tampilan persis simpan dulu sebagai PDF dari PowerPoint. Pembaca PDF (pdf.js) dan PPTX (JSZip) dimuat dari jsDelivr saat pertama dipakai.
  - **MEDIA (tab di panel kiri):** IMPOR video dan gambar; satu kali impor menjadi satu set slide (tersimpan di browser). Video tayang penuh dengan tombol LOOP dan SUARA, gambar memakai animasi transisi yang sama dengan lirik.
  - **Bar TRANSISI (di atas Library):** pilih transisi slide (Fade, Naik, Turun, Zoom, Zoom besar, Geser, Sapuan, Tirai, Lingkaran, Blur) dan lamanya (Cut sampai 3 detik), serta transisi latar (Fade, Wipe, Dissolve, Iris) dan lamanya (Cut sampai 5 detik). Pilihan ini sama dengan yang di tab TEKS dan LATAR.
  - **LIBRARY (bawah grid slide):** semua media dan kamera dari Library (video, gambar, CAM, CAM HP) tampil sebagai kartu. Arahkan kursor ke kartu: LATAR = tayang sebagai latar sekarang, KE SLIDE = lalu klik slide atau lagu untuk memasang latar khusus, OVERLAY = jadikan overlay di atas gambar (klik lagi untuk mematikan). Klik dua kali = latar, klik kanan = pengaturan (loop, mute, crop, filter).
  - **Media Library jadi slide sendiri:** di kartu Library tekan + SLIDE (atau seret kartu ke grid saat set "Slide dari Library" dipilih). Slide masuk set ◧ di tab MEDIA kiri. Tiap slide punya tombol DEPAN / LATAR: DEPAN = media tampil penuh di depan teks dan latar, LATAR = media jadi latar di belakang teks (dengan crossfade). ✕ mengeluarkan slide. Kamera juga bisa dijadikan slide.
  - **Pindah ke tab Gereja** otomatis mematikan DENYUT dan LOGO; saat kembali ke tab VJ keduanya menyala lagi bila tadinya menyala. Logo tetap bisa dinyalakan dengan F4.
  - **Latar per slide / per lagu:** seret kartu Library ke slide (latar slide itu) atau ke lagu di daftar (latar seluruh lagu). Saat slide ditayangkan, latarnya ikut berganti dengan crossfade. Label kuning ▧ menunjukkan latarnya; klik kanan label untuk melepas. Pengaturan ini tersimpan; media sendiri hanya ada selama app terbuka, jadi setelah dibuka ulang impor lagi file dengan nama yang sama (label abu-abu dicoret berarti medianya belum ada).
  - **Drag & drop:** kartu Library ke monitor atau tombol latar = latar sekarang, ke baris Overlay = overlay; lagu dari daftar ke Ibadah = masuk susunan ibadah, baris Ibadah bisa diseret untuk mengubah urutan; file dari komputer: ke strip Library = masuk Library, ke daftar atau grid = .txt jadi lagu, .pdf/.pptx jadi slide pastor, video/gambar jadi set slide media; ke monitor = masuk Library dan langsung jadi latar.
  - **LATAR GRATIS (tab LATAR atau header Library):**
    - BAWAAN: 9 latar bergerak modern yang dibuat langsung oleh app (Bokeh Emas, Sinar Surga, Aurora, Gradien Lembut, Awan Senja, Debu Cahaya, Garis Gelombang, Salib Cahaya, Geometri). Tidak perlu internet, tajam di 4K, warnanya bisa diubah dengan Hue.
    - WIKIMEDIA: cari video atau gambar berlisensi bebas di Wikimedia Commons tanpa daftar. Sebagian lisensi (CC BY / BY-SA) meminta nama pembuat dicantumkan; nama dan lisensinya tampil di kartu.
    - PIXABAY / PEXELS: video dan foto berkualitas tinggi, gratis dan tanpa wajib atribusi. Perlu API key gratis (daftar di situsnya, tempel key sekali, tersimpan di browser).
    - PASANG = unduh, simpan di browser, lalu langsung jadi latar. + LIBRARY = unduh dan simpan saja. Latar yang diunduh otomatis masuk Library lagi setiap app dibuka (tab TERSIMPAN untuk melihat atau menghapus). Bila sebuah situs menolak unduhan langsung, halaman file dibuka di tab baru untuk diunduh manual.
  - **Font dan gaya teks (tab TEKS, dengan pratinjau):** 35 Google Fonts modern (Montserrat, Poppins, Plus Jakarta Sans, Bebas Neue, Playfair Display, Cinzel, Great Vibes, dll., dimuat saat dipilih), font bawaan, + FONT untuk memakai file font sendiri (.ttf/.otf/.woff, tersimpan di browser), dan KOMPUTER untuk menampilkan font yang terpasang (Chrome/Edge). Atur ketebalan, miring, kapital, rata kiri/tengah/kanan, warna teks dan referensi, ukuran, jarak huruf, jarak baris, lebar teks, garis tepi (tebal + warna), bayangan (lembut + warna), dan kotak (warna + kepekatan). GAYA BAWAAN mengembalikan semuanya.
  - **EKSPOR / IMPOR ibadah (header panel Ibadah):** EKSPOR menyimpan satu file .mmx berisi susunan ibadah, lagu dan teks, slide pastor dan set media, video/gambar latar yang dipakai, gaya teks, font sendiri, timer dan pesan. IMPOR (atau seret file .mmx ke app) memulihkan semuanya di komputer mana pun, jadi tidak perlu menyetel ulang. Kamera tidak ikut disimpan.
  - **Panel kanan bertab:** LATAR · OVERLAY · TEKS · TIMER · PESAN, dengan tombol HAPUS SEMUA/TEKS/LATAR/LOGO selalu di atas. Di bawah monitor ada baris SEKARANG (slide yang tayang) dan BERIKUTNYA.
  - **TIMER (Shift+T mulai/jeda):** hitung mundur (preset 1–30 menit atau ketik 4:30), mundur ke jam tertentu (mis. 09:00 untuk countdown sebelum ibadah), atau stopwatch. Bisa tampil di layar jemaat (pojok atas, pojok bawah, atau layar penuh dengan judul seperti "Ibadah dimulai dalam") dan di stage display. Warna kuning di menit terakhir, merah saat lewat waktu; opsi SEMBUNYI SAAT HABIS.
  - **Gaya hitung mundur layar penuh (TIMER → Layar penuh → GAYA, dengan pratinjau):** Klasik, Cincin progres (cincin yang berkurang + 60 garis detik), Flip clock (kartu yang membalik), Gulir/odometer (angka meluncur), Neon (berkedip seperti lampu neon), Minimal + bar (angka tipis rata kiri, bar progres, jam sekarang), Denyut (angka berdenyut tiap detik dengan riak), dan Kaca (panel glass dengan kilau). Atur warna aksen, GELAP (kegelapan latar), FONT TEKS (pakai font dari tab TEKS), 10 DETIK (angka besar yang berdenyut di 10 detik terakhir) dan teks saat waktu habis (mis. "Selamat beribadah").
  - **PESAN (Shift+N):** pesan berjalan atau diam di pita bawah/atas layar jemaat (warna teks, warna pita, kecepatan). Pesan ke stage untuk pembicara/pemusik (KIRIM, atau tombol cepat 5 MENIT LAGI, PERLAMBAT, ULANGI REFF, PENUTUP) tampil berkedip di stage display. Teks cepat untuk ayat dan pengumuman juga ada di tab ini.
  - **Slide otomatis (tab TIMER → AUTO):** slide item yang sedang tayang berganti sendiri tiap 3–60 detik, dengan ULANG dari awal; video ditunggu sampai selesai. Cocok untuk pengumuman sebelum ibadah.
  - **Hapus:** arahkan kursor ke item di daftar Lagu / Slide / Media, tekan ✕ lalu HAPUS? untuk konfirmasi. Bisa juga dari EDIT/NAMA → HAPUS.
  - Keyboard: Spasi / → / ↓ / PageDown = slide berikutnya (di akhir lagu lanjut ke item ibadah berikutnya), ← / ↑ / PageUp = sebelumnya, Home = slide pertama.
  - Format lirik: baris kosong atau --- memisahkan slide. Label bagian dikenali dari [Bait 1], [Intro] 2X, atau baris seperti "Verse 1:", "Chorus 2X", "Pre-Chorus", "Bridge", "Ending".
  - Multiview di tab Gereja menampilkan tile STAGE (tampilan stage display) di samping Master dan program. Bisa juga dipecah otomatis tiap 1–4 baris. Lagu, susunan ibadah dan gaya teks tersimpan di browser.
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
| Mode Gereja | Tombol VJ (klip, crossfader, efek, scene) dimatikan agar tidak salah tekan; yang tetap jalan: H, F, D, J, K, Shift+M, Shift+R. Shift+T timer, Shift+N pesan berjalan |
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
