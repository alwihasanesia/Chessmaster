# Chessmaster ♟️

Permainan catur gratis melawan mesin, dalam satu file HTML (tanpa instalasi, tanpa server). Buka `index.html` di browser, atau mainkan lewat GitHub Pages.

## Fitur
- 4 level mesin (alpha-beta + quiescence) dan level 5 **Adaptif** yang mempelajari kebiasaan/kesalahan lawan (machine learning ringan, disimpan di browser)
- **Self-play**: mesin berlatih melawan dirinya sendiri (bobot posisi, eksperimental)
- **Sistem ELO** untuk pemain dan mesin (awal 1000; Menyerah, Batalkan = tidak dihitung, Reset Elo)
- Aturan lengkap: rokade, en passant, promosi, remis (chess.js)

## Menjalankan
Buka `index.html`. Semua data (profil ML, bobot, ELO) disimpan di `localStorage` browser.

## Lisensi
Kode permainan bebas dipakai untuk belajar. chess.js © Jeff Hlywa (BSD-2-Clause), disertakan di dalam file.
