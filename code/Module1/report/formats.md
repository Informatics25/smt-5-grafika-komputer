# Module 1 — Kebijakan Format Berkas (`Pusaka3D`)

Disusun berdasarkan pengukuran nyata `python format_compare.py` pada `data/crop_hifreq.ppm` (128×128, decoded 49,152 B) dan `data/crop_smooth.ppm` (118×118, decoded 41,772 B).

| Kegunaan | Format Dipilih | Kualitas / Mode | Alasan (Didukung Angka Pengukuran) |
| :--- | :--- | :--- | :--- |
| **Arsip Master** | **WebP Lossless** (atau **PNG**) | Lossless (`PSNR = inf`) | Menjaga 100% detail bekas pahat tanpa kehilangan permanen; pada `crop_hifreq.ppm`, WebP lossless 18,008 B (2.73×) — lebih dari 2× lebih hemat dari PNG 38,264 B (1.28×) dengan ketepatan bit-exact. |
| **Hero Image Web** | **WebP Lossy** (fallback **JPG**) | `q=92` | Pada `crop_smooth.ppm` hanya 508 B (82.23×, PSNR 48.3 dB) dan pada `crop_hifreq.ppm` 12,408 B (3.96×, PSNR 31.5 dB — lebih tinggi dari JPG q92 30.9 dB). |
| **Thumbnail / Preview** | **AVIF** (fallback **WebP / JPG**) | `q=40` (AVIF) / `q=75` (JPG) | AVIF q40 menghasilkan 3,208 B (15.32×, 27.3 dB) di `crop_hifreq` dan 367 B (113.82×, 43.1 dB) di `crop_smooth` — mengungguli JPG q75 (7,994 B, 26.9 dB) dalam ukuran maupun PSNR. |
| **Sumber Texture Modul 3** | **PNG / WebP Lossless** (sumber) &rarr; BCn/ASTC saat runtime | Lossless (master) | Mencegah artefak *double-compression* (blocking 8×8 pada JPG q40 menurunkan PSNR ke 22.1 dB) sebelum di-encode ke kompresi GPU (BCn/ASTC) dan dibentuk mipmap linear. |
| **Video Flythrough** | **MP4 (H.264 / AV1)** | ~8 Mbit/s (1080p 30 fps) | Klip mentah 1080p 30 fps membutuhkan 1.49 Gbit/s (1.74 GiB per 10 detik); H.264 ~8 Mbit/s memberi rasio kompresi ~187× dengan kompresi temporal antar-frame. |
