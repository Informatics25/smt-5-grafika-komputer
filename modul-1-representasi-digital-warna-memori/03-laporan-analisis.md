# Modul 1 — Laporan Analisis & Persiapan Viva

> **Toolchain Terverifikasi:** `Windows-11-10.0.26300-SP0` | `Python 3.13.0` | `NumPy 2.4.4` | `Pillow 12.1.1` (`WebP: True`, `AVIF: True`) | `Matplotlib 3.10.8` | Tanggal: `2026-12-21`.

---

## A1. Representasi dan Budget (Lab 1)

### 1. Ringkasan `data/manifest.csv` dan Tabel Budget (`budget.py` / `report/budget.md`)

Dataset yang digunakan adalah set deterministik Pusaka3D hasil `python make_data.py --out data` (fallback terdokumentasi resmi: **21 citra**, 10 sudut `photo_00..09.ppm`, relief, siluet, gradien, papan catur, dan crop uji).

| Metrik | Hitungan Manual | Output `report/budget.md` | Basis Satuan |
| :--- | :--- | :--- | :--- |
| **1 Frame 1080p RGB888 (E6)** | $1920 \times 1080 \times 3 = 6{,}220{,}800\text{ B}$ (`6.221 MB` / `5.933 MiB`) | `6,220,800 B = 6.221 MB = 5.933 MiB` | `MB = 10^6`, `MiB = 2^20` |
| **Klip 10s @ 30 fps (E6)** | $6{,}220{,}800 \times 300 = 1{,}866{,}240{,}000\text{ B}$ (`1.866 GB` / `1.738 GiB`) | `1,866,240,000 B = 1866.240 MB = 1.7381 GiB` | `GB = 10^9`, `GiB = 2^30` |
| **Bandwidth @ 30 fps (E6)** | $6{,}220{,}800 \times 30 = 186.624\text{ MB/s}$ (`178.0 MiB/s`, `1.49 Gbit/s`) | `178.0 MiB/s = 1.49 Gbit/s` | Desimal & Biner |
| **Total Working-Set `data/` (21 citra)** | Jumlah decoded seluruh 21 berkas PPM/PGM | `2,827,116 B` (`2.70 MiB`), on-disk `2,827,425 B` | Biner (`MiB`) |

### 2. Reproduksi Manual 1 Citra hingga ke Byte
Dipilih **`data/relief.ppm`** (`256 × 256`, 3 kanal RGB, 8-bit/kanal, format PPM P6 tanpa kompresi):
- **Byte ter-decode:** $256 \times 256 \times 3 = \mathbf{196{,}608\text{ B}}$ (`0.1966 MB` / `0.1875 MiB`).
- **Header PPM P6:** `"P6\n256 256\n255\n"` = **15 byte**.
- **Ukuran on-disk:** $196{,}608 + 15 = \mathbf{196{,}623\text{ B}}$ &rarr; rasio kompresi efektif $= 196{,}608 / 196{,}623 = \mathbf{1.00\times}$ (identik tepat hingga ke byte dengan baris `relief.ppm` di `report/budget.md` dan `data/manifest.csv`).

### 3. Implikasi Atlas 4K Capstone pada VRAM 8 GiB
- **Atlas 4K (`4096×4096` RGBA8):** $4096^2 \times 4 = 67{,}108{,}864\text{ B} = \mathbf{64.0\text{ MiB}}$ tanpa mip, dan $64 \times \frac{4}{3} = \mathbf{85.33\text{ MiB}}$ dengan *mip chain* penuh.
- **Atlas 2K (`2048×2048` RGBA8):** $16.0\text{ MiB}$ tanpa mip, dan $16 \times \frac{4}{3} = \mathbf{21.33\text{ MiB}}$ dengan *mip chain* penuh.
- **Kapasitas VRAM 8 GiB (`8,192 MiB`):** Maksimal teoretis **~96 atlas 4K** (atau ~384 atlas 2K) sebelum dipotong framebuffer, depth/shadow map, dan buffer geometri. Untuk capstone dengan **200 atlas 4K** ($200 \times 85.33\text{ MiB} \approx \mathbf{16.67\text{ GiB}} > 2\times$ VRAM), strategi mitigasinya adalah: (1) kompresi tekstur GPU (BC7/ASTC/Basis Universal, hemat 4–8×), (2) menurunkan resolusi aset sekunder ke 2K/1K, dan (3) *mip-level texture streaming*.

---

## A2. Primitif From-Scratch & Kecocokan Referensi (Lab 2)

### 1. Tabel Verifikasi Nyata (`python tests.py` & `luma.py --cross-check`)

| Primitif From-Scratch (NumPy Only) | Referensi Pembanding | Hasil Terukur Nyata | Status |
| :--- | :--- | :--- | :---: |
| `ppm_io` (P5 & P6) | Round-trip biner eksak | Error = `0` (P5 & P6 identik) | **OK** |
| `srgb` (`srgb_to_linear` / `linear_to_srgb`) | Identitas round-trip & E4 | Round-trip max err `1.11e-16`; E4 linear `187.5` vs gamma-2 `180.3` vs naif `127.5` | **OK** |
| `histogram(img, bins)` | `numpy.histogram` | **`max err = 0`** untuk bins `2..32` | **OK** |
| `box_blur_2x2` & `box_blur_3x3` | Patch 8×8 Contoh E1 | Mean = **`54`**; hasil 4×4 cocok tepat `[[6,22,38,54],...]`; 3×3 mempertahankan konstanta | **OK** |
| `resample_nearest` & `resample_bilinear` | E1 & identitas 1D `[0,100]` | Nearest `== a_ij`; bilinear `t=0.25/0.5/0.75` &rarr; **`25 / 50 / 75`**; checker naive `128` vs linear `188` | **OK** |
| `rgb_to_grey` (`luma.py`) | E5 & Pillow `convert("L")` | E5 `(200,100,50)`: benar `~126`, naif `~118`, avg `117`; flat `128 -> 128`; pada `relief.ppm` vs Pillow `"L"`: `mean \|diff\| = 0.16`, `max = 1` | **OK** |
| `cvd.simulate` | Matriks 3×3 deuter/protan | Red/green gap `242 -> deuter 128 / protan 93`; blue/orange gap `289` terjaga | **OK** |

### 2. Reproduksi Manual 1 Blok 2×2 (Kanal R `data/relief.ppm` pada koordinat `(14, 130)`)
Nilai 4 pixel sRGB 8-bit blok 2×2 tersebut adalah `[[253, 39], [247, 39]]`:
1. **Normalisasi ke $[0, 1]$:**
   `253/255 = 0.9922`, `39/255 = 0.1529`, `247/255 = 0.9686`, `39/255 = 0.1529`.
2. **Decode sRGB &rarr; Linear** ($\ell = ((c+0.055)/1.055)^{2.4}$ karena semua $c > 0.04045$):
   - $\ell(0.9922) = 0.98225$
   - $\ell(0.1529) = 0.02029$
   - $\ell(0.9686) = 0.93011$
   - $\ell(0.1529) = 0.02029$
3. **Rata-rata di ruang linear:**
   $$\bar{\ell} = \frac{0.98225 + 0.02029 + 0.93011 + 0.02029}{4} = \mathbf{0.48823}$$
4. **Encode kembali ke sRGB 8-bit:**
   $$c_{\text{out}} = 1.055 \times (0.48823)^{1/2.4} - 0.055 = 0.72757 \implies 0.72757 \times 255 = 185.53 \approx \mathbf{186}$$
5. **Perbandingan dengan `resample.py` & versi naif:**
   - Output `box_downscale_2x(..., gamma_correct=True)[7, 65, 0]` = **`186`** (cocok eksak!).
   - Rata-rata naif sRGB: $(253 + 39 + 247 + 39)/4 = 144.5 \to \mathbf{144}$ (`naive_ds[7, 65, 0] = 144`), meleset **42 kode terlalu gelap**.

---

## A3. Diagnosis dan Perbaiki dengan Bukti (Lab 2)

### 1. Diagnosis & Perbaikan `gamma_resize_bug.py`
- **Diagnosis Pra-Perbaikan ([PREDICTION.md](./PREDICTION.md)):** Dari nilai pixel `thumb_buggy.ppm` saja, mean kodenya (`144.20`) persis sama dengan `relief.ppm` (`144.20`), namun 100% sampelnya lebih gelap dibanding referensi linear (`164.44`), dengan selisih rata-rata `+20.24` dan maks `+42` kode. Hipotesis: rata-rata 2×2 dilakukan langsung pada kode sRGB tanpa decode ke linear.
- **Perbaikan 1 Baris & Verifikasi (`gamma_resize_bug.py --fix`):** Mengubah `gamma_correct=False` menjadi `gamma_correct=True` (`srgb_to_linear()` sebelum `.mean()`, lalu `linear_to_srgb()` sesudahnya).
- **Bukti Kuantitatif & Perbandingan Baseline Pillow `Image.BOX`:**

| Perbandingan | Mean Abs Diff | Max Abs Diff | PSNR | SSIM | Kesimpulan |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Naive sRGB (`thumb_buggy`) vs Linear-Correct** | `20.24` kode | `42` kode | **`21.5 dB`** | `0.962` | Bug gamma signifikan (100% pixel lebih gelap) |
| **Pillow `Image.BOX` vs Linear-Correct** | `19.74` kode | — | **`21.68 dB`** | `0.9627` | Default Pillow **mereproduksi bug gamma**! |
| **Pillow `Image.BOX` vs Naive sRGB** | `0.50` kode | `1` kode | **`51.11 dB`** | `0.9999` | Pillow `Image.BOX` beroperasi di ruang sRGB |

![Triptych Naive vs Linear vs Diff x4](./figures/relief_triptych.png)
![Pergeseran Histogram](./figures/histogram_shift.png)

### 2. Hasil Demo Aliasing (`figures/aliasing_sweep.png`)
Pada sinyal *chirp* sintetis yang menyapu frekuensi `0.05 -> 0.45 cycles/pixel` asal (menjadi `0.1 -> 0.9 cycles/output-pixel` setelah desimasi $2\times$):
- Garis batas Nyquist output berada tepat di tengah (`x = 128`, $f = 0.5\text{ cycles/out-pixel}$).
- Tanpa *pre-filter* (desimasi `::2`), pola pada sisi kanan ($f > 0.5$) melipat balik menjadi pita lebar berfrekuensi rendah sesuai rumus $|f - 1.0|$ (mis. $0.7 \to 0.3\text{ cycles/out-pixel}$ dan $0.9 \to 0.1\text{ cycles/out-pixel}$).
- Dengan *box pre-filter* 2×2 di ruang linear sebelum desimasi, energi komponen di atas Nyquist teredam tajam sehingga pita Moiré berfrekuensi rendah menghilang.

![Demo Aliasing Sweep](./figures/aliasing_sweep.png)

---

## A4. Keputusan Format Secara Kuantitatif (Lab 3)

### 1. Hasil Terukur `format_compare.py` vs Prediksi ([PREDICTION.md](./PREDICTION.md))

**Crop 1 — Region Halus (`crop_smooth.ppm`, 118×118, decoded = `41,772 B`):**

| Format | Ukuran (Byte) | Rasio | PSNR vs Asli | Catatan Rekonsiliasi |
| :--- | :---: | :---: | :---: | :--- |
| **PNG** | `6,462` | `6.46×` | `inf` | Terbesar sesuai prediksi |
| **WebP-lossless** | `4,894` | `8.54×` | `inf` | Lebih efisien 24% dari PNG |
| **JPG q92** | `1,791` | `23.32×` | `49.9 dB` | Nyaris transparan |
| **JPG q75** | `1,283` | `32.56×` | `46.7 dB` | Melampaui ekspektasi PSNR (>45 dB) |
| **JPG q40** | `1,149` | `36.36×` | `42.8 dB` | Tetap >42 dB pada region halus |
| **WebP q92** | `508` | `82.23×` | `48.3 dB` | Lebih kecil 3.5× dari JPG q92 |
| **AVIF q40** | **`367`** | **`113.82×`** | `43.1 dB` | **Terkecil** (sesuai prediksi lossy modern menang telak) |

**Crop 2 — Region Berfrekuensi Tinggi (`crop_hifreq.ppm`, 128×128, decoded = `49,152 B`):**

| Format | Ukuran (Byte) | Rasio | PSNR vs Asli | Catatan Rekonsiliasi |
| :--- | :---: | :---: | :---: | :--- |
| **PNG** | `38,264` | `1.28×` | `inf` | Terbesar sesuai prediksi (rasio sangat kecil) |
| **WebP-lossless** | `18,008` | `2.73×` | `inf` | Unggul jauh (>2× lebih kecil) dari PNG |
| **WebP q92** | `12,408` | `3.96×` | `31.5 dB` | Sedikit lebih besar dari JPG q92, namun PSNR lebih tinggi (+0.6 dB) |
| **JPG q92** | `12,223` | `4.02×` | `30.9 dB` | Jauh lebih kecil dari PNG; **PSNR aktual 30.9 dB lebih rendah dari prediksi awal (34–40 dB)** karena frekuensi pahat sangat tinggi |
| **JPG q75** | `7,994` | `6.15×` | `26.9 dB` | Penurunan detail pahat jelas (<29 dB) |
| **JPG q40** | `5,628` | `8.73×` | `22.1 dB` | **Ringing & blocking 8×8 parah** sesuai prediksi |
| **AVIF q40** | **`3,208`** | **`15.32×`** | `27.3 dB` | Lebih kecil 1.75× dari JPG q40 sekaligus PSNR +5.2 dB lebih tinggi |

**Rekonsiliasi Prediksi vs Pengukuran:** Urutan ukuran berkas (`AVIF < JPG q40 < JPG q75 < JPG q92 < WebP-lossless < PNG`) dan dominasi format lossy modern pada kedua crop **sesuai 100%** dengan prediksi. **Koreksi penting:** pada `crop_hifreq.ppm`, nilai PSNR aktual JPEG (`30.9 dB` di q92 dan `22.1 dB` di q40) ternyata lebih rendah ~3–5 dB daripada rentang prediksi awal karena pola pahat sintetis sangat rapat dan berkontras ekstrem (mendekati batas Nyquist).

### 2. Kebijakan Format Final (`code/Module1/report/formats.md`)
- **Arsip Master:** **WebP Lossless** (`18,008 B`, `inf dB`) atau **PNG** — *bukan* opsi termurah (`AVIF q40` / `JPG q40`) karena arsip lossy membuang detail bekas pahat secara permanen (`22.1–27.3 dB`) dan memicu degradasi berlipat saat diedit ulang.
- **Hero Image Web:** **WebP q92** (`508 B` halus / `12,408 B` relief, PSNR `48.3 / 31.5 dB`).
- **Thumbnail / Preview:** **AVIF q40** (`367 B` / `3,208 B`, PSNR `43.1 / 27.3 dB`) dengan fallback WebP/JPG.
- **Sumber Texture Modul 3:** Master lossless (PNG/WebP lossless) &rarr; dikompresi ke format GPU (BCn/ASTC) pada saat build.
- **Video Flythrough:** **MP4 / H.264** (~8 Mbit/s, ~187× lebih kecil dari 1.49 Gbit/s mentah).

### 3. Pernyataan Keterbatasan (&ge;2 Kondisi Konkret)
1. **Ketergantungan Dukungan Browser/Decoder & Biaya Encode AVIF:** Kebijakan memilih AVIF sebagai format terkecil runtuh pada perangkat/browser lawas yang belum memiliki decoder AV1 perangkat keras atau pada pipeline *real-time* yang sensitif latensi encode (encode AVIF jauh lebih lambat dibanding JPEG/WebP).
2. **Batas Presisi 8-bit & Global SSIM:** Perbaikan `gamma_resize_bug.py` dengan output tetap 8-bit masih mengalami kuantisasi ulang jika citra melewati rantai filter berlapis (untuk pipeline produksi/HDR perlu buffer kerja `float16/32`), serta metrik `ssim` di `metrics.py` bersifat *global* (bukan *windowed* 11×11 seperti SSIM standar Wang et al.) sehingga kurang sensitif terhadap artefak *blocking* lokal pada area kecil.
3. **Keterbatasan Dataset Sintetis:** `crop_hifreq.ppm` adalah relief prosedural bebas derau sensor kamera asli; pada foto kamera sungguhan dengan ISO tinggi, *sensor noise* akan memperbesar ukuran PNG/WebP lossless secara drastis dan mengubah rasio kompresi relatif.

---

## A5. Persepsi: CVD & Banding (Lab 1/2)

- **Bukti Legenda CVD (`python cvd.py --legend` & `figures/cvd_comparison.png`):**
  - `BAD (red/green heavy)`: `normal=True`, `deuter=False`, `protan=False`, `grayscale=False` (gagal total di CVD & cetak hitam-putih).
  - `HUE-OK`: `normal=True`, `deuter=True`, `protan=True`, `grayscale=False` (lolos CVD namun gagal di grayscale karena luminansi hampir datar).
  - `BEST (viridis: luminance ramp)`: **`normal=True`, `deuter=True`, `protan=True`, `grayscale=True`** (lolos seluruh pengujian).
- **Pengukuran Banding 8-bit vs 5-bit (`figures/banding_dither.png`):**
  - Gradien 512 px **8-bit**: terukur `256` level unik &rarr; lebar pita tepat **`2.0 px`** (halus).
  - Gradien 512 px **5-bit**: terukur `32` level unik &rarr; lebar pita tepat **`16.0 px`** (banding tangga sangat jelas), cocok tepat dengan Contoh E2.
  - Penambahan *uniform dither* ($\pm 0.5\text{ LSB}$) pada 5-bit memecah batas tegas antar pita 16 px sehingga transisi tampak jauh lebih kontinu pada jarak pandang normal.

![Perbandingan CVD](./figures/cvd_comparison.png)
![Banding & Dithering](./figures/banding_dither.png)

---

## A6. Reproducibility & Persiapan Viva

### Transkrip Eksekusi Bersih (Nyata dari Terminal)
```text
$ cd code/Module1
$ python make_data.py --out data
wrote 21 images + manifest.csv to data/  (2827425 bytes on disk)

$ python tests.py
OK   ppm_io round-trip
OK   srgb round-trip + E4
OK   make_data running patch (mean 54)
OK   boxblur: E1 2x2 result + mean 54
OK   resample: nearest==a_ij, bilinear 25/50/75, checker split
OK   histogram: max err vs numpy = 0
OK   luma: E5 numbers + flat-grey identity
OK   metrics: psnr/ssim sanity
OK   cvd: red/green collapse under deuteranopia
OK   budget: E6/E7 exact to the byte

ALL CHECKS PASSED

$ python gamma_resize_bug.py --fix --out report/
mean abs difference : 20.2 code levels
max  abs difference : 42 code levels
PSNR(naive vs linear) : 21.5 dB
SSIM(naive vs linear) : 0.962

$ python report.py
wrote report/budget.md and report/report.html
```

### Checklist & Catatan Persiapan Viva
- [x] `code/Module1/report/report.html` siap dibuka di browser (semua gambar inline) & `python tests.py` siap dijalankan langsung (`ALL CHECKS PASSED`).
- [x] Siap menjelaskan mengapa Pillow `Image.BOX` menghasilkan `PSNR 51.11 dB` terhadap versi *naive* (mereproduksi bug gamma) dan `21.68 dB` terhadap *linear-correct*.
- [x] **Jawaban Skenario Lanjutan (*"Bagaimana jika target-nya sebuah display HDR 10-bit?"*):**
  1. **Bit depth & kuantisasi:** Naik dari $L=256$ (8-bit) ke $L=1024$ (10-bit/kanal, `q = 1/1023 ≈ 0.000977`), menghilangkan *banding* pada gradien lebar dan rentang dinamis tinggi.
  2. **Transfer function (EOTF):** Mengganti kurva sRGB dengan **PQ (ST 2084)** atau **HLG** serta gamut warna lebih luas (**Rec. 2020** menggantikan Rec. 709, sehingga bobot luminansi berubah menjadi $0.2627R + 0.6780G + 0.0593B$), namun disiplin *linear workflow* tetap sama: decode ke linear $\to$ operasikan di `float16/32` $\to$ encode ke PQ/HLG.
  3. **Budget memori & format:** Memori naik dari 24 bpp (3 B/px) menjadi 30 bpp (atau 32 bpp terpaket `R10G10B10A2` = 4 B/px, naik +33% memori & bandwidth); format penyimpanan beralih ke **AVIF 10-bit / PNG 16-bit / OpenEXR**.
