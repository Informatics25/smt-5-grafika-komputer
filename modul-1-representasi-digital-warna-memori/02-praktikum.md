# Modul 1 — Checklist Praktikum (`code/Module1/`)

## Perintah Utama
```bash
cd code/Module1
pip install -r requirements.txt
make data
make test
make report
```

## Informasi Toolchain (Catat di Laporan & `code/Module1/README.md`)
- OS & Versi: `[Isi setelah cek]`
- Python / NumPy / Pillow: `[Isi versi]`
- Dukungan Pillow WebP / AVIF: `[Ya/Tidak]`
- Tanggal Verifikasi: `[YYYY-MM-DD]`

---

## Lab 1: Input Foto Warisan Budaya + Budget + Refleksi Insiden
- [ ] Siapkan minimal 15 foto warisan budaya sendiri (atau pakai `make data` sebagai fallback terdokumentasi) dan commit `data/manifest.csv`.
- [ ] Hitung budget manual untuk resolusi asli (byte/citra, working-set MiB, flythrough 10s 30fps dalam GB/GiB, bandwidth MB/s & Mbit/s), lalu cocokkan dengan `python budget.py`.
- [ ] Bandingkan ukuran *on-disk* vs *decoded* untuk 3 citra; hitung rasio kompresi efektif & jelaskan beda langit polos vs dedaunan.
- [ ] Baca 1 bab Marschner & Shirley + 1 bacaan eksternal; tulis 1 perbedaan utama dibanding `code/Module1` (~0.5 halaman).
- [ ] Tulis refleksi kasus Q5 (GPU Gems 3 / CSS Color 4 & `jet` &rarr; `viridis`), baris perbaikan di `resample.py`, & usulan cek otomatis (~0.5 halaman).

## Lab 2: Primitif From-Scratch (NumPy Only) + Diagnosis-dan-Perbaiki
- [ ] Implementasikan `histogram(img, bins)` (cocok `numpy.histogram`, `max err = 0`).
- [ ] Implementasikan `box_blur_2x2(img)` & `box_blur_3x3(img)` (reproduksi patch 4x4 Contoh E1, `mean = 54`).
- [ ] Implementasikan `resample_nearest(img, 2)` & `resample_bilinear(img, s)` (identitas 1D `[0, 100]` &rarr; `25, 50, 75`).
- [ ] Implementasikan `rgb_to_grey(img)` (decode &rarr; Rec. 709 &rarr; encode; dalam &plusmn;1 kode dari Pillow `"L"` di patch datar, laporkan celah pada warna jenuh).
- [ ] Diagnosis `gamma_resize_bug.py` dari nilai pixel (commit `PREDICTION.md` dulu!), perbaiki 1 barisnya, buktikan dengan difference image x4 & PSNR sebelum/sesudah.
- [ ] Uji kuantisasi & banding gradien 512 px 8-bit (pita 2 px) vs 5-bit (pita 16 px) + tambahkan dithering pada 5-bit.
- [ ] Terapkan &ge;1 perbaikan berbasis pitfall (pre-filter anti-alias di nearest, promosi `float64` + asersi overflow, atau cek CVD di `make test`) dengan pengukuran sebelum/sesudah.
- [ ] Bangun demo aliasing sweep frekuensi `0.1–0.9 cycles/pixel` dengan & tanpa pre-filter; verifikasi frekuensi alias `|f - fs|`.

## Lab 3: Keputusan Format + Baseline + Reproduksi Bersih + Ship
- [ ] **STOP Gate:** Pastikan `PREDICTION.md` sudah di-commit sebelum menjalankan `format_compare.py`.
- [ ] Jalankan `format_compare.py` pada crop halus & crop frekuensi tinggi; tabulasikan byte, rasio, & PSNR, lalu rekonsiliasikan dengan prediksi.
- [ ] Bandingkan downscale gamma-correct vs (a) sRGB naif dan (b) Pillow `Image.BOX`; laporkan PSNR/SSIM.
- [ ] Commit kebijakan format di `report/formats.md` (arsip, hero web, thumbnail, sumber texture Modul 3, video flythrough).
- [ ] Jalankan `make report` hingga menghasilkan `report/budget.md` dan `report/report.html` (semua gambar inline) + simpan bukti visual di `figures/`.
- [ ] Uji reproduksi dari clone bersih (`pip install -r requirements.txt && make data && make test && make report`) tanpa langkah manual.

## Jebakan Umum (Pitfalls) yang Harus Dihindari
1. Merata-ratakan/blending/lighting di gamma space (sRGB) &rarr; selalu decode ke linear dulu.
2. Overflow/wraparound `uint8` (`uint8(200) + uint8(100) = 44`) &rarr; selalu cast ke `float64`/`int32`, clip, lalu cast kembali di akhir.
3. Memperlakukan pixel sebagai kotak kecil alih-alih sampel titik di `(c+0.5, r+0.5)`.
4. Downscaling tanpa pre-filter (desimasi memicu Moiré).
5. Mengodekan makna chart dengan hue saja (gagal pada CVD & grayscale).
6. Mencampur basis desimal `MB (10^6)` dan biner `MiB (2^20)`.
7. Mengarsipkan master dalam format lossy (JPG).
