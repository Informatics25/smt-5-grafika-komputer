# Modul 2: Rendering Pipeline & Primitif 2D

- **Mata Kuliah:** Praktikum Grafika Komputer (S1 Informatika, FT Universitas Muhammadiyah Surabaya)
- **Sub-CPMK-2:** Mampu menjelaskan pipeline rendering & menampilkan primitif 2D/3D dengan pustaka grafika.
- **Tech Stack:** JavaScript polos ESM (`.mjs`, Node.js tanpa framework untuk rasteriser *from-scratch*), Three.js / WebGL untuk viewer denah 2D di browser.
- **Direktori Kode:** `../code/Module2/`

## Capaian Pembelajaran (LO1–LO11)
- **LO1–LO3:** Pipeline rendering 7-tahap (programmable vs fixed), forward (object-order) vs backward (image-order), serta konvensi sample-centre `(x+0.5, y+0.5)`.
- **LO4–LO6:** Rasterisasi garis DDA & Bresenham integer, rasterisasi segitiga via edge function & koordinat barycentric, serta aturan fill top-left untuk shared edge yang *watertight*.
- **LO7–LO11:** Implementasi JS polos cocok pixel-demi-pixel dengan referensi, diagnosis & perbaikan bug shared-edge (`triangle_gap_bug.mjs`), render denah Pusaka3D di Three.js dengan legenda aksesibel CVD, keputusan forward vs backward (`bench.mjs`), & publikasi halaman WebGL ter-hosting.

## Navigasi Isi Folder
- [`01-studi-pendahuluan.md`](./01-studi-pendahuluan.md) — Pertanyaan pra-modul (Q1–Q5) & pustaka.
- [`02-praktikum.md`](./02-praktikum.md) — Checklist Lab 1–3, perintah eksekusi, & pitfalls.
- [`PREDICTION.md`](./PREDICTION.md) — Prediksi benchmark forward vs backward & diagnosis pra-perbaikan.
- [`03-laporan-analisis.md`](./03-laporan-analisis.md) — Kerangka laporan analisis (A1–A6), Viva, & rubrik resmi.
- [`figures/`](./figures/) — Screenshot raster from-scratch, Three.js, citra selisih x6, & toggle CVD.
