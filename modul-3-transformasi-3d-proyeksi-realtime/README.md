# Modul 3: Transformasi 3D, Proyeksi, Texture & Real-Time Rendering

- **Mata Kuliah:** Praktikum Grafika Komputer (S1 Informatika, FT Universitas Muhammadiyah Surabaya)
- **Sub-CPMK-3 (Dasar UTS):** Mampu menerapkan transformasi affine, proyeksi, texture mapping, & real-time rendering (WebGL/C#).
- **Tech Stack:** Python + NumPy + Pillow (pipeline 3D *from-scratch*, z-buffer, ray tracer), Three.js / WebGL (renderer real-time di `web/`).
- **Direktori Kode:** `../code/Module3/`

## Capaian Pembelajaran (LO1–LO13)
- **LO1–LO6:** Koordinat homogen & matriks 4x4, komposisi transformasi, view matrix `V = pose^-1` & dualitas kamera-model, turunan perspektif segitiga sebangun, rantai 6 coordinate space (`Object -> World -> View -> Clip -> NDC -> Screen`), & clipping near-plane sebelum pembagian `w`.
- **LO7–LO10:** Rasterisasi z-buffer & presisi depth, texture mapping UV perspective-correct & mipmap, pipeline lengkap NumPy vs WebGL vs ray tracer pinhole (Möller-Trumbore).
- **LO11–LO13:** Diagnosis 3 scene rusak (`inside-out`, `zfight`, `stretched`), prediksi vs pengukuran rasterisation vs ray tracing, & publikasi viewer candi 3D real-time di GitHub Pages.

## Navigasi Isi Folder
- [`01-studi-pendahuluan.md`](./01-studi-pendahuluan.md) — Pertanyaan pra-modul (Q1–Q5) & pustaka.
- [`02-praktikum.md`](./02-praktikum.md) — Checklist Lab 1–3, perintah eksekusi, & pitfalls.
- [`PREDICTION.md`](./PREDICTION.md) — Prediksi raster vs ray-trace & diagnosis pra-perbaikan 3 bug.
- [`03-laporan-analisis.md`](./03-laporan-analisis.md) — Kerangka laporan analisis (A1–A6), Viva, & rubrik resmi.
- [`figures/`](./figures/) — Render NumPy, WebGL, Ray Trace, depth map, & citra selisih.
