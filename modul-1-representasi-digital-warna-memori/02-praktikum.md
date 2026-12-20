# Modul 1 — Checklist Praktikum (`code/Module1/`)

## Perintah Utama
```powershell
cd code/Module1
pip install -r requirements.txt
python make_data.py --out data       # ekuivalen: make data
python tests.py                      # ekuivalen: make test
python gamma_resize_bug.py --fix --out report/
python resample.py --image data/relief.ppm --factor 2 --methods naive-box,linear-box --out report/
python format_compare.py --image data/crop_hifreq.ppm --out report/
python format_compare.py --image data/crop_smooth.ppm --out report/
python report.py                     # ekuivalen: make report
```

## Informasi Toolchain (Tercatat & Terverifikasi)
- **OS & Versi:** `Windows-11-10.0.26300-SP0`
- **Python / NumPy / Pillow / Matplotlib:** `Python 3.13.0` / `NumPy 2.4.4` / `Pillow 12.1.1` / `Matplotlib 3.10.8`
- **Dukungan Pillow WebP / AVIF:** `WebP: Ya (True)` / `AVIF: Ya (True)`
- **Tanggal Verifikasi:** `2026-12-21`

---

## Lab 1: Input Foto Warisan Budaya + Budget + Refleksi Insiden
- [x] Gunakan dataset deterministik `python make_data.py --out data` (21 citra + `data/manifest.csv`, fallback terdokumentasi resmi).
- [x] Hitung budget manual untuk resolusi E6/E7 & set `data/`, lalu verifikasi dengan `budget.py` dan `report/budget.md` (working set `2,827,116 B` / `2.70 MiB`).
- [x] Bandingkan ukuran *on-disk* vs *decoded* (PPM/PGM mentah rasio `1.00x`, lalu perbandingan terkompresi `crop_smooth` vs `crop_hifreq` di `format_compare.py`).
- [x] Referensi Marschner & Shirley (5e) Bab 3 & 19–20 serta refleksi kasus Q5 (GPU Gems 3 / CSS Color 4 & `jet` &rarr; `viridis`) terdokumentasi di `01-studi-pendahuluan.md` dan `03-laporan-analisis.md`.

## Lab 2: Primitif From-Scratch (NumPy Only) + Diagnosis-dan-Perbaiki
- [x] `histogram(img, bins)` lulus uji `tests.py` (`max err vs numpy.histogram = 0` untuk bins 2..32).
- [x] `box_blur_2x2(img)` & `box_blur_3x3(img)` lulus uji `tests.py` (reproduksi patch 4×4 Contoh E1, `mean = 54`).
- [x] `resample_nearest(img, 2)` & `resample_bilinear(img, s)` lulus uji `tests.py` (identitas 1D `[0, 100]` &rarr; `25, 50, 75`; checker naive `128` vs linear `188`).
- [x] `rgb_to_grey(img)` lulus uji `tests.py` (Contoh E5: benar `~126`, bobot naif `~118`, rata-rata `117`; cross-check Pillow `"L"` pada `relief.ppm`: `mean |diff| = 0.16`, `max = 1`).
- [x] Diagnosis `gamma_resize_bug.py` dari nilai pixel ditulis di `PREDICTION.md` sebelum membuka kode perbaikan; `--fix` terverifikasi (`mean abs diff = 20.2`, `max = 42`, `PSNR = 21.5 dB`, `SSIM = 0.962`) & bukti disimpan di `figures/relief_triptych.png` dan `figures/histogram_shift.png`.
- [x] Uji kuantisasi & banding gradien 512 px 8-bit (`256` level, pita `2.0 px`) vs 5-bit (`32` level, pita `16.0 px`) + uniform dithering disimpan di `figures/banding_dither.png`.
- [x] Demo aliasing sweep frekuensi `0.1–0.9 cycles/pixel` dengan & tanpa pre-filter linear disimpan di `figures/aliasing_sweep.png`.
- [x] Uji CVD (`cvd.py --legend` & simulasi deuteranopia/protanopia/grayscale) disimpan di `figures/cvd_comparison.png`.

## Lab 3: Keputusan Format + Baseline + Reproduksi Bersih + Ship
- [x] **STOP Gate:** `PREDICTION.md` dilengkapi & di-commit manual sebelum menjalankan `format_compare.py`.
- [x] `format_compare.py` dijalankan pada `data/crop_hifreq.ppm` dan `data/crop_smooth.ppm`; tabel & rekonsiliasi dicatat di `03-laporan-analisis.md`.
- [x] Baseline Pillow `Image.BOX` dibandingkan: vs linear (`PSNR 21.68 dB`, `SSIM 0.9627`) dan vs naive sRGB (`PSNR 51.11 dB`, `SSIM 0.9999`, `max |diff| = 1`) — membuktikan default Pillow mereproduksi bug gamma!
- [x] Kebijakan format ditulis di `code/Module1/report/formats.md`.
- [x] `report.py` menghasilkan `code/Module1/report/budget.md` dan `code/Module1/report/report.html` (gambar inline), plus 5 bukti PNG di `modul-1-representasi-digital-warna-memori/figures/`.
- [x] Seluruh suite `python tests.py` menghasilkan **ALL CHECKS PASSED (10/10)**.
