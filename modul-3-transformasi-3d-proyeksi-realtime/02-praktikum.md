# Modul 3 — Checklist Praktikum (`code/Module3/`)

## Perintah Utama
```powershell
cd code/Module3
python make_model.py
python tests.py
python worked_example.py
python raster3d.py --model data/pusaka_model.obj --w 256 --h 256
python raytrace.py --model data/pusaka_model.obj --w 256 --h 256
python compare.py out/temple_raster.ppm out/temple_rt.ppm
python broken_scene.py --all
npx serve .   # buka http://localhost:3000/web/
```

## Informasi Toolchain (Tercatat & Terverifikasi)
- **OS:** `Windows-11-10.0.26300-SP0`
- **Python / NumPy / Pillow / Matplotlib:** `Python 3.13.0` / `NumPy 2.4.4` / `Pillow 12.1.1` / `Matplotlib 3.10.8`
- **Node.js / Three.js:** `Node v24.19.0` / `Three.js 0.160.0` (CDN importmap + `OrbitControls` + `OBJLoader`)
- **Tanggal Verifikasi:** `2026-12-21`

---

## Lab 1: Model Candi Pusaka3D + Telusuran 6 Space + Refleksi Insiden
- [x] `python make_model.py` menghasilkan `data/pusaka_model.obj` (`120 verts, 180 triangles`) dan `data/relief.ppm` (`256×256, 196,623 B`).
- [x] Telusuran 1 vertex `(2, 3, 4, 1)` melalui 6 coordinate space (`Object -> World -> View -> Clip -> NDC -> Screen`) diverifikasi manual & cocok dengan `python worked_example.py`.
- [x] Telusuran kolom matriks `M` dan `V` serta refleksi kasus Nathan Reed (2015) & OpenGL vs Direct3D terdokumentasi di `01-studi-pendahuluan.md` & `03-laporan-analisis.md`.

## Lab 2: Pipeline NumPy From-Scratch + Diagnosis 3 Bug
- [x] `transforms.py`, `raster3d.py` (near-clip, bagi `w`, z-buffer barycentric, UV bilinear perspective-correct, Lambert), dan `raytrace.py` (pinhole + Möller–Trumbore) lulus `python tests.py` (**`ALL CHECKS PASSED`**; `ref/temple_ref.ppm` byte-identical).
- [x] `compare.py out/temple_raster.ppm out/temple_rt.ppm` menghasilkan **`PSNR: 76.9 dB`, `SSIM: 1.000`, `mean |diff|: 0.0`, `max |diff|: 10`** (dua renderer independen).
- [x] **STOP Gate:** `PREDICTION.md` di-commit sebelum melihat `broken_scene.py`; seluruh 3 bug diverifikasi dengan bukti SSIM & histogram depth (`figures/broken_scenes_3bugs.png` & `figures/zfight_depth_hist.png`):
  - `inside-out`: `SSIM = 0.790`, `PSNR = 14.3 dB` (`31,059` vs `33,546` fragments, depth diff `0.082 NDC`)
  - `zfight`: `near=1e-3` (`2,852` px salah) vs `near=1.0` (`184` px), `SSIM = 0.779`, `PSNR = 16.7 dB`
  - `stretched`: `SSIM = 0.594`, `PSNR = 11.5 dB`
- [x] Contoh E4 (`u=0.1` perspective-correct vs `u=0.5` naif pada `wL=1, wR=9`) & piramida mipmap 4-level (`256 -> 128 -> 64 -> 32` linear-light box downscale) dibuktikan di `figures/uv_and_mipmap.png`.

## Lab 3: Renderer Real-Time WebGL + Keputusan + Ship
- [x] Viewer WebGL Three.js (`code/Module3/web/index.html`, `viewer.js`) terverifikasi memakai `OrbitControls`, `OBJLoader`, `DataTexture` untuk `relief.ppm`, `THREE.SRGBColorSpace`, `setPixelRatio(1)`, `512×512`, dan tombol `Export PPM`.
- [x] Benchmark in-process `256×256` (`raster3d.py` vs `raytrace.py`): **`128.8 ms`** vs **`1044.1 ms`** (**rasio `8.11×`**; total CLI `737.3 ms` vs `1780.0 ms`, `2.41×`) & bukti visual disimpan di `figures/raster_vs_raytrace.png`.
- [x] Seluruh suite `python tests.py` menghasilkan **`ALL CHECKS PASSED`**.
