# Grafika Komputer — Praktikum & Proyek Pusaka3D

Selamat datang di GitHub Organization resmi dokumentasi, kode *from-scratch*, dan presentasi interaktif untuk mata kuliah **Praktikum Grafika Komputer** (Program Sarjana S1 Informatika, Fakultas Teknik, Universitas Muhammadiyah Surabaya).

Seluruh modul dihubungkan oleh satu artefak lintas-modul bernama **Pusaka3D** — membawa satu subjek warisan budaya pilihan (default: candi bergaya Prambanan) dari **citra digital mentah**, **primitif & pipeline 2D**, **transformasi & renderer 3D real-time**, **animasi kinematika & game engine Godot 4**, hingga **grafika AI (NeRF, differentiable rendering) & aplikasi web Augmented Reality**.

## Portal Presentasi Interaktif (GitHub Pages)

Buka portal utama presentasi interaktif (HTML single-file, mendukung mode Dark/Light, simulator interaktif, & pelacak progres):
- **Portal Utama:** [`docs/index.html`](../../docs/index.html) (atau melalui URL GitHub Pages `https://<org>.github.io/<repo>/`)

## Peta Jalan Modul 1–5

| Modul | Folder | Topik Utama | Capaian (Sub-CPMK) | Konsep Inti & Tech Stack |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `modul-1-representasi-digital-warna-memori/` | Representasi Digital, Warna & Memori | **Sub-CPMK-1:** Menjelaskan representasi digital, pixel/citra, model warna, format berkas, & kebutuhan memori | Sampling Nyquist, bit depth, RGB/HSV, sRGB vs linear light, luma Rec. 709, CVD, VRAM/mip 4/3 (`Python + NumPy + Pillow`) |
| **2** | `modul-2-rendering-pipeline-primitif-2d/` | Rendering Pipeline & Primitif 2D | **Sub-CPMK-2:** Menjelaskan pipeline rendering & menampilkan primitif 2D/3D dengan pustaka grafika | Pipeline 7-tahap, forward vs backward, sample-centre `(x+0.5, y+0.5)`, DDA, Bresenham, edge function + top-left rule (`Node JS + Three.js`) |
| **3** | `modul-3-transformasi-3d-proyeksi-realtime/` | Transformasi 3D, Proyeksi, Texture & Real-Time | **Sub-CPMK-3 (UTS):** Menerapkan transformasi affine, proyeksi, texture mapping, & real-time rendering | Koordinat homogen 4x4, MVP, perspektif pinhole, near clipping, z-buffer, UV perspective-correct, mipmap, ray tracer (`NumPy + WebGL/Three.js`) |
| **4** | `modul-4-animasi-kinematika-game-engine/` | Animasi, Kinematika & Game Engine | **Sub-CPMK-5:** Menerapkan prinsip animasi, kinematika, & interpolasi serta membangun game di engine | Forward Kinematics, IK 2-bone (aturan cosinus), spline Catmull-Rom, Euler vs Quaternion (gimbal lock & slerp), foot-slide (`Python Stdlib + Godot 4`) |
| **5** | `modul-5-grafika-ai-nerf-world-model-ar/` | Grafika AI: NeRF, World Model & Augmented Reality | **Sub-CPMK-6 (& Integrasi Sub-CPMK-7):** Menerapkan grafika modern berbasis AI: NeRF, world model, & Augmented Reality | Pembangkitan ray pinhole, volume rendering compositing, differentiable renderer & finite-difference, provenans aset AI, `<model-viewer>` / WebXR (`Python + NumPy + pygltflib + WebXR`) |

## Standar Kualitas Repositori

1. **Verifikasi Kuantitatif:** Setiap implementasi *from-scratch* wajib dicocokkan terhadap pustaka referensi atau pembanding independen (mis. `max err = 0`, `PSNR/SSIM`, coverage `once/twice/gaps`, atau error FK-IK `< 1e-9`).
2. **Prediksi Sebelum Pengukuran:** Setiap eksperimen perbandingan/benchmark wajib didahului oleh prediksi tertulis di `PREDICTION.md` yang di-commit sebelum pengujian dijalankan.
3. **Reproduksi dari Bersih:** Seluruh proyek di `code/Module1..5/` harus lulus uji otomatis (`make test`, `node tests.mjs`, `python tests.py`) dari clone bersih tanpa langkah manual tersembunyi.
4. **Anti-404 GitHub Pages:** Seluruh presentasi HTML per modul wajib dicerminkan ke `docs/presentasi-modul-N.html` dan ditautkan secara relatif dari `docs/index.html`.
