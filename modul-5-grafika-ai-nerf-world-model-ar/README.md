# Modul 5: Grafika AI — NeRF, World Model & Augmented Reality

- **Mata Kuliah:** Praktikum Grafika Komputer (S1 Informatika, FT Universitas Muhammadiyah Surabaya)
- **Sub-CPMK-6 (& Integrasi Sub-CPMK-7):** Mampu menerapkan grafika modern berbasis AI: NeRF, AI-generated world model, & Augmented Reality.
- **Tech Stack:** Python 3.10+, NumPy (*from-scratch* ray generator, volume renderer, differentiable backward pass), `pygltflib` (generator `.glb`), `<model-viewer>` / WebXR (AR web app statis, HTML/CSS/JS vanilla), Playwright (opsional uji headless Chromium).
- **Direktori Kode:** `../code/Module5/`

## Capaian Pembelajaran (LO1–LO8)
- **LO1–LO2:** Membalik proyeksi pinhole menjadi pembangkit ray 3D (`d_cam = ((u-cx)/f, -(v-cy)/f, -1)`) dan volume rendering compositing depan-ke-belakang ($\alpha_i = 1 - e^{-\sigma_i \delta_i}$, $T_i = \prod_{j<i}(1-\alpha_j)$, $C = \sum T_i \alpha_i c_i + T_N c_{\text{bg}}$).
- **LO3–LO5:** Menjelaskan representasi NeRF, menurunkan gradien backward pass secara manual & memverifikasinya via *central finite differences* ($\sim 10^{-11}$), serta melatih differentiable voxel renderer dengan gradient descent dan mengevaluasinya pada *held-out novel view*.
- **LO6–LO7:** Mendiagnosis kegagalan rekonstruksi akibat cakupan view sempit (`nerf_bug.py`: 2 view rapat vs 8 view menyebar), serta mencatat provenans & lisensi aset 3D gratis/AI.
- **LO8:** Membangun & merilis aplikasi web Augmented Reality nyata (`<model-viewer>`, `ar-scale="fixed"`, 5 hotspot dwibahasa ketuk-untuk-belajar + mode kuis) di GitHub Pages (HTTPS).

## Navigasi Isi Folder
- [`01-studi-pendahuluan.md`](./01-studi-pendahuluan.md) — Pertanyaan pra-modul (Q1–Q5), pustaka, & kriteria penilaian.
- [`02-praktikum.md`](./02-praktikum.md) — Checklist Lab 1–3, perintah eksekusi, & daftar jebakan umum (pitfalls).
- [`PREDICTION.md`](./PREDICTION.md) — Prediksi tertulis oklusi hotspot AR & diagnosis pra-perbaikan `nerf_bug.py` (wajib commit sebelum eksperimen).
- [`03-laporan-analisis.md`](./03-laporan-analisis.md) — Kerangka laporan analisis (A1–A5), persiapan Viva, & rubrik resmi.
- [`figures/`](./figures/) — Bukti visual kurva training MSE, novel view vs training view, verifikasi gradien, & screenshot aplikasi AR.
