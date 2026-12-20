# Modul 2 — Laporan Analisis & Persiapan Viva

> **Struktur Wajib:** Input & Penempatan Pipeline &rarr; Primitif From-Scratch & Referensi &rarr; Diagnosis-dan-Perbaiki &rarr; Render Pustaka & Diff Pixel &rarr; Keputusan Forward/Backward &rarr; Aksesibilitas &rarr; Keterbatasan &rarr; Reproducibility (+ URL).

## A1. Pipeline dan Input (Lab 1)
- Ringkasan `myplan.json` & walk-through 7 tahap pipeline untuk 1 segmen dinding.
- Analisis kegagalan: jelaskan kerusakan visual jika 1 tahap pipeline dilewatkan.

## A2. Primitif From-Scratch & Kecocokan Referensi (Lab 2)
- **Reproduksi Manual 1 Pixel:** *[Pilih 1 pixel dekat edge yang dinyalakan `triangle()`, hitung ketiga edge function & bias top-left secara manual, cocokkan dengan kode]*.
- Bukti `lineDDA` / `lineBresenham` `(2,1)->(9,5)` & kecocokan `ref/tri_ref.ppm` (`max |diff| = 0`).

## A3. Diagnosis dan Perbaiki Shared-Edge (Lab 2)
- Diagnosis pra-perbaikan (`PREDICTION.md`), hitungan pixel double/hilang, penjelasan edge mana yang mendapat bias `0` vs `-1`, dan bukti citra coverage (`once=36, twice=0, gaps=0`) di `figures/`.

## A4. Pustaka vs From-Scratch & Keputusan Forward/Backward (Lab 3)
- Hasil `compare.mjs` (% identik, PSNR, citra selisih x6) dan penjelasan residual anti-aliasing.
- Tabel prediksi vs pengukuran nyata `bench.mjs` (ms pada zoom 1x & 10x), rekonsiliasi, & keputusan arsitektur viewer pan/zoom.
- **Pernyataan Keterbatasan (&ge;2 kondisi konkret di mana pilihan berbalik):**
  1. *[Kondisi 1]*
  2. *[Kondisi 2]*

## A5. Aksesibilitas Legenda CVD (Lab 1/3)
- Screenshot legenda sebelum & sesudah toggle deuteranopia (`figures/`) serta verifikasi keterbacaan ke-5 kategori.

## A6. Reproducibility & Persiapan Viva
- Transkrip clone bersih (`npm install && npm test`) & URL GitHub Pages aktif.
- **Checklist Viva:**
  - [ ] Siap menjalankan `node tests.mjs` langsung & membuka halaman WebGL ter-hosting.
  - [ ] Siap menjelaskan 1 commit dan menjawab: *"Bagaimana jika target-nya WebGPU / sebuah canvas 4K?"*

---

## Rubrik Penilaian Resmi Modul 2 (Skor 1–4)

| Kriteria | Bobot |
| :--- | :---: |
| Pemahaman pipeline & light transport | **20%** |
| Rasterisasi primitif 2D dari nol (garis/segitiga) | **30%** |
| Render 2D & GUI dengan pustaka (WebGL/Three.js) + aksesibilitas warna | **25%** |
| Kualitas kode & interpretasi | **15%** |
| Ketepatan waktu | **10%** |
