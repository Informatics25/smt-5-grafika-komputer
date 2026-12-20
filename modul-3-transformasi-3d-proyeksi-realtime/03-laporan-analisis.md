# Modul 3 — Laporan Analisis & Persiapan Viva

> **Struktur Wajib:** Model & Telusuran 1-Vertex &rarr; Pipeline From-Scratch & Referensi &rarr; Diagnosis 3 Bug &rarr; Texture & Sampling &rarr; Keputusan Rasterisation vs Ray-Trace &rarr; Keterbatasan &rarr; Reproducibility (+ URL).

## A1. Transformasi dan 6 Coordinate Space (Lab 1)
- Tabel angka telusuran 1 vertex melewati keenam space & interpretasi kolom `M` dan `V`.
- **Reproduksi Manual:** *[Hitung `Mp` dan `V(Mp)` manual hingga &ge;3 desimal dan cocokkan dengan `worked_example.py`]*.

## A2. Pipeline From-Scratch & Referensi (Lab 2)
- Angka nyata hasil `tests.py` (E1–E4) dan hasil `compare.py` (NumPy vs `ref/temple_ref.ppm` & NumPy vs `raytrace.py` ~77 dB).

## A3. Diagnosis dan Perbaiki 3 Bug (Lab 2)
- Tabel diagnosis pra-perbaikan, bukti (render/depth/matriks), 1 perubahan kode, dan bukti perbaikan (SSIM sebelum/sesudah & histogram depth) untuk `inside-out`, `zfight`, dan `stretched`.

## A4. Keputusan Rasterisation vs Ray Tracing (Lab 3)
- Tabel prediksi vs pengukuran nyata frame-time & shadow/reflection, rekonsiliasi, & pilihan ter-commit (viewer real-time vs beauty shot).
- **Pernyataan Keterbatasan (&ge;2 kondisi konkret):**
  1. *[Kondisi 1]*
  2. *[Kondisi 2]*

## A5. Texture & Sampling (Lab 2)
- Bukti visual `u` perspective-correct (`0.1`) vs naif (`0.5`) & mipmap sebelum/sesudah (`figures/`).

## A6. Reproducibility & Persiapan Viva
- Transkrip clone bersih (`pip install -> make_model -> tests.py`) & URL GitHub Pages.
- **Checklist Viva:**
  - [ ] Siap menjalankan `tests.py` & meng-orbit model WebGL ter-hosting.
  - [ ] Siap menjawab: *"Mengapa urutan/handedness/nilai near ini?"* & *"Bagaimana jika targetnya Direct3D / canvas 4K?"*

---

## Rubrik Penilaian Resmi Modul 3 (Skor 1–4)

| Kriteria | Bobot |
| :--- | :---: |
| Penerapan transformasi & proyeksi | **25%** |
| Texture mapping & pencahayaan | **20%** |
| Real-time renderer (WebGL / C#) | **30%** |
| Kualitas kode & interpretasi | **15%** |
| Ketepatan waktu | **10%** |
