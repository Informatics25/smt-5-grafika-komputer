# Modul 1: Representasi Digital, Warna & Memori

- **Mata Kuliah:** Praktikum Grafika Komputer (S1 Informatika, FT Universitas Muhammadiyah Surabaya)
- **Sub-CPMK-1:** Mampu menjelaskan konsep fundamental grafika: representasi digital, pixel/citra, model warna, format berkas, & kebutuhan memori.
- **Tech Stack:** Python 3.12, NumPy (*from-scratch* tanpa pustaka pencitraan), Pillow (referensi & encoder pengukuran saja), Make.
- **Direktori Kode:** `../code/Module1/`

## Capaian Pembelajaran (LO1–LO12)
- **LO1–LO2:** Citra sebagai grid sampel diskret, syarat Nyquist (`0.5 cycles/pixel`), kuantisasi & prediksi banding.
- **LO3–LO5:** Konversi manual RGB &harr; HSV, sRGB &harr; linear light, tiga operasi salah di gamma space, serta konversi RGB &rarr; grayscale Rec. 709 yang benar.
- **LO6–LO8:** Simulasi colour-vision deficiency (CVD) matriks 3x3 & desain palet aksesibel, perhitungan manual budget memori/bandwidth (MB vs MiB, mip chain 4/3), serta flicker fusion & budget waktu per frame (ms).
- **LO9–LO12:** Implementasi from-scratch NumPy (`histogram`, `box_blur`, `resample`, `luma`), diagnosis & perbaikan bug `gamma_resize_bug.py` (difference image + PSNR), prediksi vs pengukuran format (JPG/PNG/WebP/AVIF), serta pengiriman `budget.md` & `report.html` yang reproducible.

## Navigasi Isi Folder
- [`01-studi-pendahuluan.md`](./01-studi-pendahuluan.md) — Pertanyaan pra-modul (Q1–Q5), pustaka, & kriteria penilaian.
- [`02-praktikum.md`](./02-praktikum.md) — Checklist Lab 1–3, perintah eksekusi, & daftar jebakan umum (pitfalls).
- [`PREDICTION.md`](./PREDICTION.md) — Prediksi tertulis format berkas & diagnosis pra-perbaikan (wajib commit sebelum eksperimen).
- [`03-laporan-analisis.md`](./03-laporan-analisis.md) — Kerangka laporan analisis (A1–A6), persiapan Viva, & rubrik resmi.
- [`figures/`](./figures/) — Screenshot render, citra selisih x4, histogram, & bukti CVD.
