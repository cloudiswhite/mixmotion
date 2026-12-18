# MixMotion

Aplikasi VJ (video/visual jockey) yang berjalan langsung di browser, tanpa instalasi dan tanpa server. Seluruh aplikasi ada di satu file `index.html` (WebGL2, tanpa library).

Bagian dari keluarga aplikasi **MixDeck**. Aplikasi MixDeck lain bisa terhubung lewat [MixDeck Link](docs/LINK-PROTOCOL.md).

## Fitur

- Dua deck (A/B) dengan crossfader, 5 mode blend, dan transisi Fade, Wipe, Dissolve dan Iris yang durasinya mengikuti beat (1–16 beat).
- 9 generator visual bawaan, ditambah video, gambar dan kamera milikmu sendiri (seret file ke deck).
- Efek master: kaleidoskop, feedback, zoom, putar, warp, RGB split, piksel, hue, saturasi, cermin, invert, strobo dan blackout.
- Deteksi beat dari file musik atau mikrofon/line-in: onset detection (spectral flux), estimasi BPM, dan phase lock ke clock. Ada juga TAP, ÷2, ×2, SYNC dan LOCK.
- Beat FX: denyut, kilat, lompat warna, kaleido per bar, auto klip, auto fade, dan kuantisasi klip.
- Lapisan teks, 8 scene (F1–F8), MIDI learn, output kedua untuk proyektor, dan rekam ke WebM.
- Resolusi otomatis mengikuti layar (atau 540p/720p/1080p). Kualitas render otomatis turun bila FPS turun, supaya tetap lancar di laptop biasa.

## Menjalankan

- **Lokal:** buka `index.html` di Chrome atau Edge.
- **GitHub Pages:** buka Settings → Pages, pilih branch `main` dan folder `/ (root)`, lalu buka URL yang diberikan.

Kamera, mikrofon, MIDI dan jendela output butuh halaman yang dibuka langsung, atau dihosting lewat HTTPS seperti GitHub Pages. Fitur ini tidak jalan di dalam iframe yang dibatasi.

## Pintasan keyboard

| Tombol | Fungsi |
|---|---|
| 1–9 / Q–O | Klip deck A / deck B |
| Z / X / C | Crossfader ke A / tengah / B |
| ← → | Geser crossfader |
| Enter | Transisi AUTO |
| Spasi | Tap tempo |
| S (tahan) | Strobo |
| K | Blackout |
| M | Cermin |
| F | Layar penuh |
| F1–F8 / Shift+F1–F8 | Panggil / simpan scene |

## Struktur

```
index.html              aplikasi lengkap
docs/LINK-PROTOCOL.md   format pesan antar-aplikasi MixDeck
```
