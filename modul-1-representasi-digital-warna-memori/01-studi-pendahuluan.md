# Modul 1 — Studi Pendahuluan (Pra-Modul)

> **Ketentuan:** Minimum 4 halaman, satu kolom, spasi baris 1.5. Gunakan kata-kata, diagram, dan persamaan sendiri.
> **Pustaka Wajib:**
> - Marschner & Shirley, *Fundamentals of Computer Graphics* (5e), Bab 3 (Raster Images) & Bab 19–20 (Colour, Light).
> - Hughes & van Dam et al., *Computer Graphics: Principles and Practice* (3e), Bab 17 (Image Representation) & bab warna.

---

## Q1. Sampel, Bit Depth, dan Aliasing
- **Q1.(a)** Definisikan *sampling* dan *kuantisasi* untuk sebuah citra 2D. Gambar sebuah sinyal 1D, titik-titik sampelnya, dan tangga (*stair-step*) hasil rekonstruksinya, lalu tandai jarak sampelnya ($\Delta$).
  - *[Ruang jawaban & diagram orisinal Anda]*
- **Q1.(b)** Nyatakan teorema sampling Nyquist-Shannon dalam satu kalimat. Untuk grid 1 sampel/pixel, berapa frekuensi spasial tertinggi (cycles/pixel) yang bisa direpresentasikan? Apa yang terjadi pada pola `0.7 cycles/pixel`?
  - *[Ruang jawaban Anda]*
- **Q1.(c)** Sebuah gradien hitam ke putih sepanjang 512 pixel pada bit depth 8-bit: hitung quantisation step ($q$), jumlah level abu-abu, dan lebar tiap pita datar (pixel). Ulangi untuk bit depth 5-bit.
  - *[Ruang hitungan manual Anda]*
- **Q1.(d)** Berikan dua contoh sehari-hari aliasing (1 spasial, 1 temporal) dan jelaskan masing-masing menggunakan kata *"undersampled"*.
  - *[Ruang jawaban Anda]*

## Q2. Model Warna dan Pertanyaan Gamma
- **Q2.(a)** Gambar kubus RGB (tandai hitam, putih, 3 primary, 3 secondary, diagonal abu-abu) dan silinder/kerucut HSV (label hue, saturation, value).
  - *[Ruang diagram Anda]*
- **Q2.(b)** Konversi `RGB = (200, 100, 50)` (0–255) ke HSV secara manual. Tunjukkan `max`, `min`, `chroma`, dan rumus `hue`.
  - *[Ruang hitungan manual Anda]*
- **Q2.(c)** Jelaskan perbedaan nilai sRGB-encoded vs linear-light. Mengapa berkas menyimpan yang encoded? Sketsakan kurva transfer sRGB dan tandai posisi kode 50% abu-abu tengah di linear light.
  - *[Ruang jawaban & sketsa Anda]*
- **Q2.(d)** Sebutkan tiga operasi citra yang salah jika dilakukan di ruang sRGB: (i) merata-ratakan/downscaling, (ii) alpha blending, (iii) lighting/skala kecerahan. Sebutkan arah error masing-masing.
  - *[Ruang jawaban Anda]*

## Q3. Memori, Waktu, dan Mata
- **Q3.(a)** Hitung ukuran tanpa kompresi 1 frame `1920x1080` RGB888 (byte, MB `/10^6`, MiB `/2^20`), klip 10 detik @ 30 fps, serta bandwidth (byte/s & bit/s). Tunjukkan setiap langkah.
  - *[Ruang hitungan manual Anda]*
- **Q3.(b)** Atlas texture `4096x4096` RGBA8: ukuran tanpa mip dan dengan mip chain penuh (faktor `4/3`). Berapa banyak atlas muat di VRAM 8 GiB, dan apa artinya bagi capstone dengan 200 texture?
  - *[Ruang hitungan manual Anda]*
- **Q3.(c)** Definisikan *flicker fusion*, rentang frekuensinya, dan ubah 24, 60, 120, 144 Hz menjadi budget waktu per frame (ms).
  - *[Ruang jawaban Anda]*
- **Q3.(d)** Mengapa bioskop 24 fps tidak tampak seperti slideshow, dan mengapa proyektor memakai shutter dua atau tiga bilah?
  - *[Ruang jawaban Anda]*

## Q4. Format Berkas
- **Q4.(a)** Buat tabel perbandingan JPG, PNG, GIF, MP4/H.264, WebP, dan AVIF (lossy/lossless, alpha channel, animasi, kegunaan tipikal).
  - *[Ruang tabel Anda]*
- **Q4.(b)** Prediksikan efek kompresi JPG kuat (sebutkan artefaknya) vs ukuran berkas PNG pada foto relief batu berukir. Pilih format untuk arsip vs kirim ke ponsel.
  - *[Ruang jawaban Anda]*
- **Q4.(c)** Mengapa screenshot teks tajam di PNG dan buram di JPG, sedangkan foto wajah berlaku sebaliknya?
  - *[Ruang jawaban Anda]*

## Q5. Insiden Nyata & Bertanggal (Gamma Space & Chart Tidak Aksesibel)
Baca dan rangkum (1 paragraf per kasus) lalu jawab Q5a–Q5d:
- *Linear workflow:* Larry Gritz & Eugene d'Eon, "The Importance of Being Linear," *GPU Gems 3* Bab 24 (NVIDIA, 2007) & CSS Color 4 (W3C, 2016–2022).
- *Aksesibilitas colormap:* Perubahan default `jet` &rarr; `viridis` di matplotlib 2.0 (Januari 2017) & talk SciPy 2015 oleh Nathaniel Smith & Stéfan van der Walt.
- **Q5.(a)** Cacat visual spesifik kasus gamma, operasi penyebabnya, dan mengapa decode ke linear memperbaikinya.
- **Q5.(b)** Dua masalah berbeda pada `jet` (persepsi & aksesibilitas).
- **Q5.(c)** Pemeriksaan/pengukuran/simulasi apa yang bisa menangkap masing-masing bug sebelum rilis?
- **Q5.(d)** Nyatakan tanggal dan sumber referensi lengkap.
  - *[Ruang analisis & sitasi Anda]*

---
**Kriteria Penilaian Studi Pendahuluan:** Ketepatan konseptual; kebenaran aritmetika manual (Q1c, Q2b, Q3a–c); kualitas diagram kubus RGB/kurva sRGB/sampling; kedalaman analisis insiden (Q5).
