# Modul 4: Animasi, Kinematika & Game Engine

- **Mata Kuliah:** Praktikum Grafika Komputer (S1 Informatika, FT Universitas Muhammadiyah Surabaya)
- **Sub-CPMK-5:** Mampu menerapkan prinsip animasi, kinematika, & interpolasi serta membangun game di engine (Godot/Unreal).
- **Tech Stack:** Python murni (standard library saja untuk FK, IK, spline, quaternion; matplotlib opsional untuk figur), Godot 4.2+ (GDScript, ekspor HTML5 Web / Desktop).
- **Direktori Kode:** `../code/Module4/`

## Capaian Pembelajaran (LO1–LO8)
- **LO1–LO3:** Forward kinematics (rantai transformasi lokal n-bone), inverse kinematics 2-bone analitik (aturan cosinus + cek reachability), & spline Catmull-Rom untuk kamera fly-through.
- **LO4–LO6:** Konstruksi quaternion & slerp from-scratch, reproduksi sengaja gimbal lock secara numerik, serta diagnosis & perbaikan bug foot-sliding (`foot_slide_bug.py`).
- **LO7–LO8:** Rigging/impor aset bebas/AI (lisensi tercatat) dalam scene interaktif Godot 4, serta prediksi & pembuktian kegagalan Euler angle vs quaternion.

## Navigasi Isi Folder
- [`01-studi-pendahuluan.md`](./01-studi-pendahuluan.md) — Pertanyaan pra-modul (Q1–Q5) & pustaka.
- [`02-praktikum.md`](./02-praktikum.md) — Checklist Lab 1–3, perintah eksekusi, & pitfalls.
- [`PREDICTION.md`](./PREDICTION.md) — Prediksi orientasi gagal Euler vs quaternion & rumus diagnosis foot-slide.
- [`03-laporan-analisis.md`](./03-laporan-analisis.md) — Kerangka laporan analisis (A1–A5), Viva, & rubrik resmi.
- [`figures/`](./figures/) — Plot spline/FK-IK, screenshot Godot 4 (walker footfall & kubus gimbal lock).
