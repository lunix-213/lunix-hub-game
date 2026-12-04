# LUNIX Game — Portal Game Edukasi Interaktif

Satu portal web modular yang menyatukan seluruh game edukasi **LUNIX Game**, berjalan **100% client-side offline** dengan penyimpanan lokal **IndexedDB**, **1 Ruang Profil Terpadu**, serta **Backup & Restore (`.json`)** lintas game.

## Daftar Game Terpasang
- **LUNIX SQL Game** (*Chronicles of the Query Realm*) — 8 Bab · 34 Misi · `games/sql/`
- **LUNIX Math Game** (*Arithmetica: Ekspedisi Kapal Langit*) — 8 Pulau · 40 Misi · `games/math/`

## Keunggulan Arsitektur
- **Cukup 1x Upload ke GitHub Pages**: Upload seluruh isi folder `lunix-hub-game` ke repositori GitHub dan aktifkan GitHub Pages pada branch utama (`/` root).
- **100% Lazy-Loading & Terisolasi**: Halaman Portal super ringan (~35 KB); tiap game berada di sub-modul `games/<slug>/` sehingga hemat RAM, hemat GPU, dan bebas bentrok antar game.
- **1 Ruang Profil & Backup/Restore**: Atur Nama, Avatar, Tema (Gelap/Terang), dan Suara sekali di Portal — otomatis tersinkron ke seluruh game, dilengkapi ekspor/impor file `.json` dan tombol kembali `← Hub`.
- **Ter-minifikasi & Ter-obfuskasi Aman**: Setiap modul dibungkus closure privat tanpa eksposur variabel global, dilengkapi Content Security Policy (CSP) dan tanpa pelacak eksternal.

## Cara Menjalankan Lokal (Offline)
Cukup buka `index.html` langsung di browser modern (Chrome, Edge, Firefox, Safari).
