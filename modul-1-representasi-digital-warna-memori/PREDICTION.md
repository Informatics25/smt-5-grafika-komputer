# Modul 1 — Prediksi Tertulis & Diagnosis Pra-Perbaikan

> **ATURAN WAJIB:** Lengkapi file ini dan lakukan `git commit` manual **SEBELUM** menjalankan `format_compare.py` atau membaca solusi `gamma_resize_bug.py`.

---

## 1. Diagnosis Pra-Perbaikan: `gamma_resize_bug.py` (Lab 2 Item 2)

> **Catatan Integritas:** Diagnosis di bawah ini disusun murni dari pemeriksaan statistik nilai pixel mentah berkas `code/Module1/data/thumb_buggy.ppm` `(128×128×3)` dibandingkan dengan `code/Module1/data/relief.ppm` `(256×256×3)` dan hasil *downscale* 2×2 *linear-light* referensi, **tanpa** membaca kode sumber `gamma_resize_bug.py`.

- **Pengamatan dari nilai pixel (tanpa membaca kode perbaikan):**
  - Citra sumber `data/relief.ppm` `(256, 256, 3, uint8)` memiliki rata-rata nilai kode keseluruhan **`144.20`** (kanal R: `159.88`, G: `146.12`, B: `126.59`) dengan median **`155.0`**.
  - Citra *thumbnail* bermasalah `data/thumb_buggy.ppm` `(128, 128, 3, uint8)` memiliki rata-rata nilai kode yang **identik tepat** dengan citra sumber: keseluruhan **`144.20`** (kanal R: `159.88`, G: `146.12`, B: `126.59`), dengan median histogram bergeser turun ke **`144.0`**.
  - Ketika dibandingkan terhadap hasil *downscale* 2×2 *box filter* yang dilakukan di ruang cahaya linear (*sRGB decode* $\to$ rata-rata blok 2×2 $\to$ *sRGB encode*), referensi linear menghasilkan rata-rata keseluruhan **`164.44`** dan median **`164.0`**.
  - Selisih kuantitatif (`ref_linear - thumb_buggy`):
    - **Selisih kode rata-rata:** **`+20.24` kode** (secara sistematis lebih gelap).
    - **Selisih kode maksimum:** **`+42` kode** (minimum `+4` kode).
    - **Proporsi sampel lebih gelap:** **`100.0%`** nilai kanal pixel pada `thumb_buggy.ppm` lebih gelap daripada referensi linear (`0.0%` sama, `0.0%` lebih terang), dan median histogram bergeser ke kiri sebesar **`-20.0` kode** (`164.0` $\to$ `144.0`).

- **Hipotesis akar masalah:**
  - Fakta bahwa rata-rata aritmetika kode sRGB `thumb_buggy.ppm` persis sama dengan `relief.ppm` (`144.20` vs `144.20`) membuktikan bahwa operasi *downscale* 2×2 pada `gamma_resize_bug.py` dilakukan dengan **merata-ratakan nilai kode sRGB 8-bit secara langsung di ruang gamma (*naive gamma-space box average*)** tanpa melakukan *decode* ke ruang *linear light* terlebih dahulu.
  - Karena fungsi *decode* sRGB bersifat cembung ($\ell \approx c^{2.2}$), ketidaksetaraan Jensen menjamin rata-rata kode sRGB selalu menghasilkan cahaya lebih gelap dibanding rata-rata energi cahaya linear yang di-*encode* kembali—terutama mencolok pada area berfrekuensi tinggi dan berkontras tajam seperti pahatan relief batu. Perbaikannya adalah melakukan `srgb_to_linear` sebelum merata-ratakan blok 2×2, lalu `linear_to_srgb` setelahnya.

---

## 2. Prediksi Keputusan Format Berkas (Lab 3 Item 1)

> **Catatan Integritas:** Prediksi di bawah ini ditulis **sebelum** menjalankan `format_compare.py` maupun melihat keluaran perbandingan format.

- **Crop 1 — Region Halus (`data/crop_smooth.ppm`, langit / dinding polos):**
  - **Prediksi format ukuran terkecil:** Format **lossy modern (WebP lossy / AVIF jika tersedia)** dan **JPEG kualitas rendah–menengah (`q=40`, `q=75`)** akan jauh paling kecil (orde beberapa ratus byte hingga beberapa KB) karena sinyal didominasi frekuensi sangat rendah (koefisien DC & AC rendah). **PNG** dan **WebP lossless** akan berukuran jauh lebih besar dibandingkan varian lossy karena tetap menyimpan variasi halus/derau tiap pixel secara eksak, meski PNG masih bisa terkompresi lumayan baik jika gradiennya sintetis halus.
  - **Prediksi kualitas visual / PSNR:** Pada region halus hampir tidak ada tepi tajam berfrekuensi tinggi, sehingga bahkan pada kualitas lossy sedang (`JPG q=75` atau `WebP lossy`) kualitas visual akan tetap nyaris transparan dengan **PSNR tinggi ($\gtrsim 38\text{–}45\text{ dB}$)**; namun pada `JPG q=40` mungkin mulai muncul sedikit *banding* halus atau batas blok $8\times8$ pada gradien pelan (PSNR turun ke sekitar $33\text{–}38\text{ dB}$).

- **Crop 2 — Region Berfrekuensi Tinggi (`data/crop_hifreq.ppm`, relief batu / ukiran halus):**
  - **Prediksi urutan ukuran berkas (dari terkecil ke terbesar):**
    1. `JPG q=40` (atau `WebP lossy` / `AVIF` jika dibandingkan pada target kualitas rendah) — terkecil
    2. `JPG q=75`
    3. `JPG q=92`
    4. `WebP lossless`
    5. `PNG` — terbesar (karena entropi spasial bekas pahat tinggi sehingga kompresi lossless hanya mendapat rasio kecil; bahkan `JPG q=92` diprediksi masih lebih kecil daripada `PNG`).
  - **Prediksi artefak JPEG yang muncul & ambang kualitasnya:**
    - Artefak utama yang muncul adalah ***ringing* (*mosquito noise*)** di sekitar tepi tajam ukiran/pahat serta ***blocking* grid $8\times8$** yang menghaluskan atau memutus punggung pahatan halus.
    - Pada **`q=92`**, artefak diprediksi hampir tidak terlihat oleh mata (PSNR tinggi, $\sim 34\text{–}40\text{ dB}$).
    - Pada **`q=75`**, tekstur halus mulai sedikit melunak dan *ringing* tipis mulai bisa dideteksi bila diperbesar (PSNR moderat, $\sim 29\text{–}34\text{ dB}$).
    - Pada **`q=40`**, artefak ***blocking* $8\times8$** dan ***ringing*** di sepanjang garis pahat akan **terlihat sangat jelas** dengan penurunan PSNR yang signifikan ($\lesssim 25\text{–}29\text{ dB}$).
