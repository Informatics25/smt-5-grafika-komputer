# Modul 3 — Checklist Praktikum (`code/Module3/`)

## Perintah Utama
```bash
cd code/Module3
pip install -r requirements.txt
python make_model.py
python tests.py
python worked_example.py
python raster3d.py --model data/pusaka_model.obj --w 512 --h 512
python raytrace.py --model data/pusaka_model.obj --w 512 --h 512
python broken_scene.py --bug zfight
npx serve web
```

## Informasi Toolchain
- OS / Python / NumPy / Node / Browser / Three.js / Tanggal: `[Isi setelah cek]`

---

## Lab 1: Model Bangunan Sendiri + Telusuran 6 Space + Refleksi Insiden
- [ ] Bangun model low-poly bangunan sendiri (`mymodel.obj`, &ge;200 segitiga + UV/texture, catat lisensi) atau pakai `make_model.py`.
- [ ] Telusuri 1 vertex melewati 6 coordinate space (`Object -> World -> View -> Clip -> NDC -> Screen`), manual untuk 2 langkah pertama & cocokkan dengan `worked_example.py`.
- [ ] Tuliskan telusuran kolom matriks `M` dan `V` Anda.
- [ ] Baca 1 referensi (Three.js WebGLRenderer / LearnOpenGL Coordinate Systems / shader engine) & catat 1 perbedaan dari `transforms.py` (~0.5 halaman).
- [ ] Tulis refleksi kasus Nathan Reed (2015) & OpenGL vs Direct3D (Q4), tabel 4 konvensi, & usulan tes otomatis (~0.5 halaman).

## Lab 2: Pipeline NumPy From-Scratch + Diagnosis 3 Bug
- [ ] Implementasikan `transforms.py`, `raster3d.py` (near-clip, bagi `w`, z-buffer barycentric, UV bilinear perspective-correct, Lambert), dan `raytrace.py` (pinhole + Möller-Trumbore; PSNR &ge;60 dB vs rasteriser).
- [ ] **STOP Gate:** Commit `PREDICTION.md` sebelum melihat perbaikan `broken_scene.py`, lalu perbaiki `--bug inside-out`, `--bug zfight`, & `--bug stretched` beserta bukti SSIM & histogram depth.
- [ ] Reproduksi Contoh E4 (segitiga lantai `wL=1, wR=9`): tunjukkan `u=0.5` (naif) vs `u=0.1` (perspective-correct) & render perbedaannya.
- [ ] Bangun piramida mipmap 4-level (box downscale gamma-correct Modul 1) & tunjukkan hilangnya kelap-kelip dari jauh.
- [ ] Terapkan &ge;1 perbaikan pitfall (back-face culling + ukur penurunan fragment, Reverse-Z float depth, atau normal matrix inverse-transpose).

## Lab 3: Renderer Real-Time WebGL + Keputusan + Ship
- [ ] Muat model + texture di `web/` (Three.js, `OrbitControls`, directional light, colour management sRGB, `setPixelRatio(1)`), ekspor `512x512`.
- [ ] Bandingkan render NumPy vs Three.js via `compare.py` (PSNR/SSIM/citra selisih; jelaskan residual tepi/MSAA).
- [ ] Ukur frame time `raster3d.py` vs `raytrace.py`, rekonsiliasikan dengan `PREDICTION.md`, & tetapkan pilihan untuk viewer real-time vs beauty shot.
- [ ] Publikasikan `web/` ke GitHub Pages, simpan bukti visual ke `figures/`, & uji reproduksi dari clone bersih.

## Jebakan Umum (Pitfalls)
1. Urutan perkalian matriks (`P @ V @ M` column-vector vs row-vector).
2. `near` plane terlalu kecil (`0.001`) memicu z-fighting.
3. Membagi dengan `+z` alih-alih `-z` (world di belakang kamera).
4. Interpolasi UV linear di screen space (texture "berenang").
5. Tidak memakai mipmap, winding/backface terbalik, origin UV terbalik (atas-bawah), atau mencampur radian & derajat.
